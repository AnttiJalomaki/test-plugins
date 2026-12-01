# Observability and formatting

## Formatter migrations and structured values

### JSON formatter defaults (1.33.0)

The new JSON formatter always sorts properties and preserves their types, so `sort_properties` is ignored and duration values are numeric. Set `envoy.reloadable_features.logging_with_fast_json_formatter: false` to switch back temporarily.

### Non-finite metadata values (1.33.0)

Metadata formatters such as `DYNAMIC_METADATA` and `CLUSTER_METADATA` serialize `NaN` as `null` and `Infinity` as `inf`.

### Legacy route-header formatter migration (1.36.0)

Replace JSON-array arguments in route-header metadata formatters with colon-delimited paths such as `%DYNAMIC_METADATA(example.namespace:key)%` and `%UPSTREAM_METADATA(example.namespace:key)%`. Migrate `%PER_REQUEST_STATE(key)%` to `%FILTER_STATE(key:PLAIN)%`. The removal guard `envoy.reloadable_features.remove_legacy_route_formatter` defaults to `false` for this release.

### Substitution formatter operators (1.34.0)

`%CEL%` and `%METADATA%` can be used directly in substitution format strings when their extensions are linked into the build. Substitution formatters also support the `QUERY_PARAM`, `CUSTOM_FLAGS`, and `PATH` operators.

### Whitespace in response code details (1.34.0)

Use `%RESPONSE_CODE_DETAILS(ALLOW_WHITESPACES)%` to preserve whitespace. The default replaces whitespace with underscores.

### Typed CEL formatting (1.36.0)

Use `%TYPED_CEL%` in a format that supports typed values. For example, `server_error: "%TYPED_CEL(response.code >= 500)%"` inside `json_format` produces a JSON boolean.

### Access-log substitution (1.37.0)

`COALESCE` evaluates formatter operators in order and returns the first non-null value. `%REQUEST_HEADER(X?Y):Z%`, `%RESPONSE_HEADER(X?Y):Z%`, and `%RESPONSE_TRAILER(X?Y):Z%` are aliases for `REQ`, `RESP`, and `TRAILER`. A length specifier on `DYNAMIC_METADATA` truncates scalar output and preserves structured values.

### Span and query substitution (1.38.0)

Use `%SPAN_ID%` for the active downstream span ID. `QUERY_PARAMS` can output all query parameters in their original or decoded form. A `custom_response` local response policy can substitute `%TRACE_ID%` into the response body.

### File and secret substitution (1.38.0)

Formatter extensions support `%FILE_CONTENT(/path/to/file)%` and `%SECRET(name)%`. `HttpService.request_headers_to_add` can use secret substitution for authentication headers.

## Access-log timing and connection fields

### Upstream connection timing in access logs (1.33.0)

`%COMMON_DURATION%` can measure from `US_CX_BEG` to `US_CX_END` for connection establishment or to `US_HS_END` to include the handshake. For example, `%COMMON_DURATION(US_CX_BEG:US_CX_END:ms)%` logs the connection duration in milliseconds.

### Access-log address fields (1.33.0)

Use `%DOWNSTREAM_DIRECT_LOCAL_ADDRESS%` or `%DOWNSTREAM_DIRECT_LOCAL_ADDRESS_WITHOUT_PORT%` for the direct local socket address, and `%UPSTREAM_HOST_NAME_WITHOUT_PORT%` for the upstream host identifier with its port stripped.

### TLS SAN access-log fields (1.33.0)

Log certificate email SANs with `%DOWNSTREAM_LOCAL_EMAIL_SAN%` or `%DOWNSTREAM_PEER_EMAIL_SAN%` and otherName SANs with `%DOWNSTREAM_LOCAL_OTHERNAME_SAN%` or `%DOWNSTREAM_PEER_OTHERNAME_SAN%`.

### TCP tunnel byte counts (1.35.0)

