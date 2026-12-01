---
name: clickhouse-knowledge-patch
description: ClickHouse
version: "26.11.6.4"
license: MIT
metadata:
  author: Nevaberry
---


# ClickHouse knowledge patch

Load this skill when upgrading ClickHouse, adapting SQL or table definitions,
configuring access and integrations, or investigating changed query behavior.
Use the quick reference for common migration and implementation tasks; load the
topic reference for detailed conditions, examples, and version attributions.

| Reference | Topics |
| --- | --- |
| [Upgrades, security, and settings](references/upgrades-security-and-settings.md) | Credentials, grants, authentication, TLS, constraints, startup compatibility |
| [Tables, indexes, and views](references/tables-indexes-and-views.md) | Schema changes, inserts, mutations, TTL, projections, text indexes, refreshes |
| [Query language and functions](references/query-language-and-functions.md) | SQL syntax, joins, parallel replicas, aggregates, JSON, date and numeric semantics |
| [External data and formats](references/external-data-and-formats.md) | Iceberg, Delta Lake, Paimon, Hudi, catalogs, object storage, file formats |
| [Operations, integrations, and tooling](references/operations-integrations-and-tooling.md) | Clients, HTTP, Keeper, queues, Prometheus, workloads, backups, logs, disks, codecs |
| [Vectors, geometry, and classifiers](references/vectors-geometry-and-classifiers.md) | QBit, vector indexes, geometry, AI functions, dictionary classifiers |

## Breaking changes and upgrade preparation

### Credentials and named collections

User SQL accessing S3 needs explicit or operator-provisioned credentials or
`NOSIGN`; named collections default `use_environment_credentials` to `0`.
`allow_server_credentials_in_user_queries` is the new name for
`s3_allow_server_credentials_in_user_queries` and also controls use of the
server's Azure workload or managed identity. An explicit
`extra_credentials(role_arn = ...)` can assume that role with
`s3_allow_server_credentials_in_user_queries = 0`.

Overriding a stored named collection key requires `SHOW NAMED COLLECTIONS SECRETS`.
Before upgrading, remove stored tables' `SETTINGS` or alias overrides of
`NOT OVERRIDABLE` keys, or make those keys overridable, to prevent startup failure.
Adding new keys remains allowed. Persistent object-storage clients retain their
credential mode; see the security reference for session restrictions and reattachment.

Kafka rejects file-based `librdkafka` settings from SQL-created named collections
in 26.10.14.14 and 26.11.2.4. Before upgrading, move those collections into server
configuration or use inline PEM settings such as `kafka.ssl_ca_pem` for TLS material.

### Configuration and removed features

Unknown top-level server configuration elements fail startup and
`SYSTEM RELOAD CONFIG` with `UNKNOWN_ELEMENT_IN_CONFIG`. To keep accepting them,
use `<skip_check_for_incorrect_settings>1</skip_check_for_incorrect_settings>` or
`--skip_check_for_incorrect_settings=1`.

Migrate ignored `resources` and `workload_classifiers` configuration sections to
`CREATE RESOURCE` and `CREATE WORKLOAD`. The `read_resource` and `write_resource`
disk options are removed; attach resources in SQL, for example
`CREATE RESOURCE io (READ DISK fast, WRITE DISK fast)`.

The analyzer remains active at every `compatibility` value; assigning `0` to
`enable_analyzer` or `allow_experimental_analyzer` is rejected. Drop experimental
`WINDOW VIEW` definitions before upgrading; `WATCH` and `windowID` are removed.
Move library-source dictionaries to a supported source before upgrading.

Before the CatBoost removal, rewrite persisted `catboostEvaluate` expressions,
replace `system.models` references, and drain queued
`SYSTEM RELOAD MODEL(S) ON CLUSTER` commands. Revoke `SYSTEM RELOAD MODEL` from
users and roles, including Keeper-backed access storage, remove it from
`users.xml`, and regenerate affected `BACKUP ... ACCESS` backups.

### Insert deduplication and rolling upgrades

