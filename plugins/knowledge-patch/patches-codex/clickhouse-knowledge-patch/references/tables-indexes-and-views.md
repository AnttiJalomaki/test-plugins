# Tables, indexes, and views

## Contents

- [Projections and hypothetical access paths](#projections-and-hypothetical-access-paths)
- [Text search indexes and tokenization](#text-search-indexes-and-tokenization)
- [Skip indexes, primary keys, and statistics](#skip-indexes-primary-keys-and-statistics)
- [Views and refresh dependencies](#views-and-refresh-dependencies)
- [Inserts, mutations, parts, and TTL](#inserts-mutations-parts-and-ttl)
- [Schema definitions and table engines](#schema-definitions-and-table-engines)

## Projections and hypothetical access paths

### Aliases in projection ORDER BY tuples

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

26.10.16.15 writes projection definitions with aliased elements in `ORDER BY` tuples, such as `(ts AS event_time, id)`, in a form that can be parsed by `SHOW CREATE TABLE` and on server startup.

### Attaching existing projections

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Existing MergeTree tables with `_part_offset` or commit-order projections can be attached after disabling `allow_part_offset_column_in_projections` or `allow_commit_order_projection`. The switches are checked when the projection is created.

### Compound filters on partially covering projections

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

26.8.50.9 and 26.9.42.15 preserve matching rows for a `WHERE` such as `NOT (a AND b)` when a projection lacks a column referenced by one of the conjuncts. The fix also covers an `AND` used as a comparison operand or as a condition in `if`, `multiIf`, or `CASE`.

### Filtered projections and sorting keys

(batch `26.7`; 2026-07-22)

**Filtered projections.** A projection can materialize only rows that satisfy its `WHERE` predicate. The optimizer can choose it when the query's `WHERE` implies the projection predicate.

```sql
ALTER TABLE events ADD PROJECTION positive_ids (SELECT id WHERE id > 0);
```

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Sorting keys in filtered projections.** A filtered projection's `ORDER BY` can use columns outside its `SELECT` list. For example, `ALTER TABLE events ADD PROJECTION active_rows (SELECT _part_offset WHERE active = 1 ORDER BY (ts, id))` can be materialized without adding `ts` or `id` to the projection's select list.

### Hypothetical indexes, projections, and EXPLAIN WHATIF

(26.6; batch `26.3-26.6`; 2026-07-03)

**Hypothetical skip indexes.** Define session-local candidates and use `EXPLAIN WHATIF` to compare their estimated marks and bytes with the baseline. The estimator reads table data to build candidates in memory, and those reads count against session limits and quotas.

```sql
CREATE HYPOTHETICAL INDEX town_set ON uk_price_paid (town) TYPE set(10) GRANULARITY 1;
EXPLAIN WHATIF SELECT count() FROM uk_price_paid WHERE town = 'LONDON';
```

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**EXPLAIN WHATIF status details.** When a projection serves the baseline, `EXPLAIN WHATIF` reports `not_applicable` per candidate. An `empirical_status` of `unsupported` includes an `empirical_reason` explaining why the estimate was skipped.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Hypothetical projections.** `CREATE HYPOTHETICAL PROJECTION` defines a session-local candidate validated like an actual projection. `EXPLAIN WHATIF` and `system.hypothetical_projections` show candidates without building them, and `DROP HYPOTHETICAL PROJECTION` removes them from the session.

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**EXPLAIN WHATIF projection filters and row policies.** `EXPLAIN WHATIF` can estimate hypothetical projections with a `WHERE` clause. It rejects tables with a row policy.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**EXPLAIN WHATIF estimates.** `EXPLAIN WHATIF` samples hypothetical skip indexes when a scan would exceed `index_scan_budget_rows` (10 million by default) and reports sampling uncertainty as `marks_span`. For hypothetical aggregate projections, it reports estimated marks and rows and whether the optimizer would select the projection.

### MergeTree virtual columns in projections

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

Queries that need `_block_number`, `_block_offset`, or `_row_exists` read the main table unless the projection stores those columns. This lets `APPEND INCREMENTAL` refreshable materialized views track source blocks even when the source has projections.

### Primary key enforcement with projections

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`force_primary_key` checks the key of the table or projection actually read. The planner skips projections whose keys the filter does not use. If `force_optimize_projection` also requires a projection whose key is unused, the query raises `PROJECTION_NOT_USED`.

### Projection merges during rolling upgrades

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With `merge_use_batch_sorting_queue` enabled, regular and temporary projection parts also use batch sorting during merges. Mixed-version replicas can report a checksum mismatch and fetch a merged projection part from another replica.

### Projection settings

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use `ALTER TABLE ... MODIFY PROJECTION` to change an existing projection's settings, such as `index_granularity`. The new settings take effect as parts merge.

### Projection subqueries during materialization

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

In 26.10.11.12, projections that use a subquery such as `IN (SELECT ...)` or `EXISTS (SELECT ...)` in the `SELECT` list or `GROUP BY` can be materialized during inserts, merges, and `MATERIALIZE PROJECTION` even when combined with a `WHERE` clause or aggregation.

## Text search indexes and tokenization

### Beta text indexes

(25.12; batch `25.1-25.12`; 2026-01-14)

Enable text indexes with `enable_full_text_index = 1` and specify a tokenizer explicitly. Token search functions such as `hasAllTokens` can use the index.

```sql
SET enable_full_text_index = 1;
CREATE TABLE logs (
    message String,
    INDEX msg_text(message) TYPE text(tokenizer = 'splitByNonAlpha') GRANULARITY 128
) ENGINE = MergeTree ORDER BY tuple();
SELECT message FROM logs WHERE hasAllTokens(message, ['connection', 'timeout']);
```

### Language-aware text tokenizers

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use `chinese` with `tokens` or a text index for dictionary-based segmentation, with `coarse_grained` as the default and `fine_grained` as an option. `icu` supports locale-aware Unicode word boundaries, and `japanese` uses a MeCab dictionary whose location and SHA-256 checksum are configured on the server.

### Regular-expression tokenization and extraction

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Regular-expression text tokenization.** `splitByRegexp` treats its expression as a separator in `tokens` and text indexes. For example, `tokenizer = splitByRegexp('[^A-Za-z0-9#+]+')` preserves `C++` and `C#` as tokens.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Extracting text index tokens with regex.** Pass `1` as the second argument to `splitByRegexp` in a text-index tokenizer or in `tokens` to emit the first capture group per match, or the whole match if there is no group. For example, `tokenizer = splitByRegexp('tag:([A-Za-z0-9_]+)', 1)` indexes the values following `tag:`.

### Text index posting-list cache default

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

In 26.9.10.4-stable, `use_text_index_postings_cache` defaults to `1`. The server setting `text_index_postings_cache_size` caps the cache and defaults to 2 GiB.

### Text indexes on map entries

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Use `keyValuePairs` on a `Map(String, String)` column so predicates such as `attrs['service'] = 'api'` can be answered from the index. For example, define `INDEX attrs_idx attrs TYPE text(tokenizer = 'keyValuePairs') GRANULARITY 1`.

### Text-index formats and rolling upgrades

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Text index format during rolling upgrades.** The MergeTree setting `text_index_version` accepts `v0_initial`, `v1_with_codec`, and `v2_with_positions`. Choose a format the oldest server can read while upgrading or preparing to downgrade, or use `compatibility` to select the corresponding version automatically.

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Upgrading text indexes with unicode_word.** Text indexes created with the `unicode_word` tokenizer in 26.3 can be loaded after upgrading to this release.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Text-index posting-list codec default.** New text indexes default to `text_index_posting_list_codec = 'pfor'`. Servers older than 26.10 cannot read these parts, so use an older `compatibility` pin during a rolling upgrade to keep writing uncompressed posting lists.

### Text-index transforms and expression contexts

(batch `26.7`; 2026-07-22)

**Text index token postprocessing.** Set a text index's `postprocessor` argument to transform each token after tokenization, for example to lowercase it with `lower`.

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Text index expressions using aliases.** Text index `preprocessor` and `postprocessor` expressions can reference `ALIAS` columns.

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Text index tokenizers in select expressions.** Supported text search functions now pick up the indexed column's tokenizer outside `WHERE` and `PREWHERE`, including when the function result is selected.

## Skip indexes, primary keys, and statistics

### Automatic numeric minmax indexes

(25.1; batch `25.1-25.12`; 2026-01-14)

**Automatic numeric minmax indexes.** Set `add_minmax_index_for_numeric_columns = 1` on a `MergeTree` table to add a minmax skip index with granularity 1 for each numeric column. The generated indexes appear as `auto_minmax_index_<column>` in `system.data_skipping_indices`.

```sql
CREATE TABLE events (id UInt64, score Int32) ENGINE = MergeTree
ORDER BY id SETTINGS add_minmax_index_for_numeric_columns = 1;
```

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Implicit minmax indexes and existing definitions.** If an index of another type or on an `ALIAS` already uses `auto_minmax_index_<column>`, MergeTree keeps that index and skips generating one for the column, including on `ADD COLUMN` or `RENAME COLUMN`. With automatic minmax indexes enabled, tables can also load when an alias references a missing dictionary, `Join` table, or executable function.

### Bloom filter skip-index limits

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Building Bloom filter skip indexes can now raise `MEMORY_LIMIT_EXCEEDED` because the filters count toward memory limits. Creating a `tokenbf_v1`, `ngrambf_v1`, or `sparse_grams` index is rejected when filter size times the number of indexed columns exceeds 1 GiB per granule.

### Bloom filters on arrays with nullable elements

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`CREATE TABLE` and `ALTER TABLE` reject a `bloom_filter` skip index over `Array(Nullable(T))`.

### Corrupt MergeTree statistics

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

Operations that load corrupt MergeTree column statistics now fail with an error.

### Default counts in column statistics

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

The `basic` column statistic's `NullCount` is now `DefaultCount`. It counts rows equal to the column type's intrinsic default, such as `NULL` for `Nullable` or zero for an integer.

### Dropping or clearing key columns

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`ALTER TABLE ... DROP COLUMN` rejects a column used in the sorting, primary, or partition key with `ALTER_OF_COLUMN_IS_FORBIDDEN`. Dropping or clearing a `Nested` group by its common prefix is also forbidden if a member is used in a key, and a failed drop of a TTL dependency identifies the affected TTL expression.

### Forced bloom-filter indexes

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

A predicate built only from `!=` or `NOT IN` no longer selects a `bloom_filter` skip index. Requiring that index in `force_data_skipping_indices` now raises `INDEX_NOT_USED`.

### Indexes through type conversions

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

Value-preserving `LowCardinality` and `Nullable` conversions can use skip indexes and the primary key. Text and `bloom_filter` indexes can also prune through casts to a non-nullable type such as `CAST(x, 'String')`, so the cast may succeed if pruning skips the granules containing `NULL`.

### Lossy codecs on key columns

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`CREATE TABLE` and `ALTER TABLE` reject lossy codecs such as `SZ3` on columns used in the sorting or partition key.

### MergeTree statistics cache

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Configure the on-demand cache with the server settings `statistics_cache_size`, `statistics_cache_policy`, and `statistics_cache_size_ratio`, and clear it with `SYSTEM DROP STATISTICS CACHE`. The MergeTree setting `prewarm_statistics_cache` optionally loads statistics for new parts and at startup, and `refresh_statistics_interval` and `use_statistics_cache` are obsolete.

### MergeTree statistics with older compatibility

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

In 26.10.7.24 stable, pinning `compatibility` to `'26.4'`, `'26.5'`, or `'26.6'` builds `basic, uniq_v2` automatic statistics in place of `minmax, uniq`.

### Packed skip-index archives

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Packed skip indexes by default.** `packed_skip_index_max_bytes` now defaults to `'1M'` for newly written parts. Set it to `0` to keep separate index files, since servers older than 26.6 can read packed parts but skip pruning with indexes in the archive.

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

**Reading newer packed skip-index archives.** A part with a newer packed skip-index archive format can be read and merged. The indexes in that archive become usable after merging the part or materializing the index again.

### Rebuilding incorrect basic statistics

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

Parts written by 26.6 or 26.7 can hold incorrect default-value counts in `basic` statistics for non-nullable columns after `ALTER TABLE ... UPDATE` or a lightweight `DELETE`. Rebuild them with `ALTER TABLE events MATERIALIZE STATISTICS ALL`.

### Session opt-in for statistics mutations

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

When a profile defaults `allow_statistics` to `0`, session-level `SET allow_statistics = 1` enables `ALTER TABLE ... MATERIALIZE STATISTICS` and `ALTER TABLE ... DROP STATISTICS`, as with `ADD STATISTICS`. `validate_mutation_query = 0` still leaves `MATERIALIZE STATISTICS` subject to `allow_statistics`.

### Skip indexes and partition read limits

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

When `max_partitions_to_read` is set, skip indexes can eliminate parts during index analysis before counting partitions against the limit, including with `use_skip_indexes_on_data_read` enabled.

### Skip indexes for disjunctions

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`use_skip_indexes_for_disjunctions_max_rpn_elements` controls how large a filter can be when it mixes `AND` and `OR` and uses skip indexes. The default rises from 32 to 128 reverse Polish notation elements, allowing up to 64 simple predicates on different columns joined by `OR`.

### Skip indexes with transform_null_in

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

With `transform_null_in = 1`, `IN` sets without `NULL` can use `text`, `tokenbf_v1`, `ngrambf_v1`, and `sparse_grams` indexes, including when those indexes are required by `force_data_skipping_indices`.

### Statistics on inserts

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Column statistics are materialized during inserts when active table size plus the block being written fits under `materialize_statistics_on_insert_max_table_size`, which defaults to 25 GiB. The check is per written block, and larger tables continue to materialize statistics during merges.

### Threshold for loading MergeTree column statistics

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`min_marks_per_part_to_load_statistics` defaults to 64. If the primary key leaves fewer marks per part to read, the query skips loading column statistics for part pruning and PREWHERE ordering.

### UUID column statistics

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`uniq` and `uniq_v2` column statistics support `UUID`, including `Nullable(UUID)` and `LowCardinality(UUID)`.

### Unknown enum labels on indexed columns

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

With `validate_enum_literals_in_operators = 0` (the default), a comparison with an unknown string label works even when the `Enum` column is in a primary key, partition key, or `bloom_filter` index. A predicate such as `status != 'missing'` matches every stored enum value when the type has no `missing` label.

## Views and refresh dependencies

### Atomic materialized view population

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`CREATE MATERIALIZED VIEW view_name TO target POPULATE AS SELECT * FROM source` can backfill a destination, and plain `CREATE MATERIALIZED VIEW ... POPULATE` uses a local atomic snapshot/subscription cut by default with `materialized_views_populate_atomically`. The guarantee covers same-server inserts into `MergeTree` or `Memory` sources and excludes distributed writes, other replicas, replacement statements, and views in `Replicated` databases.

### Cascading refreshable materialized views

(26.6; batch `26.3-26.6`; 2026-07-03)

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

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

When dependent materialized views deduplicate asynchronous inserts, each view writes the output for a batch as one block even if it exceeds `min_insert_block_size_rows` or `min_insert_block_size_bytes`. Query and server memory limits still apply.

### Full-definition materialized view attachment

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

In 26.10.14.14 and 26.11.3.10, `ATTACH MATERIALIZED VIEW` with a full definition applies the same `SELECT` validation as `CREATE MATERIALIZED VIEW`.

### Incremental refreshes and source dependencies

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Incremental refreshable materialized views.** Use `REFRESH EVERY 1 MINUTE APPEND INCREMENTAL` in a refreshable materialized view to append rows committed to the source since the last refresh. Iceberg targets commit the refresh cursor atomically with the snapshot, providing exactly-once refresh.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Renaming incremental refresh sources.** ClickHouse rejects renaming a source table used by an incremental refreshable materialized view.

### Inferred types in ordinary views

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`CREATE VIEW ... AS SELECT ...` can infer output types gated for table storage by settings such as `allow_suspicious_low_cardinality_types` or `enable_time_time64_type`. Those storage settings can stay disabled when the view only exposes the inferred type.

### Self-referencing materialized views

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`CREATE MATERIALIZED VIEW` and `ALTER TABLE ... MODIFY QUERY` reject a materialized view query that selects from the view itself.

### View arguments and parameter retention

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Subqueries as view arguments.** A parameterized view accepts scalar subqueries that return `Array`, `Tuple`, or `LowCardinality` values as named arguments.

```sql
CREATE VIEW selected_ids AS SELECT {ids:Array(UInt64)} AS ids;
SELECT * FROM selected_ids(ids = (SELECT groupArray(number) FROM numbers(3)));
```

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Set operations in parameterized views.** Parameterized views retain their parameters and can be reloaded when the body uses `INTERSECT`, `EXCEPT`, or a chain combining `UNION ALL` and `UNION DISTINCT`. Inspect the parameters in `system.tables.parameterized_view_parameters`.

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

**Dynamic and Variant view parameters.** A parameterized view receives the value held by a `Dynamic` or `Variant` argument. For example, a wrapped `DateTime` retains its date and time type when passed to the view.

### Views with quoted LIMIT identifiers

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Re-create views whose `LIMIT`, `OFFSET`, or `FETCH` count starts with a quoted identifier named `after` or `until`, such as `` LIMIT `after` - 5 ``, if they were created before the fix. Stored definitions could lose the quotes and be parsed as a conditional limit when reloaded.

### Window view removal

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Drop experimental `WINDOW VIEW` definitions before upgrading so the server can parse its metadata at startup. `WATCH` and `windowID` are removed, and the window-view settings are obsolete.

## Inserts, mutations, parts, and TTL

### Age-based partition merges

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `min_partition_age_to_force_merge_seconds` to have the Simple and StochasticSimple MergeTree selectors compact a partition once every part reaches that age. The merge still respects `max_bytes_to_merge_at_max_space_in_pool`.

### Aggregate states in TTL expressions

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`CREATE TABLE` rejects unsupported TTL expressions such as `TTL toDateTime(state)` for an `AggregateFunction` state, including states carried by `Variant` or `Dynamic`. State-aware functions such as `finalizeAggregation` remain valid in TTL expressions.

### Asynchronous MergeTree marks

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`load_marks_asynchronously` now defaults to enabled for MergeTree part reads.

### Asynchronous inserts in transactions

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

An async `INSERT` that sends native-protocol blocks, such as `INSERT ... FROM INFILE`, raises `NOT_IMPLEMENTED` inside a transaction by default. With `throw_on_unsupported_query_inside_transaction = 0`, it runs synchronously within the transaction.

### Asynchronous inserts with a serial quorum

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Native-protocol asynchronous inserts reject `insert_quorum_parallel = 0` with `insert_quorum` greater than `1` or set to `'auto'`, returning `UNSUPPORTED_PARAMETER` even for block-form inserts.

### Asynchronous inserts: buffering, shutdown, and failures

(26.3; batch `26.3-26.6`; 2026-07-03)

**Asynchronous inserts by default.** Asynchronous inserts are enabled by default in 26.3 LTS. The server buffers insert data and flushes it when a timeout, size threshold, or queued-insert threshold is reached.

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

**Asynchronous inserts at shutdown.** Enable `async_insert_queue_flush_on_shutdown` to flush queued asynchronous inserts during shutdown.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Deferred asynchronous insert errors.** If an async insert flush fails because its submitting user was dropped or its authentication expired, `system.asynchronous_insert_log` records `FlushError` and `system.query_log` records the failure.

### Column TTL on ALIAS and EPHEMERAL columns

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

Background merges and `OPTIMIZE` can complete when a column TTL comes due on an `ALIAS` or `EPHEMERAL` column. Affected builds failed the merge with `NO_SUCH_COLUMN_IN_TABLE` and retried it indefinitely.

### Column TTL on Nested subcolumns

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

In 26.8.48.11 and 26.9.40.9, expiration of one `Nested` subcolumn through a column TTL preserves values in the other subcolumns. Affected builds could lose those values during expiration.

### Column expiration with ttl_only_drop_parts

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Column TTLs clear expired values even when `ttl_only_drop_parts = 1`. The setting continues to make row TTLs drop whole parts.

### Database resolution in updates and deletes

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

Unqualified table references and implicit-database `merge()` calls in `UPDATE` and lightweight `DELETE` resolve in the target table's database. In `DELETE FROM analytics.events WHERE id IN (SELECT id FROM expired_ids)`, `expired_ids` resolves to `analytics.expired_ids`.

### Dynamic JSON paths in asynchronous inserts

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

Asynchronous inserts honor `max_dynamic_subcolumns_in_json_type_parsing` when combining parsed data for a `JSON` column.

### Granularity checks on partition transfers

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`ATTACH PARTITION FROM`, `REPLACE PARTITION`, and `MOVE PARTITION TO TABLE` reject a non-adaptive part when the destination's `index_granularity` differs from the granularity used to write the part.

### I/O retries when loading MergeTree parts

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

On startup or `ATTACH TABLE`, a MergeTree part with an I/O error while loading its metadata is marked `broken-on-start` only after all three load attempts fail.

### INSERT RETURNING

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`INSERT ... RETURNING (SELECT ...)` streams a query result over the inserted rows, including generated values. Within that `SELECT`, omitting `FROM` or naming the destination table reads the rows from this insert.

```sql
CREATE TABLE events (
    id UInt64,
    doubled UInt64 DEFAULT id * 2
) ENGINE = MergeTree ORDER BY id;

INSERT INTO events (id) SELECT 7 RETURNING (SELECT id, doubled);
```

### Insert block squashing memory cap

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`insert_squashing_max_memory_ratio` caps `min_insert_block_size_bytes` as a fraction of the server memory limit. The default is `0.1125`, and `0` disables the cap.

### Insert parallelism and input ordering

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Insert parallelism default.** `max_insert_threads` defaults to `auto`, using the CPU cores available to the server subject to `max_insert_threads_min_free_memory_per_thread`, so `INSERT SELECT` can form different parts or insert rows in a different order. Plain `INSERT` can also parallelize writes where the destination permits it, and `max_insert_threads = 1` or `compatibility` below `26.8` restores the earlier default.

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

**Input order with parallel inserts.** With `max_insert_threads` allowing parallel writes, plain inserts and single-stream `INSERT SELECT` preserve input order for `CollapsingMergeTree`, `CoalescingMergeTree`, `GraphiteMergeTree`, and `ReplacingMergeTree` (including replicated variants), and for `EmbeddedRocksDB`, including through materialized views or `Alias` tables. A `SELECT` with multiple input streams can still write in parallel.

### JSON query TTL validation

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

The `clickhouse_json` dialect and `formatQueryFromJSON` accept a TTL element's `where_expr` only with mode `DELETE`. Other TTL modes with a predicate raise `BAD_ARGUMENTS`.

### Lightweight-update parts in upgrades and fetches

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Rolling upgrades with lightweight updates.** Lightweight `UPDATE` writes v2 patch parts by default, and upgraded servers can still read v1 parts. During a rolling upgrade from before 26.8, keep `patch_parts_version = 'v1'` or pin `compatibility` to the earlier version until all replicas are upgraded.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Fetching parts with lightweight updates.** `ALTER TABLE ... FETCH PARTITION` and `FETCH PART` reject a source partition with unapplied lightweight-update patches. Apply the patches on the source with `ALTER TABLE ... APPLY PATCHES` before fetching.

### Materialized CTEs in lightweight mutations

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

In 26.8.49.6, lightweight `UPDATE` and lightweight `DELETE` in `lightweight_update_force` mode support building an `IN` set at run time from a subquery that defines a materialized CTE.

### MergeTree empty part retention

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Set `empty_parts_lifetime` to keep empty parts left by `TRUNCATE`, `DROP PARTITION`, `DROP PART`, TTL, or mutations for at least that many seconds. The default `0` allows immediate removal.

### MergeTree part rename durability

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

`fsync_part_directory = 1` now also synchronizes the parent directory when a temporary part is renamed into place. A move across directories synchronizes both parents.

### MergeTree partition DDL and background work

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`DROP PARTITION` and `DETACH PARTITION` stop and wait only for merges and mutations in the affected partition. `DROP`, `DETACH`, and `REPLACE PARTITION` wait for a merge of that partition to commit.

### Mixed-version merges with batch sorting

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

With `merge_use_batch_sorting_queue` enabled, merging parts containing `LowCardinality` columns can produce different block boundaries across versions. During a rolling upgrade, a `ReplicatedMergeTree` replica that reports a “not byte-identical” checksum mismatch from this change fetches the merged part from another replica.

### Packed MergeTree parts and memory limits

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Packed MergeTree parts.** The opt-in `min_bytes_for_full_part_storage`, `min_rows_for_full_part_storage`, and `min_level_for_full_part_storage` settings control when a part stores its files in one `data.packed` archive. Keep the feature disabled while older servers still need to read newly written parts.

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Packed part memory limit.** `max_bytes_to_buffer_for_packed_part` caps the in-memory buffer for packed parts. Excess data spills to disk and the result uploads as a single packed part.

### Partition attachment in Replicated databases

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

The `Replicated` database engine executes `ALTER TABLE ... ATTACH PARTITION ... FROM ...` on the issuing replica and omits the statement from its DDL replication log.

### Partition pruning for mutations with IN tables

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

With `optimize_mutations_with_partition_pruning` enabled, `ALTER TABLE ... UPDATE` and `ALTER TABLE ... DELETE` with `IN table` predicates reach partitions that match the set at execution time. Affected builds could skip partitions that became eligible after submission and still report `is_done = 1`.

### Prefetch limits for merges and mutations

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Merges and mutations now honor `filesystem_prefetches_limit` and `filesystem_prefetch_max_memory_usage`.

### Redundant parentheses in part transfer and replica DDL

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`ATTACH PARTITION FROM`, `REPLACE PARTITION`, `MOVE PARTITION TO TABLE`, and replica creation accept otherwise equivalent definitions that differ only by redundant parentheses, such as `ORDER BY (id)` and `ORDER BY id`.

### ReplicatedMergeTree merge settings

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Background merges in `ReplicatedMergeTree` take their settings from `background_profile`, matching `MergeTree` merges and mutations.

### Row expansion in TTL and constraints

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

DDL rejects `arrayJoin` in TTL, `CHECK`, and `ASSUME` expressions, including constraints copied by `CREATE TABLE ... AS` or `CLONE` or supplied in a full-definition `ATTACH`. An existing constraint containing `arrayJoin` is ignored by the query optimizer.

### Skipping default-only columns on insert

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `skip_empty_columns_on_insert = 1` with `serialization_info_version = 'with_missing_columns'` to omit MergeTree columns filled entirely with their type default. Enable the new part metadata after upgrading all readers.

### Unified insert deduplication upgrade

(batch `26.7`; 2026-07-22)

To migrate from a legacy `insert_deduplication_version`, first run an intermediate release with `compatible_double_hashes` for at least `replicated_deduplication_window_seconds` on replicated tables (one hour by default) and at least `non_replicated_deduplication_window` inserts on non-replicated tables with a positive window. Before upgrading to 26.7, remove the setting or set it to `new_unified_hash`, since 26.7 uses the same hash for synchronous and asynchronous inserts and refuses to start with `old_separate_hashes` or `compatible_double_hashes`.

### Unreadable Map parts written by earlier versions

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

Parts written with a `Map` inside `Dynamic` whose stored layout and metadata disagree between `basic` and `with_buckets` remain unreadable after upgrading and must be dropped.

### Vertical merges for TTL deletes

(26.3; batch `26.3-26.6`; 2026-07-03)

`TTL DELETE` can use vertical merges. The MergeTree setting `vertical_merge_optimize_ttl_delete` is enabled by default.

### Waiting for all replicas

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

On `ReplicatedMergeTree`, `mutations_sync = 3`, `lightweight_deletes_sync = 3`, and `alter_sync = 3` wait for all replicas, just like `2`. An inactive replica can cause `UNFINISHED`, including for `OPTIMIZE`, `TRUNCATE`, `DROP` or `DETACH PARTITION`, `REPLACE PARTITION`, and `MOVE PARTITION TO TABLE` using `alter_sync`.

## Schema definitions and table engines

### ALTER on columns with key subcolumns

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`ALTER TABLE ... MODIFY COLUMN` can modify a column whose subcolumns are referenced by the primary or partition key if those key subcolumns keep on-disk-compatible types.

### Adding Enum values

(26.6; batch `26.3-26.6`; 2026-07-03)

Append labels and numeric codes to an existing Enum column with `ALTER TABLE uk_price_paid MODIFY COLUMN type ADD ENUM VALUES('royal' = 5)`.

### AggregatingMergeTree sorting key requirements

(batch `26.7`; 2026-07-22)

At creation time, `AggregatingMergeTree` now requires columns outside the sorting key to use `AggregateFunction` or `SimpleAggregateFunction`. Set `allow_dimensions_outside_sorting_key = 1` to allow other columns outside the key, where merges can retain an arbitrary value.

### Aliases in table expressions

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`CREATE TABLE` and `ALTER TABLE` reject `expr AS alias` in key expressions, table and column TTLs, skip indexes, and constraints. The skip-index check also follows referenced `ALIAS` columns. Remove the alias from the expression when defining or altering the table.

### Allowed engines in Replicated databases

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

With `database_replicated_allow_only_replicated_engine` enabled, `Replicated` databases accept `Distributed`, `Remote`, `RemoteSecure`, and nonpersistent `Set` and `Join` tables. The restriction rejects writable nonreplicated MergeTree tables and server `File` tables with explicit paths.

### Bucketed Map storage

(26.3; batch `26.3-26.6`; 2026-07-03)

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

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`TRUNCATE ALL TABLES FROM` and `TRUNCATE TABLES FROM ... LIKE ...` skip `Alias` tables. An explicit `TRUNCATE TABLE` on an alias truncates its target.

### CLONE source validation

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`CREATE TABLE ... CLONE AS SELECT ...` and `CREATE TABLE ... CLONE AS <table function>` now fail with `BAD_ARGUMENTS`. Use plain `CREATE TABLE ... AS` for these sources.

### Cancelling UNDROP TABLE

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

Use `KILL QUERY` to interrupt `UNDROP TABLE` while it waits for running queries to release the dropped table.

### Column modifier order

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`COMMENT`, `CODEC`, `STATISTICS`, `TTL`, `COLLATE`, `PRIMARY KEY`, and per-column `SETTINGS` can appear in any order in `CREATE TABLE`, once each. `ADD COLUMN` and `MODIFY COLUMN` also accept arbitrary modifier order, apply `STATISTICS`, and reject `COLLATE` and column-level `PRIMARY KEY`, while `ADD COLUMN` also applies per-column `SETTINGS`.

```sql
CREATE TABLE events (id UInt64 CODEC(ZSTD) COMMENT 'ID')
ENGINE = MergeTree ORDER BY id;
```

### Converting an alias column and setting its codec

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

One `ALTER TABLE ... MODIFY COLUMN` can turn an `ALIAS` into a physical `DEFAULT` or `MATERIALIZED` column and set its codec. For an existing alias `total`, use `ALTER TABLE events MODIFY COLUMN total UInt64 MATERIALIZED amount * 2 CODEC(ZSTD)`.

### Counting Set engine entries

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`SELECT count() FROM lookup_set` returns the number of entries stored in a `Set` engine table.

### Dynamic types in full-definition ATTACH

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

A full-definition `ATTACH TABLE` rejects `Dynamic` and `JSON` on engines such as `Log`, `TinyLog`, and `StripeLog`. Existing definitions can still load at startup or through the short form of `ATTACH TABLE`.

### Experimental UNIQUE KEY types

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`LowCardinality` columns are supported in experimental MergeTree `UNIQUE KEY` definitions.

### Keeper paths during replicated table conversion

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`ATTACH TABLE ... AS REPLICATED` and the `convert_to_replicated` flag file reject unsafe paths with `BAD_ARGUMENTS` when the database or table name expands to an unsafe component in `default_replica_path`.

### Keeper-backed auto-increment

(25.1; batch `25.1-25.12`; 2026-01-14)

`generateSerialID('counter_name')` advances a named counter stored in Keeper, so calls using the same name share a counter across queries and servers using that Keeper instance. Use the function as a `DEFAULT` for an ID column.

```sql
CREATE TABLE jobs (id UInt64 DEFAULT generateSerialID('jobs'), payload String)
ENGINE = MergeTree ORDER BY id;
INSERT INTO jobs (payload) VALUES ('first'), ('second');
```

### KeeperMap primary keys in rolling upgrades

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`KeeperMap` reads shared metadata when equivalent keys differ only by redundant outer parentheses. It writes single-expression keys without those parentheses so that 26.4 can read metadata created during supported rolling upgrades and rollbacks.

### Lazy-loaded tables in diagnostics

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

After a restart, tables in databases with `lazy_load_tables` appear in `system.parts`, `system.replicas`, and related diagnostic tables. Replica commands can target them before their first read.

### Merge schema inference

(25.1; batch `25.1-25.12`; 2026-01-14)

When inferring a schema, `merge()` and `ENGINE = Merge` give same-named columns a common type where possible and use `Variant` for incompatible types. For matching tables `players` and `players_new` with `team` types `String` and `Array(String)`, `SELECT toTypeName(team) FROM merge('^players(_new)?$')` returns `Variant(Array(String), String)`.

### MergeTree engine arguments from subcolumns

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`ReplacingMergeTree` accepts subcolumns for its version and deletion flag, and `CollapsingMergeTree` accepts a subcolumn for its sign. Tuple fields and typed JSON paths can supply these values.

```sql
CREATE TABLE events (
    id UInt64,
    meta Tuple(ver UInt64, deleted UInt8)
) ENGINE = ReplacingMergeTree(meta.ver, meta.deleted)
ORDER BY id;
```

### Metadata-only named Tuple additions

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

With `allow_metadata_only_named_tuple_alter = 1`, `ALTER TABLE ... MODIFY COLUMN` can append named `Tuple` subfields as a metadata change. For an existing `Tuple(x UInt64)` column, run `ALTER TABLE events MODIFY COLUMN details Tuple(x UInt64, y String)` with the setting enabled.

### Modifying CHECK constraints

(batch `26.7`; 2026-07-22)

Change an existing check expression with `ALTER TABLE events MODIFY CONSTRAINT IF EXISTS positive_id CHECK id > 0`.

### Names expanded in ReplicatedMergeTree paths

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

A name substituted into a Keeper path through `{database}` or `{table}` must form a single safe path component. New names containing `/`, control characters, or macro syntax, or consisting of `.` or `..`, are rejected. Existing tables can still be loaded and attached.

### Nested column name collisions

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With `flatten_nested = 0`, MergeTree `CREATE TABLE` and `ALTER TABLE` reject a non-flattened `Nested` column whose name collides with the prefix of a flattened `Nested` group.

### OPTIMIZE TABLE on engines without compaction

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`OPTIMIZE TABLE` now raises an error on `DeltaLake`, `Paimon`, `Hudi`, `HDFS`, and plain object-storage engines such as `S3` and object-storage-backed `URL`.

### Overlapping typed JSON paths

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

For a value `json` of type `JSON(a Tuple(b String), a.b Int64)`, `json.a.b` resolves to the declared `Int64` path. `MergeTree` rejects these overlapping declarations, so the precedence matters for `CAST` and other engines.

### Per-database table limits

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `max_tables` on an Atomic or Ordinary database to cap the total of tables, views, and dictionaries, for example `CREATE DATABASE app ENGINE = Atomic SETTINGS max_tables = 100`.

### Population in replicated databases

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

In 26.9.16.11-stable, `CREATE MATERIALIZED VIEW ... POPULATE` and `CREATE TABLE ... AS SELECT` in a `Replicated` database populate each replica's local table. The population step ignores the query's parallel replica settings and `parallel_distributed_insert_select`.

### Primary keys on table function proxies

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`CREATE TABLE ... AS <table function>` now rejects a `PRIMARY KEY` in the column list, which previously could leave metadata that failed to load on restart.

### Qualified renames in Replicated databases

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`RENAME` and `EXCHANGE` replay using each replica's local database name. When the current database differs from `db1`, qualify both operands, for example `RENAME TABLE db1.t TO db1.u` or `EXCHANGE TABLES db1.a AND db1.b`. Leaving the second operand unqualified is treated as a cross-database operation and rejected.

### Replicated database lag setting

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`max_replication_lag_to_enqueue` must be at least `1` for `Replicated` databases. An existing `0` in `<database_replicated>` or persisted database settings fails validation during upgrade and must be changed before replay.

### ReplicatedMergeTree log retention

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`max_replicated_logs_to_keep = 0` is rejected. Use a positive retention limit for tables that set it to zero.

### Reserved MergeTree column names

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

New MergeTree definitions and add or rename operations reject names of virtual columns such as `_part`, `_part_offset`, `_part_index`, and `_table`. Existing tables still load. Set `allow_reserved_column_names = 1` to allow the old names in new DDL.

### Resetting table engine settings

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`ALTER TABLE ... MODIFY SETTING name = DEFAULT` applies the engine's reset checks and updates the live setting. It rejects resets of immutable TimeSeries settings and unknown MergeTree settings, and a reset on a Memory table takes effect immediately.

### Shared storage for typed JSON paths

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Use `SHARED` to store typed `JSON` paths together in `MergeTree` parts while keeping each path independently readable. The MergeTree setting `object_typed_shared_data_serialization_version` selects the on-disk format.

```sql
CREATE TABLE events (
    payload JSON(SHARED a UInt32, SHARED b String)
) ENGINE = MergeTree ORDER BY tuple();
```

### Strict KeeperMap deletes

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

With `keeper_map_strict_mode = 1`, a `DELETE` from a `KeeperMap` table checks row versions and applies across all matching blocks atomically. A conflicting update can now cause the entire delete to fail.

### Table and database metadata filename limits

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

`CREATE TABLE` rejects names when the escaped database name leaves insufficient space for the table in a dropped-metadata filename. `RENAME TABLE` checks the destination database, and `RENAME DATABASE` checks even detached tables and runs the check with `check_table_dependencies = 0`.

### Table size limits and compaction

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**MergeTree table size limits.** Set `max_table_size_rows`, `max_table_size_bytes_compressed`, or `max_table_size_bytes_uncompressed` to cap table size. The server checks at the start of inserts and when parts are committed, including merges and mutations, with replicated fetches exempt.

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

**Compaction above the MergeTree row limit.** A table that already exceeds `max_table_size_rows` can compact parts to get back under the limit.

### Temporary table engines

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`CREATE TEMPORARY TABLE` now rejects engines such as `EmbeddedRocksDB`, `ReplicatedMergeTree`, and `KeeperMap`.

### Unequal tuple widths in Merge tables

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

When an unnamed tuple in an underlying table differs in width from the `Merge` table's tuple, reads supply defaults for missing trailing elements and drop extra elements. This also applies when `system.all_query_log` reads logs written with an older schema.

### Unresolved table function proxies

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

**Unresolved table function proxies.** `SYSTEM STOP`-family commands and `system.tables` size queries leave tables defined with `CREATE TABLE ... AS <table function>` unresolved. Until first access, these tables report `NULL` sizes and empty `data_paths`, and `DROP TABLE ... IF EMPTY` can remove them.

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

**Column sizes for unresolved table function proxies.** For a table created with `CREATE TABLE ... AS <table function>`, `system.columns` reports zero for `data_compressed_bytes`, `data_uncompressed_bytes`, and `marks_bytes` until the table is first accessed. Querying the size columns leaves the table unresolved.

### Virtual columns in column definitions

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

`CREATE TABLE` and `ALTER TABLE` reject `DEFAULT` and `MATERIALIZED` expressions that reference virtual columns such as `_table` or `_database`. Use `ALIAS` for a read-time expression over a virtual column. `EPHEMERAL` expressions can also reference virtual columns.

### runningConcurrency in table definitions

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`runningConcurrency` is now treated as nondeterministic and evaluated without short-circuiting. Before upgrading, replace it in sorting keys, partition keys, and text index transforms so existing tables can load.
