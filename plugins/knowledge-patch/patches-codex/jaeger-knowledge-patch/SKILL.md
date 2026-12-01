---
name: jaeger-knowledge-patch
description: Jaeger
version: "2.23.0"
license: MIT
metadata:
  author: Nevaberry
---




# Jaeger Knowledge Patch

Load this skill when migrating Jaeger deployments, configuring Collector-based
pipelines and storage, updating query clients or Go integrations, or working on
the UI, MCP, and AI integrations. Use the topic references for detailed behavior,
examples, and version-specific changes.

## Reference index

| Reference | Topics |
| --- | --- |
| [Runtime configuration and migration](references/runtime-configuration-and-migration.md) | Unified binary, deployment roles, YAML, listeners, pipelines, extensions, input sanitization |
| [Storage backends and contracts](references/storage-backends-and-contracts.md) | Storage APIs, remote gRPC, archive, authentication, Cassandra, Badger, memory, ClickHouse |
| [Elasticsearch and OpenSearch](references/elasticsearch-and-opensearch.md) | Compatibility, authentication, mappings, indexes, rotation, writes, searches, SPM |
| [Query, sampling, metrics, and telemetry](references/query-sampling-metrics-and-telemetry.md) | Query APIs, filters, capabilities, interceptors, sampling, metrics, self-tracing |
| [Operations, deployment, and development](references/operations-deployment-and-development.md) | Images, source builds, Go imports, tools, diagnostics, dashboards, demos |
| [UI and integrations](references/ui-and-integrations.md) | Search, traces, layouts, terminology, Monitor, MCP, AI, GenAI |

## Breaking changes and migration

### Runtime and configuration

The executable and Docker image are both named `jaeger`. The standalone
`jaeger-agent` and the v1 collector, query, ingester, and all-in-one distributions
have been removed. Migrate to the unified binary; use v2.x releases for the
remaining utilities. A host agent or sidecar can run `jaeger` with an OTLP receiver
and exporter. Use the standard OpenTelemetry Collector at that tier if the same
process needs to handle metrics or logs as well.

Assign separate HTTP and gRPC query listener ports and update service or proxy
mappings. Query HTTP/server TLS settings use the Collector format. Elasticsearch
and OpenSearch storage use reorganized settings and OpenTelemetry client TLS;
Cassandra uses OpenTelemetry-style settings.

Remove `grpc-plugin` storage, the Badger `namespace` field, deprecated Cassandra
namespace overrides, and dedicated gRPC archive-storage settings. Cassandra 3.x
and Elasticsearch 6 are no longer supported; Cassandra 5.x, Elasticsearch 9, and
OpenSearch 3.x are supported.

Each trace or metrics store must declare exactly one backend type. Split stores
that declare several types. Storage factories initialize on demand, so a backend
unused by enabled components can remain uninitialized.

Replace the Kafka receiver's singular `traces.topic` with `traces.topics`, even
for a single topic:

```yaml
receivers:
  kafka:
    traces:
      topics: [jaeger-spans]
```

Remove overrides for `sampling.strategies.bugfix-5270`; its corrected behavior is
always enabled. Remote sampling no longer serves its legacy response format.
The `jaeger features` command has been removed. The production binary excludes
the test-only `storage_cleaner` component.

### Query clients, storage integrations, and UI builds

Migrate clients of the removed v1 HTTP query routes to API v3. The gRPC
`MetricsQueryService` and `metricsquery.proto` have been removed, as has the
`metricstore` minimum-step API. Integrations using `storage/v1/grpc` need the
storage v2 protocol.

Use camelCase HTTP query parameters such as `query.searchDepth=20`; snake_case
aliases such as `query.search_depth` and `query.num_traces` are deprecated.
Route `/api/v3/trace-summaries` through proxies serving UI search, and forward the
v3 trace requests used by the trace view's JSON views.

Custom `tracestore.Reader` implementations must provide `FindTraceSummaries`.
The storage v2 dependency writer accepts `context.Context`, and remote-storage
`FindTraceIDs` takes `FindTraceIDsRequest`. See the storage and development
references for streaming-reader changes and Go packages moved under `internal`.

Building Jaeger from source requires Go 1.25.7. Use pnpm to build the UI, including
the embedded UI; its main package is `@jaegertracing/jaeger-ui`.

### MCP and backend validation

Move MCP settings into the query extension and remove standalone `jaegermcp`
from enabled extensions. Replace `ai.enable_mcp` with an `ai.mcp` block; omit
`mcp` to leave it disabled. A reference AI sidecar has been removed; deployments
using it need a replacement before upgrading.

ClickHouse schema creation requires an explicit table engine. Remove unused
ClickHouse feature gates from startup arguments. Set `default_search_depth` at
or below `max_search_depth` and use a non-negative `dial_timeout`.

Elasticsearch rejects mutually exclusive authentication methods and five
previously accepted but unsupported configuration keys. Remove keys named in
startup validation errors. The gate omitting legacy parent span ID references is
beta and defaults to enabled; disable it if readers still require the reference.

## Configure a runtime and ingestion pipeline

Pass Collector-format YAML to select the runtime role:

```sh
jaeger --config cmd/jaeger/config-query.yaml
```

Use dotted overrides for individual configuration values:

```sh
jaeger --set=receivers.otlp.protocols.grpc.endpoint=0.0.0.0:4317
```

Reference environment-driven settings explicitly with `${env:NAME:-fallback}`.
Declare trace stores under `jaeger_storage.backends` and metrics stores under
`jaeger_storage.metric_backends`. Match the query extension's `storage.traces`
to the exporter's `trace_storage` name to query traces written by the pipeline.

Scale all-in-one horizontally with external storage; use one instance with local
Badger. Split collector and query to scale writes and reads independently or
apply different access policies.

The stock binary includes tail sampling, the `filter` and `attributes` processors,
and the `forward` connector. For `forward`, declare it under `connectors`, use it
as an exporter upstream, and as a receiver downstream. Kafka export and ingestion
support OTLP, Jaeger, and Zipkin payloads; use matching encodings.

The storage exporter exposes queue and retry settings. Bundled Kafka ingester
configurations enable batching and block when queues fill; the synchronous
Elasticsearch configuration also retries failed writes.

Keep the supplied health-check extension enabled when probes use it. Enable
`pprof` under `service.extensions` for runtime profiles. Declare `zpages` under
`extensions` and enable it in `service.extensions` to inspect Collector state.

## Query and proxy configuration

Set `jaeger_query.base_path` to the prefix forwarded by the proxy: `/jaeger` if
that is the forwarded prefix, or `/` if the proxy strips the public prefix. Start
with `/`, omit `..` and duplicate slashes, and omit the optional trailing slash
that Jaeger strips. The UI detects its public base path from the browser URL.

HTTP trace lookups and searches accept an optional time window. When supplying
both start-time bounds, set `start_time_max` later than `start_time_min`. Supply a
positive lookback. Missing API v3 traces return `NotFound`.

Use `GET /api/v3/trace-summaries` or gRPC `FindTraceSummaries` for lightweight
search results. Discover backend search capabilities through API v3 over HTTP
or gRPC. Unsupported capabilities return gRPC `Unimplemented`. Service-less
searches require backend support; use **All Services** in the UI or omit the
service name in MCP `search_traces`.

`searchDepth` is capped at 10,000 and rejects negative values. The v3 gRPC handler
defaults omitted `search_depth`; MCP honors it even with result limit `0`
(unlimited). MCP rejects negative duration bounds before querying storage.

Structured filters have a beta gate enabled by default. SQL search statements
compile into RFC 0005 structured filters, and MCP `search_traces` accepts SQL.
Experimental span search uses `FindSpans`, the `SearchSpans` capability, and page
tokens for continuation; memory and Elasticsearch support span search and pagination.

Set `jaeger_query.max_clock_skew_adjust` to `0s` to disable timestamp correction
for every trace served by the instance. With correction enabled, adjusted spans
show the exact adjustment in a warning. Preserve the case of base64 trace IDs;
the UI treats IDs as opaque strings.

## Sampling, metrics, and storage operations

Use `remote_sampling.file.path` for a JSON strategy file, or
`remote_sampling.adaptive` for the sampling store and initial probability. Add
`adaptive_sampling` to ingestion to calculate per-service and per-endpoint
probabilities for a target trace rate. A reload interval enables periodic file
reloads. Service-specific strategies inherit default per-operation rules.

Use a positive sampling target and a positive leader-election lease refresh
interval. The sampling leader releases its lock on graceful shutdown.

SPM defaults to the OpenTelemetry span metrics connector's namespace; match the
query namespace if the connector uses a custom one. OpenTelemetry counters use
`_total`; replace affected `_total_total` names with a single suffix. Collector
metrics changes also require checking dashboards and alerts. Supplied metrics
lookback, step, and rate-window values must be positive.

Prometheus supports custom query parameters, TLS, and AWS SigV4. Elasticsearch
and OpenSearch support AWS SigV4, including writes, and custom HTTP headers.
Selected incoming request headers can be forwarded to those backends and remote
gRPC storage. Send nonempty tenant values when tenancy is enabled, and expose
the remote-storage gRPC port only to trusted clients.

Use a positive memory `max_traces`. For Elasticsearch, move numeric attribute
indexing into backend configuration; attribute ordering has its own gate. Native
Elasticsearch summaries and ClickHouse storage no longer require gate overrides.
Experimental synchronous Elasticsearch writes use `write_mode`; experimental
dead-letter output uses `jaeger_storage_exporter` as a connector.

## MCP and trace inspection

Experimental MCP discovery uses `get_services` and `get_span_names`, then `search_traces`.
Discovery responses expose `total_count` and `truncated`. Experimental trace inspection uses
`get_span_details`, `get_trace_errors`, `get_trace_topology`, and
`get_critical_path`; topology includes `total_span_count`, and an empty critical
path can succeed. Use `get_service_dependencies` for service dependencies.

Configure AI endpoint authentication with `ai.auth` and MCP transport with
`ai.mcp.streamable_http` on the query extension. The integration reference has
the conditional proxy configuration for disabling MCP localhost protection.
Use Goose v1.55.0 or later for AI trace propagation.

Experimental AI assistance is disabled by default; the UI configuration can enable it.
Experimental MCP skill discovery uses `read_skill`; experimental operator skills
use `ai.skills_dir` and are served under `custom/`. Session-scoped MCP UI tools
are experimental; use the endpoint for the active session.

The UI defaults to OpenTelemetry terminology. It supports browser OTLP uploads
with a size limit and an explicit reload action for incomplete traces. The GenAI
view includes an execution summary; **JSON (deep)** expands JSON embedded in
string values and the view recognizes `gen_ai.input` and `gen_ai.output`.
