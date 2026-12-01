# Tables, indexes, and views

Each batch attribution scopes the guidance that follows it; related changes are grouped by topic.

## Indexes, projections, and statistics

### Aliases in projection ORDER BY tuples

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

26.10.16.15 writes projection definitions with aliased elements in `ORDER BY` tuples, such as `(ts AS event_time, id)`, in a form that can be parsed by `SHOW CREATE TABLE` and on server startup.

### Attaching existing projections

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Existing MergeTree tables with `_part_offset` or commit-order projections can be attached after disabling `allow_part_offset_column_in_projections` or `allow_commit_order_projection`. The switches are checked when the projection is created.

### automatic numeric minmax indexes

*Batch: `25.1-25.12`; 25.1.*

Set `add_minmax_index_for_numeric_columns = 1` on a `MergeTree` table to add a minmax skip index with granularity 1 for each numeric column. The generated indexes appear as `auto_minmax_index_<column>` in `system.data_skipping_indices`.

```sql
CREATE TABLE events (id UInt64, score Int32) ENGINE = MergeTree
ORDER BY id SETTINGS add_minmax_index_for_numeric_columns = 1;
```

### beta text indexes

*Batch: `25.1-25.12`; 25.12.*

Enable text indexes with `enable_full_text_index = 1` and specify a tokenizer explicitly. Token search functions such as `hasAllTokens` can use the index.

```sql
SET enable_full_text_index = 1;
CREATE TABLE logs (
    message String,
    INDEX msg_text(message) TYPE text(tokenizer = 'splitByNonAlpha') GRANULARITY 128
) ENGINE = MergeTree ORDER BY tuple();
SELECT message FROM logs WHERE hasAllTokens(message, ['connection', 'timeout']);
```

### Bloom filter skip-index limits

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Building Bloom filter skip indexes can now raise `MEMORY_LIMIT_EXCEEDED` because the filters count toward memory limits. Creating a `tokenbf_v1`, `ngrambf_v1`, or `sparse_grams` index is rejected when filter size times the number of indexed columns exceeds 1 GiB per granule.

### Compound filters on partially covering projections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

26.8.50.9 and 26.9.42.15 preserve matching rows for a `WHERE` such as `NOT (a AND b)` when a projection lacks a column referenced by one of the conjuncts. The fix also covers an `AND` used as a comparison operand or as a condition in `if`, `multiIf`, or `CASE`.

### Corrupt MergeTree statistics

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Operations that load corrupt MergeTree column statistics now fail with an error.

### EXPLAIN WHATIF projection filters and row policies

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`EXPLAIN WHATIF` can estimate hypothetical projections with a `WHERE` clause. It rejects tables with a row policy.

### Filtered projections and sorting keys

*Batch: `26.7`.*

A projection can materialize only rows that satisfy its `WHERE` predicate. The optimizer can choose it when the query's `WHERE` implies the projection predicate.

```sql
ALTER TABLE events ADD PROJECTION positive_ids (SELECT id WHERE id > 0);
```

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

A filtered projection's `ORDER BY` can use columns outside its `SELECT` list. For example, `ALTER TABLE events ADD PROJECTION active_rows (SELECT _part_offset WHERE active = 1 ORDER BY (ts, id))` can be materialized without adding `ts` or `id` to the projection's select list.

### Forced bloom-filter indexes

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

A predicate built only from `!=` or `NOT IN` no longer selects a `bloom_filter` skip index. Requiring that index in `force_data_skipping_indices` now raises `INDEX_NOT_USED`.

### Hypothetical projections

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`CREATE HYPOTHETICAL PROJECTION` defines a session-local candidate validated like an actual projection. `EXPLAIN WHATIF` and `system.hypothetical_projections` show candidates without building them, and `DROP HYPOTHETICAL PROJECTION` removes them from the session.

### hypothetical skip indexes

*Batch: `26.3-26.6`; 26.6.*

Define session-local candidates and use `EXPLAIN WHATIF` to compare their estimated marks and bytes with the baseline. The estimator reads table data to build candidates in memory, and those reads count against session limits and quotas.

```sql
CREATE HYPOTHETICAL INDEX town_set ON uk_price_paid (town) TYPE set(10) GRANULARITY 1;
EXPLAIN WHATIF SELECT count() FROM uk_price_paid WHERE town = 'LONDON';
```

### Implicit minmax indexes and existing definitions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

If an index of another type or on an `ALIAS` already uses `auto_minmax_index_<column>`, MergeTree keeps that index and skips generating one for the column, including on `ADD COLUMN` or `RENAME COLUMN`. With automatic minmax indexes enabled, tables can also load when an alias references a missing dictionary, `Join` table, or executable function.

### Indexes through type conversions

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

Value-preserving `LowCardinality` and `Nullable` conversions can use skip indexes and the primary key. Text and `bloom_filter` indexes can also prune through casts to a non-nullable type such as `CAST(x, 'String')`, so the cast may succeed if pruning skips the granules containing `NULL`.

