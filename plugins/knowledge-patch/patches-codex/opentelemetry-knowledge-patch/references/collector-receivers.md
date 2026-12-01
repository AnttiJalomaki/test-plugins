# Collector Receivers

## Component IDs and support

### JMX receiver removal[^b2]

Collector Contrib removes the `jmx` receiver code. Update builds and pipelines that still depend on that receiver before upgrading.

### SignalFx receiver removal[^b14]

Contrib 0.165.0 removes the SignalFx receiver. Move ingest to the OTLP receiver and update the sending clients and pipeline references.

## OTLP ingestion

### OTLP receiver HTTP error status[^b6]

In Collector 0.162.0, the OTLP receiver preserves the original HTTP error status when the request has an unsupported or malformed `Content-Type`. For example, an authentication error still returns HTTP 401.

### Invalid UTF-8 at the OTLP receiver[^b12]

In Collector 0.166.0, `--feature-gates=receiver.otlp.rejectInvalidUTF8` rejects invalid spans, data points, log records, and profiles and reports them through OTLP partial success counts. An invalid string in the shared profiles dictionary rejects every profile in the request.

Use `--feature-gates=receiver.otlp.sanitizeInvalidUTF8` to replace runs of invalid bytes with U+FFFD and forward the whole request. Rejection takes precedence when both gates are active.

## Prometheus scraping

### Prometheus receiver scope attributes[^b7]

In 0.162.0, the Prometheus receiver reads scope attributes from `otel_scope_`-prefixed metric labels and converts `otel_scope_info` as an ordinary metric. The `receiver.prometheusreceiver.IgnoreScopeInfoMetric` gate becomes permanent and is scheduled for removal in 0.164.0.

### Simple Prometheus receiver TLS and support[^b9]

In 0.163.0, `prometheus_simple` returns to beta and removes `tls_enabled` and `tls_config`. Move `ca_file`, `cert_file`, `key_file`, and `insecure_skip_verify` under `tls`. In 0.164.0, `tls` also takes effect for inline `ca_pem`, `cert_pem`, `key_pem`, `server_name_override`, `min_version`, and `max_version`.

### Simple Prometheus receiver scrape options[^b9]

In 0.163.0, `prometheus_simple` validates that `endpoint` is set and `collection_interval` is positive. In 0.164.0, `headers` and `proxy_url` take effect, reserved header names and credentials in `proxy_url` are rejected, and `timeout` sets the scrape timeout up to `collection_interval`.

### Prometheus receiver target labels[^b14]

In Contrib 0.165.0, scraped `__scheme__` and `__metrics_path__` sample labels are retained as datapoint attributes. Enable the separate alpha gate `receiver.prometheus.UseTargetUrlForServerAddress` to derive `server.address`, `server.port`, and `url.scheme` from the post-relabeling `__address__` and `__scheme__` target labels.

### Prometheus receiver OpenMetrics 2.0[^b14]

In Contrib 0.166.0, enable the alpha `receiver.prometheus.EnableOpenMetrics2` gate to opt in to experimental OpenMetrics 2.0 scraping. Use `scrape_protocols: [OpenMetricsText2.0.0]` to request that protocol.

### Simple Prometheus receiver scrape defaults[^b14]

In Contrib 0.166.0, `prometheus_simple` falls back to Prometheus text when the target omits `Content-Type`, follows redirects, requests gzip, and enables HTTP/2. Supply `endpoint` as a host and optional port since schemes and paths fail validation.

## Prometheus Remote Write ingestion

### Prometheus Remote Write receiver resource cache[^b9]

In 0.164.0, set `resource_cache_size` to control the number of job/instance pairs cached by the `prometheus_remote_write` receiver. The default is `1000`. Monitor evictions with `otelcol_receiver_prometheusremotewrite_resource_cache_evictions`.

### Prometheus Remote Write receiver HTTP requests[^b14]

