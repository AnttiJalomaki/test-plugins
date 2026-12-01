# Collector Exporters and Extensions

## Elasticsearch

### Elasticsearch document retries[^b2]

Set `retry: {retry_on_document_status: [429, 503]}` on the `elasticsearch` exporter to select document-level retry status codes independently of request-level retries.

### Elasticsearch exporter queue migration[^b7]

In 0.162.0, replace `num_workers` with `sending_queue.num_consumers`, `flush.interval` with `sending_queue.batch.flush_timeout`, and `flush.bytes` with `sending_queue.batch.max_size` using the bytes sizer. The corresponding Go fields `Config.NumWorkers` and `Config.Flush` and the `FlushSettings` type are removed.

```yaml
sending_queue:
  num_consumers: 4
  batch:
    sizer: bytes
    max_size: 5242880
    flush_timeout: 5s
```

### Elasticsearch exporter profile data streams[^b7]

In 0.162.0, `otel` mode sends profiles to native data streams such as `profiling-events-all.otel-default`, which require Elasticsearch 9.6.0 or later. Set `mapping: {allowed_modes: [ecs]}` when exporting profiles to older clusters.

### Elasticsearch exporter histogram storage[^b9]

The `elasticsearch` exporter detects the server version by default. In OTel mapping mode, 0.163.0 stores exponential histograms in the native `exponential_histogram` field on Elasticsearch 9.3.0 or later. In 0.164.0 the minimum rises to 9.4.0, and explicit-bounds histograms also convert to that field. Set `version_detection.enabled: false` to opt out of native histogram storage and keep T-Digest storage for explicit-bounds histograms.

### Elasticsearch exporter connection deadlines[^b9]

In 0.164.0, `elasticsearch` retries connection-setup deadlines, including DNS, TCP handshake, and TLS handshake timeouts. A deadline reached once the connection is ready still ends the attempt without a retry.

### Elasticsearch exporter destination index telemetry[^b9]

In 0.164.0, set `telemetry: {include_destination_index: true}` on `elasticsearch` to add the destination index to `otelcol.elasticsearch.docs.processed`.

### Elasticsearch exporter configuration removals[^b14]

Contrib 0.165.0 rejects `mapping.mode`, `retry.max_requests`, and the `logs_dynamic_index`, `metrics_dynamic_index`, and `traces_dynamic_index` flags. Use `X-Elastic-Mapping-Mode` client metadata or the `elastic.mapping.mode` scope attribute to select a mapping mode, and use `retry.max_retries` to set the retry limit.

### Elasticsearch exporter cumulative histograms[^b14]

In Contrib 0.165.0, the exporter accepts cumulative histograms and exponential histograms. In OTel mapping mode, documents for both types include a `temporality` field.

### Elasticsearch exporter retry defaults[^b14]

Contrib 0.166.0 retries transport errors and client timeouts, bulk HTTP statuses 400, 401, 403, 404, 409, 429, 500, 502, 503, and 504, and document statuses 429, 500, 502, 503, and 504 by default. Retries give at-least-once delivery semantics. Client timeout retries are mandatory, and `retry_on_document_status` now has its own default. Set both status lists to `[429]` for the previous status defaults, or copy your custom HTTP status list to the document list to preserve inheritance behavior.

```yaml
exporters:
  elasticsearch:
    retry:
      retry_on_status: [429]
      retry_on_document_status: [429]
```

## Prometheus and Remote Write export

### Prometheus Remote Write configuration and delivery[^b1]

A nested `http` block takes precedence over flat HTTP settings, and WAL telemetry now carries the exporter ID. The exporter retries deadline timeouts, flushes buffered WAL entries while idle, and preserves consecutive label underscores when `pkg.translator.prometheus.PermissiveLabelSanitization` is enabled.

### Prometheus resource label migration[^b7][^b14]

In 0.160.0, replace the deprecated `resource_to_telemetry_conversion` in the `prometheus` and `prometheus_remote_write` exporters with wildcard patterns, for example `resource_constant_labels: {included: ["service.*"], excluded: ["service.instance.id"]}`. The gates to turn off legacy conversion are `exporter.prometheus.DisableResourceToTelemetryConversion` and `exporter.prometheusremotewrite.DisableResourceToTelemetryConversion`, respectively.

