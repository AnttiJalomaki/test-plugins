# Query, Sampling, and Metrics

## Migrating query APIs and custom integrations

### Removed v1 HTTP query routes

(2026-09-jaegertracing-jaeger-release-notes)

Jaeger removes the v1 HTTP query endpoints the UI no longer calls. Migrate clients that depend on the removed routes to the v3 query API.

### gRPC metrics query service removed

(2.3.0)

Jaeger removes the gRPC `MetricsQueryService` and its `metricsquery.proto` definition. Clients and code-generation workflows that depend on the service must migrate off those definitions before upgrading.

### Metricstore minimum-step API removed

(2.18.0)

Jaeger removes the minimum-step API from `metricstore`. Remove calls to that API from custom metrics integrations when upgrading.

### API v3 HTTP query parameter names

(2.19.0)

Use camelCase query parameters, such as `query.searchDepth=20`. The API keeps snake_case names as deprecated aliases, including `query.search_depth` and the older `query.num_traces` for search depth.

### Trace request timestamp types

(2.1.0)

Get-trace start and end times are value fields in Go, so remove pointer construction when populating them. API v2's `ArchiveTraceRequest` time fields also become non-nullable.

### Trace adjuster interface changes

(2.2.0)

Custom v1 adjusters now modify the trace in place. Update v1 and v2 adjuster implementations to drop the error return.

## Looking up traces and interpreting responses

### HTTP trace lookup time windows

(2.2.0)

HTTP trace lookups and searches accept an optional time window, including trace lookups through the API v3 HTTP gateway. Use the window to bound the lookup when the trace's approximate time is known.

### Base64 trace IDs

(2.20.0)

The HTTP query API accepts base64-encoded trace IDs, and the UI treats trace IDs as opaque strings. Preserve their original case when passing them to a query.

### Duplicate spans in query results

(2.0.0)

Trace queries deduplicate repeated spans before returning results.

### Missing traces in API v3

(2026-09-jaegertracing-jaeger-release-notes)

A lookup for a missing trace returns `NotFound`.

### Empty service lists

(2.15.0)

A service lookup with no results now returns an empty list (`[]`), including through `/api/v3/services`. Clients can handle this as an ordinary zero-result response.

### Default span kind in operation lookups

(2.15.1)

The `/api/v3/operations` endpoint now supplies a default span kind when none is set.

### Pretty-printed HTTP responses

(2026-11-jaegertracing-jaeger-release-notes)

