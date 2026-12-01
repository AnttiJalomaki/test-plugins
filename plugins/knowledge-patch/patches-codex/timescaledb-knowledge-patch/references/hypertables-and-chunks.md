# Hypertables and chunks

## Declarative hypertable creation

### Declarative hypertable creation

*(2.20.0)*

`CREATE TABLE ... WITH (...)` can create a hypertable directly. Hypertable creation is blocked for tables that are implicitly part of a logical replication publication. [Declarative creation](https://github.com/timescale/timescaledb/pull/7929) · [Publication check](https://github.com/timescale/timescaledb/pull/7928)

### Columnstore at hypertable creation

*(2.21.0)*

Set the `columnstore` option in `CREATE TABLE ... WITH` to configure the columnstore when creating a hypertable. [Columnstore option](https://github.com/timescale/timescaledb/pull/8178)

```sql
CREATE TABLE metrics (time timestamptz NOT NULL, value double precision)
WITH (tsdb.hypertable, tsdb.columnstore = true);
```

### Apache 2 Edition declarative hypertables

*(2.22.0)*

The Apache 2 Edition accepts `CREATE TABLE ... WITH (tsdb.hypertable)` with the `columnstore` option omitted. [Apache 2 Edition DDL](https://github.com/timescale/timescaledb/pull/8422)

### Declarative hypertable defaults

*(2.23.0)*

`partition_column` is optional in `CREATE TABLE ... WITH (tsdb.hypertable)`. If the declaration enables the columnstore, it also creates a columnstore policy and sets the job's `next_start`. [Optional partition column](https://github.com/timescale/timescaledb/pull/8582) · [Automatic policy](https://github.com/timescale/timescaledb/pull/8588) · [Policy scheduling](https://github.com/timescale/timescaledb/pull/8799)

```sql
CREATE TABLE readings (time timestamptz NOT NULL, value double precision)
WITH (tsdb.hypertable, tsdb.columnstore = true);
```

## Table options and chunk intervals

### `tsdb` reloption prefix

*(2.19.0)*

Use `tsdb` as an alias for `timescaledb` in SQL `WITH` and `SET` clauses that specify TimescaleDB reloptions.

```sql
ALTER TABLE metrics SET (tsdb.enable_columnstore = true);
```

### Hypertable reloptions

*(2.20.0)*

`ALTER TABLE ... SET` can change the chunk time interval. It also accepts `columnstore` as an alias for `enable_columnstore`.

```sql
ALTER TABLE metrics SET (timescaledb.chunk_time_interval = '1 day');
ALTER TABLE metrics SET (timescaledb.columnstore = true);
```

### Mixed PostgreSQL and TimescaleDB table options

*(2.23.0)*

A single `ALTER TABLE ... SET` can set both PostgreSQL storage parameters and TimescaleDB table options. [Mixed options](https://github.com/timescale/timescaledb/pull/8581)

```sql
ALTER TABLE metrics SET (fillfactor = 80, tsdb.chunk_time_interval = '1 day');
```

### Table options for future chunks

*(2.23.0)*

Use `ALTER TABLE ONLY ... SET` on a hypertable to apply table option changes only to chunks created afterward. [Future chunk options](https://github.com/timescale/timescaledb/pull/8661)

```sql
ALTER TABLE ONLY metrics SET (fillfactor = 80);
```

### Default chunk time interval

*(2.26.0)*

`timescaledb.default_chunk_time_interval` is an expert setting that supplies the default chunk interval when creating a hypertable. [Default interval setting](https://github.com/timescale/timescaledb/pull/8983)

```sql
SHOW timescaledb.default_chunk_time_interval;
```

### Adaptive chunking removed

*(2.28.0)*

Use a fixed chunk interval for hypertables that relied on adaptive chunking. [Removal](https://github.com/timescale/timescaledb/pull/9934)

## UUIDv7 partitioning, chunk display, and retention

### UUIDv7 hypertable partitioning

*(2.22.0)*

A UUIDv7 column can serve as the time partitioning column of a hypertable. Chunk boundaries use the timestamp encoded in the UUID. `uuid_timestamp()` extracts that timestamp. [UUIDv7 partitioning](https://github.com/timescale/timescaledb/pull/8505) · [UUIDv7 functions](https://github.com/timescale/timescaledb/pull/8385)

```sql
SELECT uuid_timestamp('01990d68-8b10-7f6a-9b11-bf2623dce786'::uuid);
```

### Chunk management with UUIDv7 partitioning

*(2.23.0)*

`show_chunks()` and `drop_chunks()` now support hypertables partitioned by UUIDv7. [UUIDv7 chunk operations](https://github.com/timescale/timescaledb/pull/8746)

### UUIDv7 chunk range display

*(2.24.0)*

`timescaledb_information.chunks` displays time range bounds as timestamps for UUIDv7-partitioned hypertables. [Chunk range display](https://github.com/timescale/timescaledb/pull/8786)

### Retention policies on UUIDv7 hypertables

*(2.25.0)*

`add_retention_policy` accepts UUIDv7-partitioned hypertables with a time interval for `drop_after`. [UUIDv7 retention](https://github.com/timescale/timescaledb/pull/9102)

```sql
SELECT add_retention_policy('events', drop_after => INTERVAL '30 days');
```

## Constraints on hypertables and compressed chunks

### Dropping NOT NULL on compressed hypertables

*(2.18.0)*

`ALTER TABLE ... ALTER COLUMN ... DROP NOT NULL` now works on compressed hypertables.

```sql
ALTER TABLE metrics ALTER COLUMN value DROP NOT NULL;
```

### `SET NOT NULL` on compressed chunks

*(2.19.0)*

`ALTER COLUMN ... SET NOT NULL` now works on compressed chunks, so a hypertable can keep those chunks compressed while adding the constraint.

```sql
ALTER TABLE metrics ALTER COLUMN device_id SET NOT NULL;
```

### Constraints on compressed hypertables

*(2.20.0)*

Compressed hypertables support adding foreign keys and `CHECK` constraints, including `CHECK` on a newly added column. `ADD COLUMN` can also be combined with adding a `UNIQUE` constraint.

```sql
ALTER TABLE metrics ADD COLUMN quality integer CHECK (quality >= 0);
```

### Partitioning dimension constraints

*(2.29.2)*

2.29.2 repairs mismatched `CHECK` constraints on hypertable partitioning dimensions.

### Foreign keys referencing hypertables

*(2026-10-timescale-timescaledb-release-notes)*

`TRUNCATE ... CASCADE` now preserves foreign keys that reference a hypertable. `compress_chunk()` also works on chunks of a hypertable referenced by a foreign key. [Foreign key support](https://github.com/timescale/timescaledb/pull/10718)

## Column changes and row-level security

### Column type changes with columnstore enabled

*(2.24.0)*

`ALTER COLUMN ... TYPE` can change a hypertable column's type while the columnstore is enabled if the hypertable has no compressed chunks. [Column type changes](https://github.com/timescale/timescaledb/pull/8840)

```sql
ALTER TABLE metrics ALTER COLUMN value TYPE double precision;
```

### Immutable defaults on compressed columns

*(2.25.0)*

Compressed columns accept immutable constant expressions as defaults. [Default expressions](https://github.com/timescale/timescaledb/pull/9121)

```sql
ALTER TABLE metrics ADD COLUMN sample_weight integer DEFAULT (2 * 3);
```

### Column renames on compressed chunks

*(2.28.1)*

`ALTER TABLE ... RENAME COLUMN` now handles compressed chunks when renaming a hypertable column. [Column rename](https://github.com/timescale/timescaledb/pull/10091)

### Row-level security after dropping hypertable columns

*(2026-09-timescale-timescaledb-release-notes)*

2.30.0 corrects row-level security checks after a column is dropped from a hypertable. [Row-level security fix](https://github.com/timescale/timescaledb/pull/10515)

## Statement triggers, event triggers, and trigger state

### Trigger transition tables on hypertables

*(2.18.0)*

An `AFTER` trigger on a hypertable can reference a transition table containing the rows affected by a statement. Define the trigger on the hypertable because creating a transition-table trigger directly on a chunk raises an error.

```sql
CREATE FUNCTION log_metrics_insert() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'inserted % rows', (SELECT count(*) FROM inserted);
    RETURN NULL;
END;
$$;

CREATE TRIGGER log_metrics_insert
AFTER INSERT ON metrics
REFERENCING NEW TABLE AS inserted
FOR EACH STATEMENT EXECUTE FUNCTION log_metrics_insert();
```

### Event triggers on chunk creation

*(2.20.0)*

Set `timescaledb.enable_event_triggers = on` to fire event triggers when chunks are created. The setting defaults to `off`.

### Enabling and disabling hypertable triggers

*(2.27.0)*

Use `ALTER TABLE` on the hypertable to enable or disable a trigger. [Trigger support](https://github.com/timescale/timescaledb/pull/9648)

```sql
ALTER TABLE metrics DISABLE TRIGGER log_metrics_insert;
ALTER TABLE metrics ENABLE TRIGGER log_metrics_insert;
```

### Trigger state on columnstore-enabled hypertables

*(github-releases)*

Starting with 2.28.3, `ALTER TABLE ... ENABLE TRIGGER` and `ALTER TABLE ... DISABLE TRIGGER` also work on hypertables with the columnstore enabled. [Trigger support](https://github.com/timescale/timescaledb/pull/10179)

## Splitting and merging chunks

### Chunk merging

*(2.18.0)*

Existing chunks can now be merged.

### Merging compressed chunks

*(2.19.0)*

Chunk merging now accepts compressed chunks. A merge involving a frozen chunk is rejected.

### Chunk splitting and merging

*(2.20.0)*

Use `split_chunk` to split an uncompressed chunk at a specified time. Chunk merging is blocked on hypertables with more than one partitioning dimension. [Chunk splitting](https://github.com/timescale/timescaledb/pull/7946)

### Splitting compressed chunks

*(2.21.0)*

`split_chunk` now accepts compressed chunks. [Compressed chunk splitting](https://github.com/timescale/timescaledb/pull/8100)

### Concurrent chunk merging

*(2.24.0)*

Chunk merging now has a concurrent mode. [Concurrent merges](https://github.com/timescale/timescaledb/pull/8754)

### Splitting and merging compressed chunks

*(2026-10-timescale-timescaledb-release-notes)*

Splitting or merging compressed chunks now preserves values supplied by `ADD COLUMN` defaults. `split_chunk()` routes rows to the correct output chunk, and `merge_chunks()` marks the result unordered if its batches can overlap. [Default values](https://github.com/timescale/timescaledb/pull/10797) · [Split routing](https://github.com/timescale/timescaledb/pull/10830) · [Merged chunk ordering](https://github.com/timescale/timescaledb/pull/10701)

## Attaching and detaching chunks

### Attaching and detaching chunks

*(2.21.0)*

Chunks can be manually attached to and detached from hypertables with uncompressed chunks. [Attach and detach support](https://github.com/timescale/timescaledb/pull/8223)

## Hypertables as inheritance parents

### Hypertable inheritance

*(2.27.0)*

A hypertable is now rejected as a parent in a PostgreSQL `INHERITS` clause. [Inheritance check](https://github.com/timescale/timescaledb/pull/9747)

### Attaching inheritance to a hypertable

*(2.28.0)*

`ALTER TABLE child INHERIT parent` now rejects a hypertable as the parent. [Inheritance check](https://github.com/timescale/timescaledb/pull/9982)

## Chunk compaction

### Manual chunk compaction

*(2.29.0)*

Use `compact_chunk()` to compact a chunk manually. Its `max_batches` argument limits how many batches the call processes. [Chunk compaction](https://github.com/timescale/timescaledb/pull/9957) · [Batch limit](https://github.com/timescale/timescaledb/pull/10266)

```sql
SELECT compact_chunk('_timescaledb_internal._hyper_1_1_chunk', max_batches => 10);
```

### Concurrent writes during chunk compaction

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.0, chunk compaction supports concurrent DML on the chunk. [Concurrent compaction](https://github.com/timescale/timescaledb/pull/10354)

## Compressed chunk creation, truncation, and cleanup

### Compressed-chunk column validation

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.0, `create_compressed_chunk()` validates the supplied columns and their data types. [Column validation](https://github.com/timescale/timescaledb/pull/10408)

### Truncating partially compressed chunks

*(2026-10-timescale-timescaledb-release-notes)*

`TRUNCATE` now clears both the rowstore and columnstore parts of a partially compressed chunk. [Truncation fix](https://github.com/timescale/timescaledb/pull/10715)

### Compressed chunk cleanup on schema drops

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.2, `DROP SCHEMA ... CASCADE` cleans up compressed chunks belonging to the hypertables it drops. [Schema cleanup](https://github.com/timescale/timescaledb/pull/10668)

## Unlogged hypertables

### Unlogged hypertables

*(2.23.0)*

A hypertable can be set to unlogged for workloads such as bulk imports where the data can be reloaded after a crash. [Unlogged hypertables](https://github.com/timescale/timescaledb/pull/8741)

```sql
ALTER TABLE metrics SET UNLOGGED;
```

## Logical replication publications

### Logical replication publications include new chunks

*(2.25.0)*

New chunks are automatically added to their hypertable's publication. [Publication membership](https://github.com/timescale/timescaledb/pull/9030)

### Hypertable chunks in schema publications

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.0, a publication created with `FOR TABLES IN SCHEMA` includes chunks of hypertables in the published schema. [Schema publication support](https://github.com/timescale/timescaledb/pull/10128)

```sql
CREATE PUBLICATION metrics_pub FOR TABLES IN SCHEMA metrics;
```

## MERGE, unique updates, and concurrent writes

### MERGE on hypertables

*(2.28.0)*

A `MERGE` targeting a hypertable now supports `WHEN NOT MATCHED BY SOURCE` on PostgreSQL versions that provide the clause. [Hypertable MERGE support](https://github.com/timescale/timescaledb/pull/9986)

### Unique column updates on compressed chunks

*(2.28.0)*

Unsafe updates to unique columns on compressed chunks are now rejected. Convert affected chunks to rowstore before an update that hits this restriction. [Update restriction](https://github.com/timescale/timescaledb/pull/10003)

### Concurrent updates and deletes

*(2026-11-timescale-timescaledb-release-notes)*

2.32.0 fixes silent row skipping during concurrent `UPDATE` and `DELETE` operations on hypertables under `READ COMMITTED`. [Concurrent writes fix](https://github.com/timescale/timescaledb/pull/10902)

## Chunk expansion, filtering, and query correctness

### Predicate filtering on fully matched chunks

*(2.25.0)*

`timescaledb.enable_qual_filtering` defaults to on. It lets the planner omit predicates for chunks whose entire range satisfies the filter. [2.25.0 settings](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md)

### Cross-type partition comparisons

*(2.26.0)*

2.26.0 fixes wrong results and crashes when a hypertable's partitioning column is compared with a value of another SQL type. [Cross-type comparisons](https://github.com/timescale/timescaledb/pull/9344)

### Chunk exclusion for UPDATE and DELETE

*(2.29.0)*

`timescaledb.enable_hypertable_expansion_for_dml` defaults to `on`. The optimized expansion scopes chunk-level `ROW EXCLUSIVE` locks to the chunks selected for the statement. Set it to `off` to use PostgreSQL’s generic inheritance expansion. [Hypertable expansion](https://github.com/timescale/timescaledb/pull/9315)

```sql
SET timescaledb.enable_hypertable_expansion_for_dml = off;
```

### Deferred chunk expansion

*(2026-09-timescale-timescaledb-release-notes)*

In 2.30.0, `timescaledb.enable_deferred_chunk_append` defaults to `on` and lets `DeferredChunkAppend` enumerate hypertable chunks on demand at execution time. Version 2.30.1 fixes duplicate rows when `LIMIT` cannot be pushed down and a casting error reported in queries with enum columns. [DeferredChunkAppend](https://github.com/timescale/timescaledb/pull/10292) · [Duplicate rows](https://github.com/timescale/timescaledb/pull/10592) · [Casting fix](https://github.com/timescale/timescaledb/pull/10593)

```sql
SET timescaledb.enable_deferred_chunk_append = off;
```

### Runtime chunk exclusion in parallel queries

*(2026-09-timescale-timescaledb-release-notes)*

2.30.0 fixes potentially wrong results when a parallel query excludes hypertable chunks at execution time using a filter with an uncorrelated subquery. [Parallel query fix](https://github.com/timescale/timescaledb/pull/10499)

### Chunk skipping at range boundaries and after writes

*(2026-10-timescale-timescaledb-release-notes)*

2.31.0 corrects wrong results when filtering on a chunk-skipping column at the chunk's maximum value or after writes to a compressed chunk. [Chunk skipping fix](https://github.com/timescale/timescaledb/pull/10558)

## Database, hypertable, and chunk ownership

### Database owner permissions

*(2.28.0)*

The database owner can configure hypertables and policies in the database. [Database owner permissions](https://github.com/timescale/timescaledb/pull/9668)

### Hypertable ownership for recompression

*(2.27.1)*

Recompressing a chunk now checks ownership of its parent hypertable. [Recompression permissions](https://github.com/timescale/timescaledb/pull/9800)

### Chunk operation ownership

*(2026-11-timescale-timescaledb-release-notes)*

Starting in 2.32.0, chunk operations require ownership of the chunk itself. In 2.32.1, adding a foreign key to a chunk runs as the chunk owner, and validating a unique index on a compressed chunk checks ownership. [Chunk ownership](https://github.com/timescale/timescaledb/pull/10993) · [Foreign keys](https://github.com/timescale/timescaledb/pull/11032) · [Unique index validation](https://github.com/timescale/timescaledb/pull/11042)

## Dimension metadata and index-build progress

### Primary dimension metadata

*(2.20.0)*

The informational schema now exposes the primary dimension of a hypertable. [Primary dimension metadata](https://github.com/timescale/timescaledb/pull/8000)

### Hypertable index creation progress

*(2.27.0)*

Monitor hypertable index builds in PostgreSQL's `pg_stat_progress_create_index` view. [Index creation progress](https://github.com/timescale/timescaledb/pull/9521)
