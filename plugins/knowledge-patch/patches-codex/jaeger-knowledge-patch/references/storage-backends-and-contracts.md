# Storage Backends and Extension Contracts

## Migrate storage interfaces and factories

### `grpc-plugin` storage removed (2.0.0)

The `grpc-plugin` storage type has been removed. Migrate deployments that select it to another supported backend.

### V2 storage reads (2.1.0)

The v2 storage interface has a read path, with an adapter that exposes the underlying v1 reader.

### Metrics and span reader decorators (2.1.0)

Reader decoration now happens in the corresponding factory. Custom integrations that apply Jaeger's decorators should apply the metrics-reader decorator in the metrics storage factory and the span-reader decorator in the v2 storage factory.

### Experimental streaming trace-reader migration

(2.2.0; experimental) The experimental storage v2 read API uses streaming, and `GetTrace` becomes `GetTraces`. Update custom readers and callers to use the plural method and handle streamed results.

(2.5.0) The experimental storage v2 trace reader streams OTLP trace data directly. Update custom readers and callers that used `TracesChunk` to use the OTLP payloads.

### Storage extension factory access (2.4.0)

Use the storage extension's dedicated trace-store factory getter to obtain a v2 trace factory. The extension also provides accessors for the purger and the sampling store factory.

### V2 dependency writer accepts context (2.18.0)

The storage v2 dependency writer interface now accepts a Go `context.Context`. Update custom implementations and callers to accept and pass the context.

### Trace summaries on storage readers (2026-09-jaegertracing-jaeger-release-notes)

`FindTraceSummaries` moves directly into the Go `tracestore.Reader` interface. Update custom implementations of that interface to provide the method.

## Trace requests, search types, and summaries

### Time windows for storage lookups (2.1.0)

Storage v1's `GetTraceRequest` accepts a time window for a trace lookup.

### Trace request timestamp types (2.1.0)

Get-trace start and end times are value fields in Go, so remove pointer construction when populating them. API v2's `ArchiveTraceRequest` time fields also become non-nullable.

### Trace lookup timestamps in `FindTraceIDs` (2.4.0)

`FindTraceIDs` returns start and end timestamps alongside trace IDs in both the v2 query API and the v2 remote-storage API.

### Typed trace-search attributes (2.4.0)

`TraceQueryParams` now accepts typed attributes for trace search filters.

### Storage v2 FindTraceIDs request (2.19.0)

The remote-storage `FindTraceIDs` RPC now takes `FindTraceIDsRequest`. Update generated clients and server method signatures when adopting the new protocol definitions.

### Experimental storage-backed trace summaries (2.19.0)

The query service uses native summaries when storage supports them, and the gRPC storage adapter implements `SummaryReader`. If storage cannot provide summaries directly, the query service aggregates full traces.

## Archive storage

### Shared primary/archive interfaces and removed archive settings

Primary and archive backends use the same storage interfaces. In Jaeger v2, the query service creates the archive reader and writer through the regular storage factory methods (2.3.0). The remote-storage gRPC handler removes its dedicated archive reader and writer; integrations serving archive data should expose it through the regular storage interfaces (2.3.0). Remove the dedicated archive-storage setting from gRPC storage configurations when upgrading (2.7.0).

### Archive-only traces (2026-10-jaegertracing-jaeger-release-notes)

The archive operation rejects traces that exist only in archive storage.

## Remote-storage configuration and protocol

### Shared storage configuration and remote-storage YAML

(2.0.0) Jaeger v1 and v2 share the gRPC storage configuration.

(2.14.0) The remote-storage command now reads YAML using Jaeger's shared storage configuration. Move existing command-line storage settings into that YAML when upgrading.

(2026-10-jaegertracing-jaeger-release-notes) Put the remote-storage service and backend settings in a single configuration file. Jaeger loads that file through the Collector's `confmap` decoder.

### Storage v1 gRPC implementation removed (2.14.0)

Jaeger removes `storage/v1/grpc`. Integrations that use the legacy gRPC storage implementation need to migrate to the storage v2 protocol.

### Experimental remote-storage extension (2.6.0)

The remote-storage backend can run as an extension. Remove `jaeger_query` from the backend's configuration when migrating it to the remote-storage extension.

### V2 remote-storage protobuf definitions (2.4.0)

The v2 remote-storage protocol now defines both trace storage and dependency storage. The trace definitions include the `GetTraces`, `GetServices`, and `GetOperations` RPCs.

### Experimental gRPC storage v2 factory (2.5.0)

The experimental factory implements trace reads through `GetTraces`, `FindTraces`, `FindTraceIDs`, `GetServices`, and `GetOperations`. It also supports trace writes and dependency reads.

### Experimental gRPC v2 server and factory wiring (2.6.0)

