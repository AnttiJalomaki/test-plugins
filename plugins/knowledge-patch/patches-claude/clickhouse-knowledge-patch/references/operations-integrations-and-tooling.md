# Operations, integrations, and tooling

Each batch attribution scopes the guidance that follows it; related changes are grouped by topic.

## Backup, restore, and shutdown coordination

### Backup locks after early failure

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

A `BACKUP` that fails before it starts writing data releases its destination lock even with `backups.remove_backup_files_after_failure = false`, so a retry can reuse the same destination.

### Backups of Log tables with empty column files

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

New `Log` and `TinyLog` backups retain zero-byte column files, such as those for arrays that are empty in every row. A `TinyLog` table whose data files are all zero bytes restores empty.

### Cluster backups during graceful shutdown

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

With `shutdown_wait_backups_and_restores` enabled by default, graceful shutdown also lets a host process its part of an in-progress `BACKUP ... ON CLUSTER` or `RESTORE ... ON CLUSTER` that reaches it during shutdown.

### EmbeddedRocksDB backup contents

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`BACKUP` now includes the key-value data in `EmbeddedRocksDB` tables. Backups made before this fix contain only the table definition, so take a fresh backup to preserve its rows.

### Metadata-only backups for read-only storage

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Enable the storage policy option `backup_metadata_only` for read-only storage that supplies its own table data. `BACKUP` stores the table definitions, and `RESTORE` recreates them with the saved UUIDs and lets the storage supply the data.

### Named collection backups

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Named collections can now be included in backups and restored from them.

### Object creation modes in cluster restores

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`RESTORE ... ON CLUSTER` accepts `'create'` and `'must-exist'` for `create_table`, `create_database`, `create_access`, `create_function`, `create_named_collection`, and `create_workloads_and_resources`. All six settings accept `true` as `1`, and the first two also accept `false` as `0`.

### Restoring incremental S3 backups that use an IAM role

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Incremental backup metadata retains the `role_arn` needed to reopen each base backup. For older chains with a direct S3 locator that omitted the role, restore with `SETTINGS use_same_s3_credentials_for_base_backup = 1`.

### Retry settings for S3 restores

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

When `RESTORE` from S3 uploads data to the destination disk without server-side copy, the upload honors `backup_restore_s3_retry_*`.

### S3 backup credential refresh

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`BACKUP` and `RESTORE` refresh S3 credentials and retry requests that return `ExpiredToken`. `backup_s3_expired_token_retry_timeout_ms` defaults to `120000`.

### Selective restores

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`restore_table_data`, `restore_access_entities`, and `restore_functions` override `structure_only` for individual categories. For example, `SETTINGS structure_only = 1, restore_access_entities = 1` restores definitions and access entities while leaving table data out.

### Workload and resource backups

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Back up `system.workloads` and `system.resources` to preserve SQL-created workloads and resources. Restoring those system tables recreates the definitions and supports `ON CLUSTER`.

## Clients, local sessions, and tooling

### Browser access to clickhouse-local HTTP

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

The listener opened by `SYSTEM START LISTEN HTTP` in `clickhouse-local` answers CORS preflights with the same permissive headers as the server. Browser clients can use the listener directly.

### CLI and SQL documentation

*Batch: `26.3-26.6`; 26.6.*

Type `help Geometry;` in the interactive client to look up a topic. For SQL access to the documentation, query `system.documentation`, for example with `SELECT * FROM system.documentation WHERE type = 'Data Type' LIMIT 5`.

### Client history navigation

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

The command-line client suppresses typing hints for recalled or pasted queries until the line is edited, so Up and Down continue to navigate command history.

### Client port and TLS discovery

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

With neither `port` nor `secure` specified, `clickhouse-client` tries TCP port 9000 and TLS port 9440 concurrently. It uses the first to respond and can fall back to the other if that connection is unusable.

### Client settings in XML

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Client config files accept `<hints/>`, `<highlight/>`, `<echo/>`, `<echo_query_id/>`, `<echo_formatted/>`, and `<print-profile-events/>`. Configured values for options such as `history_max_entries`, `progress`, and `profile-events-delay-ms` survive when their CLI flags are omitted.

### Closed output pipes

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`clickhouse-client` and `clickhouse-local` exit with status `0` when the consumer closes their output pipe, as in `clickhouse-local -q 'SELECT number FROM numbers(1000000)' | head -1`.

### Custom settings in clickhouse-local

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`clickhouse-local` accepts `custom_settings_prefixes` from its configuration, allowing profiles in the users configuration to set custom settings with those prefixes.

### Experimental SQL Console

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Open `/ui` on the HTTP server to use the embedded SQL Console.

### Failed queries printed by clients

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

In non-interactive mode, `clickhouse-client` and `clickhouse-local` mask credentials in the SQL they print after an error and omit the inline data of failed inserts.

