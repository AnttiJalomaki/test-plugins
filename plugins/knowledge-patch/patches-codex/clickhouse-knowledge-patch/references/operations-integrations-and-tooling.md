# Operations, integrations, and tooling

## Contents

- [Backups and restores](#backups-and-restores)
- [Keeper coordination](#keeper-coordination)
- [Message queues and background ingestion](#message-queues-and-background-ingestion)
- [Prometheus, PromQL, and TimeSeries](#prometheus-promql-and-timeseries)
- [Workloads and resource scheduling](#workloads-and-resource-scheduling)
- [Clients, local sessions, and installation](#clients-local-sessions-and-installation)
- [HTTP, protocol listeners, and handlers](#http-protocol-listeners-and-handlers)
- [Logs, metrics, and diagnostics](#logs-metrics-and-diagnostics)
- [Disks, caches, compression, and lifecycle](#disks-caches-compression-and-lifecycle)
- [Distributed execution and background tasks](#distributed-execution-and-background-tasks)
- [Dictionaries and user-defined functions](#dictionaries-and-user-defined-functions)

## Backups and restores

### Backup archives on object storage

(batch `26.7`; 2026-07-22)

Use a tar format such as `tar.gz` for object-storage backups. `BACKUP` and `RESTORE` reject `zip` and `zipx` for direct `S3(...)` and `AzureBlobStorage(...)` destinations and for `Disk(...)` destinations backed by either.

### Backup locks after early failure

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

A `BACKUP` that fails before it starts writing data releases its destination lock even with `backups.remove_backup_files_after_failure = false`, so a retry can reuse the same destination.

### Backups of Log tables with empty column files

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

New `Log` and `TinyLog` backups retain zero-byte column files, such as those for arrays that are empty in every row. A `TinyLog` table whose data files are all zero bytes restores empty.

### Cluster backups during graceful shutdown

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

With `shutdown_wait_backups_and_restores` enabled by default, graceful shutdown also lets a host process its part of an in-progress `BACKUP ... ON CLUSTER` or `RESTORE ... ON CLUSTER` that reaches it during shutdown.

### Durability of restored and detached parts

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

`RESTORE` fsyncs restored parts if the destination uses `fsync_after_insert`. `ALTER TABLE ... DETACH PARTITION` and `DETACH PART` fsync the detached copy and its directory chain when `fsync_part_directory` is enabled.

### EmbeddedRocksDB backup contents

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`BACKUP` now includes the key-value data in `EmbeddedRocksDB` tables. Backups made before this fix contain only the table definition, so take a fresh backup to preserve its rows.

### Metadata-only backups for read-only storage

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Enable the storage policy option `backup_metadata_only` for read-only storage that supplies its own table data. `BACKUP` stores the table definitions, and `RESTORE` recreates them with the saved UUIDs and lets the storage supply the data.

### Named collection backups

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Named collections can now be included in backups and restored from them.

### Object creation modes in cluster restores

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`RESTORE ... ON CLUSTER` accepts `'create'` and `'must-exist'` for `create_table`, `create_database`, `create_access`, `create_function`, `create_named_collection`, and `create_workloads_and_resources`. All six settings accept `true` as `1`, and the first two also accept `false` as `0`.

### Restoring incremental S3 backups that use an IAM role

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Incremental backup metadata retains the `role_arn` needed to reopen each base backup. For older chains with a direct S3 locator that omitted the role, restore with `SETTINGS use_same_s3_credentials_for_base_backup = 1`.

### Retry settings for S3 restores

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

When `RESTORE` from S3 uploads data to the destination disk without server-side copy, the upload honors `backup_restore_s3_retry_*`.

### S3 backup credential refresh

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`BACKUP` and `RESTORE` refresh S3 credentials and retry requests that return `ExpiredToken`. `backup_s3_expired_token_retry_timeout_ms` defaults to `120000`.

### Selective restores

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`restore_table_data`, `restore_access_entities`, and `restore_functions` override `structure_only` for individual categories. For example, `SETTINGS structure_only = 1, restore_access_entities = 1` restores definitions and access entities while leaving table data out.

### Workload and resource backups

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Back up `system.workloads` and `system.resources` to preserve SQL-created workloads and resources. Restoring those system tables recreates the definitions and supports `ON CLUSTER`.

## Keeper coordination

### Keeper Raft listeners at startup

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Keeper fails startup when it cannot bind an explicitly configured Raft listener.

### Keeper child watches with data or stats

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

A watch from `FilteredListWithStatsAndData` or `ListWithOptions` with `with_stat` or `with_data` now fires on a data change to a matching direct child or an ACL change to any direct child. Both produce a children-changed event on the listed parent path.

### Keeper container nodes

(batch `26.7`; 2026-07-22)

After upgrading the full Keeper ensemble, turn on the opt-in `create_container` feature flag to let ZooKeeper clients create container nodes with `CreateContainer`. Keeper automatically deletes childless containers.

### Keeper latest-log cache limits

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`latest_logs_cache_entry_count_threshold` caps the number of cached entries independently of `latest_logs_cache_size_threshold`. The size threshold and the reported sizes in `KeeperLatestLogsCacheSize` and `lgif` now include per-entry allocation overhead.

### Keeper log entry version

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Set `write_log_entry_version = 1` in Keeper coordination settings to use the new log encoding. Enable it only after every Keeper server supports this setting.

### Keeper on-disk storage

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Enable `use_new_storage = true` in Keeper's coordination settings and set `storage_memory_only = false` for on-disk storage. Set `data_storage_path` or `data_storage_disk` to choose the location, using an `s3_plain` disk for S3.

### Keeper session behavior under backpressure

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

When the outgoing request queue is full, an enqueue can wait up to three times `session_timeout_ms`, keeping the session open past `operation_timeout_ms`.

### Keeper session resumption

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

Keeper returns `SessionExpired` when a ZooKeeper client requests resumption of a prior session. Clients can handle that response by opening a new session and recreating their ephemeral nodes and watches.

### Keeper snapshot compression

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Set `snapshot_zstd_compression_level` in Keeper's `coordination_settings` to control the ZSTD level for snapshots. It defaults to `3`.

### Keeper snapshot streaming

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Enable the Keeper setting `snapshot_transfer_remote_disk_streaming` to stream snapshots from remote disks to followers without buffering the entire snapshot file in memory.

## Message queues and background ingestion

### Background activity controls

(batch `26.7`; 2026-07-22)

`SYSTEM STOP`, `START`, `PAUSE`, `CANCEL`, and `REFRESH` provide a common interface for Kafka, RabbitMQ, NATS, S3Queue, AzureQueue, and refreshable materialized views. Append `ALL BACKGROUND` for server-wide scope, as in `SYSTEM STOP ALL BACKGROUND`.

### Bucket migration on ordered object queues

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`ALTER TABLE ... MODIFY SETTING buckets` with `s3queue_migrate_old_metadata_to_buckets = 1` raises `SUPPORT_IS_DISABLED` on Ordered `S3Queue` and `AzureQueue` tables created without `buckets`. Those tables already distribute files over `processing_threads_num` buckets.

### Dead-letter queue host names

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

26.10.13.11 adds the `hostname` column to `system.dead_letter_queue`, which lets queries group failed messages by server.

### Exclusive S3Queue mode

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

S3Queue accepts `SETTINGS mode = 'exclusive'` for high-throughput and self-hosted deployments.

### Experimental Kafka partition affinity

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use `kafka_partition_shard_num` and `kafka_shard_count` on Kafka2 tables to assign disjoint sets of Kafka partitions to ClickHouse shards.

### FileLog and incomplete lines

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`FileLog` reads complete lines from an actively written file and waits for a terminating newline before reading the final line from its start.

### Keeper-backed Kafka lock polling

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The reloadable server setting `stream_kafka_locks_refresh_polls` controls how often Kafka tables with offsets in Keeper recheck their partition ownership. The interval was previously fixed at 15 polls.

### Malformed messages on Keeper-backed Kafka tables

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

For Kafka tables with `kafka_keeper_path`, the default error mode now blocks consumption on an unparseable message. Use `kafka_handle_error_mode = 'stream'`, `kafka_handle_error_mode = 'dead_letter_queue'`, or `kafka_skip_broken_messages` to continue past it.

### Materialized columns on message queue inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`INSERT` into a `NATS` or `RabbitMQ` table can use a schema with `MATERIALIZED` columns. The engines omit those columns from the outgoing messages.

### Message queue batch and consumer limits

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

For row-based `Kafka`, `NATS`, and `RabbitMQ` inserts, a zero value for the engine's `*_max_rows_per_message` setting raises `BAD_ARGUMENTS`, as does `output_format_avro_rows_in_file = 0` for Avro inserts. `CREATE TABLE` also requires `nats_num_consumers` and `rabbitmq_num_consumers` to be in the range 1–2147483647 and caps `nats_reconnect_wait` at 2147483647.

### NATS JetStream acknowledgements

(batch `26.7`; 2026-07-22)

JetStream ingestion now acknowledges messages after a successful insert, giving at-least-once delivery. Enable `nats_commit_on_select` to acknowledge messages read by a direct `SELECT`, or `nats_wait_for_flush_interval` to keep a consumption cycle open for the full flush interval.

### Pausing message queue ingestion

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`disable_insertion_and_mutation` now blocks background consumption from Kafka, RabbitMQ, and NATS while allowing direct writes to external storage. Gated Kafka2, RabbitMQ, and NATS tables also skip consumer initialization for direct `SELECT`, and changes to `message_queue_disable_insertion` require a server restart.

### RabbitMQ producer connection reuse

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Set the RabbitMQ table's `rabbitmq_max_idle_producer_connections` above zero to keep idle producer connections and channels for reuse across inserts. The default is 0.

### Runtime reloads for background pool increases

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

`SYSTEM RELOAD CONFIG` applies increases to `background_message_broker_schedule_pool_size` and other `background_*_schedule_pool_size` settings to running pools, including those used by `Kafka`, `RabbitMQ`, `NATS`, and `FileLog` consumers.

### Shared Keeper paths for object queues

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

`S3Queue` and `AzureQueue` tables sharing a `keeper_path` must use the same source. Deleting, moving, or tagging processed objects requires the corresponding source `WRITE` grant.

## Prometheus, PromQL, and TimeSeries

### Experimental PromQL expressions

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

PromQL now supports `clamp`, `clamp_min`, `clamp_max`, `round`, `changes`, `resets`, and `deriv`. Calendar functions such as `hour()` and `day_of_week()` accept no arguments and then use `vector(time())`.

### Experimental PromQL functions

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Supported functions now include `absent`, `count_values`, `sum_over_time`, `avg_over_time`, `count_over_time`, `min_over_time`, `max_over_time`, `present_over_time`, `absent_over_time`, `quantile_over_time`, and `predict_linear`. Support for `absent` and `count_values` includes range queries, and `count_values` supports `by` and `without`.

### Experimental PromQL start and end modifiers

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

PromQL selectors can use `@ start()` and `@ end()` to evaluate at the start or end of the range query, as in `http_requests_total @ end()`.

### Experimental Prometheus lookback override

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Pass `lookback_delta` as a Prometheus HTTP API query parameter to override the lookback window for an instant or range query.

### Experimental TimeSeries external targets

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`TimeSeries` no longer supports external target tables. Remove external target clauses and the associated `id_type` and `id_generator` settings from new definitions.

### Experimental TimeSeries schema

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

New TimeSeries tables default to `Tuple(UInt64, LowCardinality(UUID))` IDs (request the previous type with `TAGS INNER COLUMNS (id Tuple(UInt64, UUID))`) and record the schema version in the `version` engine setting, which PromQL checks. Update DDL to use `METRIC FAMILIES` and SQL references to use the outer `samples` column.

### Experimental TimeSeries series listing

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

The Prometheus HTTP API for `TimeSeries` supports `/api/v1/series` with `match[]` selectors plus optional `start`, `end`, and `limit`. Repeated `match[]` selectors return their union.

### Initial PromQL support

(25.8; batch `25.1-25.12`; 2026-01-14)

Point the client at a time-series table with `SET promql_table_name = 'metrics', dialect = 'promql'` and run expressions such as `rate(ClickHouseProfileEvents_ReadCompressedBytes[1m])[5m:1m]`. The initial function support covers `rate`, `delta`, and `increase`, and SQL queries can use the `prometheusQuery` table function.

### PromQL evaluation time default

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`promql_evaluation_time` defaults to `auto` at every `compatibility` value.

### PromQL identifiers and grouping syntax

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

**Experimental PromQL identifier syntax.** PromQL selectors accept quoted metric and label names, and aggregation grouping lists accept a trailing comma. For example, `sum by (job,) ({"http.requests", "service.name"="api"})` uses both forms.

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

**Quoted PromQL grouping labels.** PromQL accepts quoted label names in grouping modifiers, for example `sum by ("service.name") (http_requests_total)`.

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

**PromQL metric names and grouping modifiers (private preview).** Quote metric names such as `bool`, `group_left`, `group_right`, `on`, `ignoring`, and `atan2` in selectors. With `group_left` or `group_right` immediately before a parenthesized expression, supply an explicit label list, using `()` for an empty list.

```promql
{"bool"} + on (job) group_left() (b + c)
```

### Prometheus API errors and logging

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Pre-execution failures such as bad settings or authentication failures now return Prometheus JSON errors with an `errorType` matching the HTTP status. HTTP query endpoints use the PromQL expression for `system.query_log.log_comment` by default, and per-request messages and generated SQL are logged at `debug`.

### Prometheus HTTP API endpoints

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`/api/v1/labels` and `/api/v1/label/<name>/values` return sorted unique label names or values and accept optional `match[]`, `start`, `end`, and `limit` parameters. The API also supports `/api/v1/metadata` for TimeSeries metadata and `/api/v1/format_query` to canonicalize a PromQL expression.

### Prometheus HTTP range query limit

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`/api/v1/query_range` rejects requests when `(end - start) / step` exceeds `promql_max_points_per_series`, which defaults to 11000. Set it to `0` to lift this HTTP-only limit.

### Prometheus federation

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

The Prometheus HTTP API supports `/federate` to let a Prometheus server scrape the latest samples for selected series from a `TimeSeries` table.

### Prometheus remote-write acknowledgements and timeouts

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Prometheus remote-write batching.** Prometheus remote writes honor `async_insert`, which is enabled by default. A request is acknowledged after its data reaches all inner tables of the target `TimeSeries` table, and `async_insert=0` on the handler URL selects synchronous inserts.

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

**Prometheus remote-write flush timeouts.** An asynchronous insert flush timeout on the Prometheus remote-write endpoint returns a retryable HTTP `503 Service Unavailable`.

### Prometheus tracing

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The metrics, remote-write, remote-read, and query HTTP handlers accept OpenTelemetry `traceparent` and `tracestate` headers. Their server spans appear in `system.opentelemetry_span_log`.

### TimeSeries and PromQL move to private preview

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

The TimeSeries engine, PromQL dialect, and `timeSeries*` aggregates now use the private preview tier. Use `enable_time_series_table` and `enable_time_series_aggregate_functions` in settings profiles. The former names `allow_experimental_time_series_table` and `allow_experimental_time_series_aggregate_functions` remain aliases.

### TimeSeries recent samples and partitioning

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Experimental TimeSeries recent samples.** Set `recent_samples_ttl_seconds` above zero to maintain a separate TTL-limited copy of samples, partitioned by `recent_samples_partition_by` with a daily default. PromQL queries within that TTL use the copy automatically unless `time_series_prefer_recent_samples_table` is disabled.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**TimeSeries recent sample partitions (private preview).** The default partition key of the inner recent-samples table is anchored to UTC, so it no longer follows the server time zone.

### TimeSeries target definitions (private preview)

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Use literal target table names in `SAMPLES`, `TAGS`, and `METRIC FAMILIES` clauses. Identifier query parameters such as `{t:Identifier}` now produce a syntax error.

## Workloads and resource scheduling

### CPU slot parking

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

The preemptive CPU scheduler enables `cpu_slot_parking` by default, releasing slots during I/O waits or idle periods and reacquiring them on wake. With parking active, a workload can briefly exceed its CPU concurrency limit between scheduler checks, and setting `cpu_slot_parking = 0` disables parking.

### Disk scheduling resources

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

The `read_resource` and `write_resource` disk configuration options are removed. Attach the scheduler resource in SQL, for example `CREATE RESOURCE io (READ DISK fast, WRITE DISK fast)`.

### MergeTree memory scaling

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Buffers for wide inserts and the memory budget for background merges scale with `max_server_memory_usage`. The MergeTree settings `max_memory_ratio_to_activate_adaptive_write_buffer` and `merge_memory_estimate_per_source_part_column` control adaptive buffering and merge estimates respectively, and each accepts `0` to disable its adjustment.

### Startup query waiting limit

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

The server enforces `max_waiting_queries` for queries waiting on asynchronous table or database loading or distributed DDL worker startup. Excess queries receive `TOO_MANY_SIMULTANEOUS_QUERIES`, and the `WaitingQuery` metric counts current waiters.

### Workload admission and execution timeouts

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Workload admission timeout.** `workload_admission_timeout_ms` limits the time a query waits for its workload query slot and memory reservation. The default `0` allows an unbounded wait.

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

**Execution timeout and workload admission.** `max_execution_time` excludes time spent waiting for workload admission. Set `workload_admission_timeout_ms` to bound that wait separately.

### Workload configuration migration

(batch `26.7`; 2026-07-22)

The server now ignores the `resources` and `workload_classifiers` configuration sections and logs a warning. Migrate their definitions to `CREATE RESOURCE` and `CREATE WORKLOAD` before upgrading.

### Workload memory reservations

(26.6; batch `26.3-26.6`; 2026-07-03)

Create a `MEMORY RESERVATION` resource to manage memory with the workload scheduler. Set `max_memory` on a workload and route queries to it with the `workload` query setting.

```sql
CREATE RESOURCE memory (MEMORY RESERVATION);
CREATE WORKLOAD all;
CREATE WORKLOAD reports IN all SETTINGS max_memory = '20G';
SELECT count() FROM numbers(10) SETTINGS workload = 'reports';
```

### Workload scheduling for metadata statements

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Metadata-only operations such as `DROP`, `RENAME`, `GRANT`, and schema-only `ALTER` bypass workload admission and CPU and I/O scheduling. Server-wide query admission enforces `max_concurrent_queries*` for these statements.

## Clients, local sessions, and installation

### Binary output confirmation

(25.1; batch `25.1-25.12`; 2026-01-14)

The client prompts before writing binary formats such as Parquet directly to a terminal. Declining suppresses the output, and `INTO OUTFILE` or shell redirection sends it to a file.

### Browser access to clickhouse-local HTTP

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

The listener opened by `SYSTEM START LISTEN HTTP` in `clickhouse-local` answers CORS preflights with the same permissive headers as the server. Browser clients can use the listener directly.

### CLI and SQL documentation

(26.6; batch `26.3-26.6`; 2026-07-03)

Type `help Geometry;` in the interactive client to look up a topic. For SQL access to the documentation, query `system.documentation`, for example with `SELECT * FROM system.documentation WHERE type = 'Data Type' LIMIT 5`.

### Client history navigation

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

The command-line client suppresses typing hints for recalled or pasted queries until the line is edited, so Up and Down continue to navigate command history.

### Client port and TLS discovery

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

With neither `port` nor `secure` specified, `clickhouse-client` tries TCP port 9000 and TLS port 9440 concurrently. It uses the first to respond and can fall back to the other if that connection is unusable.

### Client settings in XML

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Client config files accept `<hints/>`, `<highlight/>`, `<echo/>`, `<echo_query_id/>`, `<echo_formatted/>`, and `<print-profile-events/>`. Configured values for options such as `history_max_entries`, `progress`, and `profile-events-delay-ms` survive when their CLI flags are omitted.

### Closed output pipes

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`clickhouse-client` and `clickhouse-local` exit with status `0` when the consumer closes their output pipe, as in `clickhouse-local -q 'SELECT number FROM numbers(1000000)' | head -1`.

### Command-line configuration overrides

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Overrides after `--` apply even if the configuration file omits the corresponding section. For example, `clickhouse-server -- --merge_tree.max_suspicious_broken_parts=7` applies the value without a `<merge_tree>` section.

### Custom settings in clickhouse-local

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`clickhouse-local` accepts `custom_settings_prefixes` from its configuration, allowing profiles in the users configuration to set custom settings with those prefixes.

### Experimental SQL Console

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Open `/ui` on the HTTP server to use the embedded SQL Console.

### Failed queries printed by clients

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

In non-interactive mode, `clickhouse-client` and `clickhouse-local` mask credentials in the SQL they print after an error and omit the inline data of failed inserts.

### Install script branch selection

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Install script branch selection.** The install script defaults to the latest release branch. When running a saved copy of the script, use `CLICKHOUSE_BRANCH=master sh install.sh` for a development build or `CLICKHOUSE_BRANCH=26.9 sh install.sh` to choose a release branch.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Install script default branch.** The install script defaults to `master` again. Set `CLICKHOUSE_BRANCH=latest` for the newest release branch, or specify an explicit branch such as `CLICKHOUSE_BRANCH=26.10`.

### Local configuration fragments

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`clickhouse-local` loads `config.d/` and `conf.d/` from the current directory even when it contains no main configuration file.

### Obfuscation of additional column types

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

The `obfuscate` table function and `clickhouse obfuscator` accept `LowCardinality`, `Enum`, `Date32`, `DateTime64`, `Decimal`, wide integers, `IPv4`, `IPv6`, `BFloat16`, `Tuple`, and `Map`. Errors for unsupported columns identify both the column and its type.

### Open-loop benchmarking

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`clickhouse-benchmark --arrival-rate` schedules queries with Poisson arrivals at a fixed average rate and produces one report per rate in a sweep. Use `--max-in-flight` to cap concurrent requests, `--seed` for a repeatable schedule, and `--per-query` for individual query statistics.

```bash
printf 'SELECT 1\n' | clickhouse-benchmark --arrival-rate 100 --max-in-flight 16 --seed 42
```

### Persistent clickhouse-local data and system logs

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Persistent local data directory.** Without `--path`, `clickhouse-local` keeps data between runs in `$XDG_DATA_HOME/clickhouse-local` on Linux, using `~/.local/share/clickhouse-local` when `XDG_DATA_HOME` is unset, and in `~/Library/Application Support/clickhouse-local` on macOS. Use `--tmp` for a fresh directory that is removed on exit or separate `--path` directories for concurrent persistent instances.

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

**System logs on persistent local paths.** With a system log such as `query_log` configured and a persistent data path, `clickhouse-local` keeps the log table available across runs.

### SQL statement documentation

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Query `system.statements` for SQL statement names, syntax, descriptions, and examples, for example `SELECT * FROM system.statements LIMIT 5`.

### SSH key discovery

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Pass `clickhouse-client --host db.example --ssh-key-file` with no value for the last flag to discover host identities in `~/.ssh/config`, default identity files, and keys from `ssh-agent`. Agent-backed authentication needs no passphrase in the client.

### Server settings from older native clients

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Older native clients encode unfamiliar settings as custom settings. When the server recognizes the name, it now applies the value to the corresponding built-in setting.

### Standard input with INSERT FROM INFILE

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`INSERT ... FROM INFILE` in `clickhouse-client` and `clickhouse-local` reads only the named file and leaves piped standard input unused.

### TCP and HTTP listeners in clickhouse-local

(26.6; batch `26.3-26.6`; 2026-07-03)

Run `SYSTEM START LISTEN TCP` or `SYSTEM START LISTEN HTTP` in a running local session to let external clients connect to it. Run the corresponding `SYSTEM STOP LISTEN TCP` or `SYSTEM STOP LISTEN HTTP` to close the listener.

### Table descriptions in the native client

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Use `\d hits` in the interactive native client to describe `hits`.

### Time zone for client-streamed inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`clickhouse-client` parses values for `INSERT ... SELECT ... FROM input(...)` using the server query's `session_timezone`, including a timezone set in a user profile with `apply_settings_from_server = 0`.

## HTTP, protocol listeners, and handlers

### Arrow Flight

(25.8; batch `25.1-25.12`; 2026-01-14)

Configure the server listener with `arrowflight_port`. A PyArrow client can authenticate with `authenticate_basic_token` and send SQL bytes in a Flight ticket to `do_get` with the returned token header. To read a remote dataset in SQL, use `SELECT * FROM arrowflight('localhost:6379', 'dataset')` or the `ArrowFlight` table engine.

```yaml
arrowflight_port: 6379
arrowflight:
  enable_ssl: false
listen_host: "127.0.0.1"
```

### HTTP compression controls

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

**HTTP response compression.** HTTP responses requested with `compress=1` use `network_compression_method`. For clients that require LZ4, set `network_compression_method = 'LZ4'` or use `compatibility` of `26.8` or earlier.

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

**HTTP response compression levels.** `http_zlib_compression_level` now controls `gzip` and `deflate` only. Set `output_format_compression_level` for `zstd`, `lz4`, `br`, `xz`, or `bz2` HTTP responses.

### HTTP connection pool storage limits

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`disk_connections_store_limit`, `storage_connections_store_limit`, and `http_connections_store_limit` cap the idle connections kept for reuse. Active connections do not count toward those limits.

### HTTP header precedence over FORMAT

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

With the default `http_x_clickhouse_format_overrides_output_format = 1`, the `X-ClickHouse-Format` header overrides the query's `FORMAT` clause. Set `http_x_clickhouse_format_overrides_output_format = 0` to use the header as `default_format` and give the query's `FORMAT` clause priority.

### HTTP header validation

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Outgoing HTTP headers and request lines reject CR and LF. In 26.10.2.103-stable, incoming HTTP header values also reject CR, LF, and NUL after RFC 2047 decoding.

### HTTP multipart size limit

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`http_max_multipart_form_data_size` applies cumulatively to the external-table parts in a form. An oversized upload fails the query.

### HTTP response framing

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Set `framing_output_format` to `EventStream` for server-sent events, `JSONEachPacketBase64` for base64-encoded JSON packets, or `JSONEachPacketString` for string payloads. A framed HTTP response can carry data, totals, extremes, progress, profile events, logs, and exceptions in one stream.

### Interserver mode on the TCP proxy listener

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Set the server option `tcp_with_proxy_allow_interserver_mode` to `false` to disable native interserver mode on `tcp_with_proxy_port` in 26.9.25.15-stable.

### MySQL column metadata and prepared statements

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The MySQL-compatible listener reports each result column's source database, table, column, and type display width. `COM_STMT_PREPARE` returns result column definitions, and the listener supports `COM_STMT_RESET`.

### PostgreSQL client encodings

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

The PostgreSQL-compatible listener rejects unsupported client encodings at connection time.

### Query interface and HTTP method types

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`interface` and `http_method` are now `Enum8` in `system.query_log`, `system.query_thread_log`, and `system.processes`, including derived user and union tables, and existing logs move to suffixed tables such as `query_log_0`. Plain selects return names, filters accept `interface = 'TCP'` or `interface = 1`, and arithmetic requires an explicit cast.

### SQL-defined HTTP handlers

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**SQL-defined HTTP handlers.** Use `CREATE HANDLER`, `ALTER HANDLER`, and `DROP HANDLER` to manage custom HTTP handlers in local or Keeper storage. Inspect definitions in `system.handlers` and inspect requests through `currentHandler()`, `currentRequestURL()`, or the `http_handler_name` and `http_request_url` query log columns.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**SQL-defined HTTP handler bodies.** A `CREATE HANDLER` query can consume the appended request body only as `INSERT` data. Custom HTTP handlers reject `_request_body` supplied as a URL query parameter.

### Tables in HTTP URL paths

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Enable `http_allow_database_as_path` and `http_allow_table_as_file` to request paths such as `/analytics/events.csv.gz?filter=id%3E0`. `http_allow_filters_as_path` and `http_allow_filters_as_unrecognized_url_parameters` control additional filter forms, and options such as `select`, `order`, `filter`, and `page` can compose with `query`.

### URL response header limits

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

The `URL` engine and `url()` can read responses with header fields longer than 8 KiB. Control the limits with `http_max_fields`, `http_max_field_name_size`, and `http_max_field_value_size`.

### Web terminal limits

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`/webterminal` checks `max_sessions_for_user` before opening a session and closes idle sessions after `idle_connection_timeout`. The WebSocket uses `receive_timeout` and `send_timeout`.

### psql compatibility

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Over the PostgreSQL-compatible listener, `psql` supports `\d`, `\dt`, and `\dv`. The connection stays open after a failed query.

## Logs, metrics, and diagnostics

### Active and idle connections

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Query `system.connections` to inspect client connections, including idle sessions.

### Addresses in diagnostic logs

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Fatal error reports use executable or library offsets for stack frames and fault addresses, which can be passed to `addr2line`, and `system.crash_log.fault_address` contains the executable offset or `NULL` for an address outside it. In 26.10.2.103-stable, system tables record out-of-binary frames as `0`, `system.trace_log.ptr` stores an identifier, and `system.processors_profile_log` IDs are indices within the query.

### CPU accounting for constrained containers

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`CGroupMaxCPU` reports the smaller of the CPU quota and the effective cpuset size. With an effective cpuset and no quota, it reports the cpuset size and the normalized CPU time metrics `CGroupUserTimeNormalized` and `CGroupSystemTimeNormalized` are available.

### Executed query plans in the query log

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Set `log_query_plans = 1` to populate `system.query_log.query_plan` with the executed plan and per-step runtime statistics as JSON.

### Flushing trace samples

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`SYSTEM FLUSH LOGS` waits for in-flight profiler and memory samples, so samples taken before the flush are visible in `system.trace_log` when it returns.

### Jemalloc fragmentation profiling

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Version 26.8.3.105-lts adds a jemalloc profiler for investigating memory fragmentation.

### Jemalloc heap profile addresses

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Heap profiles from `system.jemalloc_profile_text`, `system.jemalloc_sampled_allocations`, and the Keeper `/jemalloc/profile` endpoint record executable offsets, use `0` for addresses outside the executable, and omit the memory map. Analyze the profiles with `jeprof`.

### Keyed SipHash in query logs

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

The first argument to keyed SipHash SQL functions is the secret key. In 26.10.12.13, `system.query_log` masks that argument.

### Keyed asynchronous metrics and migration modes

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Keyed asynchronous metrics.** Per-core and per-device metrics now use a single name and keyed values, for example `OSUserTimeCPU` with core numbers in `system.asynchronous_metrics.key_values`, while `value` is `NaN`. The log emits one row per key in the new `key` column, Prometheus exports a label such as `device="sda"`, and Graphite paths use `<prefix>.<Metric>.<key>`.

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

**Asynchronous metric naming modes.** Set the server's `asynchronous_metrics_key_values_mode` to `legacy_names` for pre-26.8 metric names or `both` to publish old and new names during migration. The default is `key_values`, and the setting applies to the system metric tables, Prometheus, and Graphite.

### Merge and mutation profile events

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`system.part_log.ProfileEvents` includes counters from all threads of each merge or mutation. Summed thread time such as `RealTimeMicroseconds` can therefore exceed the operation's wall-clock duration.

### Object storage connection diagnostics

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

`system.blob_storage_log` exposes the connection behind each request through `connection_id`, `connection_local_port`, `connection_socket_inode`, `connection_requests`, `connection_age_microseconds`, and `connection_idle_microseconds`.

### Profile event values during a query

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`getQueryProfileEvent('SelectedRows')` reads the current query's running count once per block. Use it in query output or inserted rows to track progress during execution.

### Projection part files

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Query the new `files` column to inspect files for projection parts, for example `SELECT files FROM system.projection_parts LIMIT 5`.

### Schema dependency graph

(26.6; batch `26.3-26.6`; 2026-07-03)

Open **Schema visualizer** in the web UI to see dependencies among tables, materialized views, and dictionaries.

### Session query history

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`system.session_query_ids` lists query IDs for the current session in execution order, with up to `session_query_ids_history_size` entries (default 1000, or 0 to disable recording). `TRUNCATE TABLE system.session_query_ids` clears the current session's history.

### Skip-index diagnostics

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`system.query_log.used_data_skipping_indices` lists the skip indexes applied by a query. The profile events `GranulesDroppedByPartitionKey`, `GranulesDroppedByPrimaryKey`, and `GranulesDroppedBySkipIndexes` count the marks excluded at each layer.

### Startup and shutdown introspection

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

The native TCP introspection listener is available before table attachment and through table detachment, so operators can run `SHOW PROCESSLIST` or inspect `system.stack_trace` while the regular service is coming up or shutting down. `shutdown_wait_unfinished` now defaults to 120 seconds.

### System log flushes at the memory limit

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

At `max_server_memory_usage`, a system log flush can ask the memory overcommit tracker to stop a running query and then wait up to `flush_overcommit_wait_time_microseconds` (five seconds by default). Set the limit per log or in `system_tables`, or use `0` to fail the flush immediately.

### Text log levels and reloads

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Reloading the text log level.** `text_log.level` takes effect on configuration reload.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Text log verbosity.** An explicit `text_log.level` can be more verbose than `logger.level`. Those messages reach `system.text_log` at startup and after a configuration reload.

### Union tables for system logs

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Configure `create_union_system_log_tables` to maintain tables such as `system.all_query_log` across rotated logs or replicas. The distributed table functions also accept trailing engine settings, for example `clusterAllReplicas('default', system.query_log, SETTINGS skip_unavailable_shards = 1)`.

## Disks, caches, compression, and lifecycle

### Adaptive codec selection

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Adaptive codec selection is beta. It uses the per-table `enable_adaptive_codec_selection` switch and `adaptive_codec_selection_period` sampling interval.

### Background work during graceful shutdown

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Graceful shutdown cancels running merges, mutations, and part fetches. With `shutdown_wait_backups_and_restores = 0`, `shutdown_wait_unfinished` bounds the wait for in-flight backups and restores, and new ones are refused once shutdown starts.

### Codec gates and feature tiers

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Experimental compression codec switches.** Enable the individual codecs with `enable_alp_codec`, `enable_sz3_codec`, `enable_zxc_codec`, or `enable_quantized_codec`.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Codec feature gates.** `allow_experimental_codecs` is obsolete. Use the per-codec `enable_<codec_name>_codec` gates, with `enable_alp_codec` now in the beta tier.

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

**Compression codec tiers.** `ALP` is production-ready. `ZXC` is beta, so `allow_feature_tier = 1` or `2` now allows `enable_zxc_codec`.

### Compression codec chain validation

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

In 26.8.32.14-lts, `ALTER TABLE ... MODIFY COLUMN x CODEC(...)` validates the codec against the existing column type when the statement omits the type. Creating a chain of more than 255 codecs requires `allow_suspicious_codecs = 1`, and a chain whose required compression buffer size overflows fails with `CANNOT_COMPRESS`.

### Duplicate storage policy directories

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Each storage policy must use distinct data directories. Before upgrading, keep only one disk per shared directory in each policy, including when a cache or encrypted disk shares the directory of its underlying disk. One invalid policy can prevent startup even when no existing table uses it.

### Exclusive writable table disks

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

A writable disk with `table_disk = true` belongs to one table. A second writable table on the same storage path, an ancestor, or a descendant fails to create or attach. Read-only tables can share the path. Before upgrading, recreate all but one existing writer over a read-only disk. Detach or drop with `SYNC` to release the disk before reusing it. `ALTER` cannot change the disk of an existing table using this option.

### Experimental Tuple element codecs

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Enable `enable_tuple_element_codecs` to declare `CODEC(...)` separately for individual stored `Tuple` elements.

### Experimental ZXC format migrations

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

**Experimental ZXC codec format change.** Starting with 26.8.15.10-lts and 26.9.6.6-stable, reading data compressed by the earlier `ZXC` codec fails with `CANNOT_DECOMPRESS`. Re-encode affected columns with a different codec before upgrading, or reinsert the data after upgrading.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Experimental ZXC v9 compatibility.** The experimental `ZXC` codec now writes format v9 and cannot read v8. Rewrite or export v8 data before upgrading, and re-encode v9 data with a different codec before downgrading.

### Experimental temporary filesystem cache use

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`read_from_filesystem_cache_if_exists_otherwise_cache_temporarily` and the MergeTree setting `cache_temporarily_for_merges` let the experimental reader reuse cached segments and release newly cached segments after reading them unless another reader still holds them.

### Extending a MergeTree storage policy

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`ALTER TABLE ... MODIFY SETTING storage_policy` accepts a newly added disk if its existing table directory contains only a matching `format_version.txt` and an empty `detached/` directory.

### Filesystem cache download timeout

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Set `filesystem_cache_wait_for_concurrent_download_timeout_milliseconds` to limit how long a reader waits for a chunk being downloaded by another reader. The timeout applies individually to each buffer-sized chunk.

### Filesystem cache inspection grant

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`SHOW FILESYSTEM CACHES`, `DESCRIBE FILESYSTEM CACHE`, and `system.filesystem_cache_settings` require the global privilege `SHOW FILESYSTEM CACHES`. Grant it with `GRANT SHOW FILESYSTEM CACHES ON *.* TO cache_operator`.

### Filesystem read method fallback

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

At startup, the server checks support for `preadv2` with `RWF_NOWAIT`. If an older kernel or container seccomp profile blocks it, the default `local_filesystem_read_method` becomes `pread`, and the server logs the reason.

### First applicable compression codec

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`FirstApplicable` picks the first codec compatible with the column type and also works as the `default_compression_codec`. For example, `CODEC(FirstApplicable(PCO, ZSTD(3)))` uses PCO where supported and ZSTD elsewhere. Use `Multiple(T64, ZSTD(3))` as an alternative inside the list when one choice needs a codec chain.

### Hard links on plain-rewritable disks

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Hard links on plain-rewritable disks.** Set `enable_hard_links` on an `s3_plain_rewritable` disk or an Azure or local object-storage disk using `metadata_type = plain_rewritable` to enable MergeTree ALTER operations and mutations. The setting defaults to off, and older servers cannot read disks after hard links are created.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Hard links enabled on plain-rewritable disks.** `enable_hard_links` now defaults to enabled for `plain_rewritable` disks. Set it to `0` before upgrading if servers older than 26.10 must keep reading the disk. Those versions cannot read it after the first hard link is created by a mutation, ALTER, FREEZE, or backup.

### Inline disk definitions

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`SETTINGS disk = disk(...)` is supported on MergeTree-family tables and on `Atomic` and `Ordinary` databases. Log-family tables, `Set`, `Join`, data lake tables and table functions, and `DataLakeCatalog` reject it.

### KILL with no matching work

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`kill_throw_if_noop` now defaults to `true`. Set it to `0` or pin `compatibility` below 26.11 to retain the previous default behavior.

### Local disk startup failures

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

If a local disk directory cannot be created, the server reports the disk as broken and continues startup.

### Lossy codecs on LowCardinality

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

MergeTree rejects lossy codecs such as `SZ3` for `LowCardinality` columns, including nested occurrences inside `Array`, `Tuple`, and `Nested` and codecs assigned to subcolumns.

### Native LZ4 decoder selection

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Use `use_lz4_library_decompression = 1` for library decoding of `LZ4` and `LZ4HC` blocks or set it to `0` for the adaptive decoder.

### Native and part compression defaults

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**Default compression.** Native client/server and server/server traffic now defaults to `ZSTD(3)` (override with `network_compression_method = 'LZ4'` or older `compatibility`), and MergeTree defaults to `LZ4` below 100 MB and `ZSTD(3)` at or above 100 MB based on the part size known at write time, including source part sizes for merges and mutations. Per-column `CODEC(LZ4)` overrides data in MergeTree, Log, and TinyLog, and the server's `<compression>` section overrides the MergeTree part default used by data and some auxiliary files (HTTP `compress=1` frames, StripeLog data, persistent Set/Join files, and MergeTree checksums always use the built-in `ZSTD(3)`).

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**MergeTree insert compression.** The size-aware default codec now uses the uncompressed insert block size when writing new parts, so a bulk load can use `ZSTD(3)` on its first write.

### Native query cancellation

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Cancelling a native-protocol query or disconnecting marks it as cancelled in the process list and propagates cancellation to remote work. `KILL QUERY` and `max_execution_time` can also stop a MergeTree insert during a block write and stop `SYSTEM SYNC REPLICA` or `OPTIMIZE` while waiting on replication.

### Optional server startup checks

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

Enable the server setting `quick_startup` to skip optional startup work, including executable memory locking and remapping, the executable integrity check, and environment checks.

### Per-query filesystem cache alignment

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`filesystem_cache_boundary_alignment` now applies to disk reads per query. A value of `0` uses the cache's configured `boundary_alignment` for disk reads and disables alignment for non-disk reads.

### Per-query filesystem cache write limits

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`filesystem_cache_max_download_size`, `filesystem_cache_skip_download_if_exceeds_per_query_cache_write_limit` (alias `skip_download_if_exceeds_query_cache`), and the disk cache option `enable_filesystem_query_cache_limit` are obsolete and ignored.

### Plain-rewritable disk metadata snapshots

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

A writer publishes its metadata snapshot at `__meta/snapshot.bin` for read-only disks on the same location to load at startup and on refresh. The disk settings `metadata_snapshot_enabled` and `metadata_snapshot_write_delay_ms` control this behavior.

### Remote object inventory

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`system.remote_data_paths` includes plain-rewritable object-storage disks and exposes `metadata_type` and `last_modified`.

### Restoring tables with existing SQL-defined S3 disks

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

In 26.8.28.14-lts, loading stored metadata, short `ATTACH`, and `UNDROP TABLE` can reuse an existing SQL-defined S3 disk even if its endpoint is outside `remote_url_allow_hosts`. A full-definition `CREATE` or `ATTACH` still requires an allowed endpoint.

### SLRU filesystem cache segment size

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Each SLRU cache or split-cache part requires `max_file_segment_size <= max_size * min(slru_size_ratio, 1 - slru_size_ratio)`. With the other defaults, caches smaller than 80 MiB need smaller `max_file_segment_size` and `boundary_alignment` values before startup, attach, or config reload can succeed.

### Startup with unavailable Filesystem directories

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

At startup, a stored `Filesystem` database whose directory has been removed loads as an empty database that can be inspected or dropped. A user-issued `CREATE DATABASE` or `ATTACH DATABASE` still requires the directory.

### Table DDL for unavailable storage

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`SHOW CREATE TABLE` can retrieve a definition even if the table's storage cannot be opened, for example when a `DataLakeCatalog` reports that the table is unreadable.

## Distributed execution and background tasks

### Background queries and early errors

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**Queries that outlive the connection.** With `run_query_in_background = 1`, the server immediately returns an empty result and continues executing the query even if the client disconnects. Use the query ID in `system.processes` and `system.query_log` to track work such as `INSERT SELECT`, since the result is discarded.

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

**Background query errors.** With `run_query_in_background = 1`, the client now receives errors raised before the query's main work starts, including missing grants, unknown tables, and invalid DDL arguments.

### Database resolution for cluster-wide commands

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

Table-scoped `SYSTEM` commands, `BACKUP`, `RESTORE`, and row policy DDL with `ON CLUSTER` resolve unqualified tables in the issuing session's current database on clusters without `default_database` on their addresses. For cluster backups and restores, qualify the table name when the cluster has a mix of addresses with and without `default_database`.

### Default cluster with built-in configuration

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

A server started without a config file now has a single-node `default` cluster. Queries such as `SELECT * FROM cluster('default', system.one)` work with the built-in configuration.

### Distributed connection pool waits

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Connection pool wait timeout.** `connection_pool_max_wait_ms = 0`, the default, waits indefinitely for a free connection when the pool is full.

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

**Distributed connection pool timeouts.** A positive `connection_pool_max_wait_ms` now expires per replica while waiting for a free connection. A timeout tries the remaining replicas before reporting `ALL_CONNECTION_TRIES_FAILED`. The wait also responds to `KILL QUERY` and to `max_execution_time` with `timeout_overflow_mode = 'throw'`.

### Distributed insert spool recovery

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

With `background_insert_split_batch_on_failure`, split background batches retain unsent `Distributed` spool files for retry after transient errors. Recovery also preserves unsent files when an older server quarantined a later file in the same batch into `broken/`.

### Distributed shard error handling

(batch `26.7`; 2026-07-22)

With `skip_unavailable_shards` enabled, `skip_unavailable_shards_mode` controls which remote exceptions can be skipped. Set it on a query or on the `Distributed` engine.

### Format schemas in background tasks

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Background consumers and `Buffer` flushes reject schema queries from `format_schema_source = 'query'` when a schema must be fetched. Use `format_schema_source = 'file'` or `'string'`, or populate the schema cache in advance.

### Legacy Distributed spool files

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

The server moves `Distributed` asynchronous insert files written by versions older than 19.18 to the `broken` directory without sending them.

### Replicated DDL controls

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`SYSTEM STOP REPLICATED DDL QUERIES` and `SYSTEM START REPLICATED DDL QUERIES` pause and resume DDL in `Replicated` databases and distributed `ON CLUSTER` DDL. Use `SYSTEM STOP VIRTUAL PARTS UPDATE` or `SYSTEM STOP REDUCE BLOCKING PARTS` for those activities, and use the corresponding `SYSTEM START` command to resume them.

## Dictionaries and user-defined functions

### Cassandra dictionary source

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

The `cassandra` source supports TLS via `secure`, compression via `compression`, and custom queries via `query`. It can read Cassandra `boolean` and `timeuuid` columns.

### Database resolution for cluster-wide dictionary commands

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

On distributed DDL clusters, `SYSTEM RELOAD DICTIONARY dict ON CLUSTER my_cluster` and `SYSTEM UNLOAD DICTIONARY dict ON CLUSTER my_cluster` resolve `dict` in the issuing session's current database before queueing the command.

### Dictionary resolution in distributed queries

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`dictGet` and related functions resolve an unqualified dictionary name in the query initiator's current database. Qualify the name to select a dictionary in another database.

### Dictionary reverse lookup

(25.12; batch `25.1-25.12`; 2026-01-14)

**Reverse dictionary lookup.** `dictGetKeys` returns the keys whose attribute matches a given value, for example `SELECT dictGetKeys('taxi_zone_dictionary', 'Borough', 'Bronx')`. `max_reverse_dictionary_lookup_cache_size_bytes` bounds its per-query cache.

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

**Reverse lookup on direct and regexp dictionaries.** `dictGetKeys` uses the requested attribute for `DIRECT` and `COMPLEX_KEY_DIRECT` dictionaries with multiple attributes. It raises `UNSUPPORTED_METHOD` on `REGEXP_TREE` dictionaries.

### Experimental WebAssembly UDFs and runtime support

(26.3; batch `26.3-26.6`; 2026-07-03)

**WebAssembly UDFs.** Enable experimental WebAssembly UDFs in a server configuration fragment. Query `system.webassembly_modules` to inspect registered modules.

```xml
<clickhouse>
    <allow_experimental_webassembly_udf>true</allow_experimental_webassembly_udf>
    <webassembly_udf_engine>wasmtime</webassembly_udf_engine>
</clickhouse>
```

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**WebAssembly runtime selection.** `wasmtime` is now the only supported value of `webassembly_udf_engine`, so remove a `wasmedge` override or switch it to `wasmtime` before restarting. Builds without Wasmtime reject WebAssembly UDFs with `SUPPORT_IS_DISABLED`.

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

**WebAssembly UDF buffers.** Input blocks that exceed guest memory are split into smaller batches, with `webassembly_udf_input_split_memory_ratio` controlling the share of linear memory per call. With `BUFFERED_V1`, a nonempty result buffer must have a nonzero data pointer.

### Per-dictionary lazy loading

(batch `26.7`; 2026-07-22)

A dictionary's `dictionary_lazy_load` setting overrides the server's `dictionaries_lazy_load` setting.

### Releasing dictionary memory

(batch `26.7`; 2026-07-22)

Run `SYSTEM UNLOAD DICTIONARY db.dict` or `SYSTEM UNLOAD DICTIONARIES` to free loaded dictionary data. The definitions persist and the dictionaries reload on next access.

### Remote dictionary sources on clusters with a secret

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

A dictionary with a remote `CLICKHOUSE` source can read through a `Distributed` table whose cluster uses an interserver `<secret>`.

### Time bounds for incremental dictionary updates

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

For a dictionary with a `ClickHouse` source, `update_field` sends the incremental lower bound as a Unix timestamp when the column is non-text. This keeps the bound independent of server and column time zones.

### Wide integer keys in Redis dictionaries

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Redis-backed dictionaries reject wide integer key types such as `Int256` when validating the dictionary definition.
