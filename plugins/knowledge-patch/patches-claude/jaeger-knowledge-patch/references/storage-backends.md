# Storage Backends and Contracts

## Selecting and initializing stores

### `grpc-plugin` storage removed

(2.0.0)

The `grpc-plugin` storage type has been removed. Migrate deployments that select it to another supported backend.

### Named trace and metrics backends

(2-configuration)

Declare trace stores under `jaeger_storage.backends` and metrics stores under `jaeger_storage.metric_backends`. Use the same trace store name in the query extension's `storage.traces` and the exporter's `trace_storage` to query the traces written by the pipeline.

```yaml
extensions:
  jaeger_storage:
    backends:
      local_traces:
        memory:
          max_traces: 100000
    metric_backends:
      spm_metrics:
        prometheus:
          endpoint: http://prometheus:9090
          normalize_calls: true
          normalize_duration: true
  jaeger_query:
    storage:
      traces: local_traces
      metrics: spm_metrics
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
exporters:
  jaeger_storage_exporter:
    trace_storage: local_traces
    queue:
      num_consumers: 10
      queue_size: 100
service:
  extensions: [jaeger_storage, jaeger_query]
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [jaeger_storage_exporter]
```

### One backend type per store

(2.15.0)

Each configured trace or metrics store must declare exactly one backend type. Split configurations that declare several backend types under the same store into separate store entries.

### On-demand storage initialization

(2.15.0)

Storage factories now initialize when a component requests them. A backend that no enabled component uses can remain uninitialized.

### Storage extension factory access

(2.4.0)

Use the storage extension's dedicated trace-store factory getter to obtain a v2 trace factory. The extension also provides accessors for the purger and the sampling store factory.

### Metrics and span reader decorators

(2.1.0)

Reader decoration now happens in the corresponding factory. Custom integrations that apply Jaeger's decorators should apply the metrics-reader decorator in the metrics storage factory and the span-reader decorator in the v2 storage factory.

## Storage interfaces and generated types

### V2 storage reads

(2.1.0)

The v2 storage interface has a read path, with an adapter that exposes the underlying v1 reader.

### Time windows for storage lookups

(2.1.0)

Storage v1's `GetTraceRequest` accepts a time window for a trace lookup.

### Experimental storage v2 streaming reads

(2.2.0)

The experimental storage v2 read API uses streaming, and `GetTrace` becomes `GetTraces`. Update custom readers and callers to use the plural method and handle streamed results.

### Direct OTLP trace streaming

(2.5.0)

The experimental storage v2 trace reader streams OTLP trace data directly. Update custom readers and callers that used `TracesChunk` to use the OTLP payloads.

### V2 dependency writer accepts context

(2.18.0)

The storage v2 dependency writer interface now accepts a Go `context.Context`. Update custom implementations and callers to accept and pass the context.

### Trace lookup timestamps in `FindTraceIDs`

(2.4.0)

`FindTraceIDs` returns start and end timestamps alongside trace IDs in both the v2 query API and the v2 remote-storage API.

### Storage v2 FindTraceIDs request

(2.19.0)

The remote-storage `FindTraceIDs` RPC now takes `FindTraceIDsRequest`. Update generated clients and server method signatures when adopting the new protocol definitions.

### Trace summaries on storage readers

(2026-09-jaegertracing-jaeger-release-notes)

`FindTraceSummaries` moves directly into the Go `tracestore.Reader` interface. Update custom implementations of that interface to provide the method.

## Remote gRPC storage and archive access

### Shared gRPC storage configuration

(2.0.0)

Jaeger v1 and v2 share the gRPC storage configuration.

### Storage v1 gRPC implementation removed

(2.14.0)

Jaeger removes `storage/v1/grpc`. Integrations that use the legacy gRPC storage implementation need to migrate to the storage v2 protocol.

### Shared primary and archive storage interfaces

(2.3.0; 2.7.0)

Primary and archive backends use the same storage interfaces. In Jaeger v2, the query service creates the archive reader and writer through the regular storage factory methods. The remote-storage gRPC handler removes its dedicated archive reader and writer; integrations serving archive data should expose it through the regular storage interfaces (2.3.0). Remove the dedicated archive-storage setting from gRPC storage configurations when upgrading (2.7.0).

