# Hypertables, Chunks, and DDL

## Declarative creation and columnstore configuration

### Declarative hypertable creation (2.20.0)

`CREATE TABLE ... WITH (...)` can create a hypertable directly. Hypertable creation is blocked for tables that are implicitly part of a logical replication publication. [Declarative creation](https://github.com/timescale/timescaledb/pull/7929) · [Publication check](https://github.com/timescale/timescaledb/pull/7928)

### Columnstore at hypertable creation (2.21.0)

Set the `columnstore` option in `CREATE TABLE ... WITH` to configure the columnstore when creating a hypertable. [Columnstore option](https://github.com/timescale/timescaledb/pull/8178)

```sql
CREATE TABLE metrics (time timestamptz NOT NULL, value double precision)
WITH (tsdb.hypertable, tsdb.columnstore = true);
```

### Apache 2 Edition declarative hypertables (2.22.0)

The Apache 2 Edition accepts `CREATE TABLE ... WITH (tsdb.hypertable)` with the `columnstore` option omitted. [Apache 2 Edition DDL](https://github.com/timescale/timescaledb/pull/8422)

### Declarative hypertable defaults (2.23.0)

`partition_column` is optional in `CREATE TABLE ... WITH (tsdb.hypertable)`. If the declaration enables the columnstore, it also creates a columnstore policy and sets the job's `next_start`. [Optional partition column](https://github.com/timescale/timescaledb/pull/8582) · [Automatic policy](https://github.com/timescale/timescaledb/pull/8588) · [Policy scheduling](https://github.com/timescale/timescaledb/pull/8799)

```sql
CREATE TABLE readings (time timestamptz NOT NULL, value double precision)
WITH (tsdb.hypertable, tsdb.columnstore = true);
```

## Table options and chunk intervals

### `tsdb` reloption prefix (2.19.0)

Use `tsdb` as an alias for `timescaledb` in SQL `WITH` and `SET` clauses that specify TimescaleDB reloptions.

```sql
ALTER TABLE metrics SET (tsdb.enable_columnstore = true);
```

### Hypertable reloptions (2.20.0)

`ALTER TABLE ... SET` can change the chunk time interval. It also accepts `columnstore` as an alias for `enable_columnstore`.

```sql
ALTER TABLE metrics SET (timescaledb.chunk_time_interval = '1 day');
ALTER TABLE metrics SET (timescaledb.columnstore = true);
```

### Mixed PostgreSQL and TimescaleDB table options (2.23.0)

A single `ALTER TABLE ... SET` can set both PostgreSQL storage parameters and TimescaleDB table options. [Mixed options](https://github.com/timescale/timescaledb/pull/8581)

```sql
ALTER TABLE metrics SET (fillfactor = 80, tsdb.chunk_time_interval = '1 day');
```

### Table options for future chunks (2.23.0)

Use `ALTER TABLE ONLY ... SET` on a hypertable to apply table option changes only to chunks created afterward. [Future chunk options](https://github.com/timescale/timescaledb/pull/8661)

```sql
ALTER TABLE ONLY metrics SET (fillfactor = 80);
```

### Default chunk time interval (2.26.0)

`timescaledb.default_chunk_time_interval` is an expert setting that supplies the default chunk interval when creating a hypertable. [Default interval setting](https://github.com/timescale/timescaledb/pull/8983)

```sql
SHOW timescaledb.default_chunk_time_interval;
```

### Adaptive chunking removed (2.28.0)

Use a fixed chunk interval for hypertables that relied on adaptive chunking. [Removal](https://github.com/timescale/timescaledb/pull/9934)

### Unlogged hypertables (2.23.0)

A hypertable can be set to unlogged for workloads such as bulk imports where the data can be reloaded after a crash. [Unlogged hypertables](https://github.com/timescale/timescaledb/pull/8741)

```sql
ALTER TABLE metrics SET UNLOGGED;
```

## UUIDv7 partitioning, chunk inspection, and retention

### UUIDv7 hypertable partitioning (2.22.0)

A UUIDv7 column can serve as the time partitioning column of a hypertable. Chunk boundaries use the timestamp encoded in the UUID. `uuid_timestamp()` extracts that timestamp. [UUIDv7 partitioning](https://github.com/timescale/timescaledb/pull/8505) · [UUIDv7 functions](https://github.com/timescale/timescaledb/pull/8385)

```sql
SELECT uuid_timestamp('01990d68-8b10-7f6a-9b11-bf2623dce786'::uuid);
```

### Chunk management with UUIDv7 partitioning (2.23.0)

`show_chunks()` and `drop_chunks()` now support hypertables partitioned by UUIDv7. [UUIDv7 chunk operations](https://github.com/timescale/timescaledb/pull/8746)

### UUIDv7 chunk range display (2.24.0)

`timescaledb_information.chunks` displays time range bounds as timestamps for UUIDv7-partitioned hypertables. [Chunk range display](https://github.com/timescale/timescaledb/pull/8786)

### Retention policies on UUIDv7 hypertables (2.25.0)

`add_retention_policy` accepts UUIDv7-partitioned hypertables with a time interval for `drop_after`. [UUIDv7 retention](https://github.com/timescale/timescaledb/pull/9102)

```sql
SELECT add_retention_policy('events', drop_after => INTERVAL '30 days');
```

### Primary dimension metadata (2.20.0)

The informational schema now exposes the primary dimension of a hypertable. [Primary dimension metadata](https://github.com/timescale/timescaledb/pull/8000)

## Chunk merging, splitting, and attachment

### Chunk merging (2.18.0)

Existing chunks can now be merged.

### Merging compressed chunks (2.19.0)

Chunk merging now accepts compressed chunks. A merge involving a frozen chunk is rejected.

### Chunk splitting and merging (2.20.0)

Use `split_chunk` to split an uncompressed chunk at a specified time. Chunk merging is blocked on hypertables with more than one partitioning dimension. [Chunk splitting](https://github.com/timescale/timescaledb/pull/7946)

### Splitting compressed chunks (2.21.0)

`split_chunk` now accepts compressed chunks. [Compressed chunk splitting](https://github.com/timescale/timescaledb/pull/8100)

### Concurrent chunk merging (2.24.0)

Chunk merging now has a concurrent mode. [Concurrent merges](https://github.com/timescale/timescaledb/pull/8754)

### Attaching and detaching chunks (2.21.0)

Chunks can be manually attached to and detached from hypertables with uncompressed chunks. [Attach and detach support](https://github.com/timescale/timescaledb/pull/8223)

### Splitting and merging compressed chunks (2026-10-timescale-timescaledb-release-notes)

Splitting or merging compressed chunks now preserves values supplied by `ADD COLUMN` defaults. `split_chunk()` routes rows to the correct output chunk, and `merge_chunks()` marks the result unordered if its batches can overlap. [Default values](https://github.com/timescale/timescaledb/pull/10797) · [Split routing](https://github.com/timescale/timescaledb/pull/10830) · [Merged chunk ordering](https://github.com/timescale/timescaledb/pull/10701)

## Columns, constraints, and compressed-chunk validation

### Dropping NOT NULL on compressed hypertables (2.18.0)

`ALTER TABLE ... ALTER COLUMN ... DROP NOT NULL` now works on compressed hypertables.

```sql
ALTER TABLE metrics ALTER COLUMN value DROP NOT NULL;
```

### `SET NOT NULL` on compressed chunks (2.19.0)

`ALTER COLUMN ... SET NOT NULL` now works on compressed chunks, so a hypertable can keep those chunks compressed while adding the constraint.

```sql
ALTER TABLE metrics ALTER COLUMN device_id SET NOT NULL;
```

### Constraints on compressed hypertables (2.20.0)

Compressed hypertables support adding foreign keys and `CHECK` constraints, including `CHECK` on a newly added column. `ADD COLUMN` can also be combined with adding a `UNIQUE` constraint.

```sql
ALTER TABLE metrics ADD COLUMN quality integer CHECK (quality >= 0);
```

### Column type changes with columnstore enabled (2.24.0)

`ALTER COLUMN ... TYPE` can change a hypertable column's type while the columnstore is enabled if the hypertable has no compressed chunks. [Column type changes](https://github.com/timescale/timescaledb/pull/8840)

```sql
ALTER TABLE metrics ALTER COLUMN value TYPE double precision;
```

### Immutable defaults on compressed columns (2.25.0)

Compressed columns accept immutable constant expressions as defaults. [Default expressions](https://github.com/timescale/timescaledb/pull/9121)

```sql
ALTER TABLE metrics ADD COLUMN sample_weight integer DEFAULT (2 * 3);
```

### Column renames on compressed chunks (2.28.1)

`ALTER TABLE ... RENAME COLUMN` now handles compressed chunks when renaming a hypertable column. [Column rename](https://github.com/timescale/timescaledb/pull/10091)

### Partitioning dimension constraints (2.29.2)

2.29.2 repairs mismatched `CHECK` constraints on hypertable partitioning dimensions.

### Compressed-chunk column validation (2026-09-timescale-timescaledb-release-notes)

Starting in 2.30.0, `create_compressed_chunk()` validates the supplied columns and their data types. [Column validation](https://github.com/timescale/timescaledb/pull/10408)

## Hypertable inheritance restrictions

### Hypertable inheritance (2.27.0)

A hypertable is now rejected as a parent in a PostgreSQL `INHERITS` clause. [Inheritance check](https://github.com/timescale/timescaledb/pull/9747)

### Attaching inheritance to a hypertable (2.28.0)

`ALTER TABLE child INHERIT parent` now rejects a hypertable as the parent. [Inheritance check](https://github.com/timescale/timescaledb/pull/9982)

## Triggers and index build monitoring

### Trigger transition tables on hypertables (2.18.0)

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

### Event triggers on chunk creation (2.20.0)

Set `timescaledb.enable_event_triggers = on` to fire event triggers when chunks are created. The setting defaults to `off`.

### Enabling and disabling hypertable triggers (2.27.0)

Use `ALTER TABLE` on the hypertable to enable or disable a trigger. [Trigger support](https://github.com/timescale/timescaledb/pull/9648)

```sql
ALTER TABLE metrics DISABLE TRIGGER log_metrics_insert;
ALTER TABLE metrics ENABLE TRIGGER log_metrics_insert;
```

### Trigger state on columnstore-enabled hypertables (github-releases)

Starting with 2.28.3, `ALTER TABLE ... ENABLE TRIGGER` and `ALTER TABLE ... DISABLE TRIGGER` also work on hypertables with the columnstore enabled. [Trigger support](https://github.com/timescale/timescaledb/pull/10179)

### Hypertable index creation progress (2.27.0)

Monitor hypertable index builds in PostgreSQL's `pg_stat_progress_create_index` view. [Index creation progress](https://github.com/timescale/timescaledb/pull/9521)

## Logical replication publications

### Logical replication publications include new chunks (2.25.0)

New chunks are automatically added to their hypertable's publication. [Publication membership](https://github.com/timescale/timescaledb/pull/9030)

### Hypertable chunks in schema publications (2026-09-timescale-timescaledb-release-notes)

Starting in 2.30.0, a publication created with `FOR TABLES IN SCHEMA` includes chunks of hypertables in the published schema. [Schema publication support](https://github.com/timescale/timescaledb/pull/10128)

```sql
CREATE PUBLICATION metrics_pub FOR TABLES IN SCHEMA metrics;
```

## Truncation, schema cleanup, and foreign keys

### Truncating partially compressed chunks (2026-10-timescale-timescaledb-release-notes)

`TRUNCATE` now clears both the rowstore and columnstore parts of a partially compressed chunk. [Truncation fix](https://github.com/timescale/timescaledb/pull/10715)

### Foreign keys referencing hypertables (2026-10-timescale-timescaledb-release-notes)

`TRUNCATE ... CASCADE` now preserves foreign keys that reference a hypertable. `compress_chunk()` also works on chunks of a hypertable referenced by a foreign key. [Foreign key support](https://github.com/timescale/timescaledb/pull/10718)

### Compressed chunk cleanup on schema drops (2026-09-timescale-timescaledb-release-notes)

Starting in 2.30.2, `DROP SCHEMA ... CASCADE` cleans up compressed chunks belonging to the hypertables it drops. [Schema cleanup](https://github.com/timescale/timescaledb/pull/10668)

## Ownership and row-level security

### Database owner permissions (2.28.0)

The database owner can configure hypertables and policies in the database. [Database owner permissions](https://github.com/timescale/timescaledb/pull/9668)

### Chunk operation ownership (2026-11-timescale-timescaledb-release-notes)

Starting in 2.32.0, chunk operations require ownership of the chunk itself. In 2.32.1, adding a foreign key to a chunk runs as the chunk owner, and validating a unique index on a compressed chunk checks ownership. [Chunk ownership](https://github.com/timescale/timescaledb/pull/10993) · [Foreign keys](https://github.com/timescale/timescaledb/pull/11032) · [Unique index validation](https://github.com/timescale/timescaledb/pull/11042)

### Row-level security after dropping hypertable columns (2026-09-timescale-timescaledb-release-notes)

2.30.0 corrects row-level security checks after a column is dropped from a hypertable. [Row-level security fix](https://github.com/timescale/timescaledb/pull/10515)
