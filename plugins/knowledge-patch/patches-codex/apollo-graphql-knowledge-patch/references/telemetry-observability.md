# Router Telemetry and Observability

## Metric names and migration

### Metric name and instrument replacements

*Apollo Router; source batches: 2.0.0, router-v2-migration, router-v2-migration-update-2.*

Router 2.0 renames existing metrics to follow OpenTelemetry conventions, so update dashboards and alerts that reference the old names. Traces sent to GraphOS use OpenTelemetry by default. [Upgrade guide](https://www.apollographql.com/docs/graphos/reference/upgrade/from-router-v1)

Update queries that read removed counters or timers using these instruments and attributes.

- `apollo_router_http_requests_total` and `apollo_router_http_request_duration_seconds` move to `http.server.request.duration` for inbound requests and `http.client.request.duration` for subgraph requests. Use the histogram count for request totals.
- For `apollo_router_timeout`, filter those duration metrics by `http.response.status_code=504`. For `apollo_router_http_request_retry_total`, read `http.request.resend_count` on `http.client.request.duration` with `default_requirement_level: recommended`.
- Replace `apollo_router_session_count_active` with `http.server.active_requests`. The open-connection replacement for `apollo_router_session_count_total` is `apollo.router.open_connections`, available from 2.1.0.
- For `apollo_require_authentication_failure_count`, filter `http.server.request.duration` by `http.response.status_code=401`. Replace `apollo_authentication_failure_count` and `apollo_authentication_success_count` with `apollo.router.operations.authentication.jwt`. The `authentication.jwt.failed` attribute is true for failures and false or absent for successes.
- Replace `apollo_router_deduplicated_subscriptions_total` with `apollo.router.operations.subscriptions` filtered by `subscriptions.deduplicated`.
- Use the histogram counts of `apollo.router.cache.hit.time` and `apollo.router.cache.miss.time` for `apollo_router_cache_hit_count` and `apollo_router_cache_miss_count`, respectively. The span LRU metric gains an extra namespace segment, changing from `apollo_router_span_lru_size` to `apollo.router.exporter.span.lru.size`.

Update references to these v1 metrics to use their v2 names.

```text
apollo_router_opened_subscriptions           → apollo.router.opened.subscriptions
apollo_router_cache_hit_time                 → apollo.router.cache.hit.time
apollo_router_cache_miss_time                → apollo.router.cache.miss.time
apollo_router_cache_size                     → apollo.router.cache.size
apollo_router_state_change_total             → apollo.router.state.change.total
apollo_router_uplink_fetch_count_total       → apollo.router.uplink.fetch.count.total
apollo_router_uplink_fetch_duration_seconds  → apollo.router.uplink.fetch.duration.seconds
```

### Request processing timers

*Apollo Router; source batch: router-v2-migration.*

Remove uses of `apollo_router_span`, `apollo_router_processing_time`, `Context::busy_time()`, `Context::enter_active_request()`, `context::BusyTimer`, and `context::BusyTimerGuard`. Use the `busy_ns` and `idle_ns` trace span attributes to inspect active and idle time in nanoseconds.

### JWT authentication counters

*Apollo Router; source batch: 2.2.0.*

`apollo.router.operations.authentication.jwt` now counts successful JWT authentication with `authentication.jwt.failed=false`, as well as failures with `true`. The success-only `apollo.router.operations.jwt` counter is deprecated.

### Metric renaming

*Apollo Router; source batch: 2.8.0.*

Use an OpenTelemetry metrics view to export an instrument under a different name. [Metrics view configuration](https://www.apollographql.com/docs/graphos/routing/observability/router-telemetry-otel/telemetry-pipelines/metrics-exporters/overview#renaming-metrics)

### State-change metric event values

*Apollo Router; source batch: 2.9.0.*

Remove the `_redacted` suffix from event filters for `apollo.router.state.change.total`, for example by changing `updateconfiguration_redacted` to `updateconfiguration`. `UpdateLicense` events still append the license state name.

### Active session metric deprecation

*Apollo Router; source batch: 2.16.0.*

`apollo.router.session.count.active` continues to be emitted and now produces a startup deprecation warning. If `telemetry.instrumentation.instruments.default_requirement_level` is `none`, enable the replacement `http.server.active_requests` manually.

## Trace defaults, exporters, and reporting

### Trace and usage-reporting settings

*Apollo Router; source batch: router-v2-migration.*

`telemetry.instrumentation.spans.mode` now defaults to `spec_compliant`. Under `telemetry.apollo`, `signature_normalization_algorithm` defaults to `enhanced` and `metrics_reference_mode` defaults to `extended`. Rename the old `experimental_otlp_tracing_sampler` setting to `otlp_tracing_sampler`.

### OTLP usage reporting default

*Apollo Router; source batch: router-v2-migration-update-2.*

Router 2.x enables operation usage reporting over OTLP by default. In Router 1.x it was opt-in starting with 1.49.0.

### Jaeger export over OTLP

*Apollo Router; source batch: router-v2-migration.*

Replace the `jaeger` tracing exporter with `otlp` and keep `propagation.jaeger` if clients still send Jaeger trace headers. The guide enables Jaeger collector ingestion with `COLLECTOR_OTLP_ENABLED=true` on port 4317 for gRPC or 4318 for HTTP.

```yaml
telemetry:
  exporters:
    tracing:
      propagation:
        jaeger: true
      otlp:
        enabled: true
```

### Extended error metrics preview

*Apollo Router; source batch: 2.1.0.*

Rename `telemetry.apollo.errors.experimental_otlp_error_metrics` to `telemetry.apollo.errors.preview_extended_error_metrics`. The preview supports Connectors and respects the `send` setting under `telemetry.apollo.errors.subgraph.all` or a named subgraph. With `redact: true`, choose `Extended` in `redaction_policy` to retain `extensions.code` in reports or `Strict` to redact it.

### Hosted OTLP metrics delivery

*Apollo Router; source batch: 2.1.0.*

In 2.1.0, `telemetry.apollo.batch_processor.scheduled_delay` and `max_export_timeout` control the hosted OTLP metrics export interval and timeout, respectively. Starting in 2.1.2, realtime Studio metrics use `scheduled_delay` and other Studio metrics use a fixed 60-second interval.

### Separate telemetry batch processors

*Apollo Router; source batch: 2.7.0.*

Configure hosted tracing, OTLP metrics, and usage-report metrics independently. If the new settings are absent, the Router falls back to `telemetry.apollo.batch_processor` and logs the effective configuration at startup.

```yaml
telemetry:
  apollo:
    tracing:
      batch_processor:
        max_export_timeout: 130s
        scheduled_delay: 5s
        max_export_batch_size: 512
        max_concurrent_exports: 1
        max_queue_size: 2048
    metrics:
      otlp:
        batch_processor:
          scheduled_delay: 13s # Configuration gauge metrics keep a fixed interval.
          max_export_timeout: 30s
      usage_reports:
        batch_processor:
          max_export_timeout: 30s
          scheduled_delay: 5s
          max_queue_size: 2048
```

### OTLP HTTP endpoints and environment-variable migration

*Apollo Router; source batches: 2.4.0, 2.11.0, 2.13.0.*

**Router 2.13.0.** Remove `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, and `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` from the Router environment and configure endpoints in Router YAML. Setting any of these variables now prevents startup.

**Router 2.11.0.** The Router logs a startup warning when `OTEL_EXPORTER_OTLP_ENDPOINT` is set because it takes precedence over default endpoints and can redirect GraphOS trace export.

**Router 2.4.0.** OTLP metrics export over HTTP now uses the correct path for the default endpoint. Configure destinations with `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`, or `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`. For HTTP endpoints without TLS configured through these variables, the exporter can log protocol errors while still delivering metrics and traces.

### Cumulative OTLP UpDownCounters

*Apollo Router; source batch: 2.7.0.*

The Router exports OTLP UpDownCounter values cumulatively even when delta temporality is configured. Treat each exported value as the current aggregate.

### Telemetry exporter reloads

*Apollo Router; source batch: 2.8.0.*

Schema reloads retain existing telemetry exporters. The Router recreates exporters when the relevant configuration changes.

### Push metrics retries

*Apollo Router; source batch: 2.13.0.*

GraphOS and OTLP push metrics exporters retry failed exports up to three times with jittered exponential backoff.

### OpenTelemetry 0.31 and Zipkin export

*Apollo Router; source batch: 2.13.0.*

Rust plugins that use OpenTelemetry directly need to update for 0.31.0. The native Zipkin exporter is deprecated and loses service-name configuration, so use OTLP to send traces to Zipkin with a configured service name.

### Hosted OTLP over HTTP and through proxies

*Apollo Router; source batch: 2.14.0.*

Set the experimental protocol options to `http` for hosted OTLP trace and metrics export over HTTP. With this transport, the exporters honor `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`. For TLS inspection, add the proxy's root certificate to the Router's trust store.

```yaml
telemetry:
  apollo:
    experimental_otlp_tracing_protocol: http
    experimental_otlp_metrics_protocol: http
```

### Sampling by trace exporter

*Apollo Router; source batch: 2.16.0.*

Set `sampler` on `telemetry.exporters.tracing.otlp`, `zipkin`, or `datadog`, or on `telemetry.apollo`, to specify an absolute fraction of all requests for that exporter. The Router rejects a per-exporter rate above `telemetry.exporters.tracing.common.sampler` at startup.

```yaml
telemetry:
  exporters:
    tracing:
      common:
        sampler: 0.1
      otlp:
        enabled: true
        endpoint: http://localhost:4317
        sampler: 0.02
```

With `preview_datadog_agent_sampling` enabled, the Router forwards all spans to the agent through the `datadog` exporter and ignores that exporter's `sampler`. The OTLP exporter still samples and logs a startup warning because this can leave traces incomplete if it also points to the agent.

### Fleet detection metrics and telemetry opt-out

*Apollo Router; source batch: 2.5.0.*

`APOLLO_TELEMETRY_DISABLED` disables anonymous telemetry. Fleet detection metrics are identifiable telemetry and are emitted independently of that setting.

## Subgraph Insights configuration

### Subgraph Insights histogram and configuration names

*Apollo Router; source batches: 2.6.0, 2.7.0, 2.8.0.*

**Router 2.6.0.** Enable the experimental subgraph fetch-duration histogram with the following setting. The histogram is exported exclusively to GraphOS and has fixed instrumentation. The existing `http.client.request.duration` measures the same duration and supports customization and third-party OpenTelemetry export.

```yaml
telemetry:
  apollo:
    experimental_subgraph_metrics: true
```

**Router 2.7.0.** Rename `telemetry.apollo.experimental_subgraph_metrics` to `telemetry.apollo.preview_subgraph_metrics` when upgrading to 2.7.0.

```yaml
telemetry:
  apollo:
    preview_subgraph_metrics: true
```

**Router 2.8.0.** Subgraph Insights metrics are generally available. Rename `telemetry.apollo.preview_subgraph_metrics` to `telemetry.apollo.subgraph_metrics`.

```yaml
telemetry:
  apollo:
    subgraph_metrics: true
```

## Metric resources, units, cardinality, and views

### Custom metric attributes

*Apollo Router; source batch: router-v2-migration.*

Move fields from `telemetry.exporters.metrics.common.attributes` to `common.resource` for static values, or set dynamic attributes on each instrument that needs them.

```yaml
telemetry:
  exporters:
    metrics:
      common:
        resource:
          deployment_environment: staging
  instrumentation:
    instruments:
      router:
        http.server.request.duration:
          attributes:
            request_content_type:
              request_header: content-type
              default: application/json
```

### Prometheus resource labels

*Apollo Router; source batch: 2.4.0.*

Set `telemetry.exporters.metrics.prometheus.resource_selector` to `all` to add resource attributes as labels on every exported Prometheus metric. The default `none` exposes those attributes through `target_info` only.

```yaml
telemetry:
  exporters:
    metrics:
      common:
        resource:
          deployment_environment: staging
      prometheus:
        enabled: true
        resource_selector: all
```

### Metric cardinality overflow and configurable limits

*Apollo Router; source batches: 2.1.0, 2.16.0.*

**Router 2.1.0.** Use `apollo.router.telemetry.metrics.cardinality_overflow` to count overflow events. In this release an overflow indicates that a metric exceeded 2,000 attribute combinations in a batch and the excess attributes were ignored.

**Router 2.16.0.** Set `telemetry.exporters.metrics.common.cardinality_limit` to override the default of 2,000 distinct attribute combinations per metric, and set `cardinality_limit` on a view to override it for one metric. Excess combinations are aggregated into one series tagged `otel_metric_overflow="true"`, and raising the limit increases memory usage.

```yaml
telemetry:
  exporters:
    metrics:
      common:
        cardinality_limit: 5000
        views:
          - name: http.server.request.duration
            cardinality_limit: 20000
```

### Duration instrument units

*Apollo Router; source batch: 2.8.0.*

Telemetry instruments with `value: duration` now record in the configured unit. Use `s` (the default), `ms`, `us`, or `ns`. Before 2.8.0, measurements were always recorded in seconds.

```yaml
telemetry:
  instrumentation:
    instruments:
      subgraph:
        example.request.duration:
          value: duration
          type: histogram
          unit: ms
          description: Subgraph request duration in milliseconds
```

### Histogram buckets for longer timeouts

*Apollo Router; source batch: 2.11.0.*

The default duration histogram buckets span `0.001` to `10.0` seconds. Extend `telemetry.exporters.metrics.common.buckets` to cover longer configured timeouts.

```yaml
telemetry:
  exporters:
    metrics:
      common:
        buckets: [0.001, 0.01, 0.1, 1, 5, 10, 30, 60]
```

### Native aggregation for metric views

*Apollo Router; source batch: 2.16.0.*

Views that omit `aggregation` now preserve their instrument's native aggregation, so a counter with a view can switch from histogram series to a counter series. To keep histogram output for an existing dashboard or alert, set the view's `aggregation` explicitly, for example `aggregation: { histogram: { buckets: [0.1, 0.5, 1.0] } }`.

## Response selectors, errors, and event conditions

### Subgraph response selectors

*Apollo Router; source batch: router-v2-migration.*

Replace `subgraph_response_body` with `subgraph_response_data` or `subgraph_response_errors`. Start JSONPath at the data object or the errors array, respectively.

```yaml
telemetry:
  instrumentation:
    instruments:
      subgraph:
        http.client.request.duration:
          attributes:
            item_id:
              subgraph_response_data: $.item.id
            error_code:
              subgraph_response_errors: $[*].extensions.code
```

### Header-conditional logging

*Apollo Router; source batch: router-v2-migration.*

Replace `telemetry.exporters.logging.experimental_when_header` with request and response events under `telemetry.instrumentation.events`. Use `request_header` at the Router and supergraph stages and `supergraph_request_header` at the subgraph stage to match the original header.

```yaml
telemetry:
  instrumentation:
    events:
      subgraph:
        request:
          level: info
          condition:
            eq:
              - supergraph_request_header: apollo-router-log-request
              - my_client
```

### Conditional telemetry events

*Apollo Router; source batch: 2.2.0.*

Conditions now apply correctly to standard `response` and `error` events and to custom events. A response event can evaluate the request header used in its condition.

### Integer error codes in telemetry

*Apollo Router; source batch: 2.2.0.*

The Router converts integer error codes to strings for error reporting.

### Value completion errors

*Apollo Router; source batch: 2.1.0.*

Filter `apollo.router.graphql.error` and `apollo.router.operations.error` by `code=RESPONSE_VALIDATION_FAILED` to detect value completion errors omitted from the GraphQL `errors` array.

### GraphQL, Connector, and demand-control error traces

*Apollo Router; source batches: 2.1.0, 2.3.0, 2.16.0.*

**Router 2.1.0.** Connector and demand-control errors now add span events carrying the GraphQL error code.

**Router 2.3.0.** Traces sent to GraphOS include the original error message and path for Connector and demand-control errors.

**Router 2.16.0.** With `telemetry.apollo.errors.preview_extended_error_metrics: enabled`, GraphQL errors counted by `apollo.router.operations.error` also produce span events with `graphql.error.extensions.code`, including subgraph, supergraph, execution, and Router parse and validation errors. Connector and demand-control errors retain their source-span events.

### Router response body telemetry

*Apollo Router; source batch: 2.3.0.*

Use `response_body: true` to capture the HTTP response body as a Router span attribute.

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          response_payload:
            response_body: true
```

### GraphQL error telemetry selector

*Apollo Router; source batch: 2.4.0.*

Use `on_graphql_error` at the Router or supergraph stage. The selector now returns a boolean, including `false` for responses without GraphQL errors.

### Router response errors in telemetry

*Apollo Router; source batch: 2.7.0.*

Use `response_errors` on a Router telemetry event to extract fields from the response's errors array with JSONPath. This example logs the first error's message on `router.error`.

```yaml
telemetry:
  instrumentation:
    events:
      router:
        router.error:
          attributes:
            error_message:
              response_errors: "$.[0].message"
```

### Service attribution for entity errors

*Apollo Router; source batch: 2.7.0.*

Hosted error metrics now include the `service` attribute for `_entities` fetch errors, so those errors are counted against the originating subgraph or connector.

### Connector custom instrument selectors

*Apollo Router; source batch: 2.6.0.*

Use `supergraph_operation_name` and `supergraph_operation_kind` to select the supergraph operation's name and kind, and `request_context` to read a request context key. `connector_on_response_error` returns `true` when the response fails the configured `is_successful` condition, or when the status is anything other than HTTP 200 if the condition is unset.

Select the `boolean` variant of `connector_request_mapping_problems` or `connector_response_mapping_problems` to detect whether the corresponding mapping has any problems. For example, within a Connector custom instrument's attributes:

```yaml
attributes:
  request_mapping_failed:
    connector_request_mapping_problems: boolean
  response_mapping_failed:
    connector_response_mapping_problems: boolean
```

### Request header conditions at response time

*Apollo Router; source batch: 2.13.0.*

Response-stage coprocessors and telemetry events now accept a `request_header` selector inside an `exists` condition. When the request header is absent, the Router skips the response-stage call or event.

```yaml
condition:
  exists:
    request_header: x-debug
```

### Primary deferred response selector

*Apollo Router; source batch: 2.15.0.*

In the supergraph `on_response` and `on_response_event` scopes, `is_primary_response: true` returns `true` for the first `@defer` response part and `false` for subsequent parts.

### GraphQL error conditions on deferred responses

*Apollo Router; source batch: 2.15.0.*

Router and supergraph coprocessors and telemetry now evaluate `on_graphql_error` against each multipart `@defer` response part. Use `on_graphql_error: false` to match payloads without GraphQL errors at the router, supergraph, or subgraph stage.

### Router GraphQL error aggregates

*Apollo Router; source batch: 2.16.0.*

Use `response_errors_count` to count JSONPath matches against the serialized Router response's GraphQL errors array. Use `response_errors_field` to evaluate a path on each error and emit the matches as an OpenTelemetry string array.

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          graphql.error.count:
            response_errors_count: "$[*]"
          graphql.error.codes:
            response_errors_field: "$.extensions.code"
```

### Static telemetry selector deprecation

*Apollo Router; source batch: 2.16.0.*

Replace bare string attributes such as `my_attribute: "value"` with `my_attribute: { static: "value" }` to avoid a startup deprecation warning. The object form also accepts boolean, integer, floating-point, and array values.

## Span and log attributes

### Coprocessor outbound HTTP spans

*Apollo Router; source batch: 2.2.0.*

Coprocessor calls emit a client span with `otel.original_name: http_request` and an exported name of `POST <url>`. The span carries `http.request.method`, `server.address`, `server.port`, and `url.full`.

### Client metadata overrides in traces

*Apollo Router; source batch: 2.2.0.*

Starting in 2.2.1, plugins on the `router` service can update `apollo::telemetry::client_name` and `apollo::telemetry::client_version` for exported spans and traces.

### Path-only `http.route`

*Apollo Router; source batch: 2.2.0.*

Starting in 2.2.1, the span attribute `http.route` contains the path with the query string removed.

### Outbound HTTP request header span attributes

*Apollo Router; source batch: 2.8.0.*

Use `request_header` in `http_client` span attributes to capture an outbound request header, including one added by Rhai.

```yaml
telemetry:
  instrumentation:
    spans:
      mode: spec_compliant
      http_client:
        attributes:
          http.request.header.x-example:
            request_header: x-example
```

### Outbound HTTP span status

*Apollo Router; source batch: 2.11.0.*

Outbound `http_request` spans record `http.response.status_code` and can also carry `error.type` for non-success responses.

### Outbound HTTP client span attributes

*Apollo Router; source batch: 2.12.0.*

Attributes configured under `telemetry.instrumentation.spans.http_client` now appear on the `http_request` span. Update trace queries that looked for them on `subgraph_request`.

### HTTP client span attribute limitations

*Apollo Router; source batch: 2.13.0.*

The Router fails to start if an attribute under `telemetry.instrumentation.spans.http_client` uses a condition or the `static` selector.

### Request context IDs in telemetry

*Apollo Router; source batch: 2.13.0.*

Use `context_id: true` on Router, supergraph, subgraph, or connector instrumentation to correlate spans, logs, and custom events for a request. Its value matches Rhai's `request.id`.

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          request.id:
            context_id: true
```

### Client library metadata validation

*Apollo Router; source batch: 2.13.0.*

The Router validates client library names and versions for client awareness and telemetry and rejects invalid values from both HTTP headers and operation extensions.

### Structured JSON log attributes

*Apollo Router; source batch: 2.14.0.*

Set `expand_json_string_values: true` on a stdout or file JSON formatter to emit string attributes that contain valid JSON objects or arrays as structured fields. This lets log queries address nested fields from selectors such as `response_errors: "$[*]"`.

### Standard Router span attribute aliases

*Apollo Router; source batch: 2.14.0.*

Use `alias` on `client.name`, `client.version`, `http.route`, or `http.request.method` under `telemetry.instrumentation.spans.router.attributes` to rename the emitted attribute.

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          http.route:
            alias: http_route
```

### Telemetry header redaction overrides

*Apollo Router; source batch: 2.16.0.*

A header selector in a span, event, or instrument attribute can set `redact: mask` to force masking or `redact: allow` to emit the raw value. Omit `redact` to follow the applicable masking configuration.

```yaml
telemetry:
  instrumentation:
    spans:
      router:
        attributes:
          custom.auth:
            request_header: authorization
            redact: mask
```

### Client metric attribute selectors

*Apollo Router; source batch: 2.16.0.*

Router metric attributes `client.name` and `client.version` accept selector mappings such as `client.name: { request_header: x-client-name }` alongside their standard boolean and alias forms.

## Request, connection, and compute diagnostics

### Pipeline and connection diagnostics

*Apollo Router; source batch: 2.1.0.*

Use `apollo.router.pipelines` to count active request pipelines by `schema.id`, `config.hash`, and optional `launch.id`. After a reload, ongoing requests such as subscriptions can keep the previous pipeline active. On `apollo.router.open_connections`, filter by `http.connection.state` (`active` or `terminating`) and group by listening endpoint with `server.address` and, for TCP listeners, `server.port`.

### Compute job tracing

*Apollo Router; source batch: 2.2.0.*

`compute_job` and `compute_job.execution` spans carry `job.type` (`query_parsing`, `query_planning`, or `introspection`). The execution span also records `job.age` from `P1` to `P8`, the priority reached by the job as it ages in the queue, with `P8` highest.

### Compute job metrics

*Apollo Router; source batch: 2.2.0.*

Use these instruments to distinguish queue saturation from slow execution. Metrics that describe a job carry `job.type`, and the end-to-end histogram also carries `job.outcome` (`executed_ok`, `executed_error`, `channel_error`, `rejected_queue_full`, or `abandoned`).

- `apollo.router.compute_jobs.queue_is_full` counts rejections when the queue is full.
- `apollo.router.compute_jobs.duration` measures queueing plus execution.
- `apollo.router.compute_jobs.queue.wait.duration` measures time waiting in the queue.
- `apollo.router.compute_jobs.execution.duration` measures time spent executing.
- `apollo.router.compute_jobs.active_jobs` gauges concurrent execution.

### Query cache warmup metrics

*Apollo Router; source batch: 2.4.0.*

Filter `job.type` by `query_planning_warmup` or `query_parsing_warmup` to identify hot-reload warmup work in `apollo.router.compute_jobs.duration`, `apollo.router.compute_jobs.queue.wait.duration`, `apollo.router.compute_jobs.execution.duration`, and `apollo.router.compute_jobs.active_jobs`.

### Schema load duration metric

*Apollo Router; source batch: 2.4.0.*

Use `apollo.router.schema.load.duration` to track supergraph schema load times. The Router has emitted this name since 2.0.0, and the cache warmup documentation now uses it.

### jemalloc memory metrics

*Apollo Router; source batch: 2.5.0.*

On Linux, Router builds with the default `global-allocator` feature expose these jemalloc metrics in bytes.

- `apollo_router_jemalloc_allocated` measures memory allocated by the application.
- `apollo_router_jemalloc_active` measures memory in active pages.
- `apollo_router_jemalloc_mapped` measures memory in mapped active extents.
- `apollo_router_jemalloc_metadata` measures memory used for allocator metadata.
- `apollo_router_jemalloc_resident` reports the maximum size of physically resident data pages mapped by jemalloc.
- `apollo_router_jemalloc_retained` measures virtual memory mappings retained by jemalloc.

### Router processing overhead

*Apollo Router; source batch: 2.8.0.*

The `apollo.router.overhead` histogram excludes time spent waiting on subgraphs and Connectors. Coprocessor request time counts toward overhead.

```yaml
telemetry:
  instrumentation:
    instruments:
      router:
        apollo.router.overhead: true
```

### Active subgraph requests selector

*Apollo Router; source batch: 2.9.0.*

Use `active_subgraph_requests` in custom telemetry to select the active subgraph request count.

### HTTP server response body size metric

*Apollo Router; source batch: 2.10.0.*

`http.server.response.body.size` records responses whose body size is known exactly, including cases where `Content-Length` has yet to be set.

### Request allocation histograms

*Apollo Router; source batch: 2.11.0.*

On Unix builds with `global-allocator` enabled and `dhat-heap` disabled, `apollo.router.request.memory` tracks allocation activity across the request lifecycle and `apollo.router.query_planner.memory` tracks it for query-planning jobs. Both carry `allocation.type` (`allocated`, `deallocated`, `zeroed`, or `reallocated`) and `context` (for example, `router.request` or `query_planning`).

### Parser complexity metrics

*Apollo Router; source batch: 2.12.0.*

`apollo.router.operations.recursion` reports the recursion level reached during query parsing, and `apollo.router.operations.lexical_tokens` reports the query's token count.

### HTTP response body size metrics count compressed bytes

*Apollo Router; source batch: 2.13.0.*

`http.server.response.body.size` and `http.client.response.body.size` report compressed bytes when compression is used, even without `Content-Length`. This covers responses sent to clients and responses received from subgraphs or connectors.

### Router request duration selector

*Apollo Router; source batch: 2.14.0.*

Use `request_duration` as a custom Router instrument attribute or in a condition. It returns elapsed time since the Router received the request as floating-point `seconds` or integer `milliseconds` or `nanoseconds`.

```yaml
telemetry:
  instrumentation:
    instruments:
      router:
        my.short.requests:
          type: counter
          value: unit
          unit: reqs
          description: Requests completing in under 10 seconds
          condition:
            lt:
              - request_duration: seconds
              - 10
```

### Downstream connection timing

*Apollo Router; source batch: 2.15.0.*

The `apollo.router.connection.acquire.duration` histogram measures TCP/TLS and Unix socket setup when the pool opens a new connection to a subgraph, Connector source, or coprocessor. Group by `network.transport` (`tcp` or `unix`) and by `subgraph.name`, `connector.source.name`, or `coprocessor=true` as applicable.

## Cache, persisted-query, and client reporting

### Persisted-query usage by ID

*Apollo Router; source batch: 2.2.0.*

The Router reports usage by persisted-query ID, so usage statistics can be attributed to individual persisted queries.

### Client library usage reporting

*Apollo Router; source batch: 2.2.0.*

The Router includes the client library name and version in operation reports when the client supplies that information in the request's `extensions` object.

### Persisted-query usage for safelisted operation bodies

*Apollo Router; source batch: 2.7.0.*

Persisted-query usage metrics now count requests that submit the full body of a safelisted operation, as well as requests that submit its persisted-query ID.

### Router client awareness headers

*Apollo Router; source batch: 2.11.0.*

The Router accepts client library name and version in HTTP headers for both client awareness and enhanced client awareness.

### Redis cache metrics

*Apollo Router; source batch: 2.6.0.*

Set `metrics_interval` on the Redis query-plan cache to control how often the Router collects its metrics. It defaults to `1s`.

```yaml
supergraph:
  query_planning:
    cache:
      redis:
        urls: ["redis://localhost:6379"]
        ttl: "60s"
        metrics_interval: "1s"
```

- `apollo.router.cache.redis.connections` counts active Redis connections.
- `apollo.router.cache.redis.command_queue_length` counts commands waiting to be sent.
- `apollo.router.cache.redis.commands_executed` counts executed commands.
- `apollo.router.cache.redis.redelivery_count` counts commands retried after connection issues.
- `apollo.router.cache.redis.errors` counts errors by type.
- The experimental metrics `experimental.apollo.router.cache.redis.network_latency_avg`, `experimental.apollo.router.cache.redis.latency_avg`, `experimental.apollo.router.cache.redis.request_size_avg`, and `experimental.apollo.router.cache.redis.response_size_avg` report average network latency, command execution time, request size, and response size, respectively.

### Redis client gauge

*Apollo Router; source batch: 2.8.0.*

Replace `apollo.router.cache.redis.connections` in dashboards and alerts with `apollo.router.cache.redis.clients`. The new gauge counts Redis clients across the Router and omits the `kind` attribute.

### Redis cluster inserts and health metrics

*Apollo Router; source batch: 2.8.0.*

Multi-item cache inserts now handle keys in different cluster hash slots and report insert failures. Monitor unresponsive servers with `apollo.router.cache.redis.unresponsive` and reconnects with `apollo.router.cache.redis.reconnection`, both labeled by cache purpose (`kind`) and Redis server (`server`).

### Subgraph cache TTL telemetry

*Apollo Router; source batch: 2.9.0.*

Use `response_cache_control: max_age` as a subgraph instrument's value selector to record the TTL from the computed `Cache-Control` header.

```yaml
telemetry:
  instrumentation:
    instruments:
      subgraph:
        subgraph.response.cache_control.max_age:
          value:
            response_cache_control: max_age
          type: histogram
          unit: s
          description: Computed cache TTL for a subgraph response
```

### Response-cache timeout metrics

*Apollo Router; source batch: 2.9.0.*

Tokio and Redis timeouts both use the `timeout` code in `apollo.router.operations.response_cache.*.error` metrics.

## Subscription and extension diagnostics

### Coprocessor operation metrics

*Apollo Router; source batch: 2.3.0.*

Use `apollo.router.operations.coprocessor` to count coprocessor operations. This is the only standard coprocessor instrument with the `coprocessor.succeeded` attribute.

### Open subscriptions by operation

*Apollo Router; source batch: 2.4.0.*

The `apollo.router.opened.subscriptions` counter now carries `graphql.operation.name` for named operations.

### Subscription event counting

*Apollo Router; source batch: 2.9.0.*

`apollo.router.operations.subscriptions.events` now counts each subscription event and excludes ping, pong, and close messages. A WebSocket ping before connection acknowledgment now receives a single pong.

### Rhai callback duration

*Apollo Router; source batch: 2.14.0.*

`apollo.router.operations.rhai.duration` records each Rhai callback's duration in seconds across pipeline stages. Group by `rhai.stage` and use the boolean `rhai.succeeded` to distinguish callbacks that returned successfully from those that threw.

### Subscription and deferred response termination

*Apollo Router; source batch: 2.14.0.*

Router spans carry `apollo.subscription.end_reason` for subscriptions and `apollo.defer.end_reason` for deferred queries. Subscription reasons are `server_close`, `subgraph_error`, `heartbeat_delivery_failed`, `client_disconnect`, `schema_reload`, and `config_reload`. Deferred queries report `completed` or `client_disconnect`.

- `apollo.router.operations.subscriptions.terminated.client` counts once per client connection, including each client sharing a deduplicated upstream connection. It includes `reason` and `subgraph.name` by default. Enable `client.name: true` under the instrument's Router `attributes` to break down counts by client name.
- `apollo.router.operations.subscriptions.terminated.subgraph` counts once per subgraph WebSocket closure and includes `subgraph.name`.
- `apollo.router.operations.subscriptions.rejected` includes `reason` (`max_opened_subscriptions_limit_reached` or `subgraph` for a subgraph WebSocket connection failure) and `subgraph.name` when available.

### Coprocessor duration includes timeouts

*Apollo Router; source batch: 2.15.0.*

`apollo.router.operations.coprocessor.duration` now records calls cut short by a Router timeout.