To migrate a legacy `insert_deduplication_version`, first run an intermediate
release with `compatible_double_hashes` for at least
`replicated_deduplication_window_seconds` on replicated tables (one hour by
default), and at least `non_replicated_deduplication_window` inserts on
non-replicated tables with a positive window. Before upgrading to 26.7, remove
the setting or use `new_unified_hash`; `old_separate_hashes` and
`compatible_double_hashes` prevent startup there.

During a rolling upgrade from before 26.8, keep `patch_parts_version = 'v1'` or
pin `compatibility` to the earlier version until all replicas are upgraded.
Choose a `text_index_version` the oldest reader supports. New text indexes
default to `text_index_posting_list_codec = 'pfor'`; servers older than 26.10
cannot read those parts, so use an older `compatibility` pin while upgrading.

`enable_hard_links` defaults to enabled for `plain_rewritable` disks. Set it to
`0` before upgrading if servers older than 26.10 must keep reading the disk;
they cannot read it after the first hard link is created. Packed MergeTree
parts must stay disabled while older servers need to read newly written parts.

### Persisted expressions and changed types

Unquoted JSON numbers for `DateTime` and `DateTime64` are Unix seconds and can
have a fractional part. Producers sending scaled `DateTime64` ticks must send
seconds or a supported timestamp string instead.

`Nullable(Tuple(...))` is enabled by default. Missing tuples extracted from
Variant, Dynamic, JSON, or nullable tuples return a whole-tuple `NULL`. For
existing keys, TTL expressions, or indexes depending on extracted Dynamic or
Variant tuples, set `allow_nullable_tuple_in_extracted_subcolumns = 0` or older
`compatibility` in the default profile before first startup, and reattach any
parts already detached.

`toStartOfInterval`, `time_bucket`, and `date_bin` preserve the input type and
`DateTime64` scale. Use `to_start_of_interval_preserves_argument_type = 0` for
old expressions whose return type depends on the interval unit, including
partition or sorting keys. `arrayFirst` and `arrayLast` with no match, and
`arrayMin` and `arrayMax` on an empty array, use the lowest Enum member. Rebuild
persisted keys, indexes, projections, and `MATERIALIZED` or `DEFAULT` values
computed with the previous behavior.

### Access and storage checks

Duplicate usernames across user directories reject logins in 26.8.51.4,
26.9.42.15, 26.10.18.3, and 26.11.6.4. Handler administrators relying on old
`CREATE`, `ALTER`, or `DROP` groups need explicit handler privileges after the
move to `HANDLER ADMIN`. Workload and resource administration also requires
explicit grants when roles previously relied on those groups.

Each storage policy must use distinct data directories; an invalid policy can
prevent startup even when no table uses it. A writable `table_disk = true` disk
belongs to one table; before upgrading, recreate all but one existing writer
over a read-only disk. The operations reference details cache sizing, codec
migrations, filesystem isolation, and disk compatibility.

## Query planning and SQL

`parallel_hash` is an obsolete alias of `hash`. With `hash_join_layout = 'auto'`,
the build is serial below `parallel_hash_join_threshold` and parallel at or
above it or when the right-hand row estimate is unknown. Use `'serial'` or
`'parallel'` to override selection. `max_bytes_before_external_join` and
`max_bytes_ratio_before_external_join` control hash-join spilling;
`max_rows_in_join` and `max_bytes_in_join` are hard caps. `grace_hash` requires
a nonzero spill threshold.

`EXPLAIN ANALYZE` executes the query and reports measured execution metrics.
`EXPLAIN WHATIF` evaluates session-local hypothetical indexes and projections.
For hypothetical skip indexes, candidate construction reads table data into
memory, and those reads count against session limits and quotas.

With `enable_materialized_cte = 1`, `AS MATERIALIZED` evaluates a CTE once and
shares its temporary result across references:

```sql
SET enable_materialized_cte = 1;
WITH sample AS MATERIALIZED (SELECT rand() AS n)
SELECT a.n, b.n FROM sample AS a CROSS JOIN sample AS b;
```