### Language-aware text tokenizers

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `chinese` with `tokens` or a text index for dictionary-based segmentation, with `coarse_grained` as the default and `fine_grained` as an option. `icu` supports locale-aware Unicode word boundaries, and `japanese` uses a MeCab dictionary whose location and SHA-256 checksum are configured on the server.

### MergeTree statistics cache

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Configure the on-demand cache with the server settings `statistics_cache_size`, `statistics_cache_policy`, and `statistics_cache_size_ratio`, and clear it with `SYSTEM DROP STATISTICS CACHE`. The MergeTree setting `prewarm_statistics_cache` optionally loads statistics for new parts and at startup, and `refresh_statistics_interval` and `use_statistics_cache` are obsolete.

### MergeTree statistics with older compatibility

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

In 26.10.7.24 stable, pinning `compatibility` to `'26.4'`, `'26.5'`, or `'26.6'` builds `basic, uniq_v2` automatic statistics in place of `minmax, uniq`.

### MergeTree virtual columns in projections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

Queries that need `_block_number`, `_block_offset`, or `_row_exists` read the main table unless the projection stores those columns. This lets `APPEND INCREMENTAL` refreshable materialized views track source blocks even when the source has projections.

### Packed skip indexes by default

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`packed_skip_index_max_bytes` now defaults to `'1M'` for newly written parts. Set it to `0` to keep separate index files, since servers older than 26.6 can read packed parts but skip pruning with indexes in the archive.

### Primary key enforcement with projections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`force_primary_key` checks the key of the table or projection actually read. The planner skips projections whose keys the filter does not use. If `force_optimize_projection` also requires a projection whose key is unused, the query raises `PROJECTION_NOT_USED`.

### Projection part files

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Query the new `files` column to inspect files for projection parts, for example `SELECT files FROM system.projection_parts LIMIT 5`.

### Projection settings

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `ALTER TABLE ... MODIFY PROJECTION` to change an existing projection's settings, such as `index_granularity`. The new settings take effect as parts merge.

### Projection subqueries during materialization

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

In 26.10.11.12, projections that use a subquery such as `IN (SELECT ...)` or `EXISTS (SELECT ...)` in the `SELECT` list or `GROUP BY` can be materialized during inserts, merges, and `MATERIALIZE PROJECTION` even when combined with a `WHERE` clause or aggregation.

### Reading newer packed skip-index archives

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

A part with a newer packed skip-index archive format can be read and merged. The indexes in that archive become usable after merging the part or materializing the index again.

### Session opt-in for statistics mutations

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

When a profile defaults `allow_statistics` to `0`, session-level `SET allow_statistics = 1` enables `ALTER TABLE ... MATERIALIZE STATISTICS` and `ALTER TABLE ... DROP STATISTICS`, as with `ADD STATISTICS`. `validate_mutation_query = 0` still leaves `MATERIALIZE STATISTICS` subject to `allow_statistics`.

### Skip indexes and partition read limits

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

When `max_partitions_to_read` is set, skip indexes can eliminate parts during index analysis before counting partitions against the limit, including with `use_skip_indexes_on_data_read` enabled.

### Skip indexes for disjunctions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`use_skip_indexes_for_disjunctions_max_rpn_elements` controls how large a filter can be when it mixes `AND` and `OR` and uses skip indexes. The default rises from 32 to 128 reverse Polish notation elements, allowing up to 64 simple predicates on different columns joined by `OR`.

### Skip indexes with transform_null_in

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

With `transform_null_in = 1`, `IN` sets without `NULL` can use `text`, `tokenbf_v1`, `ngrambf_v1`, and `sparse_grams` indexes, including when those indexes are required by `force_data_skipping_indices`.

### Skip-index diagnostics

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`system.query_log.used_data_skipping_indices` lists the skip indexes applied by a query. The profile events `GranulesDroppedByPartitionKey`, `GranulesDroppedByPrimaryKey`, and `GranulesDroppedBySkipIndexes` count the marks excluded at each layer.

### Statistics default-value counts and rebuilding

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

The `basic` column statistic's `NullCount` is now `DefaultCount`. It counts rows equal to the column type's intrinsic default, such as `NULL` for `Nullable` or zero for an integer.

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

Parts written by 26.6 or 26.7 can hold incorrect default-value counts in `basic` statistics for non-nullable columns after `ALTER TABLE ... UPDATE` or a lightweight `DELETE`. Rebuild them with `ALTER TABLE events MATERIALIZE STATISTICS ALL`.

### Statistics on inserts

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Column statistics are materialized during inserts when active table size plus the block being written fits under `materialize_statistics_on_insert_max_table_size`, which defaults to 25 GiB. The check is per written block, and larger tables continue to materialize statistics during merges.