TCP tunneling access logs support `%BYTES_RECEIVED%`, `%BYTES_SENT%`, `%UPSTREAM_HEADER_BYTES_SENT%`, `%UPSTREAM_HEADER_BYTES_RECEIVED%`, `%UPSTREAM_WIRE_BYTES_SENT%`, and `%UPSTREAM_WIRE_BYTES_RECEIVED%`.

### Decompressed header sizes in access logs (1.36.0)

Use `%UPSTREAM_DECOMPRESSED_HEADER_BYTES_RECEIVED%`, `%UPSTREAM_DECOMPRESSED_HEADER_BYTES_SENT%`, `%DOWNSTREAM_DECOMPRESSED_HEADER_BYTES_RECEIVED%`, and `%DOWNSTREAM_DECOMPRESSED_HEADER_BYTES_SENT%` to log header byte counts after decompression.

### Access-log timing and connection fields (1.37.0)

Use `US_RX_BODY_BEG` in `COMMON_DURATION` for the start of upstream response body reception and `LISTENER_FILTER_CHAIN` in `METADATA` for listener filter-chain metadata. For internal listener connections, the endpoint-ID operators are `%DOWNSTREAM_LOCAL_ADDRESS_ENDPOINT_ID%`, `%DOWNSTREAM_DIRECT_LOCAL_ADDRESS_ENDPOINT_ID%`, and `%UPSTREAM_REMOTE_ADDRESS_ENDPOINT_ID%`. `REQUESTED_SERVER_NAME` supports returning SNI and host values with parameters.

### Access-log address masking (1.38.0)

Address operators ending in `_WITHOUT_PORT` accept a prefix length and return a masked address in CIDR notation. For example, `%DOWNSTREAM_REMOTE_ADDRESS_WITHOUT_PORT(16)%` returns `10.1.0.0/16` for `10.1.10.23`.

### Access-log connection attempts and closes (1.38.0)

Use `%UPSTREAM_HOSTS_ATTEMPTED%` or `%UPSTREAM_HOST_NAMES_ATTEMPTED%` and their `_WITHOUT_PORT` variants to log upstream attempts. `%UPSTREAM_CONNECTION_IDS_ATTEMPTED%` records their connection IDs.

`%DOWNSTREAM_LOCAL_CLOSE_REASON%` and `%UPSTREAM_LOCAL_CLOSE_REASON%` report local close reasons. `%DOWNSTREAM_DETECTED_CLOSE_TYPE%` and `%UPSTREAM_DETECTED_CLOSE_TYPE%` report `Normal`, `LocalReset`, or `RemoteReset`.

### Connection timing in access logs (1.39.0)

`COMMON_DURATION` supports `DS_CX_BEG` and `DS_CX_END` in HTTP, with the end time populated only for requests active when the downstream connection closes. TCP proxy supports both downstream time points plus `US_CX_BEG` and `US_CX_END`.

### Access-log connection and routing fields (2026-10-envoyproxy-envoy-release-notes)

Access logs can report downstream handshake time points, connection RTT, listener name, and time to resolve the route. Formatter configuration supports CEL expressions, and histograms can use nanosecond units.

## CEL attributes and evaluation

### CEL request and virtual-host attributes (1.33.0)

`upstream.request_attempt_count` reports upstream attempts, and `upstream.cx_pool_ready_duration` measures from upstream request creation to connection pool readiness. `xds.virtual_host_name` and `xds.virtual_host_metadata` expose the selected virtual host.

### CEL extensions and upstream locality (1.34.0)

CEL expressions can use the regex functions `re.extract`, `re.capture`, and `re.captureN`. The `upstream.locality` attribute exposes the selected upstream locality.

### Virtual-host metadata after a route miss (1.35.0)

`%METADATA%` and `%CEL%` can access the selected virtual host’s metadata even when none of its routes match.

### CEL evaluation options (1.37.0)