Chain `|>` stages, for example
`FROM numbers(5) |> WHERE number > 1 |> AGGREGATE count() AS n`.
With `ORDER BY` defining stream order, `LIMIT n AFTER cond` starts at the first
match and `LIMIT UNTIL cond` stops before the first match.
`INSERT ... RETURNING (SELECT ...)` streams a result over the inserted rows,
including generated values; omitting `FROM` or naming the destination table
inside that `SELECT` reads this insert's rows.

## Tables, indexes, and refreshes

Asynchronous inserts buffer data until a timeout, size threshold, or queued-insert
threshold is reached. `max_insert_threads` defaults to `auto`; set it to `1` or
use `compatibility` below `26.8` for the earlier default.

Enable beta text indexes with `enable_full_text_index = 1` and specify the
tokenizer explicitly. `hasAllTokens` can use the index. `keyValuePairs` on a
`Map(String, String)` supports predicates such as `attrs['service'] = 'api'`.

A filtered projection stores rows satisfying its `WHERE`; the optimizer can
choose it when the query's `WHERE` implies that predicate. Its `ORDER BY` can
use columns outside the projection's `SELECT` list.

Use `REFRESH DEPENDS ON` without a timer on downstream refreshable materialized
views to cascade upstream refreshes. `REFRESH EVERY 1 MINUTE APPEND INCREMENTAL`
appends source rows committed since the last refresh. Iceberg targets commit
the cursor atomically with the snapshot, providing exactly-once refresh.

## External data and formats

Iceberg writes are experimental with `allow_experimental_insert_into_iceberg = 1`.
REST and Glue catalogs support writes and `DROP TABLE`. Dropping `IcebergLocal`
leaves its underlying files in place; `DROP TABLE` in `DataLakeCatalog` honors
query-level `iceberg_delete_data_on_drop`.

Delta Lake reads always use Delta Kernel; `allow_delta_kernel_rs` and
`allow_experimental_delta_kernel_rs` are obsolete. GCS reads relying on
`http_client = 'gcp_oauth'` and Azure blob names with leading `/` are unsupported.
Delta writes throw on out-of-range schema casts; `delta_lake_accurate_write_cast = 0`
or `compatibility` below 26.9 restores truncation.

Use `partition_strategy = 'hive'` with `PARTITION BY` for Hive-partitioned S3
writes. Persistent `S3`, `AzureBlobStorage`, `HDFS`, and data lake tables take
format settings from the server and their table definitions; put overrides in
table DDL to retain them across sessions and restarts.
`Arrow` and `ArrowStream` always use native readers and writers; ORC input always
uses the native decoder. The external-data reference covers schema and append rules.

## Operations, vectors, and AI

Without `--path`, `clickhouse-local` retains data between runs. Use `--tmp` for
a fresh directory removed on exit, or separate `--path` directories for concurrent
persistent instances. `workload_admission_timeout_ms` bounds admission waits;
its default `0` is unbounded, and `max_execution_time` excludes that wait.

Set `log_query_plans = 1` to record the executed plan and per-step runtime
statistics in `system.query_log.query_plan`. `system.connections` includes idle
sessions. TimeSeries, PromQL, and `timeSeries*` aggregates are private preview;
use `enable_time_series_table` and `enable_time_series_aggregate_functions` in profiles.

QBit supports prefix search, approximate inner products, and quantized distances.
`vector_similarity` limits `hnsw_max_connections_per_layer` to 512 and
`hnsw_candidate_list_size_for_construction` to 3200; drop and recreate indexes
exceeding those limits before upgrading so existing tables load.

AI functions and `ai_function_*` settings are beta;
`allow_experimental_ai_functions` is obsolete. Set `allow_ai_functions = 0` to
disable them. Calls require the function privilege and `NAMED COLLECTION` access
to the credentials. Input-token, output-token, and API-call caps default to `0`
for unlimited usage. Token caps are best-effort; the API-call cap is exact, with
each distributed server or fragment enforcing its own limits. AI functions are
prohibited in MergeTree keys, TTL, skip indexes, projections, background-computed
`DEFAULT` and `MATERIALIZED` expressions, and mutations; populate columns with
lightweight `UPDATE` or `INSERT ... SELECT`.
