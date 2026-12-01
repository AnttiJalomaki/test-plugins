# Elasticsearch and OpenSearch

## Backend compatibility and storage APIs

### Elasticsearch 6 support removed (2.20.0)

Jaeger no longer supports Elasticsearch 6. Upgrade the storage cluster to a supported version before upgrading Jaeger.

### Elasticsearch 9 and OpenSearch 3 support (2.9.0)

Jaeger can use Elasticsearch 9 and OpenSearch 3.x as trace storage backends.

### Elasticsearch and OpenSearch configuration (2.0.0)

Jaeger v2 reorganizes Elasticsearch and OpenSearch storage settings and adopts OpenTelemetry's TLS client configuration. Existing storage YAML needs to follow the new grouping and TLS format.

### Elasticsearch and OpenSearch storage v2

The experimental v2 backend implements `WriteTraces`, `GetTraces`, `FindTraces`, `FindTraceIDs`, `GetServices`, and `GetOperations`, plus `GetDependencies` and `WriteDependencies` (2.6.0). Jaeger v2 uses the v2 storage implementation for Elasticsearch and OpenSearch from 2.7.0.

### Elasticsearch database tag values (2.6.0)

Both the v1 and experimental v2 Elasticsearch database models change tag values from Go `string` to `any`. Code reading those values should handle types other than strings.

## Validate settings and configure clients

### Elasticsearch startup validation (2026-09-jaegertracing-jaeger-release-notes)

Jaeger now rejects five previously accepted but unsupported Elasticsearch configuration keys at startup. Remove any keys named in the startup validation error before restarting.

### Optional Elasticsearch health check and startup timeout

(2.7.0) The Elasticsearch client exposes an option to disable its health check.

(2.16.0) Elasticsearch storage supports configuring a timeout for its startup health check.

### Elasticsearch compression and transport settings

(2.6.0) Elasticsearch request compression is now opt-in. Enable the new gzip flag if your deployment needs to keep sending compressed requests after upgrading.

(2026-09-jaegertracing-jaeger-release-notes) The Elasticsearch transport now honors `sniffing.enabled` and `log_level`. Configured gzip compression again applies to request bodies.

### Elasticsearch lifecycle retries (2.7.0)

The Elasticsearch index lifecycle management client retries failed requests.

### Elasticsearch API key authentication (2.9.0)

The Elasticsearch storage backend can authenticate requests with an API key.

### AWS SigV4 authentication, including writes

(2.12.0) Jaeger can use AWS Signature Version 4 (SigV4) to authenticate requests to Elasticsearch and OpenSearch trace storage.

(2.18.0) Elasticsearch and OpenSearch write requests now work with AWS SigV4 authentication. This fixes signing failures on writes with a request body.

### Elasticsearch admin tool authentication (2.20.0)

The Elasticsearch administration tools now accept bearer-token and API-key authentication through command-line flags.

### Elasticsearch authentication validation (2.20.0)

Jaeger now rejects configurations that combine mutually exclusive Elasticsearch authentication methods.

### Custom HTTP headers and Host override

(2.12.0) Elasticsearch and OpenSearch trace storage accept custom HTTP request headers. Set them when the backend or a proxy requires additional headers.

(2.20.0) The `custom_headers` setting now applies to all Elasticsearch clients, and Jaeger honors a configured `Host` override.

## Generate mappings and configure indexes

### Mapping generation and administration feature gates

(2.3.0) Generate Elasticsearch index mappings with the `esmapping-generator` subcommand in the main binary. The subcommand's help lists the available options.

```sh
jaeger esmapping-generator --help
```

(2.20.0) Select OpenSearch when generating index mappings with the mapping generator.

```sh
jaeger esmapping-generator --backend opensearch
```

(2026-09-jaegertracing-jaeger-release-notes) `esmapping-generator` and `es-rollover init` accept `--feature-gates`. Jaeger normalizes gate names in this release, so use the names recognized by the installed version when passing the deployment's gate settings to these tools.

### Elasticsearch span tag mapping (2.0.0)

Custom templates for the `jaeger-span` mapping should use `type` for the tag type field under `tags.properties`.

### Explicit zero Elasticsearch replicas (2.7.0)

Elasticsearch index settings now honor an explicit `replicas=0`. Set zero for indexes that should have no replica shards.

### Explicit span and service index aliases (2.14.0)

Elasticsearch and OpenSearch storage can set the span and service index aliases explicitly. The release notes list the settings as `indexspanalias` and `indexservicealias`, respectively.

### Elasticsearch span index options (2026-10-jaegertracing-jaeger-release-notes)

Use the dedicated span index options type in Go code that constructs Elasticsearch span index settings.

### Elasticsearch span kind and status tags (2.8.0)

Elasticsearch now stores `span.kind` and `span.status` as explicit span tags, making those values available to filters on stored span tags.

### Elasticsearch mappings for scope and links (2.19.0)

The bundled Elasticsearch index templates now include mappings for instrumentation scope and span link fields.

### Elasticsearch span index field limit (2026-09-jaegertracing-jaeger-release-notes)

The span index template supports an optional `index.mapping.total_fields.limit` setting for deployments that need to tune the mapping field limit.