In Contrib 0.166.0, Remote Write 2.0 requires POST and validates the `Content-Type` and its `mode` parameter. `compression_algorithms` defaults to `["snappy"]`, which accepts block Snappy and rejects framed Snappy with HTTP 400. Explicitly enable `x-snappy-framed` for framed streams or list other encodings as needed. HTTP 415 responses advertise supported encodings or content types via `Accept-Encoding` or `Accept`.

### Prometheus Remote Write receiver series validation[^b14]

Contrib 0.166.0 treats empty label values as absent and refuses series with empty label names. For Remote Write 2.0 it returns HTTP 400 for invalid payload data such as non-UTF-8 symbol references, metadata-only entries, or invalid exemplar label references, and can still forward valid translated metrics from a partially invalid request. Decode and downstream consumer errors report zero items written, and `X-Prometheus-Remote-Write-Exemplars-Written` excludes refused series and dropped native histograms.

### Prometheus Remote Write receiver native histograms[^b14]

Contrib 0.165.0 drops float-flavored native histograms and derives the OTLP point count from the translated buckets. The receiver counts dropped classic histogram and summary series in `otelcol_receiver_prometheusremotewrite_dropped_series` and counts their samples in the samples-written header. The receiver reports HTTP 400 for bucket or bound errors also rejected by Prometheus validation. In 0.166.0, a native histogram whose first bucket span begins at the minimum int32 offset also triggers HTTP 400.

### Prometheus Remote Write receiver job mapping[^b14]

In Contrib 0.166.0, enable the alpha `receiver.prometheus_remote_write.disableJobSplit` gate to put the entire `job` label into `service.name`. For example, `payments/api` stays `payments/api`.

## Kafka ingestion

### Kafka receiver tracing and shutdown[^b7]

In 0.162.0, the Kafka receiver uses `service.telemetry.traces.propagators` to link receive spans to the context in record headers. Cancelled or undelivered records are eligible for redelivery after shutdown, including when `message_marking.on_error` or `message_marking.on_permanent_error` is enabled.

### Kafka receiver partition processing[^b9]

In 0.163.0, `partition_processing.max_in_flight.records` enables concurrent processing within one partition. Above one record, marking always happens after processing, even with `message_marking.after: false`. In 0.164.0, `max_in_flight.window: cross_fetch` lets workers draw concurrent records from multiple fetches and `max_in_flight.bytes` caps their bytes. Use `max_prefetch.bytes` for fetched batches awaiting processing and migrate `max_buffered_batches` to `max_prefetch.batches` before 0.166.0.

```yaml
partition_processing:
  max_in_flight:
    records: 4
    window: cross_fetch
  max_prefetch:
    batches: 8
```

### Kafka receiver encodings[^b9]

In 0.164.0, migrate the Kafka receiver's built-in `jaeger_proto` and `jaeger_json` encodings to the Jaeger encoding extension and its built-in `json` logs encoding to the `json_log_encoding` extension. The JSON Log Encoding extension now sets the observed timestamp at decode time.

### Kafka Metrics client gate[^b14]

Contrib 0.165.0 removes the stable `receiver.kafkametricsreceiver.UseFranzGo` gate. Remove it from the Collector's feature flags.

## Kubernetes and host metrics

### Host Metrics CPU scraper defaults[^b2]

The `hostmetrics` CPU scraper aggregates `system.cpu.time` and `system.cpu.utilization` across logical CPUs by default and enables `system.cpu.logical.count`. This configuration restores per-CPU series and disables the count metric.

```yaml
receivers:
  hostmetrics:
    scrapers:
      cpu:
        metrics:
          system.cpu.time:
            attributes: [cpu, state]
          system.cpu.utilization:
            attributes: [cpu, state]
          system.cpu.logical.count:
            enabled: false
```

### Host Metrics Process scraper migration[^b7]

Enable `scraper.process.EmitV1SystemConventions` to add the new Process semantic-convention metrics and attributes, and also enable `scraper.process.DontEmitV0SystemConventions` to switch off the old schema.

### Kubelet Stats CPU measurement default[^b7]