### Install script branch selection

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The install script defaults to the latest release branch. When running a saved copy of the script, use `CLICKHOUSE_BRANCH=master sh install.sh` for a development build or `CLICKHOUSE_BRANCH=26.9 sh install.sh` to choose a release branch.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The install script defaults to `master` again. Set `CLICKHOUSE_BRANCH=latest` for the newest release branch, or specify an explicit branch such as `CLICKHOUSE_BRANCH=26.10`.

### Local configuration fragments

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`clickhouse-local` loads `config.d/` and `conf.d/` from the current directory even when it contains no main configuration file.

### Obfuscation of additional column types

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

The `obfuscate` table function and `clickhouse obfuscator` accept `LowCardinality`, `Enum`, `Date32`, `DateTime64`, `Decimal`, wide integers, `IPv4`, `IPv6`, `BFloat16`, `Tuple`, and `Map`. Errors for unsupported columns identify both the column and its type.

### Open-loop benchmarking

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`clickhouse-benchmark --arrival-rate` schedules queries with Poisson arrivals at a fixed average rate and produces one report per rate in a sweep. Use `--max-in-flight` to cap concurrent requests, `--seed` for a repeatable schedule, and `--per-query` for individual query statistics.

```bash
printf 'SELECT 1\n' | clickhouse-benchmark --arrival-rate 100 --max-in-flight 16 --seed 42
```

### PostgreSQL client encodings

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The PostgreSQL-compatible listener rejects unsupported client encodings at connection time.

### schema dependency graph

*Batch: `26.3-26.6`; 26.6.*

Open **Schema visualizer** in the web UI to see dependencies among tables, materialized views, and dictionaries.

### Server settings from older native clients

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Older native clients encode unfamiliar settings as custom settings. When the server recognizes the name, it now applies the value to the corresponding built-in setting.

### SQL statement documentation

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Query `system.statements` for SQL statement names, syntax, descriptions, and examples, for example `SELECT * FROM system.statements LIMIT 5`.

### Table descriptions in the native client

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Use `\d hits` in the interactive native client to describe `hits`.

### TCP and HTTP listeners in clickhouse-local

*Batch: `26.3-26.6`; 26.6.*

Run `SYSTEM START LISTEN TCP` or `SYSTEM START LISTEN HTTP` in a running local session to let external clients connect to it. Run the corresponding `SYSTEM STOP LISTEN TCP` or `SYSTEM STOP LISTEN HTTP` to close the listener.

### Time zone for client-streamed inserts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`clickhouse-client` parses values for `INSERT ... SELECT ... FROM input(...)` using the server query's `session_timezone`, including a timezone set in a user profile with `apply_settings_from_server = 0`.

## Dictionary operations and sources

### Cassandra dictionary source

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

The `cassandra` source supports TLS via `secure`, compression via `compression`, and custom queries via `query`. It can read Cassandra `boolean` and `timeuuid` columns.

### Database resolution for cluster-wide dictionary commands

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

On distributed DDL clusters, `SYSTEM RELOAD DICTIONARY dict ON CLUSTER my_cluster` and `SYSTEM UNLOAD DICTIONARY dict ON CLUSTER my_cluster` resolve `dict` in the issuing session's current database before queueing the command.

### Dictionary resolution in distributed queries

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`dictGet` and related functions resolve an unqualified dictionary name in the query initiator's current database. Qualify the name to select a dictionary in another database.

### MySQL dictionary local file loading

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

A MySQL source declared with `CREATE DICTIONARY` raises `BAD_ARGUMENTS` on load if `enable_local_infile` is enabled on the source or a `REPLICA`, including through inheritance from the source. With the default `dictionaries_lazy_load` this surfaces on first use, so remove the option before upgrading or move the dictionary into server configuration if it requires local file loading.

### Per-dictionary lazy loading

*Batch: `26.7`.*

A dictionary's `dictionary_lazy_load` setting overrides the server's `dictionaries_lazy_load` setting.

### Releasing dictionary memory

*Batch: `26.7`.*

Run `SYSTEM UNLOAD DICTIONARY db.dict` or `SYSTEM UNLOAD DICTIONARIES` to free loaded dictionary data. The definitions persist and the dictionaries reload on next access.

### Remote dictionary sources on clusters with a secret

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

A dictionary with a remote `CLICKHOUSE` source can read through a `Distributed` table whose cluster uses an interserver `<secret>`.

### reverse dictionary lookup

*Batch: `25.1-25.12`; 25.12.*

`dictGetKeys` returns the keys whose attribute matches a given value, for example `SELECT dictGetKeys('taxi_zone_dictionary', 'Borough', 'Bronx')`. `max_reverse_dictionary_lookup_cache_size_bytes` bounds its per-query cache.

### Reverse lookup on direct and regexp dictionaries

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`dictGetKeys` uses the requested attribute for `DIRECT` and `COMPLEX_KEY_DIRECT` dictionaries with multiple attributes. It raises `UNSUPPORTED_METHOD` on `REGEXP_TREE` dictionaries.