In Contrib 0.166.0, the beta `exporter.prometheus.DisableResourceToTelemetryConversion` gate disables `resource_to_telemetry_conversion` by default. An explicit `--feature-gates=-exporter.prometheus.DisableResourceToTelemetryConversion` temporarily restores legacy conversion.

### Prometheus label sanitization[^b7][^b9]

Contrib 0.162.0 enables `pkg.translator.prometheus.PermissiveLabelSanitization` by default, so a label such as `_foo` keeps its leading underscore. Disable the gate to restore the `key_` prefix.

In 0.164.0, `prometheus` and `prometheus_remote_write` always preserve leading and consecutive underscores. Remove `-pkg.translator.prometheus.PermissiveLabelSanitization` from `--feature-gates` to avoid a startup error. The gate is scheduled for removal in 0.166.0, `DropSanitizationGate` is deprecated, and Go callers should replace `NormalizeLabel` with `github.com/prometheus/otlptranslator.LabelNamer.Build`.

### Prometheus Remote Write timestamp and histogram handling[^b7]

The Remote Write exporter sends cumulative sum, histogram, and summary start times as `start_timestamp` with Remote Write 2.0. The receiver omits the native histogram overflow bucket from the OTLP count and drops histograms with invalid spans, more than 16,384 expanded buckets, or expansion beyond the 4,194,304-bucket request budget.

### Prometheus exporter histogram sums[^b9]

In 0.164.0, both `prometheus` and `prometheus_remote_write` exporters drop exponential histogram datapoints with an absent sum.

### Prometheus Remote Write exporter timeout[^b9]

In 0.164.0, `timeout` applies per attempt and `retry_on_failure.max_elapsed_time` bounds the entire batch, including batches split by `max_batch_size_bytes`. Setting only one of `timeout` and `http.timeout` now supplies the value for both, and retry backoff honors `retry_on_failure.max_interval`. Shutdown interrupts retries and its deadline bounds queue flushing.

### Prometheus exporters' identifying resource labels[^b14]

In Contrib 0.165.0, enable `pkg.prometheus.KeepIdentifyingResourceAttributes` on `prometheus` and `prometheus_remote_write` exporters to retain `service.name`, `service.namespace`, and `service.instance.id` on `target_info`.

### Prometheus Remote Write exporter WAL rejections[^b14]

Contrib 0.165.0 lets the write-ahead log advance past a record the remote endpoint rejects and adds `otelcol_exporter_prometheusremotewrite_wal_send_failed_batches` and `otelcol_exporter_prometheusremotewrite_wal_send_failed_samples` to count the drops. In 0.166.0, the log drops rejected batches even with `retry_on_failure` enabled.

### Prometheus exporter metric suffixes[^b14]

In Contrib 0.166.0, the `prometheus` exporter always uses `translation_strategy` and ignores `add_metric_suffixes`. Remove `-exporter.prometheusexporter.DisableAddMetricSuffixes` from `--feature-gates` to avoid a startup error. The stable gate is scheduled for removal in 0.167.0.

### Prometheus exporter sending queue[^b14]

In Contrib 0.166.0, an explicit `sending_queue` on the pull-based `prometheus` exporter logs a deprecation warning. The `exporter.prometheus.DisableSendingQueue` gate makes the option a configuration error.

### Prometheus exporter scrape escaping[^b14]

In Contrib 0.166.0, with `NoUTF8EscapingWithSuffixes` or `NoTranslation`, the exporter underscore-escapes names when the negotiated format lacks an escaping parameter. Prometheus text 1.0.0 with `escaping=allow-utf-8` preserves UTF-8 names.

### Prometheus Remote Write exporter histogram and exemplar mapping[^b14]

