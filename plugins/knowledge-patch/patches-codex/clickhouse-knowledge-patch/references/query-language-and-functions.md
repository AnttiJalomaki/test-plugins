# Query language and functions

## Contents

- [Distributed planning and parallel replicas](#distributed-planning-and-parallel-replicas)
- [Joins and query optimization](#joins-and-query-optimization)
- [Aggregates, windows, and grouping](#aggregates-windows-and-grouping)
- [JSON, tuples, Variant, and Dynamic](#json-tuples-variant-and-dynamic)
- [Dates, times, casts, and numeric semantics](#dates-times-casts-and-numeric-semantics)
- [SQL syntax, functions, and execution](#sql-syntax-functions-and-execution)

## Distributed planning and parallel replicas

### Automatic distribution for remote table functions

(25.3; batch `25.1-25.12`; 2026-01-14)

With parallel replicas enabled on a cluster, plain remote table functions such as `s3()` can distribute file reads across the cluster. Run `SET parallel_replicas_for_cluster_engines = 0` to disable this automatic distribution.

### Automatic parallel replicas for distributed inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

A distributed `INSERT ... SELECT ... SETTINGS automatic_parallel_replicas_mode = ...` honors the setting in the SELECT clause. Participating replicas follow the initiator's parallel read plan even when their own automatic mode is enabled, preventing duplicate reads and inserts.

### Automatic parallel replicas settings

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`automatic_parallel_replicas_mode` and `automatic_parallel_replicas_min_bytes_per_replica` are now production-tier settings. The automatic planner builds its parallel plan without applying `parallel_replicas_min_number_of_rows_per_replica`, including for subqueries and views.

### Automatic parallel replicas with text indexes

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

Automatic parallel replicas can parallelize queries that read directly from a text index in 26.10.5.57 stable.

### Consistent parallel-replica settings

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

A query that reads with parallel replicas rejects a subquery that sets `parallel_replicas_plan_based` to a different value from the enclosing query.

### Current database in distributed merge calls

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`merge('', 'events_.*')` in a distributed subquery or join resolves the empty database to the initiating query's current database. This applies to `remote`, `Distributed`, `*Cluster` functions, and parallel replicas.

### Distributed view pushdown

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

A view defined by a plain `SELECT` from one `Distributed` table now pushes the outer query to the shards by default, including `FINAL` and `SAMPLE` on the view reference. Set `optimize_trivial_view_pushdown_to_distributed = 0` to recover the earlier behavior, including `extremes` reporting on single-shard clusters.

### Experimental EXPLAIN for distributed fragments

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

With `make_distributed_plan = 1`, use `EXPLAIN PLAN fragments = 1` to inspect fragments and exchanges, or add `json = 1` for one structured document with exchange IDs. `EXPLAIN PLAN tree = 1` draws fragment boxes with operators and exchanges. The fragment view reports the fallback reason when planning falls back to local execution.

### Experimental distributed exchange compression

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Streaming distributed plan exchanges default to `LZ4`. Configure them independently of `network_compression_method` with `distributed_plan_exchange_compression_method` and `distributed_plan_exchange_zstd_compression_level`.

### Experimental distributed optimizer

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use `SET make_distributed_plan = 1, enable_cascades_optimizer = 1` for cost-based selection of distributed join and aggregation strategies. Distributed plans can handle `IN (subquery)` without forcing `rewrite_in_to_join`, as well as `ROLLUP`, `CUBE`, and `GROUPING SETS`.

### Experimental distributed plan compatibility

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Settings in serialized query plans are transmitted as named string values, allowing workers to skip unknown plan settings. Upgrade both ends of a serialized plan exchange to 26.11 or later because the encoding is incompatible with 26.10 and older.

### Experimental distributed plans

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`make_distributed_plan = 1` now supports `INTERSECT` and `EXCEPT`, and falls back to local execution if no viable distributed plan exists. Worker task failures propagate the worker's error code.

### Experimental distributed reader sizing

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With `make_distributed_plan = 1`, the default `distributed_plan_default_reader_bucket_count = 0` sizes rule-based distributed reads from the number of rows and workers, using `distributed_plan_min_rows_per_reader`. Stateless workers cap `max_threads` at their CPU core count.

### Experimental parallel replicas for Merge tables

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `parallel_replicas_allow_merge_tables = 1` together with `parallel_replicas_plan_based = 1` to distribute scans of a Merge table's underlying MergeTree tables and the joins and aggregations above them.

### Experimental windows on distributed plans

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

With `make_distributed_plan = 1`, distributed queries can use window functions with `PARTITION BY`.

### Native type encoding for distributed queries

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

Distributed reads through `remote`, `Distributed`, parallel replicas, and `GLOBAL IN` send type names on the wire even when `output_format_native_encode_types_in_binary_format` or `input_format_native_decode_types_in_binary_format` is enabled. The same applies to `clickhouse-client --query_kind secondary_query`, and an updated shard can handle requests from an older initiator.

### Object-storage writes with parallel replicas

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Parallel replicas support writes to object storage as of 26.8.3.105-lts.

### Parallel replicas for persistent object-storage tables

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With parallel replicas enabled, persistent tables using `S3`, `AzureBlobStorage`, `HDFS`, `Iceberg*`, `DeltaLake*`, `Hudi`, or `Paimon*` can use `cluster_for_parallel_replicas`, with participation limited to replicas that have the table. Set `parallel_replicas_for_object_storage_tables = 0` to disable this for persistent tables.

### Parallel replicas for views with a security context

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Views declared with `SQL SECURITY DEFINER` or `SQL SECURITY NONE` skip query-tree parallel replicas. Plan-based parallel replicas are still available with `parallel_replicas_plan_based = 1`.

### Parallel replicas on discovered clusters

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`Distributed` tables can use parallel replicas on clusters supplied by a `Replicated` database or cluster discovery without a `remote_servers` entry in 26.10.8.34 stable.

### Refreshing statistics for automatic parallel replicas

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`automatic_parallel_replicas_statistics_drift_ratio` controls how far a read's selected row count can differ from the count used to collect statistics before the planner collects them again. The default is `1.5`, down from the fixed ratio of `2`.

### Retry interval for undecided parallel-replica plans

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

With `automatic_parallel_replicas_mode = 1` in 26.10.10.3, the next execution retries immediately after the first undecided plan build. If the choice remains undecided, it retries every `automatic_parallel_replicas_undecided_retry_after_executions + 1` executions, with a default interval of 10 executions.

## Joins and query optimization

### ASOF ties with hash joins

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

With `join_algorithm = 'hash'`, ties at the closest `ASOF JOIN` value are resolved by right-side arrival order. `>` and `>=` take the last matching row, and `<` and `<=` take the first.

### Alias resolution across joined tables

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

With `prefer_column_name_to_alias = 1`, an unqualified name that matches columns in multiple joined tables resolves to a same-named query alias when one exists.

### Array expansion in IEJoin conditions

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

A `JOIN ON` condition evaluated by `ie_join` rejects `arrayJoin` with `INVALID_JOIN_ON_EXPRESSION`.

### Disk spilling for IN subquery sets

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`max_bytes_ratio_before_external_set` defaults to `0.5`, enabling spills for `IN (subquery)` sets at half the memory available under the applicable server or user limits. Set it to `0` to disable the ratio-based trigger, and tune `max_bytes_for_external_set_bloom_filter` and `max_bytes_for_external_set_cache` to cap the Bloom filter and cache at values other than the 128 MiB defaults.

### Dynamic top-K filter for strings

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`use_top_k_dynamic_filtering_for_single_string_sort_column` defaults to enabled. It controls dynamic filtering for MergeTree `ORDER BY ... LIMIT` queries whose sole sort column is `String` or `Nullable(String)`.

### EXPLAIN ANALYZE join estimates

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`EXPLAIN ANALYZE` reports each join input's q-error alongside `rows estimated` and `rows`. On a filtered table read, this is the error of the filter's estimate.

### Exact string keys in hash joins

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

A hash join on one `String` key can treat different keys longer than 15 bytes as equal if their packed 127-bit hashes collide. Set `enable_packed_string_keys_in_hash_join = 0` to require exact keys, or adjust `min_rows_for_packed_string_keys_in_hash_join` (default 100000) to change the right-side row estimate threshold for packing.

### Experimental caching of current-time filters

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`use_query_condition_cache_for_time_conditions` is experimental and defaults to `0`. Set it to `1` to let the query condition cache handle conditions involving the current time.

### Experimental join reordering

(25.12; batch `25.1-25.12`; 2026-01-14)

**DPsize join reordering.** The experimental `query_plan_optimize_join_order_algorithm` setting selects algorithms for `INNER JOIN` reordering. Use `SET query_plan_optimize_join_order_limit = 10, query_plan_optimize_join_order_algorithm = 'dpsize,greedy'` to try DPsize with greedy fallback.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Experimental join conflict detector setting.** Replace `query_plan_optimize_join_order_use_conflict_detector_a` and `query_plan_optimize_join_order_use_conflict_detector_c` with `query_plan_optimize_join_order_conflict_detector`. It accepts `'a'`, `'c'`, or the default empty string.

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

**Experimental DPsub join reordering.** The experimental optimizer defaults to `query_plan_optimize_join_order_algorithm = 'dpsub,greedy'` with the CD-C conflict detector, which lets it reorder semi and anti joins. Queries with more than 12 joined tables use greedy reordering.

### FINAL on joined tables

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Set `analyzer_compatibility_apply_final_to_all_joined_tables = 1` to apply a leftmost table's `FINAL` modifier to the other joined tables. Setting `compatibility` to a version before 26.6 also restores this behavior.

### Floating-point predicates on key-value tables

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

On `EmbeddedRocksDB`, `KeeperMap`, and `Redis` tables with `Decimal`, `DateTime64`, or `Time64` primary keys, a floating-point predicate generally scans the table to preserve comparison semantics, including in mutations. Use a constant convertible to the key type without first parsing it as a float, such as `WHERE key = '19.99'` for a decimal key, to retain a key lookup.

### Grace hash join bucket settings

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

`grace_hash_join_initial_buckets` and `grace_hash_join_max_buckets` can be changed without enabling experimental features.

### Hash join spill thresholds

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`max_bytes_before_external_join` and `max_bytes_ratio_before_external_join` control spilling for every hash-based join, while `max_rows_in_join` and `max_bytes_in_join` are hard caps. `grace_hash` requires a nonzero spill threshold and is skipped during algorithm selection when no threshold is set (use `legacy_join_size_limits_trigger_spilling = 1` or `compatibility` through 26.8 to restore the previous behavior).

### Hash-join algorithm selection and layout

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Two-inequality joins.** Set `join_algorithm = 'ie_join'` to join on two cross-table inequalities, for example `a.lo < b.hi AND a.hi > b.lo`. It supports `ALL INNER/LEFT/RIGHT/FULL` and `SEMI/ANTI LEFT/RIGHT` joins.

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**IEJoin default.** `join_algorithm` now defaults to `direct,parallel_hash,hash,ie_join`, making IEJoin available as the final fallback without an explicit setting.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Hash join layout.** `parallel_hash` is an obsolete alias of `hash` and is no longer listed in the default `join_algorithm`. With `hash_join_layout = 'auto'`, the build is serial below `parallel_hash_join_threshold` and parallel at or above it or when the right-hand row estimate is unknown. The maximum threshold forces a serial build, and `hash_join_layout = 'serial'` or `'parallel'` overrides automatic selection. An `ON` clause with `OR` can use a parallel build, which can change row order or select a different row for `ANY` joins. `EXPLAIN` shows `HashJoin` for both layouts, `system.query_log.used_join_algorithms` reports `HASH`, and the `HashJoinBuiltWithSerialLayout` and `HashJoinBuiltWithParallelLayout` events distinguish them. Replace `ConcurrentHashJoinPoolThreads*` metrics with `HashJoinDestroyThreads*`.

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Robin Hood hash joins.** Large hash joins no longer switch to Robin Hood hashing by default. Set `enable_robin_hood_hash_for_joins = 1` to restore the 26.10 behavior.

### JOIN USING aliases in multi-join queries

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

With `analyzer_compatibility_join_using_top_level_identifier = 1`, a query-level alias can supply a `USING` identifier only for the outermost join. An inner join resolves its `USING` identifier from its left input.

### Join keys without a common supertype

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Joins now accept key types such as `UInt64` and `Int64` even when no common supertype exists. Only values in the types' shared range can match.

### Join runtime filters move to production

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Join runtime filter settings are now available to production-only settings profiles (`allow_feature_tier = 3`).

### LOCAL JOIN parsing

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`LOCAL` before `JOIN` is parsed as a locality qualifier. Write an alias named `local` explicitly, as in `SELECT * FROM t AS local JOIN u ON local.id = u.id`.

### Lazy materialization with LIMIT and joins

(25.12; batch `25.1-25.12`; 2026-01-14)

**Lazy materialization limit.** The default `query_plan_max_limit_for_lazy_materialization` rises from 10 to 10,000 rows. Set it to `0` to remove the threshold for eligible queries.

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

**Lazy materialization for joins.** `query_plan_lazy_materialization_for_join` defaults to `1`, allowing lazy materialization for queries with a join and `LIMIT N`.

### Mixed conditions with Join engine tables

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

When a `Join` engine table is on the right, the join rejects an extra condition comparing columns from both sides, such as `ON t.key = j.key AND t.a < j.a`.

### Primary-key range sharding above outer joins

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

`query_plan_join_shard_by_pk_ranges` now excludes joins stacked above a `RIGHT` or `FULL` hash join. The exclusion preserves matches against right-side rows that had no match in the lower join.

### Qualified output names for multiple joins

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Set `analyzer_compatibility_multiple_joins_qualify_column_names = 1` to preserve legacy result names for queries with at least two joins. Columns expanded from `*` get names like `t.id`, while unaliased column references use the spelling in the select list.

### Sort re-merge memory threshold

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

In 26.10.12.13, `ORDER BY ... LIMIT` with sorted input blocks smaller than `max_block_size` can re-merge repeatedly. While no disk spill is due, `max_bytes_before_remerge_sort` counts only blocks accumulated since the previous re-merge.

### String and FixedString join keys

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`JOIN` matches mixed `String` and `FixedString` key values that differ only by trailing zero bytes, including inside tuple keys. `isNotDistinctFrom` and `isDistinctFrom` use the same padding semantics for nullable keys.

### WITH FILL planning and validation

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The experimental Cascades distributed planner supports `ORDER BY ... WITH FILL`. Fill bounds must fit the sort column type, filling stops before a step that would overflow, and duplicate `INTERPOLATE` outputs raise `INVALID_WITH_FILL_EXPRESSION`.

## Aggregates, windows, and grouping

### Aggregate states as window keys

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Window `PARTITION BY` and `ORDER BY` now reject `AggregateFunction` states with `ILLEGAL_COLUMN`, including states nested inside other types. Finalize the aggregate state before using its value as a window key.

### Aggregates over Variant

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Aggregates such as `sum`, `avg`, `min`, `max`, and `quantile` can accept `Variant` arguments. Aggregates without native support operate on the nullable least common supertype of the alternatives.

### DISTINCT spill to disk

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Control external `DISTINCT` with `max_bytes_before_external_distinct` and `max_bytes_ratio_before_external_distinct`. By default it spills when query memory usage exceeds half the available memory under the applicable user or server limits, or when the next hash-table allocation would cross that threshold.

### Distinct aggregate states for JSON and Dynamic

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Distinct operations distinguish nested values such as `{"x":[{"a":1},{"b":2,"c":3}]}` and `{"x":[{"a":1,"b":2},{"c":3}]}`. Merging older and newer `uniq*` states for affected values can count the same value twice.

### Distinct count rewrite setting

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`count_distinct_optimization` is obsolete and ignored. `optimize_uniq_exact_radix_partitioning` controls radix partitioning when `count(DISTINCT x)` uses `uniqExact` without `GROUP BY`.

### Exact averages of date and time values

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

`avg` computes date and time averages in integer space, preserving precision for large tick counts such as nanosecond-scale `DateTime64` values.

### Formatting aggregates by group

(batch `26.7`; 2026-07-22)

`groupFormat` serializes the rows of each group in a chosen output format and returns the formatted data as a `String` per group.

### GROUP BY ALL key validation

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

By default, `GROUP BY ALL` rejects inferred `Variant` and `Dynamic` keys such as untyped JSON subpaths. To restore the pre-26.7 behavior for this clause, use `SET validate_group_by_all_key_types = 0` or set `compatibility` to a version before 26.7.

### Group limits with adaptive aggregation

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

With `group_by_overflow_mode = 'throw'`, `enable_adaptive_aggregator` works with `max_rows_to_group_by`. The limit checks the merged group count in parallel two-level aggregation, including queries that spill to disk or use bucket Top-K.

### MapMerge statistics as window functions

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

`contingencyMapMerge` and the related `-MapMerge` statistics functions can run as window functions.

### Non-finite values in statistical aggregates

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`varPop`, `varSamp`, `stddevPop`, and `stddevSamp` return `NaN` for input containing a NaN or infinity. `studentTTest`, `welchTTest`, `studentTTestOneSample`, and `meanZTest` return a NaN p-value when the statistic is NaN.

### Separators in STRING_AGG and groupConcat

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`STRING_AGG(DISTINCT x, ', ')` and `STRING_AGG(x, ', ') FILTER (WHERE ...)` accept a separator. A separator also works with the `If`, `OrNull`, `OrDefault`, and `State` combinators on `groupConcat`.

### Sharded aggregation removal

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`enable_sharding_aggregator` is now an obsolete no-op. Use `enable_adaptive_aggregator`, which is enabled by default and supports external aggregation.

### Tuple aggregate combinator

(batch `26.7`; 2026-07-22)

The `-Tuple` combinator aggregates tuple positions independently, preserving element names and allowing different result types per position. For example, `SELECT sumTuple((number, number + 1)) FROM numbers(3)` returns `(3, 6)`, and `corrTuple((a1, a2), (b1, b2))` pairs the arguments by position.

### Window frames over peer groups

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`GROUPS` window frames count groups of rows sharing the same `ORDER BY` key. For example, `any(price) OVER (PARTITION BY symbol ORDER BY ts GROUPS BETWEEN CURRENT ROW AND 1 FOLLOWING)` reads the current peer group and the next one.

## JSON, tuples, Variant, and Dynamic

### Casts from Variant and Dynamic

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Casts from `Variant` and `Dynamic` check the types present in the data. A `Geometry` column containing only `MultiPolygon` values can be cast to `MultiPolygon`.

### Date and time values on Dynamic paths

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Inserting into `JSON` or extracting into `Dynamic` gives a date or time value its own type when an existing type on the path cannot represent its range or precision.

### JSON bracket access

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Read nested JSON subcolumns with chained string subscripts, for example `SELECT payload['user']['id'] FROM events` for a JSON column `payload`.

### JSON extraction of out-of-range decimals

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

When a JSON number exceeds the target `Decimal` range, `JSONExtract` and `JSONExtractKeysAndValues` return the target default or `NULL` where applicable, including for `Variant` targets.

### JSON integers beyond 64 bits

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Native `JSON`, `JSONExtract`, and `isValidJSON` can parse integers wider than 64 bits, with types such as `Int128` and `UInt256`. For example, `SELECT isValidJSON('{"n":18446744073709551616}')` returns `1`.

### JSON timestamp extraction settings

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**JSONExtract timestamp strings.** `JSONExtract` honors `cast_string_to_date_time_mode` when converting JSON strings to `DateTime` or `DateTime64`, just as `CAST` does.

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

**JSONExtract timestamp compatibility.** With `compatibility` below `'26.8'`, `JSONExtract` restores parsing ISO 8601 `DateTime` strings using `date_time_input_format = 'best_effort'`. `json_extract_use_cast_string_to_date_time_mode` controls the choice of parsing setting.

### JSONExtract on native JSON

(26.3; batch `26.3-26.6`; 2026-07-03)

The `JSONExtract` family accepts native `JSON` arguments. For example, `SELECT JSONExtractString('{"release":{"version":"26.3"}}'::JSON, 'release', 'version')` returns `26.3`.

### JSONPath wildcard on a scalar

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`JSON_QUERY`, `JSON_VALUE`, and `JSON_EXISTS` apply `[*]` to a non-array value as a one-element array. For example, `SELECT JSON_QUERY('{"p":3}', '$.p[*]')` returns `[3]`.

### Lazy JSON type hints and skip indexes

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Experimental JSON type hints and skip indexes.** With `allow_experimental_json_lazy_type_hints = 1`, `ALTER TABLE ... MODIFY COLUMN` rejects a type hint change that alters the on-disk type of a JSON subcolumn used by an explicit skip index. Adding a hint for an unrelated JSON path remains a metadata-only change.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**JSON lazy type hints move to beta.** Use `enable_json_lazy_type_hints`, the beta alias of `allow_experimental_json_lazy_type_hints`.

### Leaf values from JSON strings

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`JSONExtractLeafValues` and `JSONExtractLeafPathsAndValues` extract leaves from a JSON `String` for uses such as a text index. They accept an optional regular expression to skip subtrees.

### Named tuple casts with disjoint names

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

If the source and destination tuples have no element names in common, the cast copies values by position. For example, `SELECT CAST(CAST((1, 2), 'Tuple(a UInt8, b UInt8)'), 'Tuple(x UInt8, y UInt8)')` preserves `(1, 2)`.

### Non-finite values in native JSON conversions

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`CAST` to `JSON` and `ALTER TABLE ... MODIFY COLUMN` of a `JSON` column convert `inf`, `-inf`, and `nan` as JSON strings. A dynamic path stores them as strings by default or as `Float64` with `input_format_json_try_infer_numbers_from_strings = 1`, and a typed path that cannot accept the value raises `INCORRECT_DATA`.

### Nullable arguments to JSON extraction

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

For JSON extraction functions with an `Array` or `LowCardinality` result, a null argument returns the type's default value. For example, `SELECT JSONExtractArrayRaw(CAST(NULL AS Nullable(String)))` returns `[]`.

### Nullable tuples by default

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`Nullable(Tuple(...))` is enabled by default, including inference of nullable structs in Parquet, Arrow, ORC, Avro, and JSON, and extracting a missing tuple from Variant, Dynamic, JSON, or a nullable tuple now returns a whole-tuple `NULL`. For existing keys, TTL expressions, or indexes that depend on extracted Dynamic or Variant tuples, set `allow_nullable_tuple_in_extracted_subcolumns = 0` or older `compatibility` in the default profile before the first startup and reattach any parts already detached (`enable_nullable_tuple_type = 0` restores the old type gate).

### Ordered JSON merge patches

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`mergedJSONPatch` aggregates JSON values as RFC 7396 merge patches, using a timestamp or another sort key to compute the latest state. Its aggregate states can be stored and merged in `AggregatingMergeTree`.

### Production-ready semi-structured types

(25.3; batch `25.1-25.12`; 2026-01-14)

The `JSON` type is production-ready, as are `Variant` and `Dynamic` for standalone columns.

### Properties of nullable JSON

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Access paths on `Nullable(JSON)` with expressions such as `col::Nullable(JSON).Id`. An outer `NULL` produces `NULL` for paths whose type supports it and the type default for paths such as `Array` or `Map`.

### Short-circuiting null fallback

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`coalesce` and `ifNull` evaluate fallback expressions only for rows where all preceding arguments are `NULL`.

### String conversions in grouping and indexes

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`toString` on `Time`, `Time64`, `DateTime64`, or floating-point `QBit` can map distinct values to the same string. `GROUP BY`, `uniq*`, and index analysis account for those collisions.

### Typed JSON paths with NULL values

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `type_json_skip_null_typed_paths = 1` to treat a typed JSON path with a `NULL` value as absent, as with dynamic paths.

### Variant results from simple CASE

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`CASE expr WHEN ... THEN ... END` honors `use_variant_as_common_type` when its result branches lack a common supertype. For example, `SELECT CASE 1 WHEN 1 THEN 42 ELSE 'other' END SETTINGS use_variant_as_common_type = 1` returns a `Variant`.

## Dates, times, casts, and numeric semantics

### Accurate date and time casts

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Accurate casts to `Date`, `Date32`, `DateTime`, and `Time` reject fractional floats, and accurate casts to `Time` accept in-range negatives. For out-of-range or non-finite `Date32` inputs, `accurateCast` throws, `accurateCastOrNull` returns `NULL`, and the default-returning forms use the `Date32` default.

### Comparisons without a common numeric type

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Arrays with different numeric element types can be compared lexicographically even when the types lack a common supertype, as in `SELECT [toInt64(-1)] < [toUInt64(1)]`. Null-safe comparisons also compare supported scalar numeric and decimal pairs by value.

### Date32 range and numeric conversions

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`Date32` now supports `0000-01-01` through `9999-12-31`. In `toDate32(N)`, integers from `120530` through `2932896` now represent day numbers for `2300-01-01` through `9999-12-31`, so producers sending Unix seconds in that range must convert to a timestamp before casting to `Date32`.

### DateTime and Time arithmetic

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`DateTime` supports addition and subtraction with `Time`, for example `SELECT toDateTime('2026-09-21 00:00:00', 'UTC') + toTime('01:30:00')`.

### DateTime64 parsing at precision zero

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`toDateTime64OrNull`, `toDateTime64OrZero`, and the `parseDateTime64BestEffort` family use `DateTime64(0)` as the date-time type at precision zero, allowing pre-1970 values. For example, use `SELECT parseDateTime64BestEffort('1969-12-31 23:59:59', 0, 'UTC')`.

### Decimal comparisons across scales

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Decimal comparisons are exact even when bringing both operands to a common scale would overflow. An out-of-range constant matches no column values in equality and membership tests, and an out-of-range cast raises `DECIMAL_OVERFLOW`.

### Expanded DateTime64 range

(batch `26.7`; 2026-07-22)

`DateTime64` can now evaluate dates from `0000-01-01` through `9999-12-31`, so computations that relied on saturation at the previous bounds may change. Precisions 8 and 9 have a narrower range because the ticks must fit in an `Int64`, with a maximum date of `2262-04-11` at precision 9.

### Fixed-offset time zones

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`Fixed/UTC±HH:MM:SS` names accept offsets in 15-minute increments up to 14 hours from UTC in either direction. For example, `Fixed/UTC+05:30:00` is valid.

### Floating-point conversions to wide integers and decimals

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Float conversions to 128- and 256-bit integers and decimals now handle magnitudes of at least 2^63 exactly and consistently across platforms, including when decimal scaling crosses that boundary. Existing key values can differ from new results. Reinsert affected partitions and parts whose sorting order changed, and use `ALTER TABLE ... REWRITE PARTS` for parts with other affected sorting keys or skip indexes.

### Local times in toUTCTimestamp

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

`toUTCTimestamp` (alias `to_utc_timestamp`) interprets local `DateTime` and `DateTime64` values using the same daylight-saving rules as `toDateTime(s, time_zone)`, including ambiguous and nonexistent local times. This behavior applies in 26.8.45.6 LTS and 26.10.12.13 stable.

### Lossy common numeric types

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Set `allow_lossy_numeric_supertype = 1` to let `if`, `multiIf`, `coalesce`, `ifNull`, `array`, and `map` choose `Float64` for mixed numeric arguments without a lossless common type. For example, `SELECT toTypeName([toInt64(1), toFloat64(2)]) SETTINGS allow_lossy_numeric_supertype = 1` returns `Array(Float64)`.

### LowCardinality membership results

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`IN (subquery)` applied to a `LowCardinality` column returns `LowCardinality(UInt8)`, matching the result type of `IN` with a literal list.

### NaN in least and greatest

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

The two-argument floating-point forms of `least` and `greatest` both return the numeric operand when the other operand is `NaN`, regardless of argument order or JIT compilation.

### Nanoseconds in grouped fractional output

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

With `date_time_64_output_format_cut_trailing_zeros_align_to_groups_of_thousands = 1`, printed `DateTime64` and `Time64` fractions can have 0, 3, 6, or 9 digits. A value ending in `.000000700` retains its nanosecond precision.

### Nullable LowCardinality casts

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

With `cast_keep_nullable = 1`, casting `Nullable(T)` to `LowCardinality(T)` yields `LowCardinality(Nullable(T))`.

### Numeric Boolean values inside containers

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Numeric `1` and `0` can be parsed as `Bool` inside arrays and tuples. JSON parsing respects `allow_special_bool_values`, including `allow_special_bool_values_inside_variant` when choosing between candidates such as `Bool` and `UInt32`.

### Numeric casts to date and time types

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Ordinary numeric conversions to `Time` saturate at the type bounds, as do out-of-range floats and `UInt64` values above `Int64`'s maximum when converted to `DateTime`. Non-finite floats raise an error on these paths.

### Out-of-range integers in quoted literals

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Comparisons, membership tests, and partition selection no longer wrap integers in quoted literals to fit a narrower type, including integer fields inside quoted arrays, tuples, and maps. For example, `SELECT toInt32(0) < '2147483648', [toUInt8(44)] = '[300]'` returns `1, 0`.

### Snowflake ID conversion names

(batch `26.7`; 2026-07-22)

Use `snowflakeIDToDateTime`, `snowflakeIDToDateTime64`, `dateTimeToSnowflakeID`, and `dateTime64ToSnowflakeID` in place of the removed `snowflakeToDateTime`, `snowflakeToDateTime64`, `dateTimeToSnowflake`, and `dateTime64ToSnowflake`, respectively. The `allow_deprecated_snowflake_conversion_functions` setting is obsolete.

### Time zone operators

(batch `26.7`; 2026-07-22)

`expr AT TIME ZONE zone` is equivalent to `toTimeZone(expr, zone)`, and `expr AT LOCAL` is equivalent to `toTimeZone(expr, timeZone())`.

### Time64 constant overflow

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

Converting a lower-scale `Decimal64` in a `Time64` literal or `IN` list raises `DECIMAL_OVERFLOW` if rescaling would exceed `Int64`.

### Wide integer bitmasks

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`bitmaskToArray` and `bitmaskToList` accept signed and unsigned 128- and 256-bit integers. For example, `SELECT bitmaskToArray(toUInt128('18446744073709551616'))` returns an array containing `2^64`.

### Wide integer conversions to date and time

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Conversions from 128- and 256-bit integers to `DateTime`, `DateTime64`, and `Time64` saturate at the destination type's bounds.

### toStartOfInterval return type

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`toStartOfInterval`, `time_bucket`, and `date_bin` preserve the input type and the scale of `DateTime64`. For example, `SELECT toStartOfInterval(toDate32('1900-01-01'), INTERVAL 1 DAY)` returns a `Date32`. Set `to_start_of_interval_preserves_argument_type = 0` for old expressions whose return type depends on the interval unit, including existing partition or sorting keys.

### toTime returns Time by default

(batch `26.7`; 2026-07-22)

`use_legacy_to_time` now defaults to `0`, so `toTime` returns a `Time` value. Use `toTimeWithFixedDate` or set `use_legacy_to_time = 1` for the fixed-date conversion.

## SQL syntax, functions, and execution

### Array permutations and combinations

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`arrayPermutations(a)`, `arrayPartialPermutations(a, k)`, and `arrayCombinations(a, k)` select by array position, so duplicate input values can yield duplicate results. The functions validate `k` and enforce `function_range_max_elements_in_block`.

### Array subscripts with multiple indexes

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

An integer array can serve as a subscript to gather values in index order. `SELECT [10, 20, 30][[3, 1]]` returns `[30, 10]`.

### CTE redefinition compatibility

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

With `analyzer_compatibility_allow_cte_redefinition = 1`, a repeated CTE name in a single `WITH` clause shadows its earlier definition, which the new definition can reference. The query body reads the last definition, and `MATERIALIZED` and `WITH RECURSIVE` CTEs require distinct names.

```sql
SET analyzer_compatibility_allow_cte_redefinition = 1;
WITH v AS (SELECT 1 AS n), v AS (SELECT n + 1 AS m FROM v)
SELECT m FROM v;
```

### Capture limits for extractGroups

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`extractGroups` rejects patterns with more than 127 capturing groups with `BAD_ARGUMENTS`. Kusto `extract(regexp, 0, text)` adds a capture internally, leaving room for 126 groups in the supplied pattern. Use `(?:...)` for groups whose values are unused.

### Compression ratio estimates

(25.3; batch `25.1-25.12`; 2026-01-14)

`estimateCompressionRatio('codec')(column)` estimates the ratio of uncompressed to compressed size. The codec string accepts levels and chains, for example `SELECT estimateCompressionRatio('Gorilla, ZSTD(3)')(toFloat64(number)) FROM numbers(1000)`.

### Conditional LIMIT boundaries

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Conditional LIMIT.** With `ORDER BY` defining the stream order, `LIMIT n AFTER cond` returns up to `n` rows starting at the first match and `LIMIT UNTIL cond` stops before the first match. Combine the boundaries with `LIMIT AFTER cond1 UNTIL cond2`, or use `LIMIT n AFTER cond ALL` to return the union of ranges beginning at every match.

```sql
SELECT number FROM numbers(10) ORDER BY number LIMIT 2 AFTER number IN (2, 6) ALL
```

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

**End condition in conditional LIMIT.** With `LIMIT AFTER kind = 'login' UNTIL kind = 'logout'`, the end predicate is checked starting at the first matching `login` row. A `logout` earlier in the sort order is skipped.

### Continuous queries

(26.6; batch `26.3-26.6`; 2026-07-03)

Experimental `STREAM` queries keep emitting newly inserted rows. A `CURSOR` can supply a starting block number and offset, and the query can return those positions alongside the data.

```sql
SET enable_streaming_queries = 1;
SELECT _block_number, _block_offset, id, msg
FROM events STREAM CURSOR {'all': {'block_number': 2, 'block_offset': 0}};
```

### Digit slicing

(batch `26.7`; 2026-07-22)

`digits(n, offset[, length])` slices a number's digits from a 1-based offset. `SELECT digits(12345, 2, 3)` returns `234`, and omitting the length takes the remaining digits.

### Disabling reads from executable sources

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

Set `allow_executable_tables = 0` to block reads through `executable(...)` and the `Executable` and `ExecutablePool` table engines. The setting defaults to `1`.

### Duplicate values in array set operations

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`arrayIntersect` and `arraySymmetricDifference` treat repeated copies of a value within one input as one occurrence for that input. For example, `SELECT arrayIntersect([1], [2], [1, 1])` now returns `[]`.

### EXPLAIN ANALYZE

(batch `26.7`; 2026-07-22)

`EXPLAIN ANALYZE SELECT count() FROM numbers(10)` executes the query and reports measured execution metrics in the query plan.

### EXPLAIN SYNTAX result shape

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`EXPLAIN SYNTAX` returns one `String` record containing the entire reformatted query with embedded newlines. Use `EXPLAIN SYNTAX single_record = 0 SELECT 1` for line-by-line output.

### EXPLAIN tree output

(26.3; batch `26.3-26.6`; 2026-07-03)

Use `pretty = 1` for an indented tree and `compact = 1` to collapse Expression steps. For example, run `EXPLAIN pretty = 1, compact = 1 SELECT number FROM numbers(3) ORDER BY number`.

### Enum defaults in array functions

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`arrayFirst` and `arrayLast` with no match, and `arrayMin` and `arrayMax` on an empty array, use the lowest member of the `Enum` type, including enums inside a tuple or typed JSON path. Rebuild persisted keys, indexes, projections, and `MATERIALIZED` or `DEFAULT` values computed with the previous behavior.

### Exit status for executable sources

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

With `check_exit_code = 1`, `Executable`, `ExecutablePool`, and `executable(...)` check the command's exit status only when the query reads the output to the end. A query that stops reading early, such as a `LIMIT` query, skips the check.

### Experimental KQL compatibility

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

The KQL dialect now rejects unsupported functions by name and implements a smaller subset. Check existing scripts for unsupported functions and changed results for integer division, negative-start `substring`, and `bin`.

### Experimental KQL date binning

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

KQL `bin` and `bin_at` accept `DateTime`, `Date`, and `Date32` as well as `DateTime64`. For example, use `T | summarize count() by bin(EventTime, 1d)` with a `DateTime` column.

### Experimental SHUFFLE sampling

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

With `allow_experimental_shuffle_query = 1`, use `SHUFFLE` in place of `ORDER BY` for a uniform random ordering. Add `LIMIT` to select a uniform sample, as in `SELECT number FROM numbers(100) SHUFFLE LIMIT 10`.

### Experimental Trino dialect

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Enable `allow_experimental_trino_dialect` and set `dialect = 'trino'` to accept Trino SQL, including `ARRAY[...]`, `TRY_CAST`, `UNNEST`, `ROW`, `VALUES`, and `OFFSET` before `LIMIT`.

### Experimental streaming modifiers

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

With `enable_streaming_queries = 1`, `SELECT * FROM events STREAM BOUNDED` reads the initial snapshot and finishes. Use `SELECT * FROM events STREAM UNORDERED` to skip commit-order sorting within each snapshot.

### Materialized CTEs

(26.3; batch `26.3-26.6`; 2026-07-03)

With `enable_materialized_cte = 1`, `AS MATERIALIZED` evaluates the CTE once and shares the temporary result across references.

```sql
SET enable_materialized_cte = 1;
WITH sample AS MATERIALIZED (SELECT rand() AS n)
SELECT a.n, b.n FROM sample AS a CROSS JOIN sample AS b;
```

### Natural sort keys

(26.3; batch `26.3-26.6`; 2026-07-03)

`ORDER BY naturalSortKey(introduced_in)` compares digit runs numerically, so version strings such as `21.4.0` sort before `21.11.0`.

### Normalized string similarity

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`editDistanceRatio` (alias `levenshteinRatio`) and `stringSimilarityRatio` return normalized scores between 0 and 1, with UTF-8 variants available. `stringSimilarityRatio` matches Python's `Levenshtein.ratio`.

### PostgreSQL-style regular expression operators

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Use `~` for `match`, `~*` for case-insensitive matching, and `!~` or `!~*` for negation. For example, `SELECT 'ABC' ~* '^abc$'` returns `1`.

### Query construction settings in EXECUTE AS

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`EXECUTE AS` applies `limit`, `offset`, `page`, `select`, `filter`, `order`, and `sort` from the statement's `SETTINGS` clause. For example, `EXECUTE AS app_reader SELECT * FROM db.events SETTINGS limit = 1` returns at most one row.

### Query parameters in settings

(batch `26.7`; 2026-07-22)

Typed query parameters now work in standalone `SET` and query-level `SETTINGS`, for example `SET max_threads = {threads:UInt64}` or `SELECT 1 SETTINGS max_threads = {threads:UInt64}`.

### QueryRunner table engine

(batch `26.7`; 2026-07-22)

Insert records representing SQL queries into a `QueryRunner` table to execute those queries, for cases such as asynchronous runs or batches of generated SQL.

### Result filters and EXISTS

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`additional_result_filter` stays out of non-correlated `EXISTS` subqueries, allowing a result filter to reference outer columns or contain its own `EXISTS`.

### Result limits on tableless queries

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`max_result_rows` and `max_result_bytes` apply to queries without `FROM`, to reads of `system.one`, and to reads of quota system tables.

### Row-dependent `IN` lists

(25.12; batch `25.1-25.12`; 2026-01-14)

The right-hand side of `IN` can be an array expression evaluated for each row. For example, `SELECT number FROM numbers(4) WHERE number IN (number % 2 = 0 ? [0, 2] : [3])` matches 0, 2, and 3.

### SQL HMAC

(25.12; batch `25.1-25.12`; 2026-01-14)

`HMAC(algorithm, message, key)` returns the raw digest. For a lowercase hexadecimal SHA-256 signature, use `SELECT lower(hex(HMAC('SHA256', 'message', 'shared key')))`.

### SQL pipe operators

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Chain `|>` stages to transform the result of the preceding query, for example `FROM numbers(5) |> WHERE number > 1 |> AGGREGATE count() AS n`. A query beginning with `FROM` uses `SELECT *` when the select list is omitted.

### Source names in `_table`

(25.8; batch `25.1-25.12`; 2026-01-14)

`_table` is available on regular tables and table functions, so it can label rows from each branch of a `UNION ALL`. For example, `SELECT _table FROM foo UNION ALL SELECT _table FROM icebergLocal('/path/to/iceberg')` labels rows `foo` and `icebergLocal`.

### Spark-compatible xxHash64

(batch `26.7`; 2026-07-22)

`xxHash64Spark` accepts `String` and `NULL` inputs, uses seed `42`, and returns a signed `Int64`.

### Stable identifiers in EXPLAIN AST graphs

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`EXPLAIN AST graph = 1` assigns sequential node IDs so repeated runs can produce identical graphs.

### Tree traversal in arrays

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`arrayTreePreorder(ids, parent_ids)` orders nodes depth-first and supplies subtree sizes, parent positions, and depths for subtree operations with `arraySlice` or `arrayCumSum`. Cycles, missing parents, and duplicate IDs are accepted.

### WITH TIES on negative LIMIT

(batch `26.7`; 2026-07-22)

Use `LIMIT -1 WITH TIES` to include all rows tied at the end of the sort order, as in `SELECT number % 2 AS k FROM numbers(4) ORDER BY k LIMIT -1 WITH TIES`.

### hasColumnInTable arguments

(batch `26.7`; 2026-07-22)

`hasColumnInTable(database, table, column)` is the supported form. Remove the `hostname`, `username`, and `password` arguments from existing calls.