### Time bounds for incremental dictionary updates

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

For a dictionary with a `ClickHouse` source, `update_field` sends the incremental lower bound as a Unix timestamp when the column is non-text. This keeps the bound independent of server and column time zones.

### Wide integer keys in Redis dictionaries

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

Redis-backed dictionaries reject wide integer key types such as `Int256` when validating the dictionary definition.

## HTTP and protocol interfaces

### HTTP connection pool storage limits

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`disk_connections_store_limit`, `storage_connections_store_limit`, and `http_connections_store_limit` cap the idle connections kept for reuse. Active connections do not count toward those limits.

### HTTP header precedence over FORMAT

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

With the default `http_x_clickhouse_format_overrides_output_format = 1`, the `X-ClickHouse-Format` header overrides the query's `FORMAT` clause. Set `http_x_clickhouse_format_overrides_output_format = 0` to use the header as `default_format` and give the query's `FORMAT` clause priority.

### HTTP multipart size limit

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`http_max_multipart_form_data_size` applies cumulatively to the external-table parts in a form. An oversized upload fails the query.

### HTTP response compression

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

HTTP responses requested with `compress=1` use `network_compression_method`. For clients that require LZ4, set `network_compression_method = 'LZ4'` or use `compatibility` of `26.8` or earlier.

### HTTP response compression levels

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`http_zlib_compression_level` now controls `gzip` and `deflate` only. Set `output_format_compression_level` for `zstd`, `lz4`, `br`, `xz`, or `bz2` HTTP responses.

### HTTP response framing

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Set `framing_output_format` to `EventStream` for server-sent events, `JSONEachPacketBase64` for base64-encoded JSON packets, or `JSONEachPacketString` for string payloads. A framed HTTP response can carry data, totals, extremes, progress, profile events, logs, and exceptions in one stream.

### MySQL column metadata and prepared statements

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The MySQL-compatible listener reports each result column's source database, table, column, and type display width. `COM_STMT_PREPARE` returns result column definitions, and the listener supports `COM_STMT_RESET`.

### PostgreSQL read cancellation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

In 26.8.43.13 LTS, `KILL QUERY` and `max_execution_time` interrupt PostgreSQL reads even when the remote host stops sending data. Dropping a refreshable materialized view can also stop a refresh blocked on such a read.

### psql compatibility

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Over the PostgreSQL-compatible listener, `psql` supports `\d`, `\dt`, and `\dv`. The connection stays open after a failed query.

### SQL-defined HTTP handler bodies

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

A `CREATE HANDLER` query can consume the appended request body only as `INSERT` data. Custom HTTP handlers reject `_request_body` supplied as a URL query parameter.

### SQL-defined HTTP handlers

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `CREATE HANDLER`, `ALTER HANDLER`, and `DROP HANDLER` to manage custom HTTP handlers in local or Keeper storage. Inspect definitions in `system.handlers` and inspect requests through `currentHandler()`, `currentRequestURL()`, or the `http_handler_name` and `http_request_url` query log columns.

### Tables in HTTP URL paths

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Enable `http_allow_database_as_path` and `http_allow_table_as_file` to request paths such as `/analytics/events.csv.gz?filter=id%3E0`. `http_allow_filters_as_path` and `http_allow_filters_as_unrecognized_url_parameters` control additional filter forms, and options such as `select`, `order`, `filter`, and `page` can compose with `query`.

### Web terminal limits

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`/webterminal` checks `max_sessions_for_user` before opening a session and closes idle sessions after `idle_connection_timeout`. The WebSocket uses `receive_timeout` and `send_timeout`.

## Keeper coordination and storage

### Keeper child watches with data or stats

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

A watch from `FilteredListWithStatsAndData` or `ListWithOptions` with `with_stat` or `with_data` now fires on a data change to a matching direct child or an ACL change to any direct child. Both produce a children-changed event on the listed parent path.

### Keeper container nodes

*Batch: `26.7`.*

After upgrading the full Keeper ensemble, turn on the opt-in `create_container` feature flag to let ZooKeeper clients create container nodes with `CreateContainer`. Keeper automatically deletes childless containers.

### Keeper latest-log cache limits

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`latest_logs_cache_entry_count_threshold` caps the number of cached entries independently of `latest_logs_cache_size_threshold`. The size threshold and the reported sizes in `KeeperLatestLogsCacheSize` and `lgif` now include per-entry allocation overhead.

### Keeper log entry version

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Set `write_log_entry_version = 1` in Keeper coordination settings to use the new log encoding. Enable it only after every Keeper server supports this setting.

### Keeper on-disk storage

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Enable `use_new_storage = true` in Keeper's coordination settings and set `storage_memory_only = false` for on-disk storage. Set `data_storage_path` or `data_storage_disk` to choose the location, using an `s3_plain` disk for S3.

### Keeper Raft listeners at startup

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