In Contrib 0.166.0, `convert_explicit_histograms_to_nhcb` drops explicit histogram points with an unset sum. The Remote Write translator preserves native histogram zero thresholds, exports `otel_scope_schema_url`, and gives exemplar `trace_id` and `span_id` precedence over colliding filtered attributes in `FromMetrics`. Remote Write 2.0 adds classic histogram exemplars to `_bucket` series and drops exemplars on gauges and non-monotonic sums.

## SignalFx and Splunk HEC

### SignalFx exporter behavior[^b1]

The SignalFx exporter includes `container.memory.rss` by default. It still accepts spans after removing calls to the trace correlation endpoint.

### SignalFx exporter CPU mappings[^b2]

The SignalFx exporter derives `cpu.num_processors` from `system.cpu.logical.count` and preserves the `cpu` dimension on translated CPU series when per-CPU reporting is enabled. It exports `system.cpu.time` and `system.disk.io` by default.

### SignalFx exporter container CPU metric[^b9]

In 0.163.0, `signalfx` excludes generated `container_cpu_utilization` by default in favor of `container.cpu.usage`. To keep the old metric, set `include_metrics: [{metric_name: container_cpu_utilization}]` on the exporter.

### SignalFx and Splunk HEC exporter HTTP retries[^b9]

In 0.164.0, `signalfx` and `splunk_hec` treat 4xx responses as permanent errors except for 408 and 409, which are transient, and 429, which throttles. HTTP 503 honors `Retry-After`.

### SignalFx exporter disk metrics[^b14]

In Contrib 0.165.0, replace `disk_ops.total` with the cumulative counter `system.disk.operations`. Replace `disk_ops.pending` with `system.disk.pending_operations` in `include_metrics` to continue receiving pending operation counts.

```yaml
exporters:
  signalfx:
    include_metrics:
      - metric_name: system.disk.pending_operations
```

### Splunk HEC exporter profiles[^b14]

In Contrib 0.165.0, the Splunk HEC exporter maps eBPF CPU and allocation profiles to AlwaysOn Profiling and counts unsupported profile records it drops.

### SignalFx exporter translated metrics[^b14]

Contrib 0.166.0 excludes `memory.total`, `process.cpu_time_seconds`, `system.disk.operations.total`, `system.network.io.total`, and `system.network.packets.total` by default. Adding one to `include_metrics` restores it and logs a deprecation warning with the replacement.

### Splunk HEC exporter oversized log batches[^b14]

In Contrib 0.166.0, the exporter splits and resends logs after HTTP 413 until the endpoint accepts them or an oversized single record is dropped as a permanent error. The `otelcol_exporter_splunkhec_approaching_capacity` counter records accepted requests with response codes 24 or 25 via the `splunk_response_code` attribute.

## Datadog

### Datadog scope attributes[^b1]

Enable `datadog.EnableScopeConvention` to emit span attributes `otel.scope.name` and `otel.scope.version` alongside the deprecated `otel.library.name` and `otel.library.version`. Legacy metric clients now send delta sums marked `datadog.metric.as_type=rate` as rate metrics.

### Datadog metrics exporter retries[^b2]

Enable `--feature-gates=+datadog.serializerexporter.UseSyncForwarder` so intake failures reach the Collector's queue and retry layer on the metrics serializer path. The path honors `retry_on_failure` and reports 5xx responses as retryable and 4xx responses as permanent failures.

### Datadog exporter metric units[^b9]

In 0.163.0, the beta `exporter.datadogexporter.AddUnits` gate sends metric units by default.

### Datadog connector and exporter HTTP client span names[^b14]

In Contrib 0.165.0, under the default naming logic, an HTTP client span's backend resource name includes its `url.template` when available, such as `GET /users/{id}`. With no template, the resource name uses the method alone.

### Datadog exporter log scope and gauge intervals[^b14]

In Contrib 0.165.0, the Datadog exporter emits `otel.scope.name` and `otel.scope.version` for log instrumentation scope and remaps deprecated `otel.library.*` attributes to those names. Opt in to `datadog.serializerexporter.EnableGaugeInterval` to set gauge reporting intervals with `datadog.gauge.interval`.

## Kafka transport and authentication

