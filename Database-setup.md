# Overview

The database setup uses [PostgreSQL](https://www.postgresql.org/) with [TimescaleDB](https://www.timescale.com/) and [pg_cron](https://github.com/citusdata/pg_cron) extensions. TimescaleDB was chosen as the time series backend because of the excellent [documentation](https://docs.timescale.com/timescaledb/latest/), its low memory requirements and SQL query language support. In summary the following tables are created:
* A live table is created and filled every second with raw data from the Smartmeter. A retention policy is setup to delete live data which is older than 7 days to keep space requirements small.
* Two continuous aggregates are created which consolidate the one second interval energy consumption data into hourly and daily time periods.
* An archive table allows to insert older data and to make corrections to the daily data, _i.e._ when the Smartmeter was not running 24/7.
* A materialized view overlays the archive data with the daily table to generate a complete data set. The daily energy bill is calculated from the daily energy consumption. 
* A second materialized view consolidates the daily data into a monthly summary.
* pg_cron jobs are created to keep the daily and monthly materialized views up-to-date. Updates are scheduled every 15 minutes.

# Installation

These instructions are for Arch Linux, but the database setup is in principle applicable to any operating system supporting PostgreSQL and TimescaleDB (although not tried). 

## PostgreSQL and TimescaleDB packages
```
$ yaourt -S postgresql timescaledb
```
## pg_cron package
```
$ git clone https://aur.archlinux.org/pg_cron.git
```
Edit the PKGBUILD to bump the version from 1.2.0 to 1.3.1 (until the maintainer uploads an updated PKGBUILD):
```
pkgver=1.3.1
sha512sums=('e9758e1c3dfa12be05a9a24060d46a90299a821e0067690f07ea3356faade5fb3c157259aa553bbdb0fdb5582baedc8e51fb119ea0e78a5c88fb8bd3e6d047a6')
```
Build and install the package:
```
$ makepkg -s
$ pacman -U pg_cron-1.3.1-1-aarch64.pkg.tar.xz
```

# Database setup

Initialize the postgres database (as root):
```
$ su - postgres -c "initdb --locale en_US.UTF-8 -D '/var/lib/postgres/data'"
```

Edit the main PostgreSQL config file to enable the TimescaleDB and pg_cron extensions:
```
$ nano /var/lib/postgres/data/postgresql.conf`:

shared_preload_libraries = 'timescaledb,pg_cron'        # (change requires restart)
cron.database_name = 'pg_cron'
```

Enable and start the systemd service:
```
$ systemctl enable postgresql
$ systemctl start postgresql
```
Create the Smartmeter and pg_cron databases:
```
$ psql -U postgres
CREATE DATABASE smartmeter;
CREATE DATABASE pg_cron;
```
Create users nodejs and grafana with default passwords:
```
CREATE USER nodejs WITH PASSWORD 'nodejs';
CREATE USER grafana WITH PASSWORD 'grafana';
```

## Create tables and queries



Load the tables from the file [smartmeter.sql](https://github.com/ahpohl/smartmeter/blob/master/resources/postgres/smartmeter.sql):
```
$ psql -U postgres < smartmeter.sql
```

The SQL script enables the timescaledb extension on the smartmeter database, creates tables `live`, `plan` and `sensors`, converts `live` to a hypertable and prepopulates `sensor` and `plan` details. These should be adapted to your own needs. It also creates new users `grafana` with password `grafana` and `nodejs` with password `nodejs` and grants access to the newly created tables. A retention policy for the `live` data is set to 7 days in order to keep the space requirements small.

Verify that the timescaledb extension has been enabled and the tables are successfully created:

```
smartmeter=# \dx
                                      List of installed extensions
    Name     | Version |   Schema   |                            Description                            
-------------+---------+------------+-------------------------------------------------------------------
 plpgsql     | 1.0     | pg_catalog | PL/pgSQL procedural language
 timescaledb | 2.1.1   | public     | Enables scalable inserts and complex queries for time-series data
(2 rows)

smartmeter=# \dt
          List of relations
 Schema |  Name   | Type  |  Owner   
--------+---------+-------+----------
 public | live    | table | postgres
 public | plan    | table | postgres
 public | sensors | table | postgres
(3 rows)
```

## Aggregates

TimescaleDB allows to aggregate data into smaller time chunks using continuous aggregate queries. Create hourly and daily aggregate queries using the SQL script [aggregates.sql](https://github.com/ahpohl/smartmeter/blob/master/resources/postgres/aggregates.sql):

```
$ psql -U postgres < aggregates.sql
```

Verify that the continuous aggregates have been successfully created:

```
smartmeter=# \d cagg_hourly
                       View "public.cagg_hourly"
  Column   |           Type           | Collation | Nullable | Default 
-----------+--------------------------+-----------+----------+---------
 bucket_1h | timestamp with time zone |           |          | 
 energy_1h | double precision         |           |          | 
 total     | double precision         |           |          | 

smartmeter=# \d cagg_daily
                       View "public.cagg_daily"
  Column   |           Type           | Collation | Nullable | Default 
-----------+--------------------------+-----------+----------+---------
 bucket_1d | timestamp with time zone |           |          | 
 sensor_id | integer                  |           |          | 
 plan_id   | integer                  |           |          | 
 energy_1d | double precision         |           |          | 
 total     | double precision         |           |          | 
```

Verify the schedule intervals:

```
smartmeter=# SELECT view_name, schedule_interval, 
  config ->> 'start_offset' as start_offset,
  config ->> 'end_offset' as end_offset,
  next_start,
  materialization_hypertable_name
FROM timescaledb_information.continuous_aggregates ca
  INNER JOIN timescaledb_information.jobs j 
    ON ca.materialization_hypertable_name = j.hypertable_name
  WHERE view_name = 'cagg_daily';

 view_name  | schedule_interval | start_offset | end_offset |          next_start           | materialization_hypertable_name 
------------+-------------------+--------------+------------+-------------------------------+---------------------------------
 cagg_daily | 01:00:00          | 3 days       | 01:00:00   | 2021-03-31 23:02:19.615278+02 | _materialized_hypertable_3
(1 row)

smartmeter=# SELECT view_name, schedule_interval, 
  config ->> 'start_offset' as start_offset,
  config ->> 'end_offset' as end_offset,
  next_start,
  materialization_hypertable_name
FROM timescaledb_information.continuous_aggregates ca
  INNER JOIN timescaledb_information.jobs j 
    ON ca.materialization_hypertable_name = j.hypertable_name
  WHERE view_name = 'cagg_hourly';

  view_name  | schedule_interval | start_offset | end_offset |          next_start           | materialization_hypertable_name 
-------------+-------------------+--------------+------------+-------------------------------+---------------------------------
 cagg_hourly | 1 day             |              |            | 2021-04-01 22:02:19.59859+02  | _materialized_hypertable_2
 cagg_hourly | 01:00:00          | 1 day        | 00:01:00   | 2021-03-31 23:02:19.611876+02 | _materialized_hypertable_2
(2 rows)
```

Daily aggregates are created every hour in chunks of 3 days up to the past hour. Hourly aggregates are created every hour in 1 day chunks up to the last minute. Hourly data is automatically deleted after 7 days.

Real-time aggregates allow querying cached data from the aggregate tables simultaneously with the latest, not yet aggregated live data to present up-to-date data to the user. Enable real-time aggregates with:

```
smartmeter=# ALTER MATERIALIZED VIEW cagg_hourly SET (timescaledb.materialized_only = false);
smartmeter=# ALTER MATERIALIZED VIEW cagg_daily SET (timescaledb.materialized_only = false);
```

## Materialized views

Due to limitations of aggreagate queries, it is not allowed to calculate the bill on the fly and join external tables. Therefore the daily aggregate is not queried directly, but a standard materialized view is created instead. Create daily and monthly views using the SQL script [views.sql](https://github.com/ahpohl/smartmeter/blob/master/resources/postgres/views.sql):

```
$ psql -U postgres < views.sql
```


Enable pg_cron in the PostgreSQL config file:

```
shared_preload_libraries = 'timescaledb,pg_cron'        # (change requires restart)
cron.database_name = 'pg_cron'
```
Restart PostgreSQL:

```
$ systemctl restart postgresql
```

Create a new database `pg_cron` which stores the job schedule:

```
postgres=# CREATE database pg_cron;
```

Create jobs for updating the materialized views and to regularly purge the cron log using the SQL script [pg_cron.sql](https://github.com/ahpohl/smartmeter/blob/master/resources/postgres/pg_cron.sql):

```
$ psql -U postgres < pg_cron.sql
```

Verify the jobs have been created successfully:

```
pg_cron=# select * from cron.job;
 jobid |      schedule      |                    command                     | nodename  | nodeport |  database  | username | active |   jobname    
-------+--------------------+------------------------------------------------+-----------+----------+------------+----------+--------+--------------
     1 | 13 0 * * *         | DELETE                                        +| localhost |     5432 | pg_cron    | postgres | t      | purge_log
       |                    |     FROM cron.job_run_details                 +|           |          |            |          |        | 
       |                    |     WHERE end_time < now() - INTERVAL '3 days' |           |          |            |          |        | 
     2 | 0,15,30,45 * * * * | REFRESH                                       +| localhost |     5432 | smartmeter | postgres | t      | daily_view
       |                    |   MATERIALIZED VIEW CONCURRENTLY daily_view    |           |          |            |          |        | 
     3 | 1,16,31,46 * * * * | REFRESH                                       +| localhost |     5432 | smartmeter | postgres | t      | monthly_view
       |                    |   MATERIALIZED VIEW CONCURRENTLY monthly_view  |           |          |            |          |        | 
(3 rows)
```

The materialized views get updated every 15 minutes and the log is purged after 3 days.


## Optional: tune TimescaleDB

Install timescaledb-tune:

```
$ yaourt -S timescaledb-tune
```

Tune the PostgreSQL performance to your available cpus and memory:

```
$ timescaledb-tune -cpus 4 -memory 4GB -yes
$ systemctl restart postgresql
```

## TimescaleDB upgrade

Once in a while the TimescaleDB maintainer release a new package and the Smartmeter database stops working. In order to fix this, the database needs to be upgraded to use the new version of the TimescaleDB library. Connect without loading any plugins and issue the alter extension command:
```
$ psql -X -U postgres -d smartmeter

smartmeter=# ALTER EXTENSION timescaledb UPDATE;
INFO:  cmd executed: ALTER MATERIALIZED VIEW cagg_hourly SET (timescaledb.materialized_only=false) 
INFO:  cmd executed: ALTER MATERIALIZED VIEW cagg_daily SET (timescaledb.materialized_only=false) 
ALTER EXTENSION
```