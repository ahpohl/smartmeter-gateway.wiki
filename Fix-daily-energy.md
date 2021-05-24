# Update or insert backdated daily energy

The current setup assumes that the Smartmeter is running 24/7 without interruptions and it also has no possibility to import older data, i.e. from a time before it was first installed. In case the Smartmeter is offline for a while and not collecting data, the resulting daily energy values are likely not correct.

Create an daily energy archive table where you can import older data or make corrections:
```
\c smartmeter

DROP TABLE IF EXISTS "archive";

CREATE TABLE "archive" (
  bucket_1d TIMESTAMPTZ NOT NULL,
  sensor_id INTEGER NOT NULL,
  plan_id INTEGER NOT NULL,
  energy_1d DOUBLE PRECISION,
  total DOUBLE PRECISION,
  CONSTRAINT sensor_id FOREIGN KEY (sensor_id) REFERENCES sensors (id),
  CONSTRAINT plan_id FOREIGN KEY (plan_id) REFERENCES plan (id)
);

SELECT create_hypertable('archive', 'bucket_1d');

\copy "archive" FROM 'import.csv' DELIMITER ',' CSV HEADER
\copy "archive" FROM 'archive.csv' DELIMITER ',' CSV HEADER

GRANT SELECT ON "archive" TO grafana;
```

Create materialized view from archive and daily continuous aggregate:
```
\c smartmeter

-- create daily view with data from archive and cagg_daily
DROP MATERIALIZED VIEW IF EXISTS daily_view CASCADE;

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
-- cagg_daily filtered by end date of archive
WHERE bucket_1d > '2021-05-23 02:00:00+02'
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
GROUP BY bucket_1d, energy_1d, total, price, rate
ORDER BY time;

-- index
CREATE UNIQUE INDEX daily_idx ON daily_view (time);

-- grant
GRANT SELECT ON TABLE daily_view TO grafana;
```
Now recreate monthly materialized view:
```
$ psql -U postgres < monthly_view.sql
```