Keeper fails startup when it cannot bind an explicitly configured Raft listener.

### Keeper session behavior under backpressure

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

When the outgoing request queue is full, an enqueue can wait up to three times `session_timeout_ms`, keeping the session open past `operation_timeout_ms`.

### Keeper session resumption

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

Keeper returns `SessionExpired` when a ZooKeeper client requests resumption of a prior session. Clients can handle that response by opening a new session and recreating their ephemeral nodes and watches.

### Keeper snapshot compression

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Set `snapshot_zstd_compression_level` in Keeper's `coordination_settings` to control the ZSTD level for snapshots. It defaults to `3`.

### Keeper snapshot streaming

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Enable the Keeper setting `snapshot_transfer_remote_disk_streaming` to stream snapshots from remote disks to followers without buffering the entire snapshot file in memory.

### Shared Keeper paths for object queues

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

`S3Queue` and `AzureQueue` tables sharing a `keeper_path` must use the same source. Deleting, moving, or tagging processed objects requires the corresponding source `WRITE` grant.

## Logs, metrics, and diagnostics

### Active and idle connections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Query `system.connections` to inspect client connections, including idle sessions.

### Addresses in diagnostic logs

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Fatal error reports use executable or library offsets for stack frames and fault addresses, which can be passed to `addr2line`, and `system.crash_log.fault_address` contains the executable offset or `NULL` for an address outside it. In 26.10.2.103-stable, system tables record out-of-binary frames as `0`, `system.trace_log.ptr` stores an identifier, and `system.processors_profile_log` IDs are indices within the query.

### Executed query plans in the query log

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Set `log_query_plans = 1` to populate `system.query_log.query_plan` with the executed plan and per-step runtime statistics as JSON.

### Flushing trace samples

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`SYSTEM FLUSH LOGS` waits for in-flight profiler and memory samples, so samples taken before the flush are visible in `system.trace_log` when it returns.

### Jemalloc fragmentation profiling

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Version 26.8.3.105-lts adds a jemalloc profiler for investigating memory fragmentation.

### Jemalloc heap profile addresses

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Heap profiles from `system.jemalloc_profile_text`, `system.jemalloc_sampled_allocations`, and the Keeper `/jemalloc/profile` endpoint record executable offsets, use `0` for addresses outside the executable, and omit the memory map. Analyze the profiles with `jeprof`.

### Keyed asynchronous metrics and migration modes

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Per-core and per-device metrics now use a single name and keyed values, for example `OSUserTimeCPU` with core numbers in `system.asynchronous_metrics.key_values`, while `value` is `NaN`. The log emits one row per key in the new `key` column, Prometheus exports a label such as `device="sda"`, and Graphite paths use `<prefix>.<Metric>.<key>`.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Set the server's `asynchronous_metrics_key_values_mode` to `legacy_names` for pre-26.8 metric names or `both` to publish old and new names during migration. The default is `key_values`, and the setting applies to the system metric tables, Prometheus, and Graphite.

### Profile event quotas

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

SQL quotas and `users.xml` can set limits on named profile events. The values and limits appear in `profile_events` and `max_profile_events` in the system quota tables.

```sql
CREATE QUOTA network_egress FOR INTERVAL 1 DAY
MAX S3GetObject = 100000, NetworkSendBytes = '100G' TO user1;
```

### Profile event values during a query

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`getQueryProfileEvent('SelectedRows')` reads the current query's running count once per block. Use it in query output or inserted rows to track progress during execution.

### Query log rows for view security contexts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Work under `SQL SECURITY DEFINER` or `NONE` views is logged in a child `system.query_log` row with `is_initial_query = 0` and the caller's `initial_query_id`. `system.user_query_log` exposes only the authenticated user's top-level rows. Add `is_initial_query = 1` to user-based row policies on `system.query_log` to retain that visibility boundary.

### Session query history

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`system.session_query_ids` lists query IDs for the current session in execution order, with up to `session_query_ids_history_size` entries (default 1000, or 0 to disable recording). `TRUNCATE TABLE system.session_query_ids` clears the current session's history.

### Startup and shutdown introspection

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

The native TCP introspection listener is available before table attachment and through table detachment, so operators can run `SHOW PROCESSLIST` or inspect `system.stack_trace` while the regular service is coming up or shutting down. `shutdown_wait_unfinished` now defaults to 120 seconds.

### System log flushes at the memory limit

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

At `max_server_memory_usage`, a system log flush can ask the memory overcommit tracker to stop a running query and then wait up to `flush_overcommit_wait_time_microseconds` (five seconds by default). Set the limit per log or in `system_tables`, or use `0` to fail the flush immediately.

### System logs on persistent local paths

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

With a system log such as `query_log` configured and a persistent data path, `clickhouse-local` keeps the log table available across runs.

### Text log level and reloads

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

An explicit `text_log.level` can be more verbose than `logger.level`. Those messages reach `system.text_log` at startup and after a configuration reload.