### Text index expressions using aliases

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Text index `preprocessor` and `postprocessor` expressions can reference `ALIAS` columns.

### Text index posting-list cache default

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

In 26.9.10.4-stable, `use_text_index_postings_cache` defaults to `1`. The server setting `text_index_postings_cache_size` caps the cache and defaults to 2 GiB.

### Text index regular-expression tokenization

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`splitByRegexp` treats its expression as a separator in `tokens` and text indexes. For example, `tokenizer = splitByRegexp('[^A-Za-z0-9#+]+')` preserves `C++` and `C#` as tokens.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Pass `1` as the second argument to `splitByRegexp` in a text-index tokenizer or in `tokens` to emit the first capture group per match, or the whole match if there is no group. For example, `tokenizer = splitByRegexp('tag:([A-Za-z0-9_]+)', 1)` indexes the values following `tag:`.

### Text index token postprocessing

*Batch: `26.7`.*

Set a text index's `postprocessor` argument to transform each token after tokenization, for example to lowercase it with `lower`.

### Text index tokenizers in select expressions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Supported text search functions now pick up the indexed column's tokenizer outside `WHERE` and `PREWHERE`, including when the function result is selected.

### Text indexes on map entries

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Use `keyValuePairs` on a `Map(String, String)` column so predicates such as `attrs['service'] = 'api'` can be answered from the index. For example, define `INDEX attrs_idx attrs TYPE text(tokenizer = 'keyValuePairs') GRANULARITY 1`.

### Text-index posting-list codec default

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

New text indexes default to `text_index_posting_list_codec = 'pfor'`. Servers older than 26.10 cannot read these parts, so use an older `compatibility` pin during a rolling upgrade to keep writing uncompressed posting lists.

### Threshold for loading MergeTree column statistics

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`min_marks_per_part_to_load_statistics` defaults to 64. If the primary key leaves fewer marks per part to read, the query skips loading column statistics for part pruning and PREWHERE ordering.

### Unknown enum labels on indexed columns

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

With `validate_enum_literals_in_operators = 0` (the default), a comparison with an unknown string label works even when the `Enum` column is in a primary key, partition key, or `bloom_filter` index. A predicate such as `status != 'missing'` matches every stored enum value when the type has no `missing` label.

### UUID column statistics

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`uniq` and `uniq_v2` column statistics support `UUID`, including `Nullable(UUID)` and `LowCardinality(UUID)`.

## Insert processing and deduplication

### Asynchronous inserts at shutdown

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

Enable `async_insert_queue_flush_on_shutdown` to flush queued asynchronous inserts during shutdown.

### Asynchronous inserts in transactions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

An async `INSERT` that sends native-protocol blocks, such as `INSERT ... FROM INFILE`, raises `NOT_IMPLEMENTED` inside a transaction by default. With `throw_on_unsupported_query_inside_transaction = 0`, it runs synchronously within the transaction.

### Asynchronous inserts with a serial quorum

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

Native-protocol asynchronous inserts reject `insert_quorum_parallel = 0` with `insert_quorum` greater than `1` or set to `'auto'`, returning `UNSUPPORTED_PARAMETER` even for block-form inserts.

### Deferred asynchronous insert errors

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

If an async insert flush fails because its submitting user was dropped or its authentication expired, `system.asynchronous_insert_log` records `FlushError` and `system.query_log` records the failure.

### Dynamic JSON paths in asynchronous inserts

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

Asynchronous inserts honor `max_dynamic_subcolumns_in_json_type_parsing` when combining parsed data for a `JSON` column.

### Input order with parallel inserts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

With `max_insert_threads` allowing parallel writes, plain inserts and single-stream `INSERT SELECT` preserve input order for `CollapsingMergeTree`, `CoalescingMergeTree`, `GraphiteMergeTree`, and `ReplacingMergeTree` (including replicated variants), and for `EmbeddedRocksDB`, including through materialized views or `Alias` tables. A `SELECT` with multiple input streams can still write in parallel.

### Insert block squashing memory cap

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`insert_squashing_max_memory_ratio` caps `min_insert_block_size_bytes` as a fraction of the server memory limit. The default is `0.1125`, and `0` disables the cap.

### Insert parallelism default

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`max_insert_threads` defaults to `auto`, using the CPU cores available to the server subject to `max_insert_threads_min_free_memory_per_thread`, so `INSERT SELECT` can form different parts or insert rows in a different order. Plain `INSERT` can also parallelize writes where the destination permits it, and `max_insert_threads = 1` or `compatibility` below `26.8` restores the earlier default.

### MergeTree insert compression

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

The size-aware default codec now uses the uncompressed insert block size when writing new parts, so a bulk load can use `ZSTD(3)` on its first write.

### Skipping default-only columns on insert

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `skip_empty_columns_on_insert = 1` with `serialization_info_version = 'with_missing_columns'` to omit MergeTree columns filled entirely with their type default. Enable the new part metadata after upgrading all readers.