Query API v3 supports pretty-printed responses over HTTP. [Pretty-print option](https://github.com/jaegertracing/jaeger/pull/9990)

### Non-finite attribute values

(2026-11-jaegertracing-jaeger-release-notes)

Query responses represent non-finite floating-point attributes as strings. Elasticsearch stores non-finite double tags in OTLP JSON string form.

### Archive-only traces

(2026-10-jaegertracing-jaeger-release-notes)

The archive operation rejects traces that exist only in archive storage.

## Trace summaries and search parameters

### Query API v3 trace summaries

(2.19.0)

Use `GET /api/v3/trace-summaries` or the query gRPC `FindTraceSummaries` RPC to retrieve lightweight trace search results. The HTTP endpoint uses a default search depth when callers omit it.

### Experimental storage-backed trace summaries

(2.19.0)

The query service uses native summaries when storage supports them, and the gRPC storage adapter implements `SummaryReader`. If storage cannot provide summaries directly, the query service aggregates full traces.

### Trace ID casing in summary responses

(2.19.0-update-2)

The HTTP trace-summaries endpoint corrects trace ID casing in its response. Check case-sensitive clients against the 2.19.0 response when upgrading.

### Typed trace-search attributes

(2.4.0)

`TraceQueryParams` now accepts typed attributes for trace search filters.

### API v3 attribute filtering

(2.19.0)

`GET /api/v3/traces` now applies the `query.attributes` filter when searching for full traces.

### Query start-time bounds

(2.18.0)

When supplying both bounds, set `start_time_max` later than `start_time_min`. Jaeger now validates their order.

### Trace search depth

(2026-09-jaegertracing-jaeger-release-notes)

Jaeger caps `searchDepth` at 10,000 and rejects negative values. The v3 gRPC handler applies a default when `search_depth` is omitted, and the MCP tool honors `search_depth` even when its result limit is `0` (unlimited).

### Trace search across services

(2026-09-jaegertracing-jaeger-release-notes)

Omit the service name in the MCP `search_traces` tool or select **All Services** in the UI when the backend advertises support for service-less searches. The UI accepts a free-form span name in that mode, and Jaeger rejects service-less searches when the backend cannot serve them, including when using remote storage.

### Non-error trace searches

(2026-09-jaegertracing-jaeger-release-notes)

With `error=false`, the memory backend now matches spans whose status is unset, and Elasticsearch returns non-error traces.

### Positive query lookbacks and metric intervals

(2026-11-jaegertracing-jaeger-release-notes)

Supply a positive lookback when querying. Metrics queries require positive values for the lookback, step, and rate window when supplied.

## Structured filters and capability discovery

### Experimental structured trace filters

(2026-09-jaegertracing-jaeger-release-notes)

API v3 trace search accepts structured filter expressions, with a fluent builder and a prototype Python SDK for constructing them. Elasticsearch can evaluate these filters, including ordered comparisons on numerically indexed attributes, and remote storage carries filter expressions and capability information.

### Structured filters enabled by default

(2026-10-jaegertracing-jaeger-release-notes)

The structured-filters feature gate moves to beta and defaults to enabled.

### SQL trace search

(2026-11-jaegertracing-jaeger-release-notes)

Jaeger compiles SQL search statements into RFC 0005 structured filters. The MCP `search_traces` tool accepts a SQL statement.

### Regular expression filters

(2026-11-jaegertracing-jaeger-release-notes)

Regular expression filters now honor anchors and case folding.

### Search capability discovery

(2026-11-jaegertracing-jaeger-release-notes)

Clients can discover the storage backend’s search capabilities through Query API v3 over HTTP and gRPC before constructing a search.

### Unsupported query capabilities

(2026-10-jaegertracing-jaeger-release-notes)

A query that requests a capability the storage backend lacks now returns gRPC `Unimplemented`.

## Query interceptors and span search

### Experimental query interceptors

(2026-09-jaegertracing-jaeger-release-notes)

Query extensions can register pre- and post-query hooks that return a context, and interceptors see query predicates as a structured filter. Use `ErrAccessDenied` for access-control rejections.

### Span-search interceptor hooks

(2026-10-jaegertracing-jaeger-release-notes)

Register span-search interceptors through their dedicated hooks. Jaeger rejects a trace query if a later interceptor drops its filter.

### Experimental span search and pagination

(2026-10-jaegertracing-jaeger-release-notes)

API v3 adds the `FindSpans` operation and an HTTP route. Storage readers expose `FindSpans` and advertise the `SearchSpans` capability. The memory and Elasticsearch backends support span search and pagination. Paginating readers return a page token that callers can pass back to continue the search.

### Caller-selected span ordering

(2026-10-jaegertracing-jaeger-release-notes)

API v3 accepts a requested sort order for span search, and remote storage forwards it over gRPC. The memory backend applies the requested order.

## Clock skew, dependencies, and trace quality

### Trace adjustment in query APIs

(2.2.0)

The API v2 and v3 query handlers apply trace adjusters before returning results. Clients can see changes such as clock-skew corrections and sorted attributes and events.

### Query clock-skew adjustment limit

(2.3.0)

Jaeger v2 queries now honor the configured maximum clock-skew adjustment when correcting span timestamps.

### Clock-skew correction for span end times

(2.17.0)

Query clock-skew correction now shifts a span's end timestamp along with its start timestamp, preserving the span's duration.

### Disabling clock-skew adjustment

(2-configuration)

Set `jaeger_query.max_clock_skew_adjust` to `0s` to disable timestamp correction for every trace served by that query instance. When correction is enabled, the UI shows the exact adjustment in a warning on each adjusted span.

```yaml
extensions:
  jaeger_query:
    max_clock_skew_adjust: 0s
```

### Deep-dependencies endpoint

(2.9.0)

Use the query service's `/deep-dependencies` HTTP endpoint to retrieve deep service dependency data.

### Trace quality metrics endpoint

(2.4.0)

Jaeger 2.4.0 adds an HTTP endpoint for trace quality metrics. The release notes record a response-format fix for `/qualitymetrics`.

## Remote and adaptive sampling

### Remote sampling extension

(2.0.0)

Jaeger v2 can serve sampling strategies to clients through the remote sampling extension.

### Remote sampling strategy selection

(2-configuration)

Use `remote_sampling.file.path` for a JSON strategy file, or configure the sampling store and initial probability under `remote_sampling.adaptive`. Add the `adaptive_sampling` processor to the ingestion pipeline to calculate sampling probabilities per service and endpoint for a target trace rate.

```yaml
extensions:
  remote_sampling:
    adaptive:
      sampling_store: some_store
      initial_sampling_probability: 0.1
    http: {}
    grpc: {}
```

### Remote sampling through an upstream Collector

(v2-runtime-model)

An upstream OpenTelemetry Collector can serve Jaeger Remote Sampling from a local strategy file or proxy sampling requests to the Jaeger backend for adaptive sampling.

### Sampling file reload interval

(2.2.0)

Set a reload interval to have Jaeger reread its sampling strategy file periodically and pick up edits during operation.

### Default per-operation sampling inheritance

(2.2.0)

Service-specific sampling strategies inherit per-operation rules from the default strategy. Review sampling rates for operations that previously fell back to the service-wide rate.

### Sampling-strategy flag removed

(2.5.0)

Remove any override for `sampling.strategies.bugfix-5270` when upgrading. The corrected sampling-strategy behavior is now always enabled.

### Legacy remote-sampling response removed

(2.16.0)

The remote-sampling endpoint no longer serves its legacy response format. Update clients that depend on that format before upgrading.

### Sampling leadership on shutdown

(2.20.0)

The sampling leader releases its lock on graceful shutdown so another instance can take over.

### Positive sampling target

(2026-09-jaegertracing-jaeger-release-notes)

Set the target samples per second to a value greater than zero. Jaeger now validates this setting.

### Remote sampling lease refresh interval

(2026-10-jaegertracing-jaeger-release-notes)

Use a positive leader-election lease refresh interval. Remote sampling now rejects zero and negative intervals.

## Service Performance Monitoring backends

### SPM metrics namespace

(2.0.0)

Service Performance Monitoring in Jaeger v2 defaults to the namespace used by the OpenTelemetry span metrics connector. Set the query namespace to match if your connector uses a custom namespace.

### Custom Prometheus query parameters

(2.2.0; 2.5.0)

Jaeger can send additional, custom query parameters with requests to the Prometheus metrics backend (2.2.0). Command-line configuration is available through `prometheus.extra_query_parameters` (2.5.0).

### Prometheus TLS configuration

(2.9.0)

The Prometheus metrics backend now honors the `tls` block in its YAML configuration.

### AWS SigV4 for Prometheus metrics

(2.12.0)

The Prometheus metrics backend can sign its HTTP queries with AWS SigV4.

### Invalid UTF-8 in Prometheus labels

(2.7.0)

Invalid UTF-8 in Prometheus label values no longer causes the Jaeger API to time out.

### Experimental Elasticsearch call-rate queries

(2.8.0)

The experimental Elasticsearch metrics reader implements `GetCallRate` for Service Performance Monitoring.

### Experimental Elasticsearch and OpenSearch SPM

(2.9.0)

The bundled Elasticsearch and OpenSearch configurations add `metrics_storage` for Service Performance Monitoring. The experimental metrics reader supports error-rate and latency queries, and OpenSearch is available as a metrics backend.

### Experimental ClickHouse monitoring metrics

(2.18.0)

The Jaeger storage extension can use ClickHouse as a metrics backend for Service Performance Monitoring. It supports call-rate, error-rate, and latency queries.
