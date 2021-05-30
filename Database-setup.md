# Overview

The database setup uses [PostgreSQL](https://www.postgresql.org/) with [TimescaleDB](https://www.timescale.com/) and [pg_cron](https://github.com/citusdata/pg_cron) extensions. TimescaleDB was chosen as the time series backend because of the excellent [documentation](https://docs.timescale.com/timescaledb/latest/), its low memory requirements and SQL query language support. In summary the following tables are created:
* A live table is created and filled every second with raw data from the Smartmeter. A retention policy is setup to delete live data which is older than 7 days to keep space requirements small.
* Two continuous aggregates are created which consolidate the one second interval energy consumption data into hourly and daily time periods.
* An archive table allows to insert older data and to make corrections to the daily data, _i.e._ when the Smartmeter was not running 24/7.
* A materialized view overlays the archive data with the daily table to generate a complete data set. The daily energy bill is calculated from the daily energy consumption. 
* A second materialized view consolidates the daily data into a monthly summary.
* pg_cron jobs are created to keep the daily and monthly materialized views up-to-date. Updates are scheduled every 15 minutes.

# Installation

These instructions are for Arch Linux, but the PostgreSQL setup itself is in principle applicable to any other operating system (although not tried). 

Install PostgreSQL and TimescaleDB packages:
```
$ yaourt -S postgresql timescaledb
```
Install pg_cron package:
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
Create users nodejs and grafana with default passwords:
```
$ psql -U postgres
CREATE USER nodejs WITH PASSWORD 'nodejs';
CREATE USER grafana WITH PASSWORD 'grafana';
```
Create databases, tables, continuous aggregates and views:
```
$ sh database_setup.sh
```
Create pg_cron database and jobs:
```
$ psql -U postgres -c "CREATE DATABASE pg_cron;"
$ psql -U postgres < pg_cron.sql
```
Enable overlay with live data (real-time updates):
```
smartmeter=# ALTER MATERIALIZED VIEW cagg_hourly SET (timescaledb.materialized_only = false);
smartmeter=# ALTER MATERIALIZED VIEW cagg_daily SET (timescaledb.materialized_only = false);
```

## Database verification

Verify that the timescaledb extension has been enabled:
```
smartmeter=# \dx
                                      List of installed extensions
    Name     | Version |   Schema   |                            Description                            
-------------+---------+------------+-------------------------------------------------------------------
 plpgsql     | 1.0     | pg_catalog | PL/pgSQL procedural language
 timescaledb | 2.1.1   | public     | Enables scalable inserts and complex queries for time-series data
(2 rows)
```
Verify that all tables and views have been created:
```
smartmeter=# \d
                    List of relations
 Schema |       Name        |       Type        |  Owner   
--------+-------------------+-------------------+----------
 public | archive           | table             | postgres
 public | cagg_daily        | view              | postgres
 public | cagg_hourly       | view              | postgres
 public | daily_view        | materialized view | postgres
 public | live              | table             | postgres
 public | live_lifetime_seq | sequence          | postgres
 public | monthly_view      | materialized view | postgres
 public | plan              | table             | postgres
 public | plan_id_seq       | sequence          | postgres
 public | sensors           | table             | postgres
 public | sensors_id_seq    | sequence          | postgres
```
Verify the pg_cron jobs have been created successfully:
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

Get detailed information of views, aggregates and cron jobs:
```
smartmeter=# 
smartmeter=# SELECT * FROM timescaledb_information.continuous_aggregates;
smartmeter=# SELECT * FROM timescaledb_information.jobs WHERE application_name LIKE 'Refresh Continuous%';
pg_cron=# select * from cron.job;

```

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