In 0.161.0, Kubelet Stats computes usage and derived utilization from CPU time deltas between scrapes by default, so these series start on the second scrape. Use `--feature-gates=-receiver.kubeletstats.cpuUsageScrapeBased` for the previous kubelet-reported usage.

### Kubelet Stats node-relative utilization deprecations[^b7]

Contrib 0.162.0 deprecates `k8s.pod.cpu.node.utilization`, `k8s.pod.memory.node.utilization`, `k8s.container.cpu.node.utilization`, and `k8s.container.memory.node.utilization`.

### Kubernetes Objects informer[^b9]

In 0.164.0, enable `receiver.k8sobjects.useInformerObserver` to opt in to an informer-based observer for `k8s_objects`.

### Kubelet Stats receiver schema[^b9]

In 0.163.0, opt in to node PID metrics `k8s.node.pid.limit` and `k8s.node.pid.usage`. In 0.164.0, `kubelet_stats` removes the deprecated resource attributes `aws.volume.id`, `fs.type`, `gce.pd.name`, `glusterfs.endpoints.name`, `glusterfs.path`, and `partition`, and promotes `container.cpu.time` to beta.

### Docker Stats receiver label migration[^b14]

In Contrib 0.166.0, use `container_labels_to_resource_attributes` in place of the deprecated `container_labels_to_metric_labels`. Matching container labels appear as `container.label.<key>` resource attributes.

### Kubernetes Cluster receiver container metrics[^b14]

In Contrib 0.166.0, the Kubernetes Cluster receiver can opt in to `k8s.container` metrics for sidecar, init, and ephemeral containers. Since 0.165.0, `container.image.name` and `container.image.tag` come from the pod spec image, so they can change for images without a fully qualified registry.

### Kubelet Stats receiver CPU metrics[^b14]

In Contrib 0.166.0, `k8s.pod.cpu.time` and `k8s.node.cpu.time` reach beta and align with Semantic Conventions 1.44.0. Enable the alpha `receiver.kubelet_stats.cpuUtilizationRounding` gate to round pod and container node, request, and limit CPU utilization to the precision supported by the underlying nanocore measurements.

### Kubelet Stats receiver container memory instruments[^b14]

In Contrib 0.166.0, enable `receiver.kubelet_stats.EmitV1K8sConventions` and `receiver.kubelet_stats.DontEmitV0K8sConventions` to switch `container.memory.usage`, `container.memory.available`, `container.memory.rss`, and `container.memory.working_set` to UpDownCounters.

### Kubernetes Events and Objects watch recovery[^b14]

In Contrib 0.166.0, both receivers restart closed watches with backoff and reuse the persisted resource version until it expires. Non-410 watch errors go to the Collector log instead of the telemetry pipeline.

### Hardware scraper temperature metrics[^b14]

Contrib 0.166.0 adds the Hardware scraper for Linux temperature metrics from `hwmon`.

## File and system logs

### File Log ordering[^b1]

Set `ordering_criteria.top_n` to `0` to match all files or `1` to keep only the highest-priority file. The opt-in `filelog.requireExplicitTopN` feature gate turns an omitted `top_n` into a startup error when `ordering_criteria.sort_by` is configured, replacing the implicit fallback to one file.

### Journald receiver original records[^b2]

Set `include_log_record_original: true` on `journald` to attach the raw `journalctl` record as `log.record.original`.

### Journald semantic-convention mapping[^b7]

Set `convert_to_semantic_conventions: true` on `journald` to map known journal fields to OpenTelemetry attributes.

### File Log storage checkpoints[^b9]

In 0.164.0, `file_log` always writes protobuf checkpoints. Existing JSON checkpoints are loaded and rewritten as protobuf on the next save. Remove any flag disabling `filelog.protobufCheckpointEncoding` before upgrading, and remove references to the gate entirely before 0.165.0.

### UDP Log receiver reverse DNS[^b14]

In Contrib 0.165.0, set `resolve_names: false` on the UDP Log receiver to skip reverse DNS lookups when network attributes are enabled.