### Remote-storage YAML configuration

(2.14.0)

The remote-storage command now reads YAML using Jaeger's shared storage configuration. Move existing command-line storage settings into that YAML when upgrading.

### Remote-storage service configuration

(2026-10-jaegertracing-jaeger-release-notes)

Put the remote-storage service and backend settings in a single configuration file. Jaeger loads that file through the Collector's `confmap` decoder.

### Experimental remote-storage extension

(2.6.0)

The remote-storage backend can run as an extension. Remove `jaeger_query` from the backend's configuration when migrating it to the remote-storage extension.

### V2 remote-storage protobuf definitions

(2.4.0)

The v2 remote-storage protocol now defines both trace storage and dependency storage. The trace definitions include the `GetTraces`, `GetServices`, and `GetOperations` RPCs.

### Remote-storage protobuf generation

(2.5.0)

The experimental remote-storage definitions in `trace_storage.proto` and `dependency_storage.proto` drop their `gogoproto` annotations. Review code generation that relied on those annotations when regenerating bindings.

### Remote storage protocol definitions

(2.7.0)

Generate remote-storage client bindings from the `.proto` files in `jaeger-idl`.

### Experimental gRPC storage v2 factory

(2.5.0)

The experimental factory implements trace reads through `GetTraces`, `FindTraces`, `FindTraceIDs`, `GetServices`, and `GetOperations`. It also supports trace writes and dependency reads.

### Experimental gRPC v2 server and factory wiring

(2.6.0)

The remote-storage server accepts v2 storage factories and registers the v2 gRPC handler for trace retrieval, trace and trace-ID search, service listing, and dependency reads. The storage extension uses the v2 gRPC factory to connect to remote storage.

### Experimental remote-storage write receiver

(2.6.0)

The v2 remote-storage write path uses the standard OTLP receiver. Configure the receiver for incoming OTLP trace writes to the remote backend.

### Remote gRPC storage endpoint from the environment

(2.7.0)

The remote gRPC storage endpoint can be set through an environment variable, so deployments can reuse the configuration across environments with different endpoints.

### gRPC storage client receive limit

(2.19.0)

Set `max_recv_msg_size_mib: 32` in the gRPC storage client configuration to allow incoming messages of up to 32 MiB.

### gRPC storage call timeout

(2026-10-jaegertracing-jaeger-release-notes)

Jaeger now applies the configured gRPC storage timeout to storage calls.

### Trusted remote-storage gRPC port

(2026-11-jaegertracing-jaeger-release-notes)

Expose the remote-storage gRPC port only to trusted clients.

## Storage authentication, headers, and tenancy

### Storage bearer-token reloading

(2.9.0)

Jaeger can reload bearer tokens for multiple storage backends, allowing it to pick up rotated tokens during operation.

### Request header forwarding to storage

(2.18.0)

Jaeger can forward selected incoming request headers to remote gRPC storage, Elasticsearch, and OpenSearch. Configure forwarding when the backend needs request-specific headers.

### Tenant forwarding to gRPC storage

(2.0.0)

Jaeger propagates the request tenant to the remote gRPC storage backend.

### Nonempty gRPC tenants

(2026-11-jaegertracing-jaeger-release-notes)

Jaeger rejects empty tenant values on gRPC requests. Send a nonempty tenant value when tenancy is enabled.

### Storage authenticator resolution

(2026-11-jaegertracing-jaeger-release-notes)