Use `cel_config` on RBAC policies and CEL access-log filters to configure string conversion, concatenation, and extensions such as `replace()` and `split()` per expression. Request and response header byte counts are also available as attributes.

## Tracing and propagation

### Request-ID trace reasons (1.33.0)

`pack_trace_reason: false` disables parsing the trace reason from `x-request-id`. With packing enabled, an externally supplied request ID has its trace reason cleared.

### Empty request IDs (1.34.0)

With `generate_request_id` enabled, an empty `x-request-id` now triggers ID generation just like an absent header.

### Tracing after a route refresh (1.36.0)

A route refresh reapplies the new route’s sampling decision and decoration to the active span. With `pack_trace_reason` enabled, a request already marked for tracing keeps that mark. Set `envoy.reloadable_features.trace_refresh_after_route_refresh: false` to restore the previous behavior.

### OpenTelemetry span cache (1.35.0)

Set `max_cache_size` on the OpenTelemetry tracer to limit how many spans it caches before flushing.

### OpenTelemetry sampling precedence (1.39.0)

The OpenTelemetry tracer honors the request-entry tracing decision, including `overall_sampling`, even when a propagated `traceparent` or the tracer's sampler indicates that it should sample the span.

### Tracing formatters (1.37.0)

Use a substitution-formatted custom tag `value` to read request and response data, or to read `%REQUEST_PROPERTY%` and `%RESPONSE_PROPERTY%` in generic proxy. Request-header custom tags read HTTP headers only, with `envoy.reloadable_features.get_header_tag_from_header_map: false` available for compatibility. Downstream and upstream span operation names can also use substitution formatting.

### Zipkin W3C propagation (1.36.0)

Set `trace_context_option: USE_B3_WITH_W3C_PROPAGATION` to extract W3C trace context when B3 headers are absent and inject both formats upstream. The default `USE_B3` uses B3 alone.

### Zipkin collector HTTP service (1.36.0)

Configure `collector_service` as an `HttpService` to send custom headers and use a full URI for the collector. A full URI supplies the request host and path, while a path-only URI uses the cluster name as the host. This setting takes precedence over `collector_cluster`, `collector_endpoint`, and `collector_hostname`.

### OpenTelemetry exporters and client spans (2026-10-envoyproxy-envoy-release-notes)

OpenTelemetry supports custom exporters, instrumentation scope, and typed custom tags. The `ext_authz` and `ext_proc` filters emit client spans for their service calls.

## Log export and application logs

### Access-log volume and metrics (1.37.0)

Use `ProcessRateLimitFilter` to limit access-log emission at process scope. A metrics access logger can emit configurable metrics, and `--file-flush-min-size-kb` sets the minimum file-log flush size in kilobytes.

### OpenTelemetry access-log export (1.37.0)

Use top-level `http_service` for HTTP export or `grpc_service` for gRPC. Put `log_name`, `buffer_flush_interval`, `buffer_size_bytes`, `filter_state_objects_to_log`, and `custom_tags` at the top level when migrating from the deprecated `common_config`.

### Statistics and access logs from network filters (1.38.0)

The stats access logger accepts custom statistics, including gauges. Network filters can register access logger instances.

### gRPC access log delivery counters (1.39.0)

Watch `grpc_entries_flushed` and `grpc_entries_flush_failed` for delivery to the gRPC log service. `logs_written` and `logs_dropped` account for buffering.

### Application log formatting (1.39.0)

`--log-stacktrace-single-entry` keeps a multiline stack trace in one log entry. The `%N` flag inserts the running version in `--log-format` or `application_log_config.log_format`.

## Tap streaming and sampling

### Streamed tap flushing (1.36.0)

A streamed tap flushes buffered trace data held longer than 15 seconds even when it stays below the configured size threshold.

### Transport tap connection information (1.34.0)

Set `SocketTapConfig.set_connection_per_event: true` when each transport tap event needs to carry connection information.