### Syslog receiver RFC 3164 timestamp parsing[^b14]

In Contrib 0.166.0, set `allow_rfc3339_timestamp: true` on the Syslog receiver to accept RFC 3339 timestamps in RFC 3164 records, or `allow_second_fractions: true` for fractional seconds.

## Cloud receivers

### Lambda log subscription identity[^b1]

The built-in AWS Lambda receiver decoder sets `aws.log.subscription_filter.names` on the resource when the CloudWatch Logs event includes subscription filters. This identifies sources when several log groups feed one function.

### S3 receiver day partitions[^b7]

The `aws_s3` receiver supports day-sized collection slices when the partition format omits hours and minutes.

### Cloudflare receiver request size[^b7]

For gzip-encoded requests, the Cloudflare receiver applies `max_request_body_size` to the decompressed body and returns HTTP 422 when that limit is exceeded.

### Google Cloud Spanner receiver label types and privacy[^b9]

The `google_cloud_spanner` receiver adds `int_slice` for optimizer version labels in 0.163.0 and `date` and `timestamp` label value types in 0.164.0. Use `hide_split_stats_keys` to mask `split_start` and `split_limit` in top split statistics, and `hide_client_ip_address` to mask `client_ip_address` in oldest-active-query metrics.

### CloudWatch receiver log checkpoints[^b9]

In 0.164.0, `aws_cloudwatch` persists acknowledged log checkpoints when storage is enabled, so failed polls can resume from the unread logs after restart.

### Spanner receiver transaction and lock labels[^b14]

In Contrib 0.165.0, `operations_by_table_json_string` uses the `operations_by_table_json` value type and formats operations as `{table_name,insert_or_update_count,insert_or_update_bytes}`. The `sample_lock_requests` label reads `SAMPLE_LOCK_REQUESTS_JSON_STRING` for compatibility with GoogleSQL and PostgreSQL.

### Spanner receiver split and query statistics[^b14]

In Contrib 0.165.0, `user_split_points/split_points_count` reports `table_name`, `index_name`, `initiator`, `split_key`, and `expire_time`. Use `hide_split_stats_keys` to mask `split_key` and `truncate_text` to limit the query text on `oldest_active_queries`. Active partitioned DML statistics include `num_partitions_total`, `num_partitions_complete`, `num_trivial_partitions_complete`, and `rows_processed`.

### Cloud Monitoring receiver distributions[^b14]

In Contrib 0.165.0, the Cloud Monitoring receiver converts `CUMULATIVE` metrics with value type `DISTRIBUTION` to cumulative histograms, preserving distribution sums.

### AWS S3 receiver decoding limits[^b14]

In Contrib 0.166.0, `s3downloader.max_unmarshal_size` defaults to 256 MiB of decompressed data for non-streaming decoders. Raise the limit for larger objects or configure a streaming log or metric encoding extension to decode batches incrementally.

### AWS S3 receiver compression and message visibility[^b14]

In Contrib 0.166.0, set `s3downloader.decompression` for compressed objects whose keys lack a `.gz` or `.zst` suffix. Set `sqs.visibility_timeout_seconds` to opt in to SQS message visibility-timeout renewal.

### Azure Monitor receiver metric units[^b14]

Contrib 0.166.0 converts Azure Monitor metric units to UCUM, such as `Bytes` to `By`.

### CloudWatch receiver delayed log polling[^b14]

In Contrib 0.166.0, set `logs.delay` to end each polling window before the current time, so events that appear late can be read in a later poll.

### CloudWatch receiver leader election[^b14]

In Contrib 0.166.0, configure `k8s_leader_elector` to let replicas share a CloudWatch receiver configuration without duplicate API calls. Log collection with leader election requires shared `storage`, such as `redis_storage`.

### AWS X-Ray receiver HTTP attributes[^b14]

In Contrib 0.166.0, the beta gates `receiver.awsxray.EmitV1HttpConventions` and `receiver.awsxray.DontEmitV0HttpConventions` default to enabled. Spans use `http.request.method`, `url.full`, `client.address`, and `http.response.status_code`. Disable the gates to restore the previous attributes.