The remote-storage server accepts v2 storage factories and registers the v2 gRPC handler for trace retrieval, trace and trace-ID search, service listing, and dependency reads. The storage extension uses the v2 gRPC factory to connect to remote storage.

### Experimental remote-storage write receiver (2.6.0)

The v2 remote-storage write path uses the standard OTLP receiver. Configure the receiver for incoming OTLP trace writes to the remote backend.

### Remote-storage protobuf generation (2.5.0)

The experimental remote-storage definitions in `trace_storage.proto` and `dependency_storage.proto` drop their `gogoproto` annotations. Review code generation that relied on those annotations when regenerating bindings.

### Remote storage protocol definitions (2.7.0)

Generate remote-storage client bindings from the `.proto` files in `jaeger-idl`.

### Remote gRPC storage endpoint from the environment (2.7.0)

The remote gRPC storage endpoint can be set through an environment variable, so deployments can reuse the configuration across environments with different endpoints.

### gRPC storage client receive limit (2.19.0)

Set `max_recv_msg_size_mib: 32` in the gRPC storage client configuration to allow incoming messages of up to 32 MiB.

### gRPC storage call timeout (2026-10-jaegertracing-jaeger-release-notes)

Jaeger now applies the configured gRPC storage timeout to storage calls.

### Trusted remote-storage gRPC port (2026-11-jaegertracing-jaeger-release-notes)

Expose the remote-storage gRPC port only to trusted clients.

## Storage authentication, request headers, and tenancy

### Tenant forwarding to gRPC storage (2.0.0)

Jaeger propagates the request tenant to the remote gRPC storage backend.

### Storage bearer-token reloading (2.9.0)

Jaeger can reload bearer tokens for multiple storage backends, allowing it to pick up rotated tokens during operation.

### Request header forwarding to storage (2.18.0)

Jaeger can forward selected incoming request headers to remote gRPC storage, Elasticsearch, and OpenSearch. Configure forwarding when the backend needs request-specific headers.

### Storage authenticator resolution (2026-11-jaegertracing-jaeger-release-notes)