### Kafka exporter queue sizing[^b2]

With the opt-in `exporter.kafka.useRequestType` gate, `queue_batch.sizer: items` counts Kafka records across traces, metrics, logs, and profiles. Using `sending_queue.storage` with this gate fails startup.

### Kafka authentication and client configuration[^b7]

The Kafka exporter removes `auth.tls` and `auth.plain_text` in 0.160.0, and shared Kafka configuration removes `resolve_canonical_bootstrap_servers_only` and `auth.sasl.version` and replaces `group_rebalance_strategy` with `group_rebalance_strategies`. From 0.161.0, select at most one of `auth.sasl` and `auth.kerberos`, and supply a region for AWS MSK SASL validation in 0.162.0.

### Kafka mixed-signal topics[^b7]

Set `signal_header: true` on the Kafka exporter and receiving Kafka receivers, and configure each signal on the same `topic`. While enabled, reserve `otelcol.signal` for the exporter by removing it from `record_headers` and `include_metadata_keys`.

### Kafka metadata retry settings[^b7]

In 0.162.0, remove deprecated `metadata.full` from Kafka and Kafka Metrics receiver configurations and review explicit `metadata.retry.max` values, which now apply to consumer group and offset requests or scraper admin and offset requests, respectively, and default to `20`. The receivers and Kafka exporter also honor `metadata.retry.backoff`, with exporter produce retries governed by `retry_on_failure` and `timeout`.

### Kafka exporter record trace context[^b9]

In 0.163.0, the `kafka` exporter injects trace context into record headers using `service.telemetry.traces.propagators`.

### Kafka connection and decompression limits[^b9]

In 0.164.0, shared Kafka client configuration adds `dial_timeout` for broker connections and the Kafka receiver exposes `max_decompress_batch_bytes` in the consumer configuration.

### Kafka bearer-token file authentication[^b14]

In Contrib 0.165.0, the Kafka exporter and receiver can reference a `bearertokenauth` extension as `oauthbearer_token_source` for SASL/OAUTHBEARER. This supports a file populated by another process, such as a projected Kubernetes service account token.

### Kafka producer in-flight requests[^b14]

In Contrib 0.165.0, `producer.max_inflight_requests_per_broker` defaults to `1`. Higher values are supported with `required_acks` set to `0` or `1` and rejected with `required_acks: all`.

### Kafka message metadata for decoders[^b14]

In Contrib 0.165.0, Kafka passes message metadata for every signal to encoding extensions that implement the new optional message decoding interfaces with explicit client metadata.

## OpenSearch and ClickHouse

### OpenSearch exporter index templates[^b2]

Set `mapping: {mode: otel-v1, manage_index_template: true}` to create the `otel-v1-apm-span-index-template` and `otel-v1-logs-index-template` composable templates at startup, preserving existing templates of the same name. The option is valid only in `otel-v1` mode.

### OpenSearch exporter dynamic index values[^b2]

For `%{placeholder}` index names, the exporter treats an empty value, a value beginning with `.`, or a value containing `..` as missing. It tries the next attribute in precedence order and then the configured fallback.

### OpenSearch exporter metrics[^b7]

Contrib 0.160.0 writes one document per datapoint in `ss4o` and `otel-v1` mode, with default indexes of `ss4o_metrics-{dataset}-{namespace}` and `otel-v1-metrics`, respectively. Customize the metric index with `metrics_index`, `metrics_index_fallback`, and `metrics_index_time_format`.

### ClickHouse database engine[^b9]

In 0.163.0, set `database_engine: {name: Replicated}` on the ClickHouse exporter to select that database engine. With this engine, `ON CLUSTER` is applied only to `CREATE DATABASE`.

### ClickHouse exporter connection pool[^b14]

In Contrib 0.165.0, the pool follows `sending_queue.num_consumers` by default, with one connection per metric type per consumer for metrics. Explicit `max_open_conns` and `max_idle_conns` in `endpoint` or `connection_params` take precedence.

### ClickHouse exporter table compression[^b14]