### Tap sampling (1.39.0)

`tap_enabled` now gates the tap predicate per HTTP request or per transport-socket connection, so existing fractional settings take effect on upgrade. When sampling is configured, the first segment of each tap stream carries `configured_sample_rate`, and skipped traffic increments `rq_sampled_out` or `cx_sampled_out`.

## Metrics identity and filtering

### Cluster statistics names (1.38.0)

Cluster statistics created through the production cluster info factory, including HDS clusters, now honor `alt_stat_name`. Dashboards keyed on the configured cluster name may need the alternate name.

### Per-listener and per-cluster stats matching (1.38.0)

Set `envoy.stats_matcher` in a listener's `metadata.typed_filter_metadata` to replace its global matcher with a typed `StatsMatcher`. A value that fails to unpack rejects the listener config unless `envoy.reloadable_features.strict_stats_matcher_unpacked` is set to `false`. xDS can also configure stats matching per cluster.

### Endpoint statistics identity and tag overrides (1.39.0)

Set `Endpoint.observability_name` to distinguish per-endpoint metrics for endpoints that share an address. `allow_default_tag_overrides` lets custom `stats_tags` extractors replace built-in tags of the same name while `use_all_default_tags` remains enabled.

### Istio peer metadata label precedence (2026-10-envoyproxy-envoy-release-notes)

Versions 1.39.5 and 1.40.1 again prefer a peer's `app` and `version` labels for source and destination telemetry. Fall back to `app.kubernetes.io/name` and `app.kubernetes.io/version`, respectively, when the corresponding short label is absent or empty.

## Metric exports and native histograms

### OpenTelemetry metric resource attributes (1.36.0)

The OTLP statistics sink uses the resource attributes from the OpenTelemetry tracer’s `resource_detectors`.

### OpenTelemetry metric conversions (1.36.0)

Set `custom_metric_conversions` on the OTLP statistics sink to rename statistics, attach static labels, or aggregate several statistics into generated metrics.

### Metrics batching and filtering (1.37.0)

Set Metrics Service `batch_size` to the maximum number of metric families per gRPC message. Zero or an unset value sends all families in one message. In the OTLP statistics sink, a custom metric conversion can discard matching statistics using `DropAction`.

### Prometheus protobuf and native histograms (1.38.0)

Set `scrape_protocols: [PrometheusProto]` in the Prometheus scrape configuration to negotiate protobuf exposition, or request it explicitly with `prom_protobuf=1`. Add `histogram_buckets=prometheusnative` for native histograms in the protobuf response.

```text
/stats/prometheus?prom_protobuf=1&histogram_buckets=prometheusnative
```

### Prometheus native histogram quantiles (2026-10-envoyproxy-envoy-release-notes)

Versions 1.38.7, 1.39.4, and 1.40.0 correct native histogram bucket indices exported one bucket too low since 1.38.0. Prometheus quantiles can rise after upgrading because observations are now placed in the correct ranges.

### OTLP statistics over HTTP (1.38.0)

Set `http_service` in the OpenTelemetry statistics `SinkConfig` to export OTLP metrics directly over HTTP. The sink now omits empty delta counters and histograms.

### Kafka statistics sink (1.38.0)

The contrib extension `envoy.stat_sinks.kafka` publishes metrics to Kafka using `KafkaStatsSinkConfig`. Choose JSON or protobuf output. The protobuf output uses the same `StreamMetricsMessage` format as the gRPC metrics service sink.

### OpenTelemetry metric request size (1.39.0)

Set `max_data_points_per_request` on the OpenTelemetry stat sink to split metric exports at a configured data-point count.

## Transport failure diagnosis

### Upstream transport failure details (1.39.0)

Downstream HTTP response bodies now omit upstream transport failure reasons by default. Use `%UPSTREAM_TRANSPORT_FAILURE_REASON%` in access logs to diagnose them.