### Union tables for system logs

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Configure `create_union_system_log_tables` to maintain tables such as `system.all_query_log` across rotated logs or replicas. The distributed table functions also accept trailing engine settings, for example `clusterAllReplicas('default', system.query_log, SETTINGS skip_unavailable_shards = 1)`.

## Message queues and background consumers

### Background activity controls

*Batch: `26.7`.*

`SYSTEM STOP`, `START`, `PAUSE`, `CANCEL`, and `REFRESH` provide a common interface for Kafka, RabbitMQ, NATS, S3Queue, AzureQueue, and refreshable materialized views. Append `ALL BACKGROUND` for server-wide scope, as in `SYSTEM STOP ALL BACKGROUND`.

### Bucket migration on ordered object queues

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`ALTER TABLE ... MODIFY SETTING buckets` with `s3queue_migrate_old_metadata_to_buckets = 1` raises `SUPPORT_IS_DISABLED` on Ordered `S3Queue` and `AzureQueue` tables created without `buckets`. Those tables already distribute files over `processing_threads_num` buckets.

### Dead-letter queue host names

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

26.10.13.11 adds the `hostname` column to `system.dead_letter_queue`, which lets queries group failed messages by server.

### Exclusive S3Queue mode

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

S3Queue accepts `SETTINGS mode = 'exclusive'` for high-throughput and self-hosted deployments.

### Experimental Kafka partition affinity

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `kafka_partition_shard_num` and `kafka_shard_count` on Kafka2 tables to assign disjoint sets of Kafka partitions to ClickHouse shards.

### FileLog and incomplete lines

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`FileLog` reads complete lines from an actively written file and waits for a terminating newline before reading the final line from its start.

### Keeper-backed Kafka lock polling

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The reloadable server setting `stream_kafka_locks_refresh_polls` controls how often Kafka tables with offsets in Keeper recheck their partition ownership. The interval was previously fixed at 15 polls.

### Malformed messages on Keeper-backed Kafka tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

For Kafka tables with `kafka_keeper_path`, the default error mode now blocks consumption on an unparseable message. Use `kafka_handle_error_mode = 'stream'`, `kafka_handle_error_mode = 'dead_letter_queue'`, or `kafka_skip_broken_messages` to continue past it.

### Materialized columns on message queue inserts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`INSERT` into a `NATS` or `RabbitMQ` table can use a schema with `MATERIALIZED` columns. The engines omit those columns from the outgoing messages.

### Message queue batch and consumer limits

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

For row-based `Kafka`, `NATS`, and `RabbitMQ` inserts, a zero value for the engine's `*_max_rows_per_message` setting raises `BAD_ARGUMENTS`, as does `output_format_avro_rows_in_file = 0` for Avro inserts. `CREATE TABLE` also requires `nats_num_consumers` and `rabbitmq_num_consumers` to be in the range 1–2147483647 and caps `nats_reconnect_wait` at 2147483647.

### NATS JetStream acknowledgements

*Batch: `26.7`.*

JetStream ingestion now acknowledges messages after a successful insert, giving at-least-once delivery. Enable `nats_commit_on_select` to acknowledge messages read by a direct `SELECT`, or `nats_wait_for_flush_interval` to keep a consumption cycle open for the full flush interval.

### Pausing message queue ingestion

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`disable_insertion_and_mutation` now blocks background consumption from Kafka, RabbitMQ, and NATS while allowing direct writes to external storage. Gated Kafka2, RabbitMQ, and NATS tables also skip consumer initialization for direct `SELECT`, and changes to `message_queue_disable_insertion` require a server restart.

### RabbitMQ producer connection reuse

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Set the RabbitMQ table's `rabbitmq_max_idle_producer_connections` above zero to keep idle producer connections and channels for reuse across inserts. The default is 0.

## PromQL, Prometheus, and TimeSeries

### Experimental Prometheus lookback override

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Pass `lookback_delta` as a Prometheus HTTP API query parameter to override the lookback window for an instant or range query.

### Experimental PromQL expressions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

PromQL now supports `clamp`, `clamp_min`, `clamp_max`, `round`, `changes`, `resets`, and `deriv`. Calendar functions such as `hour()` and `day_of_week()` accept no arguments and then use `vector(time())`.

### Experimental PromQL functions

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Supported functions now include `absent`, `count_values`, `sum_over_time`, `avg_over_time`, `count_over_time`, `min_over_time`, `max_over_time`, `present_over_time`, `absent_over_time`, `quantile_over_time`, and `predict_linear`. Support for `absent` and `count_values` includes range queries, and `count_values` supports `by` and `without`.

### Experimental PromQL identifier syntax

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

PromQL selectors accept quoted metric and label names, and aggregation grouping lists accept a trailing comma. For example, `sum by (job,) ({"http.requests", "service.name"="api"})` uses both forms.

### Experimental PromQL start and end modifiers

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