In Contrib 0.165.0, newly created ClickHouse tables default to column codec `ZSTD(3)` in place of `ZSTD(1)`.

### OpenSearch exporter rollover and template overrides[^b14]

In Contrib 0.165.0, `mapping.ism.enabled` provisions an Index State Management policy and an initial write-aliased index at startup for rollover by size or age. `mapping.index_template_file` deep-merges a JSON overlay into the built-in template. Both are best-effort options for `otel-v1` mode.

```yaml
exporters:
  opensearch:
    mapping:
      mode: otel-v1
      ism:
        enabled: true
      index_template_file: /etc/otel/index-template.json
```

## Cloud exporters

### CloudWatch Logs event sizing and pod names[^b1]

The per-event truncation cap defaults to 256 KiB. Set `max_event_payload_bytes: 1048576` to opt into 1 MiB, and use `{PodName}` in `log_group_name` or `log_stream_name` with either the `k8s.pod.name` or legacy `pod` resource attribute.

### Azure Monitor HTTP success mapping[^b1]

Set `server_policy: otel` to treat server-span 4xx responses as successful in Application Insights. `additional_success_status_codes` applies to both server and client spans.

```yaml
telemetry_mappings:
  traces:
    http:
      success:
        server_policy: otel
        additional_success_status_codes: [404]
```

### AWS EMF exporter resource dimensions[^b7]

Migrate the AWS EMF exporter's `resource_to_telemetry_conversion` from `enabled` and `exclude_service_attributes` to `included` and `excluded` patterns, for example `resource_to_telemetry_conversion: {included: ["*"]}` for the old `enabled: true`. The `exporter.awsemf.DisableLegacyResourceToTelemetryConversion` gate disables the legacy fields.

### AWS X-Ray exporter semantic conventions[^b9][^b14]

In 0.164.0, enable `exporter.awsxray.EmitV1HTTPNetworkConventions` or `exporter.awsxray.EmitV1DBConventions` to read both current and legacy attributes in that category. Once span producers have migrated, also enable the matching `exporter.awsxray.DontEmitV0HTTPNetworkConventions` or `exporter.awsxray.DontEmitV0DBConventions` gate to stop reading legacy keys. All four gates default to disabled.

In Contrib 0.166.0, the beta `exporter.awsxray.EmitV1DBConventions` gate enables reading `db.namespace`, `db.system.name`, `db.query.text`, and `user.name` by default, with fallback to legacy database attributes.

### Azure Data Explorer exporter ID and exemplars[^b14]

In Contrib 0.165.0, the Azure Data Explorer exporter returns to beta. In 0.166.0, use `azure_data_explorer` in configuration in place of the deprecated `azuredataexplorer` alias. To store OTLP metric exemplars in an existing metrics table, add an `Exemplars:dynamic` column and its mapping entry if `metrics_table_json_mapping` is set.

### AWS Kinesis exporter idle connections[^b14]

In Contrib 0.166.0, set `idle_conn_timeout` on the exporter to control its HTTP client's idle connection timeout.

### Google Cloud Storage exporter metrics[^b14]

Contrib 0.166.0 adds metrics support to `google_cloud_storage`. The default encoding is `pmetric.JSONMarshaler`, and an encoding extension can supply another `pmetric.Marshaler`.

### Google Cloud Pub/Sub exporter scoped projects[^b14]

Contrib 0.166.0 accepts scoped and legacy domain-scoped project IDs inside topics, for example `projects/scope:my-project/topics/my-topic` and `projects/google.com:my-project/topics/my-topic`.

## Other exporters

### File exporter rotation[^b2]

The File exporter creates files with mode `0644` when rotation is enabled. On startup it renames legacy rotated backups from `name-timestamp.ext` to `name-timestamp-size.ext` so `max_backups` and `max_days` apply.

### Load Balancing exporter routing[^b7]

The Kubernetes resolver excludes endpoints marked unready in EndpointSlices, so set `publishNotReadyAddresses: true` on the Service to keep those endpoints eligible. In 0.162.0 the `randomness` routing key routes spans by the explicit OTel tracestate `rv`, with trace ID randomness as the fallback.