## Parts, merges, mutations, and TTL

### Adaptive codec selection

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Adaptive codec selection is beta. It uses the per-table `enable_adaptive_codec_selection` switch and `adaptive_codec_selection_period` sampling interval.

### Age-based partition merges

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `min_partition_age_to_force_merge_seconds` to have the Simple and StochasticSimple MergeTree selectors compact a partition once every part reaches that age. The merge still respects `max_bytes_to_merge_at_max_space_in_pool`.

### Aggregate states in TTL expressions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`CREATE TABLE` rejects unsupported TTL expressions such as `TTL toDateTime(state)` for an `AggregateFunction` state, including states carried by `Variant` or `Dynamic`. State-aware functions such as `finalizeAggregation` remain valid in TTL expressions.

### Asynchronous MergeTree marks

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`load_marks_asynchronously` now defaults to enabled for MergeTree part reads.

### Column expiration with ttl_only_drop_parts

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

Column TTLs clear expired values even when `ttl_only_drop_parts = 1`. The setting continues to make row TTLs drop whole parts.

### Column TTL on ALIAS and EPHEMERAL columns

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

Background merges and `OPTIMIZE` can complete when a column TTL comes due on an `ALIAS` or `EPHEMERAL` column. Affected builds failed the merge with `NO_SUCH_COLUMN_IN_TABLE` and retried it indefinitely.

### Column TTL on Nested subcolumns

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

In 26.8.48.11 and 26.9.40.9, expiration of one `Nested` subcolumn through a column TTL preserves values in the other subcolumns. Affected builds could lose those values during expiration.

### Compaction above the MergeTree row limit

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

A table that already exceeds `max_table_size_rows` can compact parts to get back under the limit.

### Converting an alias column and setting its codec

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

One `ALTER TABLE ... MODIFY COLUMN` can turn an `ALIAS` into a physical `DEFAULT` or `MATERIALIZED` column and set its codec. For an existing alias `total`, use `ALTER TABLE events MODIFY COLUMN total UInt64 MATERIALIZED amount * 2 CODEC(ZSTD)`.

### Durability of restored and detached parts

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`RESTORE` fsyncs restored parts if the destination uses `fsync_after_insert`. `ALTER TABLE ... DETACH PARTITION` and `DETACH PART` fsync the detached copy and its directory chain when `fsync_part_directory` is enabled.

### Experimental Tuple element codecs

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Enable `enable_tuple_element_codecs` to declare `CODEC(...)` separately for individual stored `Tuple` elements.

### Extending a MergeTree storage policy

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`ALTER TABLE ... MODIFY SETTING storage_policy` accepts a newly added disk if its existing table directory contains only a matching `format_version.txt` and an empty `detached/` directory.

### Fetching parts with lightweight updates

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`ALTER TABLE ... FETCH PARTITION` and `FETCH PART` reject a source partition with unapplied lightweight-update patches. Apply the patches on the source with `ALTER TABLE ... APPLY PATCHES` before fetching.

### First applicable compression codec

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`FirstApplicable` picks the first codec compatible with the column type and also works as the `default_compression_codec`. For example, `CODEC(FirstApplicable(PCO, ZSTD(3)))` uses PCO where supported and ZSTD elsewhere. Use `Multiple(T64, ZSTD(3))` as an alternative inside the list when one choice needs a codec chain.

### Granularity checks on partition transfers

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`ATTACH PARTITION FROM`, `REPLACE PARTITION`, and `MOVE PARTITION TO TABLE` reject a non-adaptive part when the destination's `index_granularity` differs from the granularity used to write the part.

### I/O retries when loading MergeTree parts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

On startup or `ATTACH TABLE`, a MergeTree part with an I/O error while loading its metadata is marked `broken-on-start` only after all three load attempts fail.

### Lossy codecs on key columns

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`CREATE TABLE` and `ALTER TABLE` reject lossy codecs such as `SZ3` on columns used in the sorting or partition key.

### Lossy codecs on LowCardinality

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

MergeTree rejects lossy codecs such as `SZ3` for `LowCardinality` columns, including nested occurrences inside `Array`, `Tuple`, and `Nested` and codecs assigned to subcolumns.

### Materialized CTEs in lightweight mutations

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

In 26.8.49.6, lightweight `UPDATE` and lightweight `DELETE` in `lightweight_update_force` mode support building an `IN` set at run time from a subquery that defines a materialized CTE.

### Merge and mutation profile events

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`system.part_log.ProfileEvents` includes counters from all threads of each merge or mutation. Summed thread time such as `RealTimeMicroseconds` can therefore exceed the operation's wall-clock duration.

### Merge schema inference

*Batch: `25.1-25.12`; 25.1.*

