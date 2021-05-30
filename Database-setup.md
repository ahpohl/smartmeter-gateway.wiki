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
psql -U postgres -c "CREATE USER nodejs WITH PASSWORD 'nodejs';"
psql -U postgres -c "CREATE USER grafana WITH PASSWORD 'grafana';"
```
Create smartmeter and pg_cron databases:
```
psql -U postgres -c "CREATE DATABASE smartmeter;"
psql -U postgres -c "CREATE DATABASE pg_cron;"
```
## Tables, queries and cron jobs

Create smartmeter tables:
```
psql -U postgres < smartmeter.sql
```
Create archive table:
```
psql -U postgres < archive.sql
```
Create continuous aggregates
```
psql -U postgres < aggregates.sql
```
Create materialized views:
```
psql -U postgres < views.sql
```
Create cron jobs:
```
psql -U postgres < pg_cron.sql
```
Enable overlay with live data (real-time updates):
```
psql -U postgres -c smartmeter
smartmeter=# ALTER MATERIALIZED VIEW cagg_hourly SET (timescaledb.materialized_only = false);
smartmeter=# ALTER MATERIALIZED VIEW cagg_daily SET (timescaledb.materialized_only = false);
```

## Database verification

Run the following script to verify all tables, queries and jobs have been created successfully:
```
psql -U postgres < verify.sql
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