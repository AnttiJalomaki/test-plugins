# Operations, Jobs, and Query Behavior

## Job naming, configuration, and memory

### Background job names (2.20.0)

Background jobs accept custom names. Continuous aggregate jobs have more descriptive default names, and the jobs informational view includes the continuous aggregate name. [Custom job names](https://github.com/timescale/timescaledb/pull/7958)

### Job configuration JSON errors (2.21.0)

Background-job configuration parsing now reports a JSON error code for invalid JSON. [Job configuration parsing](https://github.com/timescale/timescaledb/pull/8081)

### Merging background-job configuration (2.29.0)

Pass a JSONB object as `config_merge` to `alter_job()` to update selected settings while preserving the other keys in the existing configuration. This example changes the retention window for an existing retention job. [Configuration merge](https://github.com/timescale/timescaledb/pull/10225)

```sql
SELECT alter_job(1000, config_merge => '{"drop_after": "90 days"}'::jsonb);
```

### Job configuration check permissions (2026-11-timescale-timescaledb-release-notes)

Starting in 2.32.0, changing a job's configuration check function requires job ownership. [Job ownership check](https://github.com/timescale/timescaledb/pull/10988)

### Background worker memory (2.25.0)

Background worker jobs support a configurable `work_mem`. [Worker memory configuration](https://github.com/timescale/timescaledb/pull/9059)

## Job history, visibility, and policy permissions

### Job history retention limits (2.23.0)

Job history configuration accepts separate caps on the number of successful and failed runs retained for each job. [Job history limits](https://github.com/timescale/timescaledb/pull/8606)

### Job status before the first run (2.23.0)

`timescaledb_information.job_stats` now shows status for jobs that have yet to run. [Job status](https://github.com/timescale/timescaledb/pull/8567)

### Failed-job visibility (2.27.1)

The `job_errors` view now applies job ownership checks when showing failed jobs. [Job error visibility](https://github.com/timescale/timescaledb/pull/9799)

### Job history after an upgrade (2.28.1)

2.28.1 corrects the `bgw_job_stat_history` definition to address a `job_history` view issue reported after upgrades to 2.28.0. [Job history fix](https://github.com/timescale/timescaledb/pull/10069)

### Reorder policy removal (2.27.1)

Reorder policy removal now protects policy information from unauthorized callers. [Policy removal](https://github.com/timescale/timescaledb/pull/9801)

## Job ownership, cancellation, restarts, and transaction control

### Background worker ownership (2026-11-timescale-timescaledb-release-notes)

Starting in 2.32.0, the scheduler runs as the database owner, who can start, stop, and restart background workers without superuser privileges. Database commands that stop or restart those workers check database ownership, and a PostgreSQL restart applies the loader changes. [Scheduler role](https://github.com/timescale/timescaledb/pull/10983) · [Worker control](https://github.com/timescale/timescaledb/pull/10953) · [Ownership checks](https://github.com/timescale/timescaledb/pull/10966)

### Ownership of user-defined jobs (2026-10-timescale-timescaledb-release-notes)

Changing a hypertable's owner now preserves the owners of its user-defined jobs. [Job ownership](https://github.com/timescale/timescaledb/pull/10844)

### Graceful background-job cancellation (2.26.0)

Deleting a running background job now uses graceful cancellation. The release removes the advisory locks previously used by background jobs. [Job cancellation](https://github.com/timescale/timescaledb/pull/9312)

### Job restart delay after a crash (2026-11-timescale-timescaledb-release-notes)

In 2.32.1, reloading the scheduler's job list preserves the wait before a crashed job is restarted. [Restart delay fix](https://github.com/timescale/timescaledb/pull/10971) · [Follow-up fix](https://github.com/timescale/timescaledb/pull/11086)

### Commits inside manually run jobs (2026-11-timescale-timescaledb-release-notes)

In 2.32.1, a job invoked with `CALL run_job(...)` can commit when PostgreSQL permits transaction control, such as in a top-level call. [Manual job commit fix](https://github.com/timescale/timescaledb/pull/11019)

## Telemetry role and connection verification

### Telemetry execution and connections (2026-11-timescale-timescaledb-release-notes)

Starting in 2.32.0, the telemetry job runs as the database owner. Telemetry SSL connections verify the server certificate. [Job role](https://github.com/timescale/timescaledb/pull/10960) · [Certificate verification](https://github.com/timescale/timescaledb/pull/10965)

## Columnar scans and diagnostics

### Columnar scan plan node (2.22.0)

In `EXPLAIN` output, the `DecompressChunk` custom scan node is now named `ColumnarScan`. [Plan node rename](https://github.com/timescale/timescaledb/pull/8376)

### Columnar scan debug setting (2026-10-timescale-timescaledb-release-notes)

Replace overrides for `timescaledb.enable_columnarscan` with `timescaledb.debug_enable_columnarscan` when debugging columnar scans. [Setting rename](https://github.com/timescale/timescaledb/pull/10666)

### Experimental columnar index scans (2.25.0)

`timescaledb.enable_columnarindexscan` enables scans that can return results directly from compression metadata. The setting is experimental and defaults to off. [Columnar index scans](https://github.com/timescale/timescaledb/pull/9088)

### Columnar index scans enabled (2.26.0)

`ColumnarIndexScan` is now enabled by default. In `EXPLAIN`, look for this node on eligible columnstore queries using `COUNT`, `MIN`, `MAX`, or supported forms of `FIRST` and `LAST`. [Columnar index scan default](https://github.com/timescale/timescaledb/pull/9267)

### Columnar index scans for grouped queries (2.27.1)

Queries that group by an expression or use `GROUPING SETS`, `ROLLUP`, or `CUBE` are excluded from `ColumnarIndexScan`. [Grouping expressions](https://github.com/timescale/timescaledb/pull/9828) · [Grouping sets](https://github.com/timescale/timescaledb/pull/9830)

### Metadata-only scans for LIMIT 1 (2026-10-timescale-timescaledb-release-notes)

`timescaledb.enable_columnarscan_metadata_only` defaults to `on` and lets eligible `LIMIT 1` queries on compressed chunks read batch metadata without decompressing rows. Set it to `off` to disable these scans. [Metadata-only scans](https://github.com/timescale/timescaledb/pull/10770) · [Setting default](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

### Columnar scan filter pushdown (2.27.0)

`timescaledb.enable_columnar_scan_filter_pushdown` controls whether columnar scans push filters down to the compressed scan level and defaults to `on`. [Settings](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md)

```sql
SET timescaledb.enable_columnar_scan_filter_pushdown = off;
```

### Bloom filtering diagnostics for updates and deletes (2.27.0)

For `UPDATE` and `DELETE` with equality predicates on columnstore data, `EXPLAIN (ANALYZE)` can report `Compressed batches filtered` and a separate count of batches filtered after decompression. These counters show which filtering happened before decompression. [Bloom filtering](https://github.com/timescale/timescaledb/pull/9399)

## SkipScan and aggregate result fixes

### Multikey SkipScan (2.22.0)

SkipScan supports multiple `DISTINCT` keys when all keys are guaranteed non-null. `timescaledb.enable_multikey_skipscan` controls this behavior and defaults to `on`. [Multikey SkipScan](https://github.com/timescale/timescaledb/pull/8513)

### Compressed SkipScan results (2.29.2)

Compressed SkipScan now includes uncompressed rows when the sort keys differ from the `DISTINCT` keys. This corrects affected `COUNT(DISTINCT ...)` results.

### Columnar MIN and MAX results (2.29.0)

Columnar `MIN` and `MAX` now match PostgreSQL’s aggregate results in cases affected by the previous inconsistency. [Aggregate correctness](https://github.com/timescale/timescaledb/pull/10052)

### `first` and `last` aggregates (2.28.1)

`first` and `last` now work in `HAVING`. Calls that share a value column and use different ordering columns now honor their respective orderings. [HAVING support](https://github.com/timescale/timescaledb/pull/10059) · [Ordering fix](https://github.com/timescale/timescaledb/pull/10060)

The release also fixes an internal error involving unsortable types. [Type handling](https://github.com/timescale/timescaledb/pull/10061)

## Chunk expansion and exclusion

### Predicate filtering on fully matched chunks (2.25.0)

`timescaledb.enable_qual_filtering` defaults to on. It lets the planner omit predicates for chunks whose entire range satisfies the filter. [2.25.0 settings](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md)

### Chunk exclusion for UPDATE and DELETE (2.29.0)

`timescaledb.enable_hypertable_expansion_for_dml` defaults to `on`. The optimized expansion scopes chunk-level `ROW EXCLUSIVE` locks to the chunks selected for the statement. Set it to `off` to use PostgreSQL’s generic inheritance expansion. [Hypertable expansion](https://github.com/timescale/timescaledb/pull/9315)

```sql
SET timescaledb.enable_hypertable_expansion_for_dml = off;
```

### Deferred chunk expansion (2026-09-timescale-timescaledb-release-notes)

In 2.30.0, `timescaledb.enable_deferred_chunk_append` defaults to `on` and lets `DeferredChunkAppend` enumerate hypertable chunks on demand at execution time. Version 2.30.1 fixes duplicate rows when `LIMIT` cannot be pushed down and a casting error reported in queries with enum columns. [DeferredChunkAppend](https://github.com/timescale/timescaledb/pull/10292) · [Duplicate rows](https://github.com/timescale/timescaledb/pull/10592) · [Casting fix](https://github.com/timescale/timescaledb/pull/10593)

```sql
SET timescaledb.enable_deferred_chunk_append = off;
```

### Runtime chunk exclusion in parallel queries (2026-09-timescale-timescaledb-release-notes)

2.30.0 fixes potentially wrong results when a parallel query excludes hypertable chunks at execution time using a filter with an uncorrelated subquery. [Parallel query fix](https://github.com/timescale/timescaledb/pull/10499)

### Chunk skipping at range boundaries and after writes (2026-10-timescale-timescaledb-release-notes)

2.31.0 corrects wrong results when filtering on a chunk-skipping column at the chunk's maximum value or after writes to a compressed chunk. [Chunk skipping fix](https://github.com/timescale/timescaledb/pull/10558)

### Cross-type partition comparisons (2.26.0)

2.26.0 fixes wrong results and crashes when a hypertable's partitioning column is compared with a value of another SQL type. [Cross-type comparisons](https://github.com/timescale/timescaledb/pull/9344)

## Time buckets and GapFill

### Constant timezone for `time_bucket_gapfill` (2.26.0)

The `timezone` argument to `time_bucket_gapfill` must now be constant. Use a timezone literal when specifying it. [Timezone requirement](https://github.com/timescale/timescaledb/pull/7629)

```sql
SELECT time_bucket_gapfill(INTERVAL '1 hour', time, timezone => 'Europe/Helsinki') AS bucket,
       count(*) AS sample_count
FROM metrics
WHERE time >= TIMESTAMPTZ '2026-03-24 00:00:00+00'
  AND time <  TIMESTAMPTZ '2026-03-25 00:00:00+00'
GROUP BY bucket;
```

### Subquery results as GapFill bounds (2.28.0)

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

### Time interval validation (2.27.0)

With a `date` input, `time_bucket` rejects sub-day offsets. The `chunk_interval` setting rejects negative intervals, and creating a continuous aggregate requires a positive bucket width. [Date offsets](https://github.com/timescale/timescaledb/pull/9479) · [Chunk intervals](https://github.com/timescale/timescaledb/pull/9490) · [Bucket widths](https://github.com/timescale/timescaledb/pull/9717)

### Negative day offsets for date buckets (2026-10-timescale-timescaledb-release-notes)

The `date` overload of `time_bucket()` now accepts negative whole-day offsets. [Date offsets](https://github.com/timescale/timescaledb/pull/10765)

```sql
SELECT time_bucket(INTERVAL '7 days', DATE '2026-10-20', INTERVAL '-1 day');
```

### User-defined `time_bucket` functions (2.29.2)

Queries that call a user-defined `time_bucket` function no longer raise SQLSTATE `XX000` because of the function name.

### GapFill with window aggregates over constants (2.29.2)

`time_bucket_gapfill()` now works in queries that use window aggregates over constants.

### Joins on time buckets (2026-09-timescale-timescaledb-release-notes)

2.30.0 corrects potentially wrong results when a join condition uses `time_bucket`. [Time-bucket join fix](https://github.com/timescale/timescaledb/issues/9905)

## Compressed predicates and collations

### NaN comparisons on compressed tables (2.18.0)

`WHERE` comparisons involving `NaN` on compressed tables now follow PostgreSQL comparison behavior.

### `IS NULL` with min/max sparse indexes (2.29.2)

2.29.2 fixes incorrect `IS NULL` results caused by min/max sparse-index pushdown on compressed data.

### Nondeterministic collations in vectorized text comparisons (2026-09-timescale-timescaledb-release-notes)

Starting in 2.30.2, vectorized text comparisons honor an explicitly specified nondeterministic collation. [Collation fix](https://github.com/timescale/timescaledb/pull/10682)

## Insert, update, and delete correctness

### `ON CONFLICT DO NOTHING` on compressed chunks (2.19.0)

A conflict on a compressed chunk no longer stops a multirow `INSERT ... ON CONFLICT DO NOTHING` from attempting subsequent rows.

### Unique column updates on compressed chunks (2.28.0)

Unsafe updates to unique columns on compressed chunks are now rejected. Convert affected chunks to rowstore before an update that hits this restriction. [Update restriction](https://github.com/timescale/timescaledb/pull/10003)

### Deletes with a false subquery predicate (2.28.1)

On a compressed hypertable, a `DELETE` whose subquery predicate returns a constant `false` now leaves all rows intact. [Delete behavior](https://github.com/timescale/timescaledb/pull/10089)

### Direct deletes with NULL array elements (github-releases)

2.28.3 fixes direct deletes on compressed data when the predicate uses an array containing `NULL`. Affected deletes could remove rows outside the intended predicate. [Delete fix](https://github.com/timescale/timescaledb/pull/10254)

### Conflict detection on writes (2026-09-timescale-timescaledb-release-notes)

2.30.1 fixes missed conflicts in `INSERT ... ON CONFLICT` on tables with multiple unique constraints. It also corrects conflict resolution for `NULL` values when single-column bloom filtering is used. [Multiple unique constraints](https://github.com/timescale/timescaledb/pull/10580) · [NULL conflict resolution](https://github.com/timescale/timescaledb/pull/10583)

### Conflict checks on compressed inserts (2026-10-timescale-timescaledb-release-notes)

Conflict checks for compressed inserts now use the unique index's collation. [Index collation](https://github.com/timescale/timescaledb/pull/10693)

### Concurrent updates and deletes (2026-11-timescale-timescaledb-release-notes)

2.32.0 fixes silent row skipping during concurrent `UPDATE` and `DELETE` operations on hypertables under `READ COMMITTED`. [Concurrent writes fix](https://github.com/timescale/timescaledb/pull/10902)

## COPY conversion errors and limits

### COPY conversion errors and reject limits (2026-11-timescale-timescaledb-release-notes)

Starting in 2.32.0, `COPY FROM ... WITH (ON_ERROR ignore)` skips rows with conversion errors. On PostgreSQL 18 and later, it also enforces `REJECT_LIMIT`. [Conversion errors](https://github.com/timescale/timescaledb/pull/10854) · [Reject limit](https://github.com/timescale/timescaledb/pull/10855)

## MERGE clauses

### MERGE on hypertables (2.28.0)

A `MERGE` targeting a hypertable now supports `WHEN NOT MATCHED BY SOURCE` on PostgreSQL versions that provide the clause. [Hypertable MERGE support](https://github.com/timescale/timescaledb/pull/9986)
