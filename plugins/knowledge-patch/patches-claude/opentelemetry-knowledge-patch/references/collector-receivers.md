# Collector Receivers

## Contents

- [Cloud and vendor receivers](#cloud-and-vendor-receivers)
- [Databases and data services](#databases-and-data-services)
- [Host, Kubernetes, container, and infrastructure metrics](#host-kubernetes-container-and-infrastructure-metrics)
- [Kafka and receiver discovery](#kafka-and-receiver-discovery)
- [Log files, parsers, and network log ingestion](#log-files-parsers-and-network-log-ingestion)
- [Prometheus and StatsD ingestion](#prometheus-and-statsd-ingestion)
- [Receiver availability and network checks](#receiver-availability-and-network-checks)

## Cloud and vendor receivers

### AWS S3 receiver compression and message visibility [^contrib-11]

In Contrib 0.166.0, set `s3downloader.decompression` for compressed objects whose keys lack a `.gz` or `.zst` suffix. Set `sqs.visibility_timeout_seconds` to opt in to SQS message visibility-timeout renewal.

### AWS S3 receiver decoding limits [^contrib-11]

In Contrib 0.166.0, `s3downloader.max_unmarshal_size` defaults to 256 MiB of decompressed data for non-streaming decoders. Raise the limit for larger objects or configure a streaming log or metric encoding extension to decode batches incrementally.

### AWS X-Ray receiver HTTP attributes [^contrib-11]

In Contrib 0.166.0, the beta gates `receiver.awsxray.EmitV1HttpConventions` and `receiver.awsxray.DontEmitV0HttpConventions` default to enabled. Spans use `http.request.method`, `url.full`, `client.address`, and `http.response.status_code`. Disable the gates to restore the previous attributes.

### Azure Monitor receiver metric units [^contrib-11]

Contrib 0.166.0 converts Azure Monitor metric units to UCUM, such as `Bytes` to `By`.

### Cloud Monitoring receiver distributions [^contrib-11]

In Contrib 0.165.0, the Cloud Monitoring receiver converts `CUMULATIVE` metrics with value type `DISTRIBUTION` to cumulative histograms, preserving distribution sums.

### CloudWatch receiver delayed log polling [^contrib-11]

In Contrib 0.166.0, set `logs.delay` to end each polling window before the current time, so events that appear late can be read in a later poll.

### CloudWatch receiver leader election [^contrib-11]

In Contrib 0.166.0, configure `k8s_leader_elector` to let replicas share a CloudWatch receiver configuration without duplicate API calls. Log collection with leader election requires shared `storage`, such as `redis_storage`.

### CloudWatch receiver log checkpoints [^contrib-10]

In 0.164.0, `aws_cloudwatch` persists acknowledged log checkpoints when storage is enabled, so failed polls can resume from the unread logs after restart.

### Cloudflare receiver request size [^contrib-09]

For gzip-encoded requests, the Cloudflare receiver applies `max_request_body_size` to the decompressed body and returns HTTP 422 when that limit is exceeded.

### Datadog receiver v1 traces [^contrib-11]

In Contrib 0.166.0, the receiver accepts v1-format traces from the agent at `/api/v0.2/traces`. Set `traces.enable_v1_endpoint: true` to also accept them at `/v1.0/traces`. Sending traces to the receiver as an additional agent endpoint no longer requires `disable-convert-traces`.

### Faro receiver deployment environment [^contrib-09]

In 0.161.0 the Faro receiver defaults to `deployment.environment.name` in place of `deployment.environment`. The gates are `pkg.translator.faro.EmitV1DeploymentEnvironmentConventions` and `pkg.translator.faro.DontEmitV0DeploymentEnvironmentConventions`.

### Lambda log subscription identity [^aug-stable]

The built-in AWS Lambda receiver decoder sets `aws.log.subscription_filter.names` on the resource when the CloudWatch Logs event includes subscription filters. This identifies sources when several log groups feed one function.

### S3 receiver day partitions [^contrib-09]

The `aws_s3` receiver supports day-sized collection slices when the partition format omits hours and minutes.

### Splunk Enterprise search job TTL [^contrib-10]

In 0.164.0, `splunk_enterprise` converts its configured `timeout` to whole seconds for search job retention.

### Splunk HEC receiver deadlines and timestamps [^contrib-09]

During an active request-body transfer, `splunk_hec` treats its response write timeout as an idle timeout and gives the downstream consumer a fresh timeout window after reading the body. The receiver sets `ObservedTimestamp` to receipt time for both raw and event logs.


## Databases and data services

### Database query sample waits and context [^contrib-11]

In Contrib 0.165.0, `db.server.query_sample` gains `mysql.wait_event.type` and `mysql.wait_event.name` in MySQL, `oracledb.wait.start_time` in Oracle DB, and `postgresql.backend.type` in PostgreSQL. PostgreSQL also reads trace context from a SQLCommenter `traceparent` in the query, with a `traceparent` in `application_name` taking precedence.

### Database query text normalization [^aug-stable]

The Oracle DB and SQL Server top-query and query-sample collectors normalize obfuscated `db.query.text`, which can change downstream query signatures. Oracle strips comments and trailing terminators while preserving identifier quotation and extracting `db.query.comment_tags` from the raw query, while SQL Server strips comments and aliases and returns an empty string for comment-only statements.

### Database receiver endpoint attributes [^contrib-09]

MySQL and Oracle DB emit `server.address` and `server.port` by default, and PostgreSQL emits them regardless of `receiver.postgresql.useOTelSemconv` in 0.162.0. All three use the Collector host name as `server.address` for loopback connections.

### Database receiver query plan events [^contrib-09]

Enable the opt-in `db.server.query_plan` event alongside `db.server.top_query` in Oracle DB, PostgreSQL, or SQL Server to route query plans separately. PostgreSQL moves `postgresql.query_plan` off `db.server.top_query` when enabled, and SQL Server moves `sqlserver.query_plan` to the separate event and correlates it with `sqlserver.query_hash` plus `sqlserver.query_plan_hash`.

### Elasticsearch receiver cluster collection [^contrib-09]

Set `cluster_stats_master_only: true` or `index_stats_master_only: true` to restrict the respective scrapes to the elected master when collecting from several nodes, and enable `elasticsearch.cluster.uuid` under `resource_attributes` to distinguish same-named clusters. In 0.162.0, `elasticsearch.index.shards.size` includes `aggregation: primary_shards` alongside `aggregation: total`.

### Flink Metrics receiver job identity [^contrib-11]

In Contrib 0.165.0, opt in to `flink.job.id` to distinguish submissions of a job across job, task, and operator metrics. It uses the REST API's `jid`.

### Google Cloud Spanner receiver label types and privacy [^contrib-10]

The `google_cloud_spanner` receiver adds `int_slice` for optimizer version labels in 0.163.0 and `date` and `timestamp` label value types in 0.164.0. Use `hide_split_stats_keys` to mask `split_start` and `split_limit` in top split statistics, and `hide_client_ip_address` to mask `client_ip_address` in oldest-active-query metrics.

### MongoDB receiver endpoint identity [^contrib-10]

In 0.163.0, loopback nodes use the Collector host name for `server.address` and to seed `service.instance.id`. `server.port` is enabled by default. Set `resource_attributes.server.port.enabled: false` to omit it.

### MongoDB receiver operation latency [^contrib-10]

In 0.164.0, the opt-in `mongodb.operation.latency.time` becomes a monotonic cumulative sum. The receiver adds opt-in `mongodb.operation.latency.count` and `mongodb.query_executor.collection_scan.non_tailable.count`.

### MongoDB receiver replica sets [^contrib-09]

The MongoDB receiver connects to discovered secondaries using the configured TLS settings. It adds opt-in topology and oplog metrics on replica set members and the opt-in `db.system.version` resource attribute.

### MySQL receiver IAM authentication [^contrib-09]

The MySQL receiver supports AWS IAM authentication in 0.161.0.

### MySQL receiver auto-increment metrics [^contrib-11]

Contrib 0.166.0 adds `mysql.table.auto_increment.limit`, `mysql.table.auto_increment.usage`, and `mysql.table.auto_increment.utilization` to track how close an auto-increment column is to its integer limit.

### MySQL receiver blocker attributes [^contrib-11]

In Contrib 0.166.0, `db.server.query_sample` can expose concurrent InnoDB row-lock blockers through `mysql.blocking.blocker.details` and `mysql.blocking.blocker.count`.

### MySQL receiver metrics [^aug-stable]

The MySQL receiver adds opt-in `mysql.file.open`, `mysql.table.open`, and `mysql.thread.slow_launch` metrics, along with metrics for replica threads, open temporary tables, and InnoDB I/O and pending operations. `mysql.commands` now includes `alter_table`, `create_index`, `create_table`, and `optimize`.

### MySQL receiver query plan events [^contrib-09]

Enable `db.server.query_plan` alongside `db.server.top_query` or `db.server.query_sample` to move MySQL execution plans to separate records. The query events retain `mysql.query_plan.hash` for correlation.

### MySQL receiver resource identity [^collector-0157]

The MySQL receiver adds `service.instance.id` to metrics and logs by default using a deterministic UUID v5 derived from the endpoint. Use `resource_attributes` to enable or override `service.name` (whose default value is `unknown_service:mysql`) and `service.namespace`, both disabled by default.

### Oracle DB and SQL Server procedure statistics [^contrib-09]

Both database receivers add the opt-in `db.server.top_procedure` event, collecting procedure deltas and ranking by recent elapsed time. Correlate with query events using `oracledb.procedure_id` or `sqlserver.procedure_id`, and grant `VIEW ANY DEFINITION` for SQL Server collection.

```yaml
top_procedure_collection:
  max_procedure_sample_count: 100
  top_procedure_count: 10
  collection_interval: 60s
```

### Oracle DB collection scope [^contrib-09]

The Oracle DB receiver adds opt-in `oracledb.asm.disk_group.*` and `oracledb.asm.disk.*` metrics via the regular RDBMS connection and collects system and resource limit metrics on direct PDB connections in 0.162.0. With CDB-root connections, grants on `CDB_PROCEDURES` and `CDB_OBJECTS` enable container-qualified procedure and object metadata.

### Oracle DB receiver Kerberos [^contrib-10]

In 0.163.0, set `auth_type: kerberos` on `oracledb` and supply credentials in the `kerberos` block. The receiver supports keytab, credential-cache, and password authentication.

### Oracle tablespace and wait-event telemetry [^aug-stable]

The three tablespace health metrics are opt-in, and enabling `oracle.db.pdb` on CDB-root connections keeps same-named tablespaces in different PDBs distinct. Session wait sample events now include the wait-event timeout count.

### PostgreSQL receiver connection and timeout [^contrib-10]

In 0.163.0, set `connect_database` to choose the database used for cluster-wide statistics. The scrape `timeout` defaults to `60s`. Set a longer duration for slower scrapes, or `timeout: 0` to restore unbounded scrapes.

### PostgreSQL receiver query and metric semantics [^contrib-09]

The top-query and query-sample collectors honor `exclude_databases`. The opt-in `postgresql.database.locks` metric includes non-relation locks with an empty `relation` attribute, and `postgresql.table.size` includes indexes and TOAST data.

### PostgreSQL receiver query user ID [^contrib-10]

In 0.163.0, `db.server.top_query` and `db.server.query_plan` add `postgresql.userid`. Query counter deltas remain continuous when a role is renamed because the receiver now uses the user ID as its identity.

### PostgreSQL receiver resource model [^collector-0157]

Enable `receiver.postgresql.useOTelSemconv` for one resource per server with `server.address`, `server.port`, and a UUID v5 `service.instance.id`. The gate adds the metric attributes `db.namespace`, `db.collection.name`, and `postgresql.index.name` and is mutually exclusive with `receiver.postgresql.separateSchemaAttr`.

### RabbitMQ receiver exchange metrics [^collector-0157]

Opt in to `rabbitmq.exchange.messages.published_in` and `rabbitmq.exchange.messages.published_out` for exchange-level counts from `/api/exchanges` with `rabbitmq.exchange.name` and `rabbitmq.exchange.type` resource attributes.

### SQL Query receiver scrape interval [^contrib-11]

In Contrib 0.166.0, `sql_query` defaults to a 60-second collection interval. Set `collection_interval: 10s` to retain the previous cadence.

### SQL Server connection pooling [^aug-stable]

The SQL Server receiver shares one pool across the scrapers of each metrics or logs receiver instance, with default `max_open` and `max_idle` derived from the scraper count. Tune those and the optional `max_lifetime` and `max_idle_time` in `connection_pool`, for example `connection_pool: {max_open: 8, max_idle: 4}`.

### SQL Server index metrics [^collector-0157]

Collecting the opt-in `sqlserver.index.fragmentation`, `sqlserver.index.page.count`, `sqlserver.index.size`, `sqlserver.index.page.utilization`, and `sqlserver.index.record.count` metrics requires `CONNECT ANY DATABASE` and `VIEW ANY DEFINITION` in addition to the existing direct-connection permissions.

### SQL Server lock timeout metric [^collector-0157]

Opting in to `sqlserver.lock.timeout.rate` now emits two points per scrape, distinguished by the required `sqlserver.lock.timeout.type` attribute with values `all` and `nonzero`.

### SQL Server receiver ID and database dimensions [^contrib-10]

In 0.163.0, update receiver and pipeline references to `sql_server`. `sqlserver` is a deprecated alias. For direct connections, `sqlserver.database.backup_or_restore.rate` is now emitted per `sqlserver.database.name` without an unlabeled aggregate, so aggregate across database names for an instance-wide rate.

### SQL Server receiver Resource Governor metrics [^contrib-11]

In Contrib 0.166.0, `sqlserver.lock.wait.count` adds `sqlserver.workload_group.name` and `sqlserver.memory.usage` adds `sqlserver.resource_pool.name`. Enable `sqlserver.thread_pool.task.count` to track scheduler task queueing.

### SQL Server receiver database selection [^contrib-11]

In Contrib 0.165.0, `databases` and `exclude_databases` limit the databases reported by the SQL Server receiver's metrics and events.

### SQL Server receiver endpoint attributes [^contrib-09]

Read `server.address` and `server.port` from the resource, as 0.161.0 removes them from `db.server.top_query` log attributes and removes `receiver.sqlserver.RemoveServerResourceAttribute`. For loopback targets, `server.address` uses the Collector host name.

### SQL Server receiver metric values [^contrib-10]

In 0.163.0, `sqlserver.session.duration` reports whole seconds since login. On direct connections, performance counter rate metrics report per-second rates and `sqlserver.page.buffer_cache.free_list.stalls.rate` changes to double. Rate series calculated from counter differences start on the second scrape.

### SQL Server receiver procedure DDL [^contrib-10]

In 0.164.0, `db.server.procedure_definition` captures the DDL of stored procedures observed in `db.server.top_procedure`.

### SQL Server receiver query wait timestamps [^contrib-11]

In Contrib 0.166.0, the `db.server.query_sample` event adds `sqlserver.wait.start_time` for the current wait's start timestamp.

### SQL Server receiver tempdb metrics [^contrib-10]

In 0.164.0, enable `sqlserver.tempdb.file.size` and `sqlserver.tempdb.allocation.waiters.count` to collect tempdb file sizes and allocation waiter counts.

### Spanner receiver split and query statistics [^contrib-11]

In Contrib 0.165.0, `user_split_points/split_points_count` reports `table_name`, `index_name`, `initiator`, `split_key`, and `expire_time`. Use `hide_split_stats_keys` to mask `split_key` and `truncate_text` to limit the query text on `oldest_active_queries`. Active partitioned DML statistics include `num_partitions_total`, `num_partitions_complete`, `num_trivial_partitions_complete`, and `rows_processed`.

### Spanner receiver transaction and lock labels [^contrib-11]

In Contrib 0.165.0, `operations_by_table_json_string` uses the `operations_by_table_json` value type and formats operations as `{table_name,insert_or_update_count,insert_or_update_bytes}`. The `sample_lock_requests` label reads `SAMPLE_LOCK_REQUESTS_JSON_STRING` for compatibility with GoogleSQL and PostgreSQL.


## Host, Kubernetes, container, and infrastructure metrics

### Docker Stats receiver label migration [^contrib-11]

In Contrib 0.166.0, use `container_labels_to_resource_attributes` in place of the deprecated `container_labels_to_metric_labels`. Matching container labels appear as `container.label.<key>` resource attributes.

### Hardware scraper temperature metrics [^contrib-11]

Contrib 0.166.0 adds the Hardware scraper for Linux temperature metrics from `hwmon`.

### Host Metrics CPU scraper defaults [^collector-0157]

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

### Host Metrics Process scraper migration [^contrib-09]

Enable `scraper.process.EmitV1SystemConventions` to add the new Process semantic-convention metrics and attributes, and also enable `scraper.process.DontEmitV0SystemConventions` to switch off the old schema.

### Kubelet Stats CPU measurement default [^contrib-09]

In 0.161.0, Kubelet Stats computes usage and derived utilization from CPU time deltas between scrapes by default, so these series start on the second scrape. Use `--feature-gates=-receiver.kubeletstats.cpuUsageScrapeBased` for the previous kubelet-reported usage.

### Kubelet Stats node-relative utilization deprecations [^contrib-09]

Contrib 0.162.0 deprecates `k8s.pod.cpu.node.utilization`, `k8s.pod.memory.node.utilization`, `k8s.container.cpu.node.utilization`, and `k8s.container.memory.node.utilization`.

### Kubelet Stats receiver CPU metrics [^contrib-11]

In Contrib 0.166.0, `k8s.pod.cpu.time` and `k8s.node.cpu.time` reach beta and align with Semantic Conventions 1.44.0. Enable the alpha `receiver.kubelet_stats.cpuUtilizationRounding` gate to round pod and container node, request, and limit CPU utilization to the precision supported by the underlying nanocore measurements.

### Kubelet Stats receiver container memory instruments [^contrib-11]

In Contrib 0.166.0, enable `receiver.kubelet_stats.EmitV1K8sConventions` and `receiver.kubelet_stats.DontEmitV0K8sConventions` to switch `container.memory.usage`, `container.memory.available`, `container.memory.rss`, and `container.memory.working_set` to UpDownCounters.

### Kubelet Stats receiver schema [^contrib-10]

In 0.163.0, opt in to node PID metrics `k8s.node.pid.limit` and `k8s.node.pid.usage`. In 0.164.0, `kubelet_stats` removes the deprecated resource attributes `aws.volume.id`, `fs.type`, `gce.pd.name`, `glusterfs.endpoints.name`, `glusterfs.path`, and `partition`, and promotes `container.cpu.time` to beta.

### Kubernetes Cluster receiver container metrics [^contrib-11]

In Contrib 0.166.0, the Kubernetes Cluster receiver can opt in to `k8s.container` metrics for sidecar, init, and ephemeral containers. Since 0.165.0, `container.image.name` and `container.image.tag` come from the pod spec image, so they can change for images without a fully qualified registry.

### Kubernetes Events and Objects watch recovery [^contrib-11]

In Contrib 0.166.0, both receivers restart closed watches with backoff and reuse the persisted resource version until it expires. Non-410 watch errors go to the Collector log instead of the telemetry pipeline.

### Kubernetes Objects informer [^contrib-10]

In 0.164.0, enable `receiver.k8sobjects.useInformerObserver` to opt in to an informer-based observer for `k8s_objects`.

### Redfish receiver TLS and temperatures [^contrib-11]

Contrib 0.166.0 removes the `insecure` server setting. Move the old setting to `tls.insecure_skip_verify`. The `tls` server setting also supports mutual TLS. The `temperature.reading` metric now reports double values for decimal temperatures.

### Windows Performance Counters aggregate instances [^contrib-09]

Use `instances: ["*", "_Total"]` to include the rollup alongside wildcard instances. For a custom rollup, set `aggregation_name` and list the same name beside `"*"`.

### vCenter receiver instance proxy [^contrib-09]

Set `proxy_url: http://proxy.example:8080` per `vcenter` receiver to override the process-wide proxy settings. The receiver supports `http`, `https`, `socks5`, and `socks5h` URLs.

### vCenter receiver state metrics [^contrib-11]

Contrib 0.166.0 adds opt-in metrics `vcenter.host.power.status`, `vcenter.host.connection.status`, `vcenter.host.uptime`, `vcenter.host.alarm.count`, `vcenter.datastore.maintenance.status`, `vcenter.datastore.alarm.count`, and `vcenter.vm.power.status`.


## Kafka and receiver discovery

### Kafka Metrics client gate [^contrib-11]

Contrib 0.165.0 removes the stable `receiver.kafkametricsreceiver.UseFranzGo` gate. Remove it from the Collector's feature flags.

### Kafka Topics Observer removal [^aug-stable]

Collector Contrib 0.159.0 removes `kafkatopicsobserver`, the `kafka.topics` endpoint type, and the Go types `observer.KafkaTopicType` and `observer.KafkaTopic`. Migrate receiver-creator rules and resource attributes that depend on the endpoint to a Kafka receiver configured with a topic regex.

### Kafka receiver encodings [^contrib-10]

In 0.164.0, migrate the Kafka receiver's built-in `jaeger_proto` and `jaeger_json` encodings to the Jaeger encoding extension and its built-in `json` logs encoding to the `json_log_encoding` extension. The JSON Log Encoding extension now sets the observed timestamp at decode time.

### Kafka receiver partition processing [^contrib-10]

In 0.163.0, `partition_processing.max_in_flight.records` enables concurrent processing within one partition. Above one record, marking always happens after processing, even with `message_marking.after: false`. In 0.164.0, `max_in_flight.window: cross_fetch` lets workers draw concurrent records from multiple fetches and `max_in_flight.bytes` caps their bytes. Use `max_prefetch.bytes` for fetched batches awaiting processing and migrate `max_buffered_batches` to `max_prefetch.batches` before 0.166.0.

```yaml
partition_processing:
  max_in_flight:
    records: 4
    window: cross_fetch
  max_prefetch:
    batches: 8
```

### Kafka receiver tracing and shutdown [^contrib-09]

In 0.162.0, the Kafka receiver uses `service.telemetry.traces.propagators` to link receive spans to the context in record headers. Cancelled or undelivered records are eligible for redelivery after shutdown, including when `message_marking.on_error` or `message_marking.on_permanent_error` is enabled.

### Receiver Creator custom endpoint types [^contrib-11]

In Contrib 0.165.0, Receiver Creator accepts custom observer endpoint detail types in the `type == <endpoint_details>` prefix of a rule. Custom distributions can use types supplied by their own observers.


## Log files, parsers, and network log ingestion

### File Log ordering [^aug-stable]

Set `ordering_criteria.top_n` to `0` to match all files or `1` to keep only the highest-priority file. The opt-in `filelog.requireExplicitTopN` feature gate turns an omitted `top_n` into a startup error when `ordering_criteria.sort_by` is configured, replacing the implicit fallback to one file.

### File Log storage checkpoints [^contrib-10]

In 0.164.0, `file_log` always writes protobuf checkpoints. Existing JSON checkpoints are loaded and rewritten as protobuf on the next save. Remove any flag disabling `filelog.protobufCheckpointEncoding` before upgrading, and remove references to the gate entirely before 0.165.0.

### Fluent Forward receiver connection limit [^contrib-11]

Contrib 0.166.0 makes the Fluent Forward connection limit configurable via `max_connections`. The default is 100.

### Journald receiver original records [^collector-0157]

Set `include_log_record_original: true` on `journald` to attach the raw `journalctl` record as `log.record.original`.

### Journald semantic-convention mapping [^contrib-09]

Set `convert_to_semantic_conventions: true` on `journald` to map known journal fields to OpenTelemetry attributes.

### Stanza Collector log parser [^contrib-11]

In Contrib 0.165.0, use the `otelcol` Stanza operator to parse Collector self-logs. It promotes `ts`, `level`, `msg`, and `resource` to the log record's timestamp, severity, body, and resource.

### Stanza TCP input authentication [^contrib-09]

The `tcp_input` operator and receivers built on it, including TCP Log and Syslog, accept a server auth extension through `auth.authenticator`. Each accepted connection is authenticated before logs are read, and a failed authentication closes the connection.

### Stanza default instrumentation scope [^contrib-10]

In 0.163.0, the beta `pkg.stanza.addDefaultScopeName` gate supplies a default instrumentation scope name and version for Stanza log entries with an unset scope name.

### Stanza parser input removal [^contrib-11]

In Contrib 0.166.0, use `drop_field` on a Stanza parser to delete the parsed source field after extracting its contents.

### Syslog receiver RFC 3164 timestamp parsing [^contrib-11]

In Contrib 0.166.0, set `allow_rfc3339_timestamp: true` on the Syslog receiver to accept RFC 3339 timestamps in RFC 3164 records, or `allow_second_fractions: true` for fractional seconds.

### UDP Log receiver reverse DNS [^contrib-11]

In Contrib 0.165.0, set `resolve_names: false` on the UDP Log receiver to skip reverse DNS lookups when network attributes are enabled.

### Webhook Event receiver FIPS validation [^contrib-11]

In Contrib 0.166.0, FIPS 140-3 mode requires `hmac_signature.secret` to be at least 14 bytes. A shorter key fails configuration validation at startup.

### Webhook Event receiver signature verification [^collector-0157]

The `webhook_event` receiver supports HMAC signature verification on incoming webhook requests.


## Prometheus and StatsD ingestion

### Prometheus Remote Write receiver HTTP requests [^contrib-11]

In Contrib 0.166.0, Remote Write 2.0 requires POST and validates the `Content-Type` and its `mode` parameter. `compression_algorithms` defaults to `["snappy"]`, which accepts block Snappy and rejects framed Snappy with HTTP 400. Explicitly enable `x-snappy-framed` for framed streams or list other encodings as needed. HTTP 415 responses advertise supported encodings or content types via `Accept-Encoding` or `Accept`.

### Prometheus Remote Write receiver job mapping [^contrib-11]

In Contrib 0.166.0, enable the alpha `receiver.prometheus_remote_write.disableJobSplit` gate to put the entire `job` label into `service.name`. For example, `payments/api` stays `payments/api`.

### Prometheus Remote Write receiver native histograms [^contrib-11]

Contrib 0.165.0 drops float-flavored native histograms and derives the OTLP point count from the translated buckets. The receiver counts dropped classic histogram and summary series in `otelcol_receiver_prometheusremotewrite_dropped_series` and counts their samples in the samples-written header. The receiver reports HTTP 400 for bucket or bound errors also rejected by Prometheus validation. In 0.166.0, a native histogram whose first bucket span begins at the minimum int32 offset also triggers HTTP 400.

### Prometheus Remote Write receiver resource cache [^contrib-10]

In 0.164.0, set `resource_cache_size` to control the number of job/instance pairs cached by the `prometheus_remote_write` receiver. The default is `1000`. Monitor evictions with `otelcol_receiver_prometheusremotewrite_resource_cache_evictions`.

### Prometheus Remote Write receiver series validation [^contrib-11]

Contrib 0.166.0 treats empty label values as absent and refuses series with empty label names. For Remote Write 2.0 it returns HTTP 400 for invalid payload data such as non-UTF-8 symbol references, metadata-only entries, or invalid exemplar label references, and can still forward valid translated metrics from a partially invalid request. Decode and downstream consumer errors report zero items written, and `X-Prometheus-Remote-Write-Exemplars-Written` excludes refused series and dropped native histograms.

### Prometheus receiver OpenMetrics 2.0 [^contrib-11]

In Contrib 0.166.0, enable the alpha `receiver.prometheus.EnableOpenMetrics2` gate to opt in to experimental OpenMetrics 2.0 scraping. Use `scrape_protocols: [OpenMetricsText2.0.0]` to request that protocol.

### Prometheus receiver scope attributes [^contrib-09]

In 0.162.0, the Prometheus receiver reads scope attributes from `otel_scope_`-prefixed metric labels and converts `otel_scope_info` as an ordinary metric. The `receiver.prometheusreceiver.IgnoreScopeInfoMetric` gate becomes permanent and is scheduled for removal in 0.164.0.

### Prometheus receiver target labels [^contrib-11]

In Contrib 0.165.0, scraped `__scheme__` and `__metrics_path__` sample labels are retained as datapoint attributes. Enable the separate alpha gate `receiver.prometheus.UseTargetUrlForServerAddress` to derive `server.address`, `server.port`, and `url.scheme` from the post-relabeling `__address__` and `__scheme__` target labels.

### Simple Prometheus receiver TLS and support [^contrib-10]

In 0.163.0, `prometheus_simple` returns to beta and removes `tls_enabled` and `tls_config`. Move `ca_file`, `cert_file`, `key_file`, and `insecure_skip_verify` under `tls`. In 0.164.0, `tls` also takes effect for inline `ca_pem`, `cert_pem`, `key_pem`, `server_name_override`, `min_version`, and `max_version`.

### Simple Prometheus receiver scrape defaults [^contrib-11]

In Contrib 0.166.0, `prometheus_simple` falls back to Prometheus text when the target omits `Content-Type`, follows redirects, requests gzip, and enables HTTP/2. Supply `endpoint` as a host and optional port since schemes and paths fail validation.

### Simple Prometheus receiver scrape options [^contrib-10]

In 0.163.0, `prometheus_simple` validates that `endpoint` is set and `collection_interval` is positive. In 0.164.0, `headers` and `proxy_url` take effect, reserved header names and credentials in `proxy_url` are rejected, and `timeout` sets the scrape timeout up to `collection_interval`.

### StatsD counter semantics [^contrib-09]

Enable `receiver.statsd.monotonicCounterDefault` to make the StatsD receiver emit monotonic delta sums for counters by default. An explicit receiver `is_monotonic_counter` setting takes precedence.


## Receiver availability and network checks

### Apache receiver metric migration [^aug-stable]

Enable `receiver.apache.enableNewFormatMetrics` to emit both schemas, then also enable `receiver.apache.disableOldFormatMetrics` to emit only the new schema. Update queries for these changes.

- `apache.current_connections` → `apache.connection.active`
- `apache.connections.async` → `apache.connection.status`, with `apache.connection.state` replacing `connection_state`
- `apache.requests` → `apache.request.count`
- `apache.scoreboard` → `apache.worker.status`, with `apache.worker.state` replacing `state`
- `apache.workers` → `apache.worker.active` and `apache.worker.idle`
- On `apache.cpu.time`, `level` → `apache.process.level` and `mode` → `cpu.mode`

### Apache receiver rates and worker limit [^aug-stable]

The Apache receiver adds `apache.request.rate`, opt-in `apache.traffic.rate`, and `apache.worker.limit`, which is a cumulative UpDownCounter.

### DNS Check receiver [^aug-stable]

The `dns_check` receiver now performs DNS checks and emits metrics and resource attributes.

### JMX receiver removal [^collector-0157]

Collector Contrib removes the `jmx` receiver code. Update builds and pipelines that still depend on that receiver before upgrading.

### SNMP receiver GETBULK and empty attributes [^contrib-10]

In 0.164.0, tune `max_repetitions` (default `25`) for GETBULK requests when responses hit MTU limits. Indexed attributes with an empty value now yield a datapoint with an empty attribute. Missing rows are scrape errors.

### SNMP receiver trap logs [^contrib-11]

Contrib 0.166.0 adds opt-in SNMP trap reception over UDP on a logs pipeline. Logs support is in development and SNMPv3 informs are unsupported.

### SignalFx receiver removal [^contrib-11]

Contrib 0.165.0 removes the SignalFx receiver. Move ingest to the OTLP receiver and update the sending clients and pipeline references.

### TLS Check receiver certificate coverage [^contrib-09]

Set `scrape_all_certs: true` to check all certificates found on an endpoint or in a PEM file. Use the `tlscheck.x509.fingerprint` metric attribute to distinguish certificates.

### YANG gRPC receiver security settings [^contrib-10]

In 0.163.0, `yang_grpc` enforces `security.allowed_clients` and `security.rate_limiting` on `MdtDialout` streams.

### gNMI receiver [^contrib-10]

Contrib 0.164.0 introduces the `gnmi` receiver.

## Source batch attributions

[^aug-stable]: `2026-08-stable`.
[^collector-0157]: `collector-0.157.0`.
[^contrib-09]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^contrib-10]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^contrib-11]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