When inferring a schema, `merge()` and `ENGINE = Merge` give same-named columns a common type where possible and use `Variant` for incompatible types. For matching tables `players` and `players_new` with `team` types `String` and `Array(String)`, `SELECT toTypeName(team) FROM merge('^players(_new)?$')` returns `Variant(Array(String), String)`.

### MergeTree diagnostic access checks

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Describing `mergeTreeCodecBlockCounts` requires `SELECT` on the source table. `mergeTreeTextIndex` denies reads whenever a row policy applies to the source table, regardless of the columns it uses.

### MergeTree empty part retention

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Set `empty_parts_lifetime` to keep empty parts left by `TRUNCATE`, `DROP PARTITION`, `DROP PART`, TTL, or mutations for at least that many seconds. The default `0` allows immediate removal.

### MergeTree engine arguments from subcolumns

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`ReplacingMergeTree` accepts subcolumns for its version and deletion flag, and `CollapsingMergeTree` accepts a subcolumn for its sign. Tuple fields and typed JSON paths can supply these values.

```sql
CREATE TABLE events (
    id UInt64,
    meta Tuple(ver UInt64, deleted UInt8)
) ENGINE = ReplacingMergeTree(meta.ver, meta.deleted)
ORDER BY id;
```

### MergeTree memory scaling

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Buffers for wide inserts and the memory budget for background merges scale with `max_server_memory_usage`. The MergeTree settings `max_memory_ratio_to_activate_adaptive_write_buffer` and `merge_memory_estimate_per_source_part_column` control adaptive buffering and merge estimates respectively, and each accepts `0` to disable its adjustment.

### MergeTree part rename durability

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

`fsync_part_directory = 1` now also synchronizes the parent directory when a temporary part is renamed into place. A move across directories synchronizes both parents.

### MergeTree partition DDL and background work

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`DROP PARTITION` and `DETACH PARTITION` stop and wait only for merges and mutations in the affected partition. `DROP`, `DETACH`, and `REPLACE PARTITION` wait for a merge of that partition to commit.

### MergeTree table size limits

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `max_table_size_rows`, `max_table_size_bytes_compressed`, or `max_table_size_bytes_uncompressed` to cap table size. The server checks at the start of inserts and when parts are committed, including merges and mutations, with replicated fetches exempt.

### Mixed-version batch-sorted merges

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

With `merge_use_batch_sorting_queue` enabled, merging parts containing `LowCardinality` columns can produce different block boundaries across versions. During a rolling upgrade, a `ReplicatedMergeTree` replica that reports a “not byte-identical” checksum mismatch from this change fetches the merged part from another replica.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

With `merge_use_batch_sorting_queue` enabled, regular and temporary projection parts also use batch sorting during merges. Mixed-version replicas can report a checksum mismatch and fetch a merged projection part from another replica.

### Packed MergeTree parts

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

The opt-in `min_bytes_for_full_part_storage`, `min_rows_for_full_part_storage`, and `min_level_for_full_part_storage` settings control when a part stores its files in one `data.packed` archive. Keep the feature disabled while older servers still need to read newly written parts.

### Packed part memory limit

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`max_bytes_to_buffer_for_packed_part` caps the in-memory buffer for packed parts. Excess data spills to disk and the result uploads as a single packed part.

### Partition attachment in Replicated databases

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

The `Replicated` database engine executes `ALTER TABLE ... ATTACH PARTITION ... FROM ...` on the issuing replica and omits the statement from its DDL replication log.

### Partition pruning for mutations with IN tables

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

With `optimize_mutations_with_partition_pruning` enabled, `ALTER TABLE ... UPDATE` and `ALTER TABLE ... DELETE` with `IN table` predicates reach partitions that match the set at execution time. Affected builds could skip partitions that became eligible after submission and still report `is_done = 1`.

### Prefetch limits for merges and mutations

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Merges and mutations now honor `filesystem_prefetches_limit` and `filesystem_prefetch_max_memory_usage`.

### Redundant parentheses in part transfer and replica DDL

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`ATTACH PARTITION FROM`, `REPLACE PARTITION`, `MOVE PARTITION TO TABLE`, and replica creation accept otherwise equivalent definitions that differ only by redundant parentheses, such as `ORDER BY (id)` and `ORDER BY id`.

### ReplicatedMergeTree log retention

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`max_replicated_logs_to_keep = 0` is rejected. Use a positive retention limit for tables that set it to zero.

### ReplicatedMergeTree merge settings

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

Background merges in `ReplicatedMergeTree` take their settings from `background_profile`, matching `MergeTree` merges and mutations.

### Reserved MergeTree column names

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

New MergeTree definitions and add or rename operations reject names of virtual columns such as `_part`, `_part_offset`, `_part_index`, and `_table`. Existing tables still load. Set `allow_reserved_column_names = 1` to allow the old names in new DDL.

### Row expansion in TTL and constraints

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