PromQL selectors can use `@ start()` and `@ end()` to evaluate at the start or end of the range query, as in `http_requests_total @ end()`.

### Experimental TimeSeries external targets

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`TimeSeries` no longer supports external target tables. Remove external target clauses and the associated `id_type` and `id_generator` settings from new definitions.

### Experimental TimeSeries recent samples

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Set `recent_samples_ttl_seconds` above zero to maintain a separate TTL-limited copy of samples, partitioned by `recent_samples_partition_by` with a daily default. PromQL queries within that TTL use the copy automatically unless `time_series_prefer_recent_samples_table` is disabled.

### Experimental TimeSeries schema

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

New TimeSeries tables default to `Tuple(UInt64, LowCardinality(UUID))` IDs (request the previous type with `TAGS INNER COLUMNS (id Tuple(UInt64, UUID))`) and record the schema version in the `version` engine setting, which PromQL checks. Update DDL to use `METRIC FAMILIES` and SQL references to use the outer `samples` column.

### Experimental TimeSeries series listing

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

The Prometheus HTTP API for `TimeSeries` supports `/api/v1/series` with `match[]` selectors plus optional `start`, `end`, and `limit`. Repeated `match[]` selectors return their union.

### initial PromQL support

*Batch: `25.1-25.12`; 25.8.*

Point the client at a time-series table with `SET promql_table_name = 'metrics', dialect = 'promql'` and run expressions such as `rate(ClickHouseProfileEvents_ReadCompressedBytes[1m])[5m:1m]`. The initial function support covers `rate`, `delta`, and `increase`, and SQL queries can use the `prometheusQuery` table function.

### Prometheus API errors and logging

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Pre-execution failures such as bad settings or authentication failures now return Prometheus JSON errors with an `errorType` matching the HTTP status. HTTP query endpoints use the PromQL expression for `system.query_log.log_comment` by default, and per-request messages and generated SQL are logged at `debug`.

### Prometheus federation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The Prometheus HTTP API supports `/federate` to let a Prometheus server scrape the latest samples for selected series from a `TimeSeries` table.

### Prometheus HTTP API endpoints

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`/api/v1/labels` and `/api/v1/label/<name>/values` return sorted unique label names or values and accept optional `match[]`, `start`, `end`, and `limit` parameters. The API also supports `/api/v1/metadata` for TimeSeries metadata and `/api/v1/format_query` to canonicalize a PromQL expression.

### Prometheus HTTP range query limit

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`/api/v1/query_range` rejects requests when `(end - start) / step` exceeds `promql_max_points_per_series`, which defaults to 11000. Set it to `0` to lift this HTTP-only limit.

### Prometheus remote-write batching

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Prometheus remote writes honor `async_insert`, which is enabled by default. A request is acknowledged after its data reaches all inner tables of the target `TimeSeries` table, and `async_insert=0` on the handler URL selects synchronous inserts.

### Prometheus remote-write flush timeouts

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

An asynchronous insert flush timeout on the Prometheus remote-write endpoint returns a retryable HTTP `503 Service Unavailable`.

### Prometheus tracing

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The metrics, remote-write, remote-read, and query HTTP handlers accept OpenTelemetry `traceparent` and `tracestate` headers. Their server spans appear in `system.opentelemetry_span_log`.

### PromQL and TimeSeries feature tier and settings

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

The TimeSeries engine, PromQL dialect, and `timeSeries*` aggregates now use the private preview tier. Use `enable_time_series_table` and `enable_time_series_aggregate_functions` in settings profiles. The former names `allow_experimental_time_series_table` and `allow_experimental_time_series_aggregate_functions` remain aliases.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`promql_evaluation_time` defaults to `auto` at every `compatibility` value.

### PromQL metric names and grouping modifiers (private preview)

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

Quote metric names such as `bool`, `group_left`, `group_right`, `on`, `ignoring`, and `atan2` in selectors. With `group_left` or `group_right` immediately before a parenthesized expression, supply an explicit label list, using `()` for an empty list.

```promql
{"bool"} + on (job) group_left() (b + c)
```

### Quoted PromQL grouping labels

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

PromQL accepts quoted label names in grouping modifiers, for example `sum by ("service.name") (http_requests_total)`.

### TimeSeries recent sample partitions (private preview)

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The default partition key of the inner recent-samples table is anchored to UTC, so it no longer follows the server time zone.

### TimeSeries target definitions (private preview)

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Use literal target table names in `SAMPLES`, `TAGS`, and `METRIC FAMILIES` clauses. Identifier query parameters such as `{t:Identifier}` now produce a syntax error.

## Workload scheduling and server operation

### Amazon MSK IAM authentication

*Batch: `26.7`.*

Set `kafka_sasl_mechanism = 'AWS_MSK_IAM'` on a Kafka table to authenticate to Amazon MSK using an IAM role.

### Background query errors

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

With `run_query_in_background = 1`, the client now receives errors raised before the query's main work starts, including missing grants, unknown tables, and invalid DDL arguments.