### Syslog exporter Unix sockets[^b7]

The Syslog exporter can send to Unix datagram sockets such as `/dev/log`.

### NATS exporter publishing[^b9]

In 0.163.0, the `nats` exporter publishes traces, metrics, and logs to per-signal subjects derived from OTTL value expressions. Omit `jetstream` because the exporter rejects that block at startup.

### NATS exporter Go configuration[^b9]

In 0.164.0, move direct Go assignments for `Endpoint`, `Pedantic`, `TLS`, and `Auth` under `Config.ClientConfig`. The auth types move into `internal/natsclient`.

### Load Balancing exporter service fallback[^b14]

With `routing_key: service`, logs in Contrib 0.165.0 and metrics in 0.166.0 that lack `service.name` are routed by a hash of their resource attributes. Logs can move to different backends on upgrade, and previously dropped metrics can now reach a backend.

### File exporter native compression framing[^b14]

In Contrib 0.166.0, with `exporter.file.nativeCompression` enabled, stream-decodable `text_encoding` output is newline-delimited after decompression. An unset `compression_params.level` uses the zstd default under the gate, and an explicit level also takes effect with the gate disabled.

## Authentication extensions

### Bearer token file startup[^b7]

The Bearer Token Auth extension can retry loading a token file while a mounted secret becomes available. Configure `retry_on_failure: {enabled: true, max_retries: 5, interval: 1s}` and set `wait_for_token_file: true` to block startup until the token is read.

### OIDC projected key rotation[^b7]

The OIDC extension reloads `public_keys_file` when a Kubernetes projected Secret changes its symlink target, so rotations can take effect without restarting the Collector.

### Basic Auth secret providers[^b9]

In 0.163.0, use `htpasswd.secret_provider` for server credentials or `client_auth.secret_provider` for client credentials. The referenced extension must implement `GetSecret` and `OnChange` on the `SecretProvider` interface so credentials can rotate without restarting the Collector.

### Google Client Auth extension ID[^b9]

In 0.164.0, use `google_client_auth` for the extension and its pipeline references. `googleclientauth` is a deprecated alias.

### Azure database authentication[^b14]

Contrib 0.165.0 adds a database credential provider to `azure_auth`, enabling Microsoft Entra authentication, including managed identity, for `sql_query` with Azure SQL and Azure Database for PostgreSQL. The `sql_server` receiver accepts a database credential provider through `db_auth`.

### Google Client Auth certificate federation[^b14]

In Contrib 0.165.0, `google_client_auth` supports X.509 certificate-based Workload Identity Federation through its credential detection.

### OIDC extension token format and JWKS[^b14]

Contrib 0.166.0 accepts compact signed JWTs and rejects signed tokens in JSON serialization. For a provider that publishes keys directly, set `jwks_url` at provider level to skip OIDC discovery and cache the verification keys for five minutes.

### Basic Auth extension ID[^b14]

In Contrib 0.166.0, use `basic_auth` for the extension and its references. `basicauth` is a deprecated alias.

## OpAMP management

### systemd notifications and OpAMP upgrades[^b1]

Enable the `sd_notify` extension to use the systemd notification protocol. OpAMP Supervisor supports `.tar.gz` Collector upgrade packages and adds `agent_binary` to select the agent executable.

### OpAMP Supervisor crash reports[^b2]

Set `agent: {collector_crash_log_snippet_kib: 4}` to include up to 4 KiB of recent Collector logs in crash-related health and remote configuration failure messages sent to the OpAMP server. This is disabled by default and accepts a positive limit up to 1024 KiB.

### OpAMP Supervisor configuration rollback[^b2]

Set `agent: {automatic_config_rollback: true}` to restore the last working remote configuration when an incoming one fails to apply. The Supervisor reports the restored configuration as applied.

### OpAMP Supervisor remote configuration capabilities[^b7][^b9][^b14]

In 0.161.0, `accepts_remote_config` enables both AcceptsRemoteConfig and ReportsRemoteConfig. Remove `reports_remote_config` from Supervisor capability settings before 0.163.0, when its presence starts failing startup.