DDL rejects `arrayJoin` in TTL, `CHECK`, and `ASSUME` expressions, including constraints copied by `CREATE TABLE ... AS` or `CLONE` or supplied in a full-definition `ATTACH`. An existing constraint containing `arrayJoin` is ignored by the query optimizer.

### Unequal tuple widths in Merge tables

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

When an unnamed tuple in an underlying table differs in width from the `Merge` table's tuple, reads supply defaults for missing trailing elements and drop extra elements. This also applies when `system.all_query_log` reads logs written with an older schema.

### vertical merges for TTL deletes

*Batch: `26.3-26.6`; 26.3.*

`TTL DELETE` can use vertical merges. The MergeTree setting `vertical_merge_optimize_ttl_delete` is enabled by default.

## Table definitions, schemas, and engines

### adding Enum values

*Batch: `26.3-26.6`; 26.6.*

Append labels and numeric codes to an existing Enum column with `ALTER TABLE uk_price_paid MODIFY COLUMN type ADD ENUM VALUES('royal' = 5)`.

### Aliases in table expressions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`CREATE TABLE` and `ALTER TABLE` reject `expr AS alias` in key expressions, table and column TTLs, skip indexes, and constraints. The skip-index check also follows referenced `ALIAS` columns. Remove the alias from the expression when defining or altering the table.

### Allowed engines in Replicated databases

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

With `database_replicated_allow_only_replicated_engine` enabled, `Replicated` databases accept `Distributed`, `Remote`, `RemoteSecure`, and nonpersistent `Set` and `Join` tables. The restriction rejects writable nonreplicated MergeTree tables and server `File` tables with explicit paths.

### ALTER on columns with key subcolumns

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`ALTER TABLE ... MODIFY COLUMN` can modify a column whose subcolumns are referenced by the primary or partition key if those key subcolumns keep on-disk-compatible types.

### Attaching data lake tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

Data lake tables attach from stored metadata without reading object storage. Their row counts are omitted from system table statistics.

### Bloom filters on arrays with nullable elements

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`CREATE TABLE` and `ALTER TABLE` reject a `bloom_filter` skip index over `Array(Nullable(T))`.

### bucketed Map storage

*Batch: `26.3-26.6`; 26.3.*

Set `map_serialization_version = 'with_buckets'` so single-key lookups can read the relevant bucket. `max_buckets_in_map` defaults to 32. This example keeps newly inserted parts in the basic format and applies a fixed bucket layout during merges.

```sql
CREATE TABLE tagged (id UInt64, tags Map(String, String))
ENGINE = MergeTree ORDER BY id
SETTINGS map_serialization_version = 'with_buckets',
         map_serialization_version_for_zero_level_parts = 'basic',
         max_buckets_in_map = 3, map_buckets_strategy = 'const',
         map_buckets_min_avg_size = 0;
```

### Bulk truncation with Alias tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`TRUNCATE ALL TABLES FROM` and `TRUNCATE TABLES FROM ... LIKE ...` skip `Alias` tables. An explicit `TRUNCATE TABLE` on an alias truncates its target.

### Cancelling UNDROP TABLE

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Use `KILL QUERY` to interrupt `UNDROP TABLE` while it waits for running queries to release the dropped table.

### CLONE source validation

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`CREATE TABLE ... CLONE AS SELECT ...` and `CREATE TABLE ... CLONE AS <table function>` now fail with `BAD_ARGUMENTS`. Use plain `CREATE TABLE ... AS` for these sources.

### Column modifier order

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`COMMENT`, `CODEC`, `STATISTICS`, `TTL`, `COLLATE`, `PRIMARY KEY`, and per-column `SETTINGS` can appear in any order in `CREATE TABLE`, once each. `ADD COLUMN` and `MODIFY COLUMN` also accept arbitrary modifier order, apply `STATISTICS`, and reject `COLLATE` and column-level `PRIMARY KEY`, while `ADD COLUMN` also applies per-column `SETTINGS`.

```sql
CREATE TABLE events (id UInt64 CODEC(ZSTD) COMMENT 'ID')
ENGINE = MergeTree ORDER BY id;
```

### Column sizes for unresolved table function proxies

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

For a table created with `CREATE TABLE ... AS <table function>`, `system.columns` reports zero for `data_compressed_bytes`, `data_uncompressed_bytes`, and `marks_bytes` until the table is first accessed. Querying the size columns leaves the table unresolved.

### Counting Set engine entries

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`SELECT count() FROM lookup_set` returns the number of entries stored in a `Set` engine table.

### Database resolution in updates and deletes

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Unqualified table references and implicit-database `merge()` calls in `UPDATE` and lightweight `DELETE` resolve in the target table's database. In `DELETE FROM analytics.events WHERE id IN (SELECT id FROM expired_ids)`, `expired_ids` resolves to `analytics.expired_ids`.