## Database query events and identity

### Database query text normalization[^b1]

The Oracle DB and SQL Server top-query and query-sample collectors normalize obfuscated `db.query.text`, which can change downstream query signatures. Oracle strips comments and trailing terminators while preserving identifier quotation and extracting `db.query.comment_tags` from the raw query, while SQL Server strips comments and aliases and returns an empty string for comment-only statements.

### Database receiver query plan events[^b7]

Enable the opt-in `db.server.query_plan` event alongside `db.server.top_query` in Oracle DB, PostgreSQL, or SQL Server to route query plans separately. PostgreSQL moves `postgresql.query_plan` off `db.server.top_query` when enabled, and SQL Server moves `sqlserver.query_plan` to the separate event and correlates it with `sqlserver.query_hash` plus `sqlserver.query_plan_hash`.

### Oracle DB and SQL Server procedure statistics[^b7]

Both database receivers add the opt-in `db.server.top_procedure` event, collecting procedure deltas and ranking by recent elapsed time. Correlate with query events using `oracledb.procedure_id` or `sqlserver.procedure_id`, and grant `VIEW ANY DEFINITION` for SQL Server collection.

```yaml
top_procedure_collection:
  max_procedure_sample_count: 100
  top_procedure_count: 10
  collection_interval: 60s
```

### Database receiver endpoint attributes[^b7]

MySQL and Oracle DB emit `server.address` and `server.port` by default, and PostgreSQL emits them regardless of `receiver.postgresql.useOTelSemconv` in 0.162.0. All three use the Collector host name as `server.address` for loopback connections.

### SQL Server receiver endpoint attributes[^b7]

Read `server.address` and `server.port` from the resource, as 0.161.0 removes them from `db.server.top_query` log attributes and removes `receiver.sqlserver.RemoveServerResourceAttribute`. For loopback targets, `server.address` uses the Collector host name.

### Database query sample waits and context[^b14]

In Contrib 0.165.0, `db.server.query_sample` gains `mysql.wait_event.type` and `mysql.wait_event.name` in MySQL, `oracledb.wait.start_time` in Oracle DB, and `postgresql.backend.type` in PostgreSQL. PostgreSQL also reads trace context from a SQLCommenter `traceparent` in the query, with a `traceparent` in `application_name` taking precedence.

## MySQL

### MySQL receiver metrics[^b1]

The MySQL receiver adds opt-in `mysql.file.open`, `mysql.table.open`, and `mysql.thread.slow_launch` metrics, along with metrics for replica threads, open temporary tables, and InnoDB I/O and pending operations. `mysql.commands` now includes `alter_table`, `create_index`, `create_table`, and `optimize`.

### MySQL receiver resource identity[^b2]

The MySQL receiver adds `service.instance.id` to metrics and logs by default using a deterministic UUID v5 derived from the endpoint. Use `resource_attributes` to enable or override `service.name` (whose default value is `unknown_service:mysql`) and `service.namespace`, both disabled by default.

### MySQL receiver query plan events[^b7]

Enable `db.server.query_plan` alongside `db.server.top_query` or `db.server.query_sample` to move MySQL execution plans to separate records. The query events retain `mysql.query_plan.hash` for correlation.

### MySQL receiver IAM authentication[^b7]

The MySQL receiver supports AWS IAM authentication in 0.161.0.

### MySQL receiver blocker attributes[^b14]

In Contrib 0.166.0, `db.server.query_sample` can expose concurrent InnoDB row-lock blockers through `mysql.blocking.blocker.details` and `mysql.blocking.blocker.count`.

### MySQL receiver auto-increment metrics[^b14]

Contrib 0.166.0 adds `mysql.table.auto_increment.limit`, `mysql.table.auto_increment.usage`, and `mysql.table.auto_increment.utilization` to track how close an auto-increment column is to its integer limit.

## PostgreSQL

### PostgreSQL receiver resource model[^b2]