The OpAMP Supervisor in 0.163.0 rejects `reports_remote_config: true` at startup. The option is scheduled for removal in 0.165.0.

Contrib 0.166.0 removes the Supervisor's deprecated `reports_remote_config` capability option.

### OpAMP extension raw configuration reporting[^b7]

Enable `reports_raw_config` with the `reports_effective_config` capability to send the unexpanded configuration under `raw` alongside the expanded configuration under the empty-string key. The raw copy preserves provider references and redacts typed opaque fields, while plaintext secrets written directly into configuration can appear in the report.

### OpAMP Supervisor telemetry and log rotation[^b7]

The Supervisor supports its own `telemetry.resource.detection/development.detectors` with `container`, `host`, `process`, and `service`. In 0.162.0, `agent.log` supports external copy-truncate rotation on Linux and Windows.

### OpAMP extension local sockets[^b9]

In 0.163.0, configure `socket` under `server.ws` or `server.http` with `transport: unix` for a Unix domain socket or `transport: npipe` for a Windows named pipe. With a socket configured, `endpoint` supplies the scheme, request path, and Host header, while the socket supplies the destination.

### OpAMP extension heartbeat capability[^b9]

In 0.164.0, `reports_heartbeat` is enabled by default, allowing the OpAMP server to configure the agent heartbeat interval.

### OpAMP Supervisor shutdown grace period[^b9]

In 0.164.0, `agent.stop_grace_period` defaults to `10s` and controls how long the Supervisor waits after a graceful shutdown signal before killing the Collector.

### OpAMP Supervisor interrupted configuration[^b14]

In Contrib 0.166.0, after a restart the Supervisor reports an interrupted remote configuration application as `FAILED` with its original hash. When `automatic_config_rollback` is enabled, it uses the last working configuration if available.

### OpAMP Supervisor identity in Collector telemetry[^b14]

In Contrib 0.166.0, set `agent.description.include_supervisor_instance_id: true` to copy the Supervisor's `service.instance.id` into Collector telemetry as `supervisor.service.instance.id`. The setting defaults to false.

## Storage and fleet extensions

### Pebble tail storage disk limit[^b1]

Set `max_storage_size_mib: 10240` on the `pebble_tail_storage` extension to cap disk usage for pending tail-sampling traces at 10 GiB.

### Sumo Logic fleet registration[^b1]

Set `fleet_id` on the `sumologic` extension to register the Collector in a fleet. If registration returns `invalid_fleet_id` or `fleet_not_found`, the extension retries without the fleet ID.

### Pebble tail storage read errors[^b9]

In 0.163.0, `on_read_error: drop_trace` is the default when a stored batch cannot be read or decoded. The storage extension deletes the trace and the tail sampling processor drops it without making a sampling decision. Set `on_read_error: return_partial` to keep the readable batches.

## Encodings and translators

### Google Cloud LogEntry RPC attributes[^b2]

Enable `extension.encoding.googlecloudlogentryencoding.DontEmitV0RPCConventions` to omit the deprecated `rpc.jsonrpc.error_code` and `rpc.jsonrpc.error_message` attributes from the encoding extension. It always emits `rpc.response.status_code`.

### Cloud log encoding defaults[^b7]

The AWS Logs Encoding extension emits `rpc.system.name` and fully qualified CloudTrail `rpc.method` values such as `ec2.amazonaws.com/StartInstances` by default in 0.160.0, alongside legacy RPC attributes. In 0.161.0, the Google Cloud LogEntry Encoding extension drops legacy `rpc.jsonrpc.error_code` and `rpc.jsonrpc.error_message` by default, and the Azure Encoding extension emits `exception.message` in place of `error.message` by default.

### Faro deployment environment migration[^b7][^b14]

In 0.161.0 the Faro receiver defaults to `deployment.environment.name` in place of `deployment.environment`. The gates are `pkg.translator.faro.EmitV1DeploymentEnvironmentConventions` and `pkg.translator.faro.DontEmitV0DeploymentEnvironmentConventions`.