### Dropping or clearing key columns

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`ALTER TABLE ... DROP COLUMN` rejects a column used in the sorting, primary, or partition key with `ALTER_OF_COLUMN_IS_FORBIDDEN`. Dropping or clearing a `Nested` group by its common prefix is also forbidden if a member is used in a key, and a failed drop of a TTL dependency identifies the affected TTL expression.

### Dynamic types in full-definition ATTACH

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

A full-definition `ATTACH TABLE` rejects `Dynamic` and `JSON` on engines such as `Log`, `TinyLog`, and `StripeLog`. Existing definitions can still load at startup or through the short form of `ATTACH TABLE`.

### Experimental UNIQUE KEY types

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`LowCardinality` columns are supported in experimental MergeTree `UNIQUE KEY` definitions.

### EXPLAIN WHATIF status details

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

When a projection serves the baseline, `EXPLAIN WHATIF` reports `not_applicable` per candidate. An `empirical_status` of `unsupported` includes an `empirical_reason` explaining why the estimate was skipped.

### Inline disk definitions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`SETTINGS disk = disk(...)` is supported on MergeTree-family tables and on `Atomic` and `Ordinary` databases. Log-family tables, `Set`, `Join`, data lake tables and table functions, and `DataLakeCatalog` reject it.

### Keeper-backed auto-increment

*Batch: `25.1-25.12`; 25.1.*

`generateSerialID('counter_name')` advances a named counter stored in Keeper, so calls using the same name share a counter across queries and servers using that Keeper instance. Use the function as a `DEFAULT` for an ID column.

```sql
CREATE TABLE jobs (id UInt64 DEFAULT generateSerialID('jobs'), payload String)
ENGINE = MergeTree ORDER BY id;
INSERT INTO jobs (payload) VALUES ('first'), ('second');
```

### Lazy-loaded tables in diagnostics

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

After a restart, tables in databases with `lazy_load_tables` appear in `system.parts`, `system.replicas`, and related diagnostic tables. Replica commands can target them before their first read.

### Metadata-only named Tuple additions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

With `allow_metadata_only_named_tuple_alter = 1`, `ALTER TABLE ... MODIFY COLUMN` can append named `Tuple` subfields as a metadata change. For an existing `Tuple(x UInt64)` column, run `ALTER TABLE events MODIFY COLUMN details Tuple(x UInt64, y String)` with the setting enabled.

### Modifying CHECK constraints

*Batch: `26.7`.*

Change an existing check expression with `ALTER TABLE events MODIFY CONSTRAINT IF EXISTS positive_id CHECK id > 0`.

### Nested column name collisions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

With `flatten_nested = 0`, MergeTree `CREATE TABLE` and `ALTER TABLE` reject a non-flattened `Nested` column whose name collides with the prefix of a flattened `Nested` group.

### OPTIMIZE TABLE on engines without compaction

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`OPTIMIZE TABLE` now raises an error on `DeltaLake`, `Paimon`, `Hudi`, `HDFS`, and plain object-storage engines such as `S3` and object-storage-backed `URL`.

### Overlapping typed JSON paths

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

For a value `json` of type `JSON(a Tuple(b String), a.b Int64)`, `json.a.b` resolves to the declared `Int64` path. `MergeTree` rejects these overlapping declarations, so the precedence matters for `CAST` and other engines.

### Per-database table limits

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `max_tables` on an Atomic or Ordinary database to cap the total of tables, views, and dictionaries, for example `CREATE DATABASE app ENGINE = Atomic SETTINGS max_tables = 100`.

### Primary keys on table function proxies

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`CREATE TABLE ... AS <table function>` now rejects a `PRIMARY KEY` in the column list, which previously could leave metadata that failed to load on restart.

### Qualified renames in Replicated databases

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`RENAME` and `EXCHANGE` replay using each replica's local database name. When the current database differs from `db1`, qualify both operands, for example `RENAME TABLE db1.t TO db1.u` or `EXCHANGE TABLES db1.a AND db1.b`. Leaving the second operand unqualified is treated as a cross-database operation and rejected.

### Replicated DDL controls

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`SYSTEM STOP REPLICATED DDL QUERIES` and `SYSTEM START REPLICATED DDL QUERIES` pause and resume DDL in `Replicated` databases and distributed `ON CLUSTER` DDL. Use `SYSTEM STOP VIRTUAL PARTS UPDATE` or `SYSTEM STOP REDUCE BLOCKING PARTS` for those activities, and use the corresponding `SYSTEM START` command to resume them.

### Resetting table engine settings

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`ALTER TABLE ... MODIFY SETTING name = DEFAULT` applies the engine's reset checks and updates the live setting. It rejects resets of immutable TimeSeries settings and unknown MergeTree settings, and a reset on a Memory table takes effect immediately.

### Shared storage for typed JSON paths

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Use `SHARED` to store typed `JSON` paths together in `MergeTree` parts while keeping each path independently readable. The MergeTree setting `object_typed_shared_data_serialization_version` selects the on-disk format.