Enable `receiver.postgresql.useOTelSemconv` for one resource per server with `server.address`, `server.port`, and a UUID v5 `service.instance.id`. The gate adds the metric attributes `db.namespace`, `db.collection.name`, and `postgresql.index.name` and is mutually exclusive with `receiver.postgresql.separateSchemaAttr`.

### PostgreSQL receiver query and metric semantics[^b7]

The top-query and query-sample collectors honor `exclude_databases`. The opt-in `postgresql.database.locks` metric includes non-relation locks with an empty `relation` attribute, and `postgresql.table.size` includes indexes and TOAST data.

### PostgreSQL receiver connection and timeout[^b9]

In 0.163.0, set `connect_database` to choose the database used for cluster-wide statistics. The scrape `timeout` defaults to `60s`. Set a longer duration for slower scrapes, or `timeout: 0` to restore unbounded scrapes.

### PostgreSQL receiver query user ID[^b9]

In 0.163.0, `db.server.top_query` and `db.server.query_plan` add `postgresql.userid`. Query counter deltas remain continuous when a role is renamed because the receiver now uses the user ID as its identity.

## Oracle Database

### Oracle tablespace and wait-event telemetry[^b1]

The three tablespace health metrics are opt-in, and enabling `oracle.db.pdb` on CDB-root connections keeps same-named tablespaces in different PDBs distinct. Session wait sample events now include the wait-event timeout count.

### Oracle DB collection scope[^b7]

The Oracle DB receiver adds opt-in `oracledb.asm.disk_group.*` and `oracledb.asm.disk.*` metrics via the regular RDBMS connection and collects system and resource limit metrics on direct PDB connections in 0.162.0. With CDB-root connections, grants on `CDB_PROCEDURES` and `CDB_OBJECTS` enable container-qualified procedure and object metadata.

### Oracle DB receiver Kerberos[^b9]

In 0.163.0, set `auth_type: kerberos` on `oracledb` and supply credentials in the `kerberos` block. The receiver supports keytab, credential-cache, and password authentication.

## SQL Server and SQL Query

### SQL Server connection pooling[^b1]

The SQL Server receiver shares one pool across the scrapers of each metrics or logs receiver instance, with default `max_open` and `max_idle` derived from the scraper count. Tune those and the optional `max_lifetime` and `max_idle_time` in `connection_pool`, for example `connection_pool: {max_open: 8, max_idle: 4}`.

### SQL Server lock timeout metric[^b2]

Opting in to `sqlserver.lock.timeout.rate` now emits two points per scrape, distinguished by the required `sqlserver.lock.timeout.type` attribute with values `all` and `nonzero`.

### SQL Server index metrics[^b2]

Collecting the opt-in `sqlserver.index.fragmentation`, `sqlserver.index.page.count`, `sqlserver.index.size`, `sqlserver.index.page.utilization`, and `sqlserver.index.record.count` metrics requires `CONNECT ANY DATABASE` and `VIEW ANY DEFINITION` in addition to the existing direct-connection permissions.

### SQL Server receiver ID and database dimensions[^b9]

In 0.163.0, update receiver and pipeline references to `sql_server`. `sqlserver` is a deprecated alias. For direct connections, `sqlserver.database.backup_or_restore.rate` is now emitted per `sqlserver.database.name` without an unlabeled aggregate, so aggregate across database names for an instance-wide rate.

### SQL Server receiver metric values[^b9]

In 0.163.0, `sqlserver.session.duration` reports whole seconds since login. On direct connections, performance counter rate metrics report per-second rates and `sqlserver.page.buffer_cache.free_list.stalls.rate` changes to double. Rate series calculated from counter differences start on the second scrape.

### SQL Server receiver tempdb metrics[^b9]

In 0.164.0, enable `sqlserver.tempdb.file.size` and `sqlserver.tempdb.allocation.waiters.count` to collect tempdb file sizes and allocation waiter counts.

### SQL Server receiver procedure DDL[^b9]