### Elasticsearch numeric attribute indexing (2026-10-jaegertracing-jaeger-release-notes)

Move numeric attribute indexing from feature-gate settings into the Elasticsearch backend configuration. Attribute ordering has its own feature gate.

### Elasticsearch legacy index prefixes (2026-10-jaegertracing-jaeger-release-notes)

The `index-prefix` setting now applies to the legacy dependencies and sampling index templates. Prefixes that already end in `-` produce a single separator.

## Index rotation, rollover, and retention

### Index rotation configuration and feature gates (2.20.0)

Elasticsearch and OpenSearch have a dedicated index rotation configuration schema, and the legacy rotation flags are deprecated. The `es.*` rotation and index-cleaner feature gates are now beta.

### Idempotent Elasticsearch rollover setup (2.4.0)

The `es-rollover` tool checks for existing indexes or aliases before creating them. Rerunning setup can reuse those resources.

### OpenSearch rollover alias (2.20.0)

Jaeger now emits the Index State Management `rollover_alias` setting when configuring OpenSearch rollover.

### Current-time Elasticsearch index cleanup (2.5.0)

The `es-index-cleaner` can use the current time as the reference when calculating which indices have passed the retention cutoff.

### Rollover lookback validation (2026-10-jaegertracing-jaeger-release-notes)

The `es-rollover` lookback action rejects unknown `--unit` values and requires a positive `--unit-count`.

### Experimental data streams and composable templates

(2.20.0; experimental) The Elasticsearch and OpenSearch storage backend adds an experimental rotation strategy that writes spans to data streams.

(2026-09-jaegertracing-jaeger-release-notes; experimental) Jaeger can render and create composable templates for span data streams. Data stream writes use an RFC 3339 string for `@timestamp`.

## Write modes, failures, and legacy references

### Legacy parent span ID references

(2.20.0) A feature gate controls whether Jaeger writes the parent span ID field used for compatibility with legacy span references.

(2026-10-jaegertracing-jaeger-release-notes) The gate for omitting the legacy parent span ID reference moves to beta and defaults to enabled. Disable that gate if your readers still require the legacy reference.

### Experimental synchronous Elasticsearch writes (2026-09-jaegertracing-jaeger-release-notes)

Use `write_mode` to select synchronous writes. The synchronous writer supports dropping permanently failing spans and treats bulk `409` conflicts as successful retries with deterministic content-hash document IDs.

### Experimental dead-letter output for Elasticsearch writes (2026-10-jaegertracing-jaeger-release-notes)

Use `jaeger_storage_exporter` as a connector to route spans permanently rejected by Elasticsearch bulk writes to a dead-letter pipeline. The synchronous writer reports those terminal bulk rejections in a typed error.

## Trace searches, summaries, and discovery

### Legacy trace-ID handling and its stable gate

In 2.5.0, the Elasticsearch span reader can skip legacy trace-ID handling; keep that handling enabled if queries still need to resolve IDs stored in the legacy format. In 2.8.0, `jaeger.es.disablelegacyid` becomes stable and Elasticsearch trace lookups skip legacy trace-ID handling.

### Trace duration and query time ranges (2.20.0)

Elasticsearch storage exposes `max_trace_duration` for its trace query time-range calculation. Set it to reflect the longest traces your deployment needs to find.

### Native Elasticsearch trace summaries

(2.20.0) The Elasticsearch backend now implements `SummaryReader`, so Jaeger can compute Elasticsearch-backed trace search summaries in storage.

(2026-10-jaegertracing-jaeger-release-notes) The native trace-summaries gate is stable. Elasticsearch-backed trace searches use native summaries without a gate override.

### Elasticsearch multi-search requests (2026-09-jaegertracing-jaeger-release-notes)

Allow `POST` to the Elasticsearch `_msearch` endpoint in proxy or firewall rules that filter HTTP methods. Jaeger now surfaces failed multi-search items instead of silently omitting their traces.

### Elasticsearch service and operation lookback (2026-09-jaegertracing-jaeger-release-notes)

Service and operation discovery uses a bounded lookback, so older service or span names can fall out of those lists.

### Elasticsearch structured filter fields (2026-10-jaegertracing-jaeger-release-notes)

Elasticsearch supports `span.traceid` and `span.spanid` in structured filters, along with ordered comparisons on span start time and built-in text fields.

### Elasticsearch span search tie-breaking (2026-11-jaegertracing-jaeger-release-notes)

Elasticsearch span search omits the `_id` tie-breaker by default. Review pagination that depends on document IDs to order otherwise tied spans.

## Metrics and Service Performance Monitoring

### Elasticsearch metrics restored (2.7.0)

Jaeger emits Elasticsearch metrics again, restoring their availability to monitoring systems.

### Experimental Elasticsearch and OpenSearch SPM

The experimental Elasticsearch metrics reader implements `GetCallRate` for Service Performance Monitoring (2.8.0). The bundled Elasticsearch and OpenSearch configurations add `metrics_storage` for SPM, the experimental metrics reader supports error-rate and latency queries, and OpenSearch is available as a metrics backend (2.9.0).