Storage now resolves authentication extension references deterministically. Review the references in deployments that configure multiple authenticator instances. [Resolution change](https://github.com/jaegertracing/jaeger/pull/9772)

### Nonempty gRPC tenants (2026-11-jaegertracing-jaeger-release-notes)

Jaeger rejects empty tenant values on gRPC requests. Send a nonempty tenant value when tenancy is enabled.

## Cassandra configuration and provisioning

### Cassandra version support (2.0.0)

The release drops Cassandra 3.x support and adds Cassandra 5.x support.

### Cassandra storage configuration (2.0.0)

Jaeger v2 adopts OpenTelemetry-style Cassandra storage settings.

### Cassandra namespace options removed (2.14.0)

Cassandra storage drops its deprecated namespace options. Remove namespace-based Cassandra storage overrides when upgrading.

### Cassandra schema initialization (2.1.0)

Jaeger can create the Cassandra schema when it initializes the database session. If you rely on that initialization to provision the schema, use credentials with schema-creation permissions.

### Cassandra schema replication (2.3.0)

The Cassandra schema script accepts a replication parameter. Pass it when provisioning a keyspace that needs custom replication settings.

### Cassandra compaction window (2.1.0)

The default Cassandra compaction window changes to two hours. Set the window explicitly if your deployment requires a different value.

### Cassandra timeout defaults (2.18.0)

When Cassandra timeouts are omitted from the configuration, Jaeger now preserves the `gocql` driver defaults. Set timeouts explicitly to override those defaults.

## Cassandra reads and writes

### Cassandra operation lookup fallback (2.0.0)

Database failures during operation-name lookup no longer trigger a fallback to the legacy operation-names table.

### Cassandra storage v2 service and operation listing (2.14.0)

The Cassandra v2 trace reader implements `GetServices` and `GetOperations`, so callers can list services and their operations.

### Cassandra storage v2 trace writes (2.18.0)

Cassandra implements the storage v2 trace writer, so integrations can write traces to Cassandra through the v2 storage interface.

### Cassandra duration search depth (2026-11-jaegertracing-jaeger-release-notes)

Cassandra applies the search-depth limit to duration-filtered searches. Increase the depth if the candidate scan ends before reaching matching traces.

## Badger configuration

### Badger namespace setting removed (2.0.0)

Remove the `namespace` field from existing Badger storage configurations.

## Memory storage and search

### Memory storage v2 capabilities and selection

(2.6.0; experimental) The v2 memory backend implements `WriteTraces`, `GetServices`, and `GetOperations`.

(2.7.0; experimental) The v2 memory backend implements `GetTraces`, `FindTraces`, `FindTraceIDs`, and `GetDependencies`, adding trace retrieval, search, and dependency queries.

(2.8.0) Selecting the memory backend in Jaeger v2 now uses the storage API v2 implementation.

### First-class OTLP fields in memory-storage search (2.14.0)

Trace searches against the memory backend now match first-class OTLP fields as well as attributes.

### Span link attributes in memory-storage searches (2.16.0)

Tag filters against the memory backend now match attributes on span links.

### String-form error filters in memory storage (2.17.0)

Trace searches against the memory backend now accept string values for the `error` filter, such as `"true"`.

### Memory backend trace limit (2026-10-jaegertracing-jaeger-release-notes)

Set `max_traces` to a positive value. The memory backend rejects zero and negative limits.

### In-memory text filters (2026-11-jaegertracing-jaeger-release-notes)

The memory backend evaluates phrase and full-text search operators.

## ClickHouse setup, schema, and validation

### Experimental ClickHouse trace writes (2.11.0)

The experimental ClickHouse backend adds a trace writer and a storage factory with minimal configuration. Its schema stores span and event attributes and supports complex attribute values.

### ClickHouse backend selection and feature gates

(2.12.0; experimental) The Jaeger storage extension can select ClickHouse as a trace backend.

(2026-09-jaegertracing-jaeger-release-notes) The ClickHouse storage feature gate is stable, so enabling ClickHouse storage no longer requires opting into the experimental gate.

(2026-11-jaegertracing-jaeger-release-notes) Jaeger removes unused ClickHouse feature gates. Remove references to those gates from startup arguments. [Removed gates](https://github.com/jaegertracing/jaeger/pull/9988)

### Explicit ClickHouse table engine (2026-11-jaegertracing-jaeger-release-notes)

ClickHouse schema creation now requires an explicit table engine. Supply the engine in automated schema setup before upgrading.

### Zero values in ClickHouse configuration (2026-09-jaegertracing-jaeger-release-notes)

Explicit zero values now survive configuration loading. Omit a setting to use its default.

### ClickHouse search depth and connection timeout (2026-11-jaegertracing-jaeger-release-notes)

Set `default_search_depth` at or below `max_search_depth` and use a non-negative `dial_timeout`. ClickHouse configuration now rejects values outside those bounds.

### ClickHouse TLS configuration (2.19.0)

The ClickHouse storage backend now supports TLS configuration for connections to ClickHouse.

### ClickHouse v26 analyzer compatibility (2.18.0)

Jaeger fixes an array-join alias that caused queries to fail with the ClickHouse v26 analyzer.

### ClickHouse ID validation on reads (2.20.0-update-2)

ClickHouse storage now validates decoded trace and span ID lengths when reading rows, preventing panics caused by malformed IDs in stored data.

## ClickHouse attributes and trace reads

### Experimental ClickHouse service and operation listing (2.7.0)

The ClickHouse trace reader implements `GetServices` and `GetOperations`, enabling callers to list services and their operations.

### Experimental ClickHouse trace retrieval (2.8.0)

The experimental ClickHouse trace reader implements `GetTraces` to retrieve traces by ID.

### Experimental ClickHouse scope and resource attributes

ClickHouse trace storage persists OpenTelemetry resource and instrumentation scope attributes (experimental, 2.12.0). ClickHouse trace queries include the stored instrumentation scope attributes (experimental, 2.18.0).

### Experimental ClickHouse event and link writes (2.12.0)

The ClickHouse trace writer now persists span events and span links, so the stored trace data can retain both.

### Experimental ClickHouse trace search (2.14.0)

ClickHouse adds `FindTraces` and `FindTraceIDs`. Trace-ID searches can filter by time, duration, and primitive or complex attributes, and return start and end timestamps with the IDs.

### Experimental ClickHouse attribute lookup (2.15.0)

The ClickHouse backend now looks up attribute types when search values arrive as strings. Its schema adds a materialized view for event attribute metadata.

### Experimental ClickHouse trace-ID deduplication (2.17.0)

The ClickHouse backend now returns each matching trace ID once from `FindTraceIDs`.

### ClickHouse structured filters (2026-11-jaegertracing-jaeger-release-notes)

ClickHouse now evaluates structured query filters as SQL `WHERE` predicates.

### ClickHouse trace lookup precision (2026-11-jaegertracing-jaeger-release-notes)

ClickHouse binds `GetTraces` time bounds at nanosecond precision.

## ClickHouse metrics, retention, and dependencies

### Experimental ClickHouse monitoring metrics (2.18.0)

The Jaeger storage extension can use ClickHouse as a metrics backend for Service Performance Monitoring. It supports call-rate, error-rate, and latency queries.

### Experimental ClickHouse retention (2.18.0)

ClickHouse storage v2 supports time-to-live (TTL) settings for automatically expiring stored data.

### Experimental ClickHouse dependency writes (2.18.0)

ClickHouse implements the dependency writer, so it can persist service dependency data.