In 0.164.0, `db.server.procedure_definition` captures the DDL of stored procedures observed in `db.server.top_procedure`.

### SQL Server receiver database selection[^b14]

In Contrib 0.165.0, `databases` and `exclude_databases` limit the databases reported by the SQL Server receiver's metrics and events.

### SQL Query receiver scrape interval[^b14]

In Contrib 0.166.0, `sql_query` defaults to a 60-second collection interval. Set `collection_interval: 10s` to retain the previous cadence.

### SQL Server receiver Resource Governor metrics[^b14]

In Contrib 0.166.0, `sqlserver.lock.wait.count` adds `sqlserver.workload_group.name` and `sqlserver.memory.usage` adds `sqlserver.resource_pool.name`. Enable `sqlserver.thread_pool.task.count` to track scheduler task queueing.

### SQL Server receiver query wait timestamps[^b14]

In Contrib 0.166.0, the `db.server.query_sample` event adds `sqlserver.wait.start_time` for the current wait's start timestamp.

## MongoDB and Elasticsearch

### Elasticsearch receiver cluster collection[^b7]

Set `cluster_stats_master_only: true` or `index_stats_master_only: true` to restrict the respective scrapes to the elected master when collecting from several nodes, and enable `elasticsearch.cluster.uuid` under `resource_attributes` to distinguish same-named clusters. In 0.162.0, `elasticsearch.index.shards.size` includes `aggregation: primary_shards` alongside `aggregation: total`.

### MongoDB receiver replica sets[^b7]

The MongoDB receiver connects to discovered secondaries using the configured TLS settings. It adds opt-in topology and oplog metrics on replica set members and the opt-in `db.system.version` resource attribute.

### MongoDB receiver endpoint identity[^b9]

In 0.163.0, loopback nodes use the Collector host name for `server.address` and to seed `service.instance.id`. `server.port` is enabled by default. Set `resource_attributes.server.port.enabled: false` to omit it.

### MongoDB receiver operation latency[^b9]

In 0.164.0, the opt-in `mongodb.operation.latency.time` becomes a monotonic cumulative sum. The receiver adds opt-in `mongodb.operation.latency.count` and `mongodb.query_executor.collection_scan.non_tailable.count`.

## Network and webhook ingestion

### DNS Check receiver[^b1]

The `dns_check` receiver now performs DNS checks and emits metrics and resource attributes.

### Webhook Event receiver signature verification[^b2]

The `webhook_event` receiver supports HMAC signature verification on incoming webhook requests.

### TLS Check receiver certificate coverage[^b7]

Set `scrape_all_certs: true` to check all certificates found on an endpoint or in a PEM file. Use the `tlscheck.x509.fingerprint` metric attribute to distinguish certificates.

### Splunk HEC receiver deadlines and timestamps[^b7]

During an active request-body transfer, `splunk_hec` treats its response write timeout as an idle timeout and gives the downstream consumer a fresh timeout window after reading the body. The receiver sets `ObservedTimestamp` to receipt time for both raw and event logs.

### gNMI receiver[^b9]

Contrib 0.164.0 introduces the `gnmi` receiver.

### SNMP receiver GETBULK and empty attributes[^b9]

In 0.164.0, tune `max_repetitions` (default `25`) for GETBULK requests when responses hit MTU limits. Indexed attributes with an empty value now yield a datapoint with an empty attribute. Missing rows are scrape errors.

### YANG gRPC receiver security settings[^b9]

In 0.163.0, `yang_grpc` enforces `security.allowed_clients` and `security.rate_limiting` on `MdtDialout` streams.

### Datadog receiver v1 traces[^b14]

In Contrib 0.166.0, the receiver accepts v1-format traces from the agent at `/api/v0.2/traces`. Set `traces.enable_v1_endpoint: true` to also accept them at `/v1.0/traces`. Sending traces to the receiver as an additional agent endpoint no longer requires `disable-convert-traces`.

### Fluent Forward receiver connection limit[^b14]