### Background work during graceful shutdown

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Graceful shutdown cancels running merges, mutations, and part fetches. With `shutdown_wait_backups_and_restores = 0`, `shutdown_wait_unfinished` bounds the wait for in-flight backups and restores, and new ones are refused once shutdown starts.

### binary output confirmation

*Batch: `25.1-25.12`; 25.1.*

The client prompts before writing binary formats such as Parquet directly to a terminal. Declining suppresses the output, and `INTO OUTFILE` or shell redirection sends it to a file.

### Command-line configuration overrides

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

Overrides after `--` apply even if the configuration file omits the corresponding section. For example, `clickhouse-server -- --merge_tree.max_suspicious_broken_parts=7` applies the value without a `<merge_tree>` section.

### Connection pool waiting and replica timeouts

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

`connection_pool_max_wait_ms = 0`, the default, waits indefinitely for a free connection when the pool is full.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

A positive `connection_pool_max_wait_ms` now expires per replica while waiting for a free connection. A timeout tries the remaining replicas before reporting `ALL_CONNECTION_TRIES_FAILED`. The wait also responds to `KILL QUERY` and to `max_execution_time` with `timeout_overflow_mode = 'throw'`.

### CPU accounting for constrained containers

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`CGroupMaxCPU` reports the smaller of the CPU quota and the effective cpuset size. With an effective cpuset and no quota, it reports the cpuset size and the normalized CPU time metrics `CGroupUserTimeNormalized` and `CGroupSystemTimeNormalized` are available.

### CPU slot parking

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

The preemptive CPU scheduler enables `cpu_slot_parking` by default, releasing slots during I/O waits or idle periods and reacquiring them on wake. With parking active, a workload can briefly exceed its CPU concurrency limit between scheduler checks, and setting `cpu_slot_parking = 0` disables parking.

### Database resolution for cluster-wide commands

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

Table-scoped `SYSTEM` commands, `BACKUP`, `RESTORE`, and row policy DDL with `ON CLUSTER` resolve unqualified tables in the issuing session's current database on clusters without `default_database` on their addresses. For cluster backups and restores, qualify the table name when the cluster has a mix of addresses with and without `default_database`.

### Default cluster with built-in configuration

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

A server started without a config file now has a single-node `default` cluster. Queries such as `SELECT * FROM cluster('default', system.one)` work with the built-in configuration.

### Distributed insert spool recovery

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

With `background_insert_split_batch_on_failure`, split background batches retain unsent `Distributed` spool files for retry after transient errors. Recovery also preserves unsent files when an older server quarantined a later file in the same batch into `broken/`.

### Distributed shard error handling

*Batch: `26.7`.*

With `skip_unavailable_shards` enabled, `skip_unavailable_shards_mode` controls which remote exceptions can be skipped. Set it on a query or on the `Distributed` engine.

### Exit status for executable sources

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

With `check_exit_code = 1`, `Executable`, `ExecutablePool`, and `executable(...)` check the command's exit status only when the query reads the output to the end. A query that stops reading early, such as a `LIMIT` query, skips the check.

### Filesystem cache download timeout

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Set `filesystem_cache_wait_for_concurrent_download_timeout_milliseconds` to limit how long a reader waits for a chunk being downloaded by another reader. The timeout applies individually to each buffer-sized chunk.

### Filesystem read method fallback

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

At startup, the server checks support for `preadv2` with `RWF_NOWAIT`. If an older kernel or container seccomp profile blocks it, the default `local_filesystem_read_method` becomes `pread`, and the server logs the reason.

### Local disk startup failures

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

If a local disk directory cannot be created, the server reports the disk as broken and continues startup.

### Native LZ4 decoder selection

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Use `use_lz4_library_decompression = 1` for library decoding of `LZ4` and `LZ4HC` blocks or set it to `0` for the adaptive decoder.

### Native query cancellation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Cancelling a native-protocol query or disconnecting marks it as cancelled in the process list and propagates cancellation to remote work. `KILL QUERY` and `max_execution_time` can also stop a MergeTree insert during a block write and stop `SYSTEM SYNC REPLICA` or `OPTIMIZE` while waiting on replication.

### Object storage connection diagnostics

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

`system.blob_storage_log` exposes the connection behind each request through `connection_id`, `connection_local_port`, `connection_socket_inode`, `connection_requests`, `connection_age_microseconds`, and `connection_idle_microseconds`.

### Optional server startup checks

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

Enable the server setting `quick_startup` to skip optional startup work, including executable memory locking and remapping, the executable integrity check, and environment checks.

### Per-query filesystem cache alignment

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`filesystem_cache_boundary_alignment` now applies to disk reads per query. A value of `0` uses the cache's configured `boundary_alignment` for disk reads and disables alignment for non-disk reads.