Storage now resolves authentication extension references deterministically. Review the references in deployments that configure multiple authenticator instances. [Resolution change](https://github.com/jaegertracing/jaeger/pull/9772)

## Elasticsearch and OpenSearch configuration

### Elasticsearch and OpenSearch configuration

(2.0.0)

Jaeger v2 reorganizes Elasticsearch and OpenSearch storage settings and adopts OpenTelemetry's TLS client configuration. Existing storage YAML needs to follow the new grouping and TLS format.

### Elasticsearch 6 support removed

(2.20.0)

Jaeger no longer supports Elasticsearch 6. Upgrade the storage cluster to a supported version before upgrading Jaeger.

### Elasticsearch 9 and OpenSearch 3 support

(2.9.0)

Jaeger can use Elasticsearch 9 and OpenSearch 3.x as trace storage backends.

### Experimental Elasticsearch and OpenSearch storage v2

(2.6.0)

The v2 backend implements `WriteTraces`, `GetTraces`, `FindTraces`, `FindTraceIDs`, `GetServices`, and `GetOperations`. It also supports `GetDependencies` and `WriteDependencies`.

### Elasticsearch and OpenSearch storage v2

(2.7.0)

Jaeger v2 now uses the v2 storage implementation for Elasticsearch and OpenSearch.

### Optional Elasticsearch health check

(2.7.0)

The Elasticsearch client exposes an option to disable its health check.

### Elasticsearch startup health-check timeout

(2.16.0)

Elasticsearch storage supports configuring a timeout for its startup health check.

### Explicit zero Elasticsearch replicas

(2.7.0)

Elasticsearch index settings now honor an explicit `replicas=0`. Set zero for indexes that should have no replica shards.

### Elasticsearch startup validation

(2026-09-jaegertracing-jaeger-release-notes)

Jaeger now rejects five previously accepted but unsupported Elasticsearch configuration keys at startup. Remove any keys named in the startup validation error before restarting.

### Explicit span and service index aliases

(2.14.0)

Elasticsearch and OpenSearch storage can set the span and service index aliases explicitly. The release notes list the settings as `indexspanalias` and `indexservicealias`, respectively.

### Elasticsearch gzip compression

(2.6.0)

Elasticsearch request compression is now opt-in. Enable the new gzip flag if your deployment needs to keep sending compressed requests after upgrading.

### Elasticsearch transport settings

(2026-09-jaegertracing-jaeger-release-notes)

The Elasticsearch transport now honors `sniffing.enabled` and `log_level`. Configured gzip compression again applies to request bodies.

## Elasticsearch and OpenSearch authentication

### Elasticsearch API key authentication

(2.9.0)

The Elasticsearch storage backend can authenticate requests with an API key.

### AWS SigV4 for Elasticsearch and OpenSearch

(2.12.0; 2.18.0)

Elasticsearch and OpenSearch trace storage can authenticate requests with AWS Signature Version 4 (SigV4) (2.12.0). Write requests work with SigV4 in 2.18.0, fixing signing failures on writes with a request body.

### Custom storage headers and Host override

(2.12.0; 2.20.0)

Elasticsearch and OpenSearch trace storage accept custom HTTP request headers; set them when the backend or a proxy requires additional headers (2.12.0). The `custom_headers` setting applies to all Elasticsearch clients, and Jaeger honors a configured `Host` override (2.20.0).

### Elasticsearch authentication validation

(2.20.0)

Jaeger now rejects configurations that combine mutually exclusive Elasticsearch authentication methods.

### Elasticsearch admin tool authentication

(2.20.0)

The Elasticsearch administration tools now accept bearer-token and API-key authentication through command-line flags.

## Elasticsearch mappings and stored fields

### Elasticsearch span tag mapping

(2.0.0)

Custom templates for the `jaeger-span` mapping should use `type` for the tag type field under `tags.properties`.

### Elasticsearch database tag values

(2.6.0)

Both the v1 and experimental v2 Elasticsearch database models change tag values from Go `string` to `any`. Code reading those values should handle types other than strings.

### Elasticsearch span kind and status tags

(2.8.0)

Elasticsearch now stores `span.kind` and `span.status` as explicit span tags, making those values available to filters on stored span tags.

### Elasticsearch mappings for scope and links

(2.19.0)

The bundled Elasticsearch index templates now include mappings for instrumentation scope and span link fields.

### Legacy parent span ID references

(2.20.0; 2026-10-jaegertracing-jaeger-release-notes)

A feature gate controls whether Jaeger writes the parent span ID field used for compatibility with legacy span references (2.20.0). The gate for omitting the legacy parent span ID reference moves to beta and defaults to enabled in 2026-10-jaegertracing-jaeger-release-notes. Disable that gate if your readers still require the legacy reference.

### Elasticsearch span index field limit

(2026-09-jaegertracing-jaeger-release-notes)

The span index template supports an optional `index.mapping.total_fields.limit` setting for deployments that need to tune the mapping field limit.

### Elasticsearch numeric attribute indexing

(2026-10-jaegertracing-jaeger-release-notes)

Move numeric attribute indexing from feature-gate settings into the Elasticsearch backend configuration. Attribute ordering has its own feature gate.

### Elasticsearch span index options

(2026-10-jaegertracing-jaeger-release-notes)

Use the dedicated span index options type in Go code that constructs Elasticsearch span index settings.

## Index lifecycle, mapping tools, and writes

### Index rotation configuration and feature gates

(2.20.0)

Elasticsearch and OpenSearch have a dedicated index rotation configuration schema, and the legacy rotation flags are deprecated. The `es.*` rotation and index-cleaner feature gates are now beta.

### Experimental data-stream rotation

(2.20.0)

The Elasticsearch and OpenSearch storage backend adds an experimental rotation strategy that writes spans to data streams.

### Experimental Elasticsearch data stream templates

(2026-09-jaegertracing-jaeger-release-notes)

Jaeger can render and create composable templates for span data streams. Data stream writes use an RFC 3339 string for `@timestamp`.

### Experimental synchronous Elasticsearch writes

(2026-09-jaegertracing-jaeger-release-notes)

Use `write_mode` to select synchronous writes. The synchronous writer supports dropping permanently failing spans and treats bulk `409` conflicts as successful retries with deterministic content-hash document IDs.

### Elasticsearch mapping generator command

(2.3.0)

Generate Elasticsearch index mappings with the `esmapping-generator` subcommand in the main binary. The subcommand's help lists the available options.

```sh
jaeger esmapping-generator --help
```

### OpenSearch mapping generation

(2.20.0)

Select OpenSearch when generating index mappings with the mapping generator.

```sh
jaeger esmapping-generator --backend opensearch
```

### Feature gates for Elasticsearch tools

(2026-09-jaegertracing-jaeger-release-notes)

`esmapping-generator` and `es-rollover init` accept `--feature-gates`. Jaeger normalizes gate names in this release, so use the names recognized by the installed version when passing the deployment's gate settings to these tools.

### Idempotent Elasticsearch rollover setup

(2.4.0)

The `es-rollover` tool checks for existing indexes or aliases before creating them. Rerunning setup can reuse those resources.

### Elasticsearch lifecycle retries

(2.7.0)

The Elasticsearch index lifecycle management client retries failed requests.

### OpenSearch rollover alias

(2.20.0)

Jaeger now emits the Index State Management `rollover_alias` setting when configuring OpenSearch rollover.

### Current-time Elasticsearch index cleanup

(2.5.0)

The `es-index-cleaner` can use the current time as the reference when calculating which indices have passed the retention cutoff.

### Rollover lookback validation

(2026-10-jaegertracing-jaeger-release-notes)

The `es-rollover` lookback action rejects unknown `--unit` values and requires a positive `--unit-count`.

### Elasticsearch legacy index prefixes

(2026-10-jaegertracing-jaeger-release-notes)

The `index-prefix` setting now applies to the legacy dependencies and sampling index templates. Prefixes that already end in `-` produce a single separator.

## Elasticsearch search behavior and summaries

### Legacy Elasticsearch trace-ID handling

(2.5.0; 2.8.0)

In 2.5.0 the Elasticsearch span reader can skip legacy trace-ID handling; at that stage, keep it enabled if queries still need to resolve IDs stored in the legacy format. In 2.8.0 the `jaeger.es.disablelegacyid` feature gate is stable and Elasticsearch trace lookups skip legacy trace-ID handling.

### Trace duration and query time ranges

(2.20.0)

Elasticsearch storage exposes `max_trace_duration` for its trace query time-range calculation. Set it to reflect the longest traces your deployment needs to find.

### Native Elasticsearch trace summaries

(2.20.0; 2026-10-jaegertracing-jaeger-release-notes)

Elasticsearch implements `SummaryReader`, allowing Jaeger to compute Elasticsearch-backed trace search summaries in storage (2.20.0). The native trace-summaries gate is stable in 2026-10-jaegertracing-jaeger-release-notes; Elasticsearch-backed trace searches use native summaries without a gate override.

### Elasticsearch multi-search requests

(2026-09-jaegertracing-jaeger-release-notes)

Allow `POST` to the Elasticsearch `_msearch` endpoint in proxy or firewall rules that filter HTTP methods. Jaeger now surfaces failed multi-search items instead of silently omitting their traces.

### Elasticsearch service and operation lookback

(2026-09-jaegertracing-jaeger-release-notes)

Service and operation discovery uses a bounded lookback, so older service or span names can fall out of those lists.

### Elasticsearch structured filter fields

(2026-10-jaegertracing-jaeger-release-notes)

Elasticsearch supports `span.traceid` and `span.spanid` in structured filters, along with ordered comparisons on span start time and built-in text fields.

### Elasticsearch span search tie-breaking

(2026-11-jaegertracing-jaeger-release-notes)

Elasticsearch span search omits the `_id` tie-breaker by default. Review pagination that depends on document IDs to order otherwise tied spans.

### Elasticsearch metrics restored

(2.7.0)

Jaeger emits Elasticsearch metrics again, restoring their availability to monitoring systems.

## Cassandra configuration and storage operations

### Cassandra version support

(2.0.0)

The release drops Cassandra 3.x support and adds Cassandra 5.x support.

### Cassandra storage configuration

(2.0.0)

Jaeger v2 adopts OpenTelemetry-style Cassandra storage settings.

### Cassandra namespace options removed

(2.14.0)

Cassandra storage drops its deprecated namespace options. Remove namespace-based Cassandra storage overrides when upgrading.

### Cassandra schema initialization

(2.1.0)

Jaeger can create the Cassandra schema when it initializes the database session. If you rely on that initialization to provision the schema, use credentials with schema-creation permissions.

### Cassandra schema replication

(2.3.0)

The Cassandra schema script accepts a replication parameter. Pass it when provisioning a keyspace that needs custom replication settings.

### Cassandra compaction window

(2.1.0)

The default Cassandra compaction window changes to two hours. Set the window explicitly if your deployment requires a different value.

### Cassandra timeout defaults

(2.18.0)

When Cassandra timeouts are omitted from the configuration, Jaeger now preserves the `gocql` driver defaults. Set timeouts explicitly to override those defaults.

### Cassandra operation lookup fallback

(2.0.0)

Database failures during operation-name lookup no longer trigger a fallback to the legacy operation-names table.

### Cassandra storage v2 service and operation listing

(2.14.0)

The Cassandra v2 trace reader implements `GetServices` and `GetOperations`, so callers can list services and their operations.

### Cassandra storage v2 trace writes

(2.18.0)

Cassandra implements the storage v2 trace writer, so integrations can write traces to Cassandra through the v2 storage interface.

### Cassandra duration search depth

(2026-11-jaegertracing-jaeger-release-notes)

Cassandra applies the search-depth limit to duration-filtered searches. Increase the depth if the candidate scan ends before reaching matching traces.

## ClickHouse configuration and schema

### Experimental ClickHouse storage configuration

(2.12.0)

The Jaeger storage extension can select ClickHouse as a trace backend.

### Stable ClickHouse storage gate

(2026-09-jaegertracing-jaeger-release-notes)

The ClickHouse storage feature gate is stable, so enabling ClickHouse storage no longer requires opting into the experimental gate.

### Removed ClickHouse feature gates

(2026-11-jaegertracing-jaeger-release-notes)

Jaeger removes unused ClickHouse feature gates. Remove references to those gates from startup arguments. [Removed gates](https://github.com/jaegertracing/jaeger/pull/9988)

### Explicit ClickHouse table engine

(2026-11-jaegertracing-jaeger-release-notes)

ClickHouse schema creation now requires an explicit table engine. Supply the engine in automated schema setup before upgrading.

### Zero values in ClickHouse configuration

(2026-09-jaegertracing-jaeger-release-notes)

Explicit zero values now survive configuration loading. Omit a setting to use its default.

### ClickHouse search depth and connection timeout

(2026-11-jaegertracing-jaeger-release-notes)

Set `default_search_depth` at or below `max_search_depth` and use a non-negative `dial_timeout`. ClickHouse configuration now rejects values outside those bounds.

### ClickHouse TLS configuration

(2.19.0)

The ClickHouse storage backend now supports TLS configuration for connections to ClickHouse.

### Experimental ClickHouse retention

(2.18.0)

ClickHouse storage v2 supports time-to-live (TTL) settings for automatically expiring stored data.

### ClickHouse v26 analyzer compatibility

(2.18.0)

Jaeger fixes an array-join alias that caused queries to fail with the ClickHouse v26 analyzer.

## ClickHouse trace data and searches

### Experimental ClickHouse service and operation listing

(2.7.0)

The ClickHouse trace reader implements `GetServices` and `GetOperations`, enabling callers to list services and their operations.

### Experimental ClickHouse trace retrieval

(2.8.0)

The experimental ClickHouse trace reader implements `GetTraces` to retrieve traces by ID.

### Experimental ClickHouse trace writes

(2.11.0)

The experimental ClickHouse backend adds a trace writer and a storage factory with minimal configuration. Its schema stores span and event attributes and supports complex attribute values.

### Experimental ClickHouse resource and scope attributes

(2.12.0)

ClickHouse trace storage now persists OpenTelemetry resource and instrumentation scope attributes.

### Experimental ClickHouse event and link writes

(2.12.0)

The ClickHouse trace writer now persists span events and span links, so the stored trace data can retain both.

### Experimental ClickHouse trace search

(2.14.0)

ClickHouse adds `FindTraces` and `FindTraceIDs`. Trace-ID searches can filter by time, duration, and primitive or complex attributes, and return start and end timestamps with the IDs.

### Experimental ClickHouse attribute lookup

(2.15.0)

The ClickHouse backend now looks up attribute types when search values arrive as strings. Its schema adds a materialized view for event attribute metadata.

### Experimental ClickHouse trace-ID deduplication

(2.17.0)

The ClickHouse backend now returns each matching trace ID once from `FindTraceIDs`.

### Experimental ClickHouse scope attributes in queries

(2.18.0)

ClickHouse trace queries now include instrumentation scope attributes, which the backend already stores.

### Experimental ClickHouse dependency writes

(2.18.0)

ClickHouse implements the dependency writer, so it can persist service dependency data.

### ClickHouse ID validation on reads

(2.20.0-update-2)

ClickHouse storage now validates decoded trace and span ID lengths when reading rows, preventing panics caused by malformed IDs in stored data.

### ClickHouse structured filters

(2026-11-jaegertracing-jaeger-release-notes)

ClickHouse now evaluates structured query filters as SQL `WHERE` predicates.

### ClickHouse trace lookup precision

(2026-11-jaegertracing-jaeger-release-notes)

ClickHouse binds `GetTraces` time bounds at nanosecond precision.

## Memory and Badger storage

### Badger namespace setting removed

(2.0.0)

Remove the `namespace` field from existing Badger storage configurations.

### Experimental memory storage v2

(2.6.0)

The v2 memory backend implements `WriteTraces`, `GetServices`, and `GetOperations`.

### Experimental memory storage v2 reads

(2.7.0)

The v2 memory backend implements `GetTraces`, `FindTraces`, `FindTraceIDs`, and `GetDependencies`, adding trace retrieval, search, and dependency queries.

### Memory backend uses storage API v2

(2.8.0)

Selecting the memory backend in Jaeger v2 now uses the storage API v2 implementation.

### Memory backend trace limit

(2026-10-jaegertracing-jaeger-release-notes)

Set `max_traces` to a positive value. The memory backend rejects zero and negative limits.

### First-class OTLP fields in memory-storage search

(2.14.0)

Trace searches against the memory backend now match first-class OTLP fields as well as attributes.

### Span link attributes in memory-storage searches

(2.16.0)

Tag filters against the memory backend now match attributes on span links.

### String-form error filters in memory storage

(2.17.0)

Trace searches against the memory backend now accept string values for the `error` filter, such as `"true"`.

### In-memory text filters

(2026-11-jaegertracing-jaeger-release-notes)

The memory backend evaluates phrase and full-text search operators.