Contrib 0.166.0 makes the Fluent Forward connection limit configurable via `max_connections`. The default is 100.

### SNMP receiver trap logs[^b14]

Contrib 0.166.0 adds opt-in SNMP trap reception over UDP on a logs pipeline. Logs support is in development and SNMPv3 informs are unsupported.

### Webhook Event receiver FIPS validation[^b14]

In Contrib 0.166.0, FIPS 140-3 mode requires `hmac_signature.secret` to be at least 14 bytes. A shorter key fails configuration validation at startup.

## Other infrastructure receivers

### Apache receiver metric migration[^b1]

Enable `receiver.apache.enableNewFormatMetrics` to emit both schemas, then also enable `receiver.apache.disableOldFormatMetrics` to emit only the new schema. Update queries for these changes.

- `apache.current_connections` → `apache.connection.active`
- `apache.connections.async` → `apache.connection.status`, with `apache.connection.state` replacing `connection_state`
- `apache.requests` → `apache.request.count`
- `apache.scoreboard` → `apache.worker.status`, with `apache.worker.state` replacing `state`
- `apache.workers` → `apache.worker.active` and `apache.worker.idle`
- On `apache.cpu.time`, `level` → `apache.process.level` and `mode` → `cpu.mode`

### Apache receiver rates and worker limit[^b1]

The Apache receiver adds `apache.request.rate`, opt-in `apache.traffic.rate`, and `apache.worker.limit`, which is a cumulative UpDownCounter.

### RabbitMQ receiver exchange metrics[^b2]

Opt in to `rabbitmq.exchange.messages.published_in` and `rabbitmq.exchange.messages.published_out` for exchange-level counts from `/api/exchanges` with `rabbitmq.exchange.name` and `rabbitmq.exchange.type` resource attributes.

### StatsD counter semantics[^b7]

Enable `receiver.statsd.monotonicCounterDefault` to make the StatsD receiver emit monotonic delta sums for counters by default. An explicit receiver `is_monotonic_counter` setting takes precedence.

### vCenter receiver instance proxy[^b7]

Set `proxy_url: http://proxy.example:8080` per `vcenter` receiver to override the process-wide proxy settings. The receiver supports `http`, `https`, `socks5`, and `socks5h` URLs.

### Windows Performance Counters aggregate instances[^b7]

Use `instances: ["*", "_Total"]` to include the rollup alongside wildcard instances. For a custom rollup, set `aggregation_name` and list the same name beside `"*"`.

### Splunk Enterprise search job TTL[^b9]

In 0.164.0, `splunk_enterprise` converts its configured `timeout` to whole seconds for search job retention.

### Flink Metrics receiver job identity[^b14]

In Contrib 0.165.0, opt in to `flink.job.id` to distinguish submissions of a job across job, task, and operator metrics. It uses the REST API's `jid`.

### Receiver Creator custom endpoint types[^b14]

In Contrib 0.165.0, Receiver Creator accepts custom observer endpoint detail types in the `type == <endpoint_details>` prefix of a rule. Custom distributions can use types supplied by their own observers.

### Redfish receiver TLS and temperatures[^b14]

Contrib 0.166.0 removes the `insecure` server setting. Move the old setting to `tls.insecure_skip_verify`. The `tls` server setting also supports mutual TLS. The `temperature.reading` metric now reports double values for decimal temperatures.

### vCenter receiver state metrics[^b14]

Contrib 0.166.0 adds opt-in metrics `vcenter.host.power.status`, `vcenter.host.connection.status`, `vcenter.host.uptime`, `vcenter.host.alarm.count`, `vcenter.datastore.maintenance.status`, `vcenter.datastore.alarm.count`, and `vcenter.vm.power.status`.

## Source attributions

[^b1]: `2026-08-stable`.
[^b2]: `collector-0.157.0`.
[^b6]: `2026-09-open-telemetry-opentelemetry-collector-release-notes`.
[^b7]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b9]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b12]: `2026-11-open-telemetry-opentelemetry-collector-release-notes`.
[^b14]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