```sql
CREATE TABLE events (
    payload JSON(SHARED a UInt32, SHARED b String)
) ENGINE = MergeTree ORDER BY tuple();
```

### Startup with unavailable Filesystem directories

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

At startup, a stored `Filesystem` database whose directory has been removed loads as an empty database that can be inspected or dropped. A user-issued `CREATE DATABASE` or `ATTACH DATABASE` still requires the directory.

### Strict KeeperMap deletes

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

With `keeper_map_strict_mode = 1`, a `DELETE` from a `KeeperMap` table checks row versions and applies across all matching blocks atomically. A conflicting update can now cause the entire delete to fail.

### Table and database metadata filename limits

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

`CREATE TABLE` rejects names when the escaped database name leaves insufficient space for the table in a dropped-metadata filename. `RENAME TABLE` checks the destination database, and `RENAME DATABASE` checks even detached tables and runs the check with `check_table_dependencies = 0`.

### Temporary table engines

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`CREATE TEMPORARY TABLE` now rejects engines such as `EmbeddedRocksDB`, `ReplicatedMergeTree`, and `KeeperMap`.

### Unresolved table function proxies

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`SYSTEM STOP`-family commands and `system.tables` size queries leave tables defined with `CREATE TABLE ... AS <table function>` unresolved. Until first access, these tables report `NULL` sizes and empty `data_paths`, and `DROP TABLE ... IF EMPTY` can remove them.

### Virtual columns in column definitions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

`CREATE TABLE` and `ALTER TABLE` reject `DEFAULT` and `MATERIALIZED` expressions that reference virtual columns such as `_table` or `_database`. Use `ALIAS` for a read-time expression over a virtual column. `EPHEMERAL` expressions can also reference virtual columns.

### Waiting for all replicas

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

On `ReplicatedMergeTree`, `mutations_sync = 3`, `lightweight_deletes_sync = 3`, and `alter_sync = 3` wait for all replicas, just like `2`. An inactive replica can cause `UNFINISHED`, including for `OPTIMIZE`, `TRUNCATE`, `DROP` or `DETACH PARTITION`, `REPLACE PARTITION`, and `MOVE PARTITION TO TABLE` using `alter_sync`.

## Views and refresh dependencies

### Atomic materialized view population

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`CREATE MATERIALIZED VIEW view_name TO target POPULATE AS SELECT * FROM source` can backfill a destination, and plain `CREATE MATERIALIZED VIEW ... POPULATE` uses a local atomic snapshot/subscription cut by default with `materialized_views_populate_atomically`. The guarantee covers same-server inserts into `MergeTree` or `Memory` sources and excludes distributed writes, other replicas, replacement statements, and views in `Replicated` databases.

### cascading refreshable materialized views

*Batch: `26.3-26.6`; 26.6.*

Use `REFRESH DEPENDS ON` without a timer on downstream refreshable materialized views so upstream refreshes trigger the cascade.

```sql
CREATE TABLE stage_one (n UInt64) ENGINE = MergeTree ORDER BY n;
CREATE TABLE stage_two (n UInt64) ENGINE = MergeTree ORDER BY n;
CREATE MATERIALIZED VIEW stage_one_mv
REFRESH EVERY 2 MINUTES TO stage_one AS SELECT toUInt64(1) AS n;
CREATE MATERIALIZED VIEW stage_two_mv
REFRESH DEPENDS ON stage_one_mv TO stage_two AS SELECT n FROM stage_one;
```

### Deduplicating asynchronous inserts in materialized views

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

When dependent materialized views deduplicate asynchronous inserts, each view writes the output for a batch as one block even if it exceeds `min_insert_block_size_rows` or `min_insert_block_size_bytes`. Query and server memory limits still apply.

### Incremental refreshable materialized views

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Use `REFRESH EVERY 1 MINUTE APPEND INCREMENTAL` in a refreshable materialized view to append rows committed to the source since the last refresh. Iceberg targets commit the refresh cursor atomically with the snapshot, providing exactly-once refresh.

### Population in replicated databases

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

In 26.9.16.11-stable, `CREATE MATERIALIZED VIEW ... POPULATE` and `CREATE TABLE ... AS SELECT` in a `Replicated` database populate each replica's local table. The population step ignores the query's parallel replica settings and `parallel_distributed_insert_select`.

### Renaming incremental refresh sources

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

ClickHouse rejects renaming a source table used by an incremental refreshable materialized view.

### Self-referencing materialized views

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`CREATE MATERIALIZED VIEW` and `ALTER TABLE ... MODIFY QUERY` reject a materialized view query that selects from the view itself.

### Views with quoted LIMIT identifiers

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

Re-create views whose `LIMIT`, `OFFSET`, or `FETCH` count starts with a quoted identifier named `after` or `until`, such as `` LIMIT `after` - 5 ``, if they were created before the fix. Stored definitions could lose the quotes and be parsed as a conditional limit when reloaded.
