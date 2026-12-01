# Columnstore and ingest

## Columnstore layout defaults and reset

### Columnstore layout defaults

*(2.20.0)*

The columnstore has updated defaults for `segmentby` and `orderby`. An explicit `orderby` suppresses automatic `segmentby` selection.

### Compression defaults and reset

*(2.22.0)*

Default compression settings are resolved at compression time, and `ALTER TABLE ... RESET` clears explicit compression settings. A `NULL` `orderby` setting blocks downgrading. [Compression defaults](https://github.com/timescale/timescaledb/pull/8398) · [Reset support](https://github.com/timescale/timescaledb/pull/8401) · [Downgrade check](https://github.com/timescale/timescaledb/pull/8424)

```sql
ALTER TABLE metrics RESET (timescaledb.segmentby);
```

### Default columnstore segmentation

*(2.24.0)*

Date and time columns are excluded from automatic `segmentby` selection. [Default segmentby](https://github.com/timescale/timescaledb/pull/8975)

### Compression layout default functions

*(2026-11-timescale-timescaledb-release-notes)*

The `compression_orderby_default_function` and `compression_segmentby_default_function` settings select the functions that calculate default `orderby` and `segmentby` values for compression, respectively. Their documented defaults are `timescaledb.compression_orderby_default_function` and `timescaledb.compression_segmentby_default_function`. [Configuration settings](https://github.com/timescale/timescaledb/releases/tag/2.32.0)

## Boolean compression and downgrade preparation

### Early-access boolean compression

*(2.19.0)*

The boolean compression algorithm is off by default and may change incompatibly while in early access. If you enable it, convert the affected columns with the downgrade script before returning to a TimescaleDB version earlier than 2.19.0. [Downgrade script](https://github.com/timescale/timescaledb-extras/blob/master/utils/2.19.0-downgrade_new_compression_algorithms.sql)

```sql
SET timescaledb.enable_bool_compression = on;
```

### Boolean compression default

*(2.20.0)*

`timescaledb.enable_bool_compression` now defaults to `on`.

## UUID compression and format compatibility

### Experimental UUID compression

*(2.22.0)*

`timescaledb.enable_uuid_compression` defaults to `off`. The experimental algorithm is optimized for UUIDv7 and accepts other UUID versions. Its storage format carries no backward-compatibility guarantee. [UUID compression](https://github.com/timescale/timescaledb/pull/8393)

```sql
SET timescaledb.enable_uuid_compression = on;
```

### UUIDv7 columnstore compression default

*(2.23.0)*

The columnstore now enables UUIDv7 compression by default. [Default change](https://github.com/timescale/timescaledb/pull/8798)

## Adaptive Integer Compression

### Adaptive Integer Compressor preview

*(2026-10-timescale-timescaledb-release-notes)*

Enable `timescaledb.enable_aic_compression` to try the experimental compressor that selects an encoding for each block of integers. It defaults to `off` in 2.31.0, with default enablement planned for 2.32.0. [Release notes](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

```sql
SET timescaledb.enable_aic_compression = on;
```

### Adaptive Integer Compression default

*(2026-11-timescale-timescaledb-release-notes)*

In 2.32.0, `timescaledb.enable_aic_compression` defaults to `on`. [Default change](https://github.com/timescale/timescaledb/pull/10878)

## Compression, recompression, and concurrent writes

### Segmentwise recompression setting

*(2.18.0)*

A new server setting controls segmentwise recompression.

### Columnstore recompression locking

*(2.19.0)*

Columnstore chunk recompression allows concurrent `INSERT`, `UPDATE`, and `DELETE` by default. Set `timescaledb.enable_exclusive_locking_recompression = on` to restore exclusive locking.

### Compression cleanup and warnings

*(2.20.0)*

`timescaledb.compress_truncate_behaviour` controls how compression clears the source rows and defaults to `truncate_only`. Compression can fall back to `DELETE` when it cannot acquire the locks needed for `TRUNCATE`. Poor compression ratios warn by default. Use `SET timescaledb.enable_compression_ratio_warnings = off;` to disable those warnings.

### In-memory recompression

*(2.24.0)*

Pass `recompress => true` to `convert_to_columnstore` to recompress a chunk in memory. The `timescaledb.enable_in_memory_recompression` setting controls this capability. [In-memory recompression](https://github.com/timescale/timescaledb/pull/8569) · [Configuration](https://github.com/timescale/timescaledb/pull/8993)

```sql
CALL convert_to_columnstore('_timescaledb_internal._hyper_1_1_chunk', recompress => true);
```

### Columnstore rebuilds

*(2.25.0)*

The new `rebuild_columnstore` procedure rebuilds columnstore data. Recompression now supports changes to `orderby` or indexes. [Rebuild procedure](https://github.com/timescale/timescaledb/pull/9033) · [Recompression support](https://github.com/timescale/timescaledb/pull/9111)

### Chunk settings during recompression

*(2.27.0)*

Recompressing a chunk preserves its chunk-level compression settings. [Recompression settings](https://github.com/timescale/timescaledb/pull/9632)

### Moving chunk rows to the columnstore

*(2026-10-timescale-timescaledb-release-notes)*

`move_to_columnstore()` compresses chunk rows while allowing concurrent DML. Use `timescaledb.move_to_columnstore_tuple_sort_limit` to cap how many tuples it sorts at once and bound sort memory use. The default `0` leaves the tuple count uncapped. [Columnstore API](https://github.com/timescale/timescaledb/pull/10632) · [Sort limit](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

```sql
SET timescaledb.move_to_columnstore_tuple_sort_limit = 10000;
```

## Recompressing unordered chunks by policy

### Recompressing unordered chunks by policy

*(2.29.0)*

Set `recompress_unordered` on a columnstore policy to have it recompress unordered chunks. [Compaction policy](https://github.com/timescale/timescaledb/pull/10163) · [Policy option](https://github.com/timescale/timescaledb/pull/10226)

```sql
CALL add_columnstore_policy('metrics', after => INTERVAL '7 days', recompress_unordered => true);
```

## Vacuum and compressed relations

### Recompression during `VACUUM FULL`

*(2.25.0)*

`VACUUM FULL` can recompress some columnstore chunks during maintenance. [Recompression during vacuum](https://github.com/timescale/timescaledb/pull/9024)

### Vacuuming compressed chunks directly

*(2.29.0)*

Running `VACUUM` directly on a chunk now vacuums its compressed relation too. [Chunk vacuum](https://github.com/timescale/timescaledb/pull/10286)

## Direct Compress input and sorting controls

### Direct Compress for `COPY`

*(2.21.0)*

Experimental Direct Compress writes `COPY` data directly to the columnstore and defaults to off. `timescaledb.enable_direct_compress_copy_sort_batches` defaults to on. Enable `timescaledb.enable_direct_compress_copy_client_sorted`, which defaults to off, only if the client supplies correctly sorted input. [Direct Compress for COPY](https://github.com/timescale/timescaledb/pull/8209)

```sql
SET timescaledb.enable_direct_compress_copy = on;
```

### Direct Compress for `INSERT`

*(2.23.0)*

`timescaledb.enable_direct_compress_insert` enables direct compression for inserts into hypertables and their chunks. Use `timescaledb.enable_direct_compress_insert_client_sorted` for presorted input and `timescaledb.enable_direct_compress_insert_sort_batches` to control batch sorting. A warning is emitted when triggers or unique constraints cause Direct Compress to be skipped. [INSERT support](https://github.com/timescale/timescaledb/pull/8637) · [Chunk inserts](https://github.com/timescale/timescaledb/pull/8734) · [Skip warnings](https://github.com/timescale/timescaledb/pull/8561)

```sql
SET timescaledb.enable_direct_compress_insert = on;
```

### Direct Compress sort limits

*(2.24.0)*

`timescaledb.direct_compress_copy_tuple_sort_limit` and `timescaledb.direct_compress_insert_tuple_sort_limit` control how many tuples Direct Compress sorts at once for `COPY` and `INSERT`, respectively. [Release changelog](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md#2240-2025-12-03)

### Direct Compress batch sorting settings

*(2026-10-timescale-timescaledb-release-notes)*

The Direct Compress batch sorting switches `timescaledb.enable_direct_compress_copy_sort_batches` and `timescaledb.enable_direct_compress_insert_sort_batches` are now available only in debug builds. Remove overrides for these settings when upgrading a non-debug build. [Debug-build restriction](https://github.com/timescale/timescaledb/pull/10772)

## Direct Compress per hypertable

### Per-hypertable Direct Compress

*(2.29.0)*

Enable Direct Compress for one hypertable with the `tsdb.direct_compress` storage parameter, independently of the global settings. [Hypertable storage parameter](https://github.com/timescale/timescaledb/pull/10240)

```sql
ALTER TABLE metrics SET (tsdb.direct_compress = true);
```

### Batch-size checks for per-hypertable Direct Compress

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.0, Direct Compress skips the batch-size check when enabled through the hypertable option `tsdb.direct_compress`. [Batch-size check](https://github.com/timescale/timescaledb/pull/10536)

## Direct Compress automatic segmentation

### Direct Compress segment selection

*(2.27.0)*

When Direct Compress runs with an unset `segmentby`, it analyzes the data and chooses the default when flushing the batch. [Segment analysis](https://github.com/timescale/timescaledb/pull/9396) · [Flush behavior](https://github.com/timescale/timescaledb/pull/9403)

### Direct Compress with automatic segmentation

*(2026-10-timescale-timescaledb-release-notes)*

2.31.0 fixes potential data loss when Direct Compress chooses `segmentby` columns automatically. [Data loss fix](https://github.com/timescale/timescaledb/pull/10791)

## Direct Compress on continuous-aggregate sources

### Direct Compress on continuous-aggregate sources

*(2.24.0)*

Direct Compress now works on hypertables that feed continuous aggregates. It records the invalidations for the ingested data at transaction commit so continuous aggregate refreshes can pick up those writes. [Direct Compress support](https://github.com/timescale/timescaledb/pull/8909)

## Direct Compress write correctness and constraints

### Direct Compress with `INSERT ... SELECT`

*(2.26.0)*

2.26.0 fixes potential data loss when Direct Compress uses client-ordered input for an `INSERT ... SELECT` that reads from a compressed hypertable. [Direct Compress data-loss fix](https://github.com/timescale/timescaledb/pull/9381)

### Constraints on Direct Compress inserts

*(2.28.1)*

Direct Compress `INSERT` now enforces table `CHECK` and `NOT NULL` constraints and the target view’s `WITH CHECK OPTION`. [Constraint enforcement](https://github.com/timescale/timescaledb/pull/10056)

### Direct Compress INSERT results

*(2.29.0)*

Direct Compress now honors `INSERT ... RETURNING`. Directly compressed rows count toward the command tag only when the `INSERT` sets that tag. [RETURNING](https://github.com/timescale/timescaledb/pull/10280) · [Command tag](https://github.com/timescale/timescaledb/pull/10282)

### Direct Compress with exclusion constraints

*(2.29.0)*

An insert into a table with an exclusion constraint bypasses Direct Compress so the constraint is enforced. [Exclusion constraint enforcement](https://github.com/timescale/timescaledb/pull/10281)

## Custom TOAST writer for compressed inserts

### Custom TOAST writer for compressed inserts

*(2026-09-timescale-timescaledb-release-notes)*

In 2.30.0, `timescaledb.use_custom_toaster` enables a custom TOAST writer for compressed row inserts. It defaults to `off`. [TOAST writer setting](https://github.com/timescale/timescaledb/releases/tag/2.30.0)

```sql
SET timescaledb.use_custom_toaster = on;
```

## COPY conversion errors and reject limits

### COPY conversion errors and reject limits

*(2026-11-timescale-timescaledb-release-notes)*

Starting in 2.32.0, `COPY FROM ... WITH (ON_ERROR ignore)` skips rows with conversion errors. On PostgreSQL 18 and later, it also enforces `REJECT_LIMIT`. [Conversion errors](https://github.com/timescale/timescaledb/pull/10854) · [Reject limit](https://github.com/timescale/timescaledb/pull/10855)

## Sparse-index configuration and maintenance

### Bloom sparse indexes

*(2.20.0)*

Compression creates `bloom1` sparse indexes by default for point lookups on columns such as UUIDs. Use `SET timescaledb.enable_sparse_index_bloom = off;` to disable their creation.

### Explicit sparse-index configuration

*(2.22.0)*

Use `ALTER TABLE` to explicitly configure sparse indexes on compressed hypertables. A single hypertable can have sparse indexes configured on multiple columns. [Sparse-index configuration](https://github.com/timescale/timescaledb/pull/8247)

### Compression with bloom sparse indexes disabled

*(2.23.0)*

If bloom sparse indexes are configured and `timescaledb.enable_sparse_index_bloom` is off, compression now proceeds with a warning. [Bloom index warning](https://github.com/timescale/timescaledb/pull/8807)

### Composite bloom indexes

*(2.26.0)*

`timescaledb.enable_composite_bloom_indexes` defaults to `on` and controls creation of composite bloom indexes on compressed chunks. `SELECT` and `INSERT ... ON CONFLICT` can use these indexes to prune compressed batches for predicates on multiple columns. `EXPLAIN` profiling reports batch pruning and false positives. [SELECT support](https://github.com/timescale/timescaledb/pull/9372) · [UPSERT support](https://github.com/timescale/timescaledb/pull/9374)

```sql
SET timescaledb.enable_composite_bloom_indexes = off;
```

### Sparse indexes on dropped columns

*(2.27.0)*

Dropping a column also drops sparse indexes that reference it. [Sparse index cleanup](https://github.com/timescale/timescaledb/pull/9583)

### Rebuilding sparse indexes

*(github-releases)*

2.28.0 adds `rebuild_sparse_index()` for sparse-index maintenance. Use 2.29.0 or later when rebuilding on compressed chunks, where earlier versions could leave stale index entries. [Rebuild API](https://github.com/timescale/timescaledb/pull/9938) · [Compressed-chunk fix](https://github.com/timescale/timescaledb/pull/10324)

## Bloom lookup API changes

### Bloom lookup function changes

*(2026-11-timescale-timescaledb-release-notes)*

2.32.0 removes `bloom1_contains()`. Calls to `bloom1_contains_any()` now reject anonymous record arrays. [Bloom lookup changes](https://github.com/timescale/timescaledb/pull/10075)

## Columnar scans and EXPLAIN

### Columnar scan plan node

*(2.22.0)*

In `EXPLAIN` output, the `DecompressChunk` custom scan node is now named `ColumnarScan`. [Plan node rename](https://github.com/timescale/timescaledb/pull/8376)

### Experimental columnar index scans

*(2.25.0)*

`timescaledb.enable_columnarindexscan` enables scans that can return results directly from compression metadata. The setting is experimental and defaults to off. [Columnar index scans](https://github.com/timescale/timescaledb/pull/9088)

### Columnar index scans enabled

*(2.26.0)*

`ColumnarIndexScan` is now enabled by default. In `EXPLAIN`, look for this node on eligible columnstore queries using `COUNT`, `MIN`, `MAX`, or supported forms of `FIRST` and `LAST`. [Columnar index scan default](https://github.com/timescale/timescaledb/pull/9267)

### Columnar index scans for grouped queries

*(2.27.1)*

Queries that group by an expression or use `GROUPING SETS`, `ROLLUP`, or `CUBE` are excluded from `ColumnarIndexScan`. [Grouping expressions](https://github.com/timescale/timescaledb/pull/9828) · [Grouping sets](https://github.com/timescale/timescaledb/pull/9830)

### Columnar scan filter pushdown

*(2.27.0)*

`timescaledb.enable_columnar_scan_filter_pushdown` controls whether columnar scans push filters down to the compressed scan level and defaults to `on`. [Settings](https://github.com/timescale/timescaledb/blob/main/CHANGELOG.md)

```sql
SET timescaledb.enable_columnar_scan_filter_pushdown = off;
```

### Columnar scan debug setting

*(2026-10-timescale-timescaledb-release-notes)*

Replace overrides for `timescaledb.enable_columnarscan` with `timescaledb.debug_enable_columnarscan` when debugging columnar scans. [Setting rename](https://github.com/timescale/timescaledb/pull/10666)

### Metadata-only scans for LIMIT 1

*(2026-10-timescale-timescaledb-release-notes)*

`timescaledb.enable_columnarscan_metadata_only` defaults to `on` and lets eligible `LIMIT 1` queries on compressed chunks read batch metadata without decompressing rows. Set it to `off` to disable these scans. [Metadata-only scans](https://github.com/timescale/timescaledb/pull/10770) · [Setting default](https://github.com/timescale/timescaledb/releases/tag/2.31.0)

## SkipScan and DISTINCT

### Multikey SkipScan

*(2.22.0)*

SkipScan supports multiple `DISTINCT` keys when all keys are guaranteed non-null. `timescaledb.enable_multikey_skipscan` controls this behavior and defaults to `on`. [Multikey SkipScan](https://github.com/timescale/timescaledb/pull/8513)

### Compressed SkipScan results

*(2.29.2)*

Compressed SkipScan now includes uncompressed rows when the sort keys differ from the `DISTINCT` keys. This corrects affected `COUNT(DISTINCT ...)` results.

## Bloom filtering diagnostics for writes

### Bloom filtering diagnostics for updates and deletes

*(2.27.0)*

For `UPDATE` and `DELETE` with equality predicates on columnstore data, `EXPLAIN (ANALYZE)` can report `Compressed batches filtered` and a separate count of batches filtered after decompression. These counters show which filtering happened before decompression. [Bloom filtering](https://github.com/timescale/timescaledb/pull/9399)

## Compressed comparison and aggregate results

### NaN comparisons on compressed tables

*(2.18.0)*

`WHERE` comparisons involving `NaN` on compressed tables now follow PostgreSQL comparison behavior.

### Columnar MIN and MAX results

*(2.29.0)*

Columnar `MIN` and `MAX` now match PostgreSQL’s aggregate results in cases affected by the previous inconsistency. [Aggregate correctness](https://github.com/timescale/timescaledb/pull/10052)

### `IS NULL` with min/max sparse indexes

*(2.29.2)*

2.29.2 fixes incorrect `IS NULL` results caused by min/max sparse-index pushdown on compressed data.

### Nondeterministic collations in vectorized text comparisons

*(2026-09-timescale-timescaledb-release-notes)*

Starting in 2.30.2, vectorized text comparisons honor an explicitly specified nondeterministic collation. [Collation fix](https://github.com/timescale/timescaledb/pull/10682)

## Compressed conflict detection

### `ON CONFLICT DO NOTHING` on compressed chunks

*(2.19.0)*

A conflict on a compressed chunk no longer stops a multirow `INSERT ... ON CONFLICT DO NOTHING` from attempting subsequent rows.

### Conflict detection on writes

*(2026-09-timescale-timescaledb-release-notes)*

2.30.1 fixes missed conflicts in `INSERT ... ON CONFLICT` on tables with multiple unique constraints. It also corrects conflict resolution for `NULL` values when single-column bloom filtering is used. [Multiple unique constraints](https://github.com/timescale/timescaledb/pull/10580) · [NULL conflict resolution](https://github.com/timescale/timescaledb/pull/10583)

### Conflict checks on compressed inserts

*(2026-10-timescale-timescaledb-release-notes)*

Conflict checks for compressed inserts now use the unique index's collation. [Index collation](https://github.com/timescale/timescaledb/pull/10693)

## Compressed DELETE predicate correctness

### Deletes with a false subquery predicate

*(2.28.1)*

On a compressed hypertable, a `DELETE` whose subquery predicate returns a constant `false` now leaves all rows intact. [Delete behavior](https://github.com/timescale/timescaledb/pull/10089)

### Direct deletes with NULL array elements

*(github-releases)*

2.28.3 fixes direct deletes on compressed data when the predicate uses an array containing `NULL`. Affected deletes could remove rows outside the intended predicate. [Delete fix](https://github.com/timescale/timescaledb/pull/10254)

## Compressed size estimates and statistics

### Compressed column size return type

*(2.27.0)*

`compressed_data_column_size` now returns `bigint`. Update callers that require a 32-bit result. [Return type change](https://github.com/timescale/timescaledb/pull/9710)

### Compressed chunk statistics cache

*(2.28.0)*

`timescaledb.stats_max_chunks` caps the in-memory statistics cache for compressed chunks at 1,024 chunks per database by default. Set it to `0` to disable the cache. [Compressed chunk statistics](https://github.com/timescale/timescaledb/pull/9730)

### Sampling for uncompressed size estimates

*(2.29.0)*

`_timescaledb_functions.estimate_uncompressed_size()` accepts a `samplerate` argument to control sampling for the estimate. [Sampling argument](https://github.com/timescale/timescaledb/pull/10081)
