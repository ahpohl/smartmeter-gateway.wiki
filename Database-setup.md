# Overview

The database setup uses [PostgreSQL](https://www.postgresql.org/) with [TimescaleDB](https://www.timescale.com/) and [pg_cron](https://github.com/citusdata/pg_cron) extensions. TimescaleDB was chosen as the time series backend because of the excellent [documentation](https://docs.timescale.com/timescaledb/latest/), its low memory requirements and SQL query language support. In summary the following tables are created:
* A live table is created and filled every second with raw data from the Smartmeter. A retention policy is setup to delete live data which is older than 7 days to keep space requirements small.
* Two continuous aggregates are created which consolidate the one second live data into a daily energy and into 5-min power averages.
* An archive table allows to insert older data and to make corrections to the daily data, _i.e._ when the Smartmeter was not running 24/7.
* A materialized view overlays the archive data with the daily table to generate a complete data set. The daily energy bill is calculated from the daily energy consumption. 
* Further materialized views consolidate the daily data into monthly and yearly summaries.
* pg_cron jobs are created to keep the materialized views up-to-date. Updates are scheduled every 15 minutes.

# Installation

These instructions are for Arch Linux, but the PostgreSQL setup itself is in principle applicable to any other operating system (although not tried). 

Install PostgreSQL and TimescaleDB packages:
```
$ yaourt -S postgresql timescaledb
```
Initialize the postgres database (as root):
```
$ su - postgres -c "initdb --locale en_US.UTF-8 -D '/var/lib/postgres/data'"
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
$ makepkg -Cfs
$ sudo pacman -U pg_cron-1.3.1-1-aarch64.pkg.tar.xz
```

# Database setup

Edit the main PostgreSQL config file to enable the TimescaleDB and pg_cron extensions:
```
$ nano /var/lib/postgres/data/postgresql.conf:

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
# Create tables, queries and cron jobs

Smartmeter tables:
```
psql -U postgres < /usr/share/smartmeter/postgres/smartmeter.sql
```
Archive table:
```
psql -U postgres < /usr/share/smartmeter/postgres/archive.sql
```
Continuous aggregates:
```
psql -U postgres < /usr/share/smartmeter/postgres/aggregates.sql
```
Materialized views:
```
psql -U postgres < /usr/share/smartmeter/postgres/views.sql
```
Cron jobs:
```
psql -U postgres < /usr/share/smartmeter/postgres/pg_cron.sql
```
Run the following script to verify all tables, queries and jobs have been created successfully:
```
psql -U postgres < /usr/share/smartmeter/postgres/verify.sql
```
After some testing, enable overlay with the live data (real-time updates):
```
psql -U postgres -d smartmeter
smartmeter=# ALTER MATERIALIZED VIEW cagg_power SET (timescaledb.materialized_only = false);
smartmeter=# ALTER MATERIALIZED VIEW cagg_daily SET (timescaledb.materialized_only = false);
```

# Customize your setup

The `smartmeter.sql` script pre-populates the sensors and plan tables with default meta data. The Smartmeter IDs need to be update to reflect the actual hardware, which are transmitted in the beginning of the raw datagram:
```
$ picocom -b 9600 -d 7 -y e /dev/ttyUSB0

/EBZ5DD3BZ06ETA_107                # serial number
1-0:0.0.0*255(1EBZ0100507409)      # custom ID
1-0:96.1.0*255(1EBZ0100507409)     # device ID
....
```
Issue the update query:
```
$ psql -U postgres -d smartmeter
UPDATE sensors SET 
  serial = 'EBZ5DD3BZ06ETA_107', 
  custom_id = '1EBZ0100507409', 
  device_id = '1EBZ0100507409'
WHERE "id" = '1';
``` 
The default electricity tafiff set in the Smartmeter configuration file most likely needs to be updated as well to match your actual plan:
```
UPDATE plan SET price = '0.2426', rate = '14.66' WHERE id = '1';
```
If your contract finishes or your plan changes for any reason, you need to update the configuration file and insert the new plan information into the plan table:
```
INSERT INTO plan (id, price, rate) VALUES ('2', '0.2154', '15.99');
```
# Edit data in the cagg_daily table

The continuous aggregate table is not editable directly, hence you need to copy the data into the archive table first and edit the data there. Sometimes this becomes necessary when for example the smartmeter daemon is not running for some reason and its missing some days. Copy the data from the `cagg_daily` table from the last date of the `archive` table up to the current date:
```
SELECT * FROM archive ORDER BY bucket_1d DESC LIMIT 1;

       bucket_1d        | sensor_id | plan_id |    energy_1d     |     total     
------------------------+-----------+---------+------------------+---------------
 2022-01-15 01:00:00+01 |         1 |       2 | 6.28441928000029 | 7816.79017053

COPY (SELECT * FROM cagg_daily WHERE bucket_1d > '2022-01-15 01:00:00+01' ORDER BY bucket_1d) TO '/tmp/daily.csv' WITH CSV DELIMITER ',' HEADER;
```
The resulting csv file can be edited with Excel or Libreoffice calc and then imported into the `archive` table as described in the next section.

# Import old data into archive

It is not possible to insert or edit the data directly in the tables cagg_daily or daily_view as they are constantly recreated and updated in the background. Hence, in case there is a mistake in the daily energy values (_i.e._ the Smartmeter was not running 24/7) or you have older data from a previous setup you want to import, the scripts have created an archive table for this purpose. The archive table can be edited and updated as you wish. For the import to work, the data needs to written into a csv file with following columns:
```
$ nano archive.csv

bucket_1d,sensor_id,plan_id,energy_1d,total
2021-03-25T00:00:00Z,1,2,10.271127,4805.073300
2021-03-26T00:00:00Z,1,2,8.165218,4815.344427
2021-03-27T00:00:00Z,1,2,8.835051,4823.509645
2021-03-28T00:00:00Z,1,2,8.583229,4832.344696
2021-03-29T00:00:00Z,1,2,10.330249,4840.927925
2021-03-30T00:00:00Z,1,2,8.500888,4851.258174
2021-03-31T00:00:00Z,1,2,7.259313,4859.759062
```
The csv file is copied into the table:
```
psql -U postgres -d smartmeter -c "\copy "archive" FROM 'archive.csv' DELIMITER ',' CSV HEADER"
```
In case you want to make corrections or updates to already collected daily energy data, you first need to copy the data from the cagg_daily table into the archive table (adjust the date range accordingly):
```
psql -U postgres -d smartmeter

smartmeter=# INSERT INTO archive (bucket_1d,sensor_id,plan_id,energy_1d,total)
(SELECT bucket_1d,sensor_id,plan_id,energy_1d,total FROM cagg_daily 
WHERE bucket_1d BETWEEN '2021-05-13 01:00:00+01' AND '2021-05-19 01:00:00+01');
```
Now there is probably an overlap between the data range in the archive and the data in the cagg_daily table. Therefore the daily view needs to be modified to filter the overlapping data:
```
$ cp /usr/share/smartmeter/postgres/views.sql ~/
```
Edit the script and insert the end date of the archive:
```
$ nano views.sql

CREATE MATERIALIZED VIEW daily_view
AS
SELECT
  bucket_1d AS time,
  energy_1d AS energy,
  energy_1d * price + rate * 12.0 / 365.0 AS bill,
  total,
  price,
  rate
FROM archive JOIN plan ON archive.plan_id = plan.id
GROUP BY bucket_1d, energy_1d, total, price, rate
UNION
SELECT
  bucket_1d AS time,
  energy_1d AS energy,
  energy_1d * price + rate * 12.0 / 365.0 AS bill,
  total,
  price,
  rate
FROM cagg_daily JOIN plan ON cagg_daily.plan_id = plan.id
--- insert end time of archive
WHERE bucket_1d > TIMESTAMP WITH TIME ZONE '2021-05-19 01:00:00+01'
GROUP BY bucket_1d, energy_1d, total, price, rate
ORDER BY time;
```
Recreate the materialized views:
```
psql -U postgres -d smartmeter < views.sql
```

# Optional: tune TimescaleDB

Install timescaledb-tune:

```
$ yaourt -S timescaledb-tune
```

Tune the PostgreSQL performance to your available cpus and memory:

```
$ timescaledb-tune -cpus 4 -memory 4GB -yes
$ systemctl restart postgresql
```

# TimescaleDB upgrade

Once in a while the TimescaleDB maintainer release a new package and the Smartmeter database stops working. In order to fix this, the database needs to be upgraded to use the new version of the TimescaleDB library. Connect without loading any plugins and issue the alter extension command:
```
$ psql -X -U postgres -d smartmeter -c "ALTER EXTENSION timescaledb UPDATE;"
```

# Backup and restore

In this section I will cover my database backup strategy and how to recover from a complete data loss using the point-in-time recovery. The postgres data directory gets copied once a week to a remote folder on my NAS server while the server is offline for a short time. This is equivalent to a PostgreSQL base backup taken with the `pg_basebackup` utility. For the very recent data I use continuous write-ahead-log (WAL) archiving which allows for point-in-time recovery. The WAL log records every change made to the database files and is replayed since the last checkpoint. For details how this works see the PostgreSQL [documentation](https://www.postgresql.org/docs/14/continuous-archiving.html).

Enable automatic WAL archiving in `postgresql.conf`:
```
archive_mode = on
archive_command = '/usr/local/bin/postgres-archive.sh %p %f'
wal_buffers = 16MB
```

The `postgres-archive.sh` script copies the WAL log files to the remote folder using the rsync protocol:
```
#!/bin/bash

RSYNC_PASSWORD="YOUR SECRET PASSWORD"
export RSYNC_PASSWORD
PGDATA="/var/lib/postgres/data"
WALPATH=$1
WALFILE=$2

rsync -aq --ignore-existing $PGDATA/$WALPATH admin@syno.fritz.box::NetBackup/wal/$WALFILE
exit $?
```

WAL log files which are older than 30 days are automatically deleted from the remote folder on the NAS. The log files, which take about 5 GB space in total, are pruned daily using the following command:
```
find /volume1/NetBackup/wal -mtime +30 -delete
```

To restore the data from the remote folder, we need to copy the `PGDATA` folder back to the database server, delete previous WAL files and create a special file which triggers the WAL logfile replay:
```
rsync -av admin@syno.fritz.box::NetBackup/postgres/data/* /var/lib/postgres/data
rm -rf pg_wal/* pg_dynshmem/* pg_notify/* pg_serial/* pg_snapshots/* pg_stat_tmp/* pg_subtrans/*
touch recovery.signal
```

Next we need to enable the replay of the WAL log files. Most importantly archival mode must be disabled on the server to prevent overwriting the WAL backup files on the remote folder. In `postgresql.conf`:
```
archive_mode = off
restore_command = '/usr/local/bin/postgres-restore.sh %p %f'
```

The `postgres-restore.sh` script is very similar to the `postgres-archive.sh` script, except source and destination directories are swapped:
```
#!/bin/bash

RSYNC_PASSWORD="YOUR SECRET PASSWORD"
export RSYNC_PASSWORD
PGDATA="/var/lib/postgres/data"
WALPATH=$1
WALFILE=$2

rsync -aq --ignore-existing admin@syno.fritz.box::NetBackup/wal/$WALFILE $PGDATA/$WALPATH
exit $?
```

When  the postgresql server is started, it begins to replay the write ahead logs between the time of the base backup and the WAL files available on the remote folder. Verify that the process completed successfully:
```
journalctl -f --unit postgresql
psql -U postgres -d smartmeter -c "SELECT time FROM live ORDER BY time DESC LIMIT 1"
```