### Persistent local data directory

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Without `--path`, `clickhouse-local` keeps data between runs in `$XDG_DATA_HOME/clickhouse-local` on Linux, using `~/.local/share/clickhouse-local` when `XDG_DATA_HOME` is unset, and in `~/Library/Application Support/clickhouse-local` on macOS. Use `--tmp` for a fresh directory that is removed on exit or separate `--path` directories for concurrent persistent instances.

### Plain-rewritable disk metadata snapshots

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

A writer publishes its metadata snapshot at `__meta/snapshot.bin` for read-only disks on the same location to load at startup and on refresh. The disk settings `metadata_snapshot_enabled` and `metadata_snapshot_write_delay_ms` control this behavior.

### Queries that outlive the connection

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

With `run_query_in_background = 1`, the server immediately returns an empty result and continues executing the query even if the client disconnects. Use the query ID in `system.processes` and `system.query_log` to track work such as `INSERT SELECT`, since the result is discarded.

### QueryRunner table engine

*Batch: `26.7`.*

Insert records representing SQL queries into a `QueryRunner` table to execute those queries, for cases such as asynchronous runs or batches of generated SQL.

### Quota intervals without commas

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`CREATE QUOTA` and `ALTER QUOTA` apply every `FOR INTERVAL` block even when the separating commas are omitted.

```sql
CREATE QUOTA request_limits
    FOR INTERVAL 1 HOUR MAX QUERIES = 100
    FOR INTERVAL 1 DAY MAX QUERIES = 1000;
```

### Retry interval for undecided parallel-replica plans

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

With `automatic_parallel_replicas_mode = 1` in 26.10.10.3, the next execution retries immediately after the first undecided plan build. If the choice remains undecided, it retries every `automatic_parallel_replicas_undecided_retry_after_executions + 1` executions, with a default interval of 10 executions.

### Runtime reloads for background pool increases

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

`SYSTEM RELOAD CONFIG` applies increases to `background_message_broker_schedule_pool_size` and other `background_*_schedule_pool_size` settings to running pools, including those used by `Kafka`, `RabbitMQ`, `NATS`, and `FileLog` consumers.

### SSH key discovery

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Pass `clickhouse-client --host db.example --ssh-key-file` with no value for the last flag to discover host identities in `~/.ssh/config`, default identity files, and keys from `ssh-agent`. Agent-backed authentication needs no passphrase in the client.

### Standard input with INSERT FROM INFILE

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`INSERT ... FROM INFILE` in `clickhouse-client` and `clickhouse-local` reads only the named file and leaves piped standard input unused.

### Startup query waiting limit

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

The server enforces `max_waiting_queries` for queries waiting on asynchronous table or database loading or distributed DDL worker startup. Excess queries receive `TOO_MANY_SIMULTANEOUS_QUERIES`, and the `WaitingQuery` metric counts current waiters.

### Unused data directory cleanup

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

26.8.45.6 LTS, 26.9.37.5 stable, and 26.10.11.12 stable leave unused directories in `store/` untouched. The server settings `database_catalog_unused_dir_hide_timeout_sec`, `database_catalog_unused_dir_rm_timeout_sec`, and `database_catalog_unused_dir_cleanup_period_sec` are obsolete and have no effect.

### WebAssembly UDF buffers

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Input blocks that exceed guest memory are split into smaller batches, with `webassembly_udf_input_split_memory_ratio` controlling the share of linear memory per call. With `BUFFERED_V1`, a nonempty result buffer must have a nonzero data pointer.

### WebAssembly UDFs

*Batch: `26.3-26.6`; 26.3.*

Enable experimental WebAssembly UDFs in a server configuration fragment. Query `system.webassembly_modules` to inspect registered modules.

```xml
<clickhouse>
    <allow_experimental_webassembly_udf>true</allow_experimental_webassembly_udf>
    <webassembly_udf_engine>wasmtime</webassembly_udf_engine>
</clickhouse>
```

### Workload admission waiting and execution timeout

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`workload_admission_timeout_ms` limits the time a query waits for its workload query slot and memory reservation. The default `0` allows an unbounded wait.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`max_execution_time` excludes time spent waiting for workload admission. Set `workload_admission_timeout_ms` to bound that wait separately.

### workload memory reservations

*Batch: `26.3-26.6`; 26.6.*

Create a `MEMORY RESERVATION` resource to manage memory with the workload scheduler. Set `max_memory` on a workload and route queries to it with the `workload` query setting.

```sql
CREATE RESOURCE memory (MEMORY RESERVATION);
CREATE WORKLOAD all;
CREATE WORKLOAD reports IN all SETTINGS max_memory = '20G';
SELECT count() FROM numbers(10) SETTINGS workload = 'reports';
```

### Workload scheduling for metadata statements

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Metadata-only operations such as `DROP`, `RENAME`, `GRANT`, and schema-only `ALTER` bypass workload admission and CPU and I/O scheduling. Server-wide query admission enforces `max_concurrent_queries*` for these statements.