In Contrib 0.166.0, `pkg.translator.faro.EmitV1DeploymentEnvironmentConventions` and `pkg.translator.faro.DontEmitV0DeploymentEnvironmentConventions` reach stable and can no longer be disabled. The translator also omits `deployment.environment.name` and `service.version` for empty input values.

### JSON Log Encoding integer values[^b7]

Set `parse_ints: true` in the `json_log_encoding` extension to preserve int64-range integer literals, including nested values in arrays, objects, and NDJSON. Decimal and exponent literals and integers outside that range still parse as `float64`.

### Azure Logs translator defaults[^b9]

In 0.164.0, `pkg.translator.azurelogs.EmitV1LogConventions` and `pkg.translator.azurelogs.DontEmitV0LogConventions` reach beta. The translator defaults to `code.function.name` and `code.file.path` in place of `code.function` and `code.filepath`, and always emits the `event.name` resource attribute.

### Azure diagnostic metric aggregates[^b9]

In 0.163.0, the Azure Encoding extension and Azure Event Hub receiver skip configured aggregates that are absent from a diagnostic record. This removes synthetic zero series for missing total, count, minimum, maximum, or average values.

### Google Cloud LogEntry decoding[^b9]

In 0.163.0, Cloud DNS logs use the string `vmInstanceIdString` for `host.id`. A bare trace ID is accepted, and unparseable IDs are preserved as `gcp.trace` or `gcp.span_id`. In 0.164.0, an unparseable `httpRequest.requestUrl` is kept as `url.full` without derived URL fields.

### Zipkin translator defaults[^b9]

In 0.164.0, the Zipkin translator defaults to `http.response.status_code`, `otel.scope.name`, and `otel.scope.version` in place of `http.status_code`, `otel.library.name`, and `otel.library.version`. The HTTP and scope convention gates reach beta.

### Jaeger translator HTTP attributes[^b14]

In Contrib 0.165.0, `pkg.translator.jaeger.EmitV1HttpConventions` and `pkg.translator.jaeger.DontEmitV0HttpConventions` reach beta. The translator defaults to `http.response.status_code` in place of `http.status_code`.

### Zipkin translator cloud resource identity[^b14]

In Contrib 0.165.0, `pkg.translator.zipkin.EmitV1CloudResourceConventions` and `pkg.translator.zipkin.DontEmitV0CloudResourceConventions` reach beta, so the translator emits `cloud.resource_id` in place of `faas.id` by default.

### Zipkin translator network attributes[^b14]

In Contrib 0.165.0, `pkg.translator.zipkin.EmitV1NetworkConventions` and `pkg.translator.zipkin.DontEmitV0NetworkConventions` reach stable. Migrate queries from `net.host.ip`, `net.peer.ip`, and `peer.service` to `network.local.address`, `network.peer.address`, and `service.peer.name`.

### AWS Logs Encoding CloudTrail RPC attributes[^b14]

In Contrib 0.165.0, decoded CloudTrail logs emit `rpc.system.name` by default. Disable the beta `extension.encoding.awslogsencoding.DontEmitV0RPCConventions` gate to restore `rpc.system` and `rpc.service`.

### Faro translator log fields[^b14]

In Contrib 0.165.0, the Faro translator preserves sub-millisecond timestamps in the log body's epoch-microsecond `timestamp_micros` field. It translates mobile metadata in `meta.device`, `meta.os`, and `meta.network` in both directions.

### Azure Encoding exception attributes[^b14]

In Contrib 0.166.0, `extension.azureencoding.EmitV1LogConventions` and `extension.azureencoding.DontEmitV0LogConventions` reach stable. The extension always writes `exception.message` in place of `error.message`.

## Source attributions

[^b1]: `2026-08-stable`.
[^b2]: `collector-0.157.0`.
[^b7]: `2026-09-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b9]: `2026-10-open-telemetry-opentelemetry-collector-contrib-release-notes`.
[^b14]: `2026-11-open-telemetry-opentelemetry-collector-contrib-release-notes`.
