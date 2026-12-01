# Continuous aggregates

## Partial-format migration

### Partial continuous-aggregate format removal

*(2.24.0)*

The next release will remove the deprecated partial format for continuous aggregates. Run `cagg_migrate` on each aggregate still in that format before upgrading. [Continuous aggregate migration](https://www.tigerdata.com/docs/use-timescale/latest/continuous-aggregates/migrate)

```sql
CALL cagg_migrate('metrics_hourly');
```

## WAL invalidation preview and removal

### WAL-based continuous aggregate invalidation removed

*(2.25.0)*

The preview WAL-based invalidation method has been removed. Use trigger-based invalidation and remove any configuration that enabled the WAL-based preview. [WAL-based invalidation removal](https://github.com/timescale/timescaledb/pull/9022)

### WAL-based continuous aggregate invalidation

*(2.22.0)*

The tech-preview `timescaledb.invalidate_using` option lets a continuous aggregate collect invalidations through hypertable triggers or through WAL logical decoding. When omitted, the aggregate inherits the hypertable's method. [Invalidation methods](https://github.com/timescale/timescaledb/pull/8306)

`timescaledb.cagg_processing_wal_batch_size` defaults to 10,000 entries. The invalidation processing memory limits `timescaledb.cagg_processing_low_work_mem` and `timescaledb.cagg_processing_high_work_mem` default to 38.4 MB and 51.2 MB, respectively. [Release changelog](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md#2220-2025-09-02)

### WAL-based invalidation feature switch

*(2.23.0)*

`timescaledb.enable_cagg_wal_based_invalidation` enables experimental WAL-based invalidation for continuous aggregates. [Feature switch](https://github.com/timescale/timescaledb/pull/8774)

```conf
timescaledb.enable_cagg_wal_based_invalidation = on
```

## Experimental policy API migration and behavior

### Experimental continuous-aggregate policy APIs

*(2.24.0)*

An upcoming release will remove `timescaledb_experimental.policies` and the experimental `add_policies`, `alter_policies`, `show_policies`, `remove_policies`, and `remove_all_policies` functions. Use the Jobs API to manage those policies. [Jobs API](https://www.tigerdata.com/docs/api/latest/jobs-automation)

### Experimental policy calls

*(2026-11-timescale-timescaledb-release-notes)*

In 2.32.0, a query can call `show_policies()` more than once. `add_policies()` and `alter_policies()` also work when a `drop_created_before` retention policy already exists on the hypertable or continuous aggregate. [Repeated calls](https://github.com/timescale/timescaledb/pull/10967) · [Existing retention policy](https://github.com/timescale/timescaledb/pull/10968)

## Refresh batching, order, and final buckets

### Incremental continuous aggregate refreshes

*(2.19.0)*

Continuous aggregate refresh policies can refresh in smaller, configurable batches. Refreshes materialize newer data before older data.

### Continuous aggregate refresh order

*(2.20.0)*

Set `refresh_newest_first => false` when adding a continuous aggregate refresh policy to process older batches first.

```sql
SELECT add_continuous_aggregate_policy(
    'metrics_hourly',
    start_offset => INTERVAL '7 days',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour',
    buckets_per_batch => 24,
    refresh_newest_first => false
);
```

### Incremental refresh policy default

*(2.21.0)*

Continuous aggregate refresh policies now use incremental refresh by default. [Default change](https://github.com/timescale/timescaledb/pull/8265)

### Refresh policy batch size

*(2.25.0)*

Continuous aggregate refresh policies now default to `buckets_per_batch => 10`, which limits each batch to ten time buckets. [Batch size default](https://github.com/timescale/timescaledb/pull/9031)

### Batched manual continuous aggregate refresh

*(2.28.0)*

`refresh_continuous_aggregate()` accepts batching controls for manual refreshes. This call processes up to three batches of 24 hourly buckets each, starting with the oldest. [Manual refresh batching](https://github.com/timescale/timescaledb/pull/9903)

```sql
CALL refresh_continuous_aggregate(
    'metrics_hourly',
    TIMESTAMPTZ '2026-06-01 00:00+00',
    TIMESTAMPTZ '2026-06-08 00:00+00',
    buckets_per_batch => 24,
    max_batches_per_execution => 3,
    refresh_newest_first => false
);
```

### Incremental refresh through the final bucket

*(2.29.0)*

An incremental continuous aggregate refresh now processes the last eligible bucket in its refresh window. [Final bucket fix](https://github.com/timescale/timescaledb/pull/10221)

## Concurrent and hierarchical refresh policies

### Concurrent continuous aggregate refreshes

*(2.21.0)*

Continuous aggregate refreshes can run concurrently over non-overlapping time ranges. A continuous aggregate can also have concurrent refresh policies for separate windows. [Concurrent refreshes](https://github.com/timescale/timescaledb/pull/8187) · [Concurrent policies](https://github.com/timescale/timescaledb/pull/8274)

### Concurrent refresh policies for hierarchical continuous aggregates

*(2.29.0)*

Concurrent refresh policies now work on continuous aggregates built on top of other continuous aggregates. [Hierarchical refresh policies](https://github.com/timescale/timescaledb/pull/10048)

## Tiered data in policy refreshes

### Tiered data in continuous aggregate refresh policies

*(2.18.0)*

Set `include_tiered_data => true` in `add_continuous_aggregate_policy` to allow policy refreshes to read tiered data.

## Query functions

### Continuous aggregate functions

*(2.20.0)*

Continuous aggregates experimentally accept non-immutable functions and window functions. To use window functions, enable `timescaledb.enable_cagg_window_functions`, which defaults to `off`.

```sql
SET timescaledb.enable_cagg_window_functions = on;
```

### Set-returning functions in continuous aggregates

*(2.23.0)*

Continuous aggregate queries can use set-returning functions such as `generate_series` in the select list. [Set-returning functions](https://github.com/timescale/timescaledb/pull/8703)

```sql
CREATE MATERIALIZED VIEW metrics_hourly WITH (timescaledb.continuous) AS
SELECT time_bucket(INTERVAL '1 hour', time) AS bucket,
       generate_series(1, 2) AS slot,
       count(*) AS sample_count
FROM metrics
GROUP BY bucket;
```

## Adding aggregate columns and DDL privileges

### Adding an aggregate column

*(2.28.0)*

Add a stored generated column to an existing continuous aggregate to materialize another aggregate over its source data. Existing rows start with `NULL` in the new column, and a forced refresh backfills the requested time window. [Adding columns](https://github.com/timescale/timescaledb/pull/9825)

```sql
ALTER MATERIALIZED VIEW metrics_hourly
    ADD COLUMN mean_value double precision GENERATED ALWAYS AS (avg(value)) STORED;

CALL refresh_continuous_aggregate(
    'metrics_hourly',
    TIMESTAMPTZ '2026-06-01 00:00+00',
    TIMESTAMPTZ '2026-06-08 00:00+00',
    force => true
);
```

### Continuous aggregate DDL privileges

*(2026-11-timescale-timescaledb-release-notes)*

Creating a continuous aggregate in 2.32.0 requires `CREATE` privilege on the target schema. In 2.32.1, creating indexes and analyzing expressions for newly added columns run as the calling user. [Schema privilege](https://github.com/timescale/timescaledb/pull/10919) · [Index creation](https://github.com/timescale/timescaledb/pull/11031) · [Expression analysis](https://github.com/timescale/timescaledb/pull/11029)

## Invalidation processing and bulk loads

### Continuous aggregate invalidation APIs

*(2.20.0)*

Separate APIs are available for the hypertable invalidation log and for materialization invalidations. [Hypertable invalidations](https://github.com/timescale/timescaledb/pull/7992) · [Materialization invalidations](https://github.com/timescale/timescaledb/pull/8027)

### Hypertable invalidation processing

*(2.21.0)*

Hypertable invalidations can be processed through a dedicated background policy or invoked directly through a function. An option lets callers skip hypertable invalidation processing. [Policy](https://github.com/timescale/timescaledb/pull/8131) · [Function](https://github.com/timescale/timescaledb/pull/8141) · [Skip option](https://github.com/timescale/timescaledb/pull/8191)

### Invalidation consumption during forced refresh

*(2.26.0)*

A continuous aggregate refresh with `force => true` now consumes pending invalidations for the refreshed window, so later refreshes can skip those already processed. [Forced refresh](https://github.com/timescale/timescaledb/pull/9401)

### Skipping continuous aggregate invalidation during bulk loads

*(2.28.0)*

`timescaledb.skip_cagg_invalidation` defaults to `off`. Enable it for the load transaction to suppress invalidation tracking for its DML and DDL, then force a refresh of the affected time window to update existing materializations. [Invalidation setting](https://github.com/timescale/timescaledb/pull/9842)

```sql
BEGIN;
SET LOCAL timescaledb.skip_cagg_invalidation = on;
INSERT INTO metrics (time, value) SELECT time, value FROM metrics_staging;
COMMIT;
```

### Continuous aggregate invalidation after MERGE and chunk drops

*(2026-10-timescale-timescaledb-release-notes)*

`MERGE` updates and deletes now invalidate the affected continuous aggregate buckets, as does dropping a chunk by an unqualified name. [MERGE invalidation](https://github.com/timescale/timescaledb/pull/10508) · [Chunk drop invalidation](https://github.com/timescale/timescaledb/pull/10783)

## Columnstore layout, refresh compression, and policies

### Columnstore layout defaults for continuous aggregates

*(2.25.0)*

Compressed continuous aggregates use new defaults for `segmentby` and `orderby`. Specify these options explicitly if you rely on a particular columnstore layout. [Continuous aggregate layout defaults](https://github.com/timescale/timescaledb/pull/9038)

### Direct Compress during continuous aggregate refresh

*(2.25.0)*

Enable `timescaledb.enable_direct_compress_on_cagg_refresh` to let refreshes write directly to the columnstore. This option is experimental and defaults to off. [Direct Compress for refreshes](https://github.com/timescale/timescaledb/pull/8777)

```sql
SET timescaledb.enable_direct_compress_on_cagg_refresh = on;
```

### Compression in continuous aggregate refresh policies

*(2.27.0)*

A refresh policy on a compressed continuous aggregate can run compression in the same job as the refresh. [Refresh policy compression](https://github.com/timescale/timescaledb/pull/9437)

### Columnstore policy creation on continuous aggregates

*(github-releases)*

Starting with 2.27.2, `add_columnstore_policy()` skips the refresh-policy check when adding a columnstore policy to a continuous aggregate. [Policy change](https://github.com/timescale/timescaledb/pull/9895)

## Storage parameters and maintenance

### PostgreSQL storage parameters on continuous aggregates

*(2.25.0)*

`ALTER MATERIALIZED VIEW ... SET` accepts PostgreSQL storage parameters for continuous aggregates. [Storage parameter support](https://github.com/timescale/timescaledb/pull/9046)

```sql
ALTER MATERIALIZED VIEW metrics_hourly SET (fillfactor = 80);
```

### Resetting materialization table options

*(2.27.0)*

Use `ALTER TABLE ... RESET` on a continuous aggregate's materialization hypertable to clear a table option. [Reset support](https://github.com/timescale/timescaledb/pull/9504)

```sql
ALTER TABLE _timescaledb_internal._materialized_hypertable_2 RESET (fillfactor);
```

### Continuous aggregate maintenance

*(2.28.0)*

`ANALYZE` and `VACUUM` accept the continuous aggregate directly and run against its materialization hypertable. [Maintenance commands](https://github.com/timescale/timescaledb/pull/4054)

```sql
VACUUM metrics_hourly;
ANALYZE metrics_hourly;
```

## Query rewrites

### Continuous aggregate query rewrites

*(2.27.0)*

Enable `timescaledb.enable_cagg_rewrites` to let the planner use a continuous aggregate whose aggregation exactly matches the query. Enable `timescaledb.cagg_rewrites_debug_info` for rewrite diagnostics. Both settings default to `off`. [Query rewrites](https://github.com/timescale/timescaledb/pull/8967) · [Settings](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md)

```sql
SET timescaledb.enable_cagg_rewrites = on;
SET timescaledb.cagg_rewrites_debug_info = on;
```

## UUIDv7 time buckets

### UUIDv7 time buckets and continuous aggregates

*(2.24.0)*

`time_bucket` accepts UUIDv7 values directly and returns a `timestamptz`. Use the UUIDv7 partition column as the bucket input when defining a continuous aggregate on a UUIDv7-partitioned hypertable. [Time bucketing](https://github.com/timescale/timescaledb/pull/8908) · [Continuous aggregates](https://github.com/timescale/timescaledb/pull/8939)

```sql
CREATE MATERIALIZED VIEW events_hourly WITH (timescaledb.continuous) AS
SELECT time_bucket(INTERVAL '1 hour', event_id) AS bucket, count(*) AS event_count
FROM events
GROUP BY bucket;
```

## Time-bucket validation and date offsets

### Time interval validation

*(2.27.0)*

With a `date` input, `time_bucket` rejects sub-day offsets. The `chunk_interval` setting rejects negative intervals, and creating a continuous aggregate requires a positive bucket width. [Date offsets](https://github.com/timescale/timescaledb/pull/9479) · [Chunk intervals](https://github.com/timescale/timescaledb/pull/9490) · [Bucket widths](https://github.com/timescale/timescaledb/pull/9717)

### Negative day offsets for date buckets

*(2026-10-timescale-timescaledb-release-notes)*

The `date` overload of `time_bucket()` now accepts negative whole-day offsets. [Date offsets](https://github.com/timescale/timescaledb/pull/10765)

```sql
SELECT time_bucket(INTERVAL '7 days', DATE '2026-10-20', INTERVAL '-1 day');
```

## GapFill timezones, bounds, and window aggregates

### Constant timezone for `time_bucket_gapfill`

*(2.26.0)*

The `timezone` argument to `time_bucket_gapfill` must now be constant. Use a timezone literal when specifying it. [Timezone requirement](https://github.com/timescale/timescaledb/pull/7629)

```sql
SELECT time_bucket_gapfill(INTERVAL '1 hour', time, timezone => 'Europe/Helsinki') AS bucket,
       count(*) AS sample_count
FROM metrics
WHERE time >= TIMESTAMPTZ '2026-03-24 00:00:00+00'
  AND time <  TIMESTAMPTZ '2026-03-25 00:00:00+00'
GROUP BY bucket;
```

### Subquery results as GapFill bounds

*(2.28.0)*

`time_bucket_gapfill` accepts a scalar subquery result as a bound when PostgreSQL supplies it as an execution-time parameter. [GapFill parameter support](https://github.com/timescale/timescaledb/pull/9821)

```sql
SELECT time_bucket_gapfill(
           INTERVAL '1 hour', time,
           start => (SELECT min(time) FROM metrics),
           finish => TIMESTAMPTZ '2026-06-08 00:00+00'
       ) AS bucket, avg(value)
FROM metrics
GROUP BY bucket;
```

### GapFill with window aggregates over constants

*(2.29.2)*

`time_bucket_gapfill()` now works in queries that use window aggregates over constants.

## Time-bucket functions, joins, and first/last aggregates

### `first` and `last` aggregates

*(2.28.1)*

`first` and `last` now work in `HAVING`. Calls that share a value column and use different ordering columns now honor their respective orderings. [HAVING support](https://github.com/timescale/timescaledb/pull/10059) · [Ordering fix](https://github.com/timescale/timescaledb/pull/10060)

The release also fixes an internal error involving unsortable types. [Type handling](https://github.com/timescale/timescaledb/pull/10061)

### User-defined `time_bucket` functions

*(2.29.2)*

Queries that call a user-defined `time_bucket` function no longer raise SQLSTATE `XX000` because of the function name.

### Joins on time buckets

*(2026-09-timescale-timescaledb-release-notes)*

2.30.0 corrects potentially wrong results when a join condition uses `time_bucket`. [Time-bucket join fix](https://github.com/timescale/timescaledb/issues/9905)

## Variable-width bucket refresh fixes

### Refresh with variable-sized buckets and negative offsets

*(2026-10-timescale-timescaledb-release-notes)*

2.31.0 fixes a refresh loop that could run indefinitely when a continuous aggregate uses variable-sized buckets and a negative offset. [Refresh loop fix](https://github.com/timescale/timescaledb/pull/10749)

### Refreshing the last invalidated variable-width bucket

*(2026-11-timescale-timescaledb-release-notes)*

2.32.0 fixes continuous aggregate refreshes that could skip the last invalidated bucket when buckets have variable widths. [Refresh fix](https://github.com/timescale/timescaledb/pull/10296) · [Bucket boundary fix](https://github.com/timescale/timescaledb/pull/10745)

## Granular refresh configuration and administration

### Granular continuous aggregate refresh settings

*(2026-09-timescale-timescaledb-release-notes)*

2.30.2 renames the granular refresh options to `timescaledb.cagg_granular_refresh_*`. Update existing configuration overrides to use the renamed settings. [Settings rename](https://github.com/timescale/timescaledb/pull/10613)

### Granular refresh administration

*(2026-10-timescale-timescaledb-release-notes)*

Disable granular refresh on a hypertable before altering or dropping its tracking column. You can now change a hypertable's granular refresh offsets and inspect granular refresh through informational views, while continuous aggregate materialization hypertables reject granular refresh. [Disable API](https://github.com/timescale/timescaledb/pull/10546) · [Tracking column](https://github.com/timescale/timescaledb/pull/10512) · [Offsets](https://github.com/timescale/timescaledb/pull/10588) · [Informational views](https://github.com/timescale/timescaledb/pull/10589) · [Materialization restriction](https://github.com/timescale/timescaledb/pull/10517)

## Refresh logging and statistics

### Continuous aggregate refresh logging

*(2.24.0)*

Continuous aggregate refresh messages now use `DEBUG1`. Set `log_min_messages` to `DEBUG1` or a more verbose level to include them in the server log. [Refresh log level](https://github.com/timescale/timescaledb/pull/8853)

### Continuous aggregate refresh statistics

*(2026-10-timescale-timescaledb-release-notes)*

Set `timescaledb.cagg_refresh_stats_level` to `summary` or `verbose_log` to collect refresh statistics, which include counts of rows materialized and deleted. The default is `off`. [Statistics setting](https://github.com/timescale/timescaledb/pull/10730) · [Row counts](https://github.com/timescale/timescaledb/pull/10780)

```sql
SET timescaledb.cagg_refresh_stats_level = 'summary';
```
