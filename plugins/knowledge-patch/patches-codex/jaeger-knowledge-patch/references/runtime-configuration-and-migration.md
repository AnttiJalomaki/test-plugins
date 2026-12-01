# Runtime Configuration and Migration

## Choose the binary, role, and deployment shape

### Unified release artifacts and retired v1 components

The v2 executable and Docker image are both named `jaeger` (2.0.0). Jaeger no longer publishes the v1 collector, query, ingester, or all-in-one (2.14.0). Migrate those deployments to the unified v2 binary used by the updated Docker Compose files, and use v2.x releases for the remaining utilities.

### Replace standalone agents and configure trace forwarding

(2.0.0) The release distributions drop `jaeger-agent`. Deployments that start the standalone agent need to update their trace forwarding before upgrading.

(v2-runtime-model) Run `jaeger` with an OTLP receiver and exporter to forward traces from a host agent or sidecar. Use the standard OpenTelemetry Collector at that tier if the same process needs to handle metrics or logs as well.

### Selecting a runtime role (v2-runtime-model)

Pass a Collector-format YAML file to `jaeger --config` to select the role. The release examples under `cmd/jaeger/` use `config-query.yaml` for standalone query and `config-{storage}.yaml` for collectors that write to specific backends.

```sh
jaeger --config cmd/jaeger/config-query.yaml
```

### Scaling all-in-one and split deployments (v2-runtime-model)

Scale the all-in-one configuration horizontally with external storage, and use a single instance with local Badger storage. Deploy collector and query separately to scale writes and reads independently or apply different access policies.

## Configure stores and override YAML values

### Dotted command-line overrides (2-configuration)

Use dotted `--set` paths to override individual values, including values from the built-in all-in-one configuration at `cmd/jaeger/internal/all-in-one.yaml`.

```sh
jaeger --set=receivers.otlp.protocols.grpc.endpoint=0.0.0.0:4317
```

### Environment variables in YAML (v2-runtime-model)

When migrating an environment-driven v1 setting, reference the variable explicitly in the v2 YAML with `${env:NAME:-fallback}`.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "${env:JAEGER_LISTEN_HOST:-localhost}:4317"
```

### Named trace and metrics backends (2-configuration)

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

### One backend type per store (2.15.0)

Each configured trace or metrics store must declare exactly one backend type. Split configurations that declare several backend types under the same store into separate store entries.

### On-demand storage initialization (2.15.0)

Storage factories now initialize when a component requests them. A backend that no enabled component uses can remain uninitialized.

## Configure listeners, TLS, and proxy paths

### Query HTTP and TLS settings (2.0.0)

The query service adopts the OpenTelemetry Collector's HTTP and server TLS configuration. Migrate query listener and certificate settings to the Collector format when upgrading.

### Separate HTTP and gRPC query ports (2.4.0)

The query server now requires separate HTTP and gRPC listener ports. If your deployment shared a port, assign distinct ports and update the corresponding service or proxy mappings.

### OTLP receiver binding (2.0.0)

The OTLP receiver again listens on all IP addresses by default.

### Container listen host (2.1.0)

Jaeger parameterizes the listen host and overrides it for container runs, so native and container runs can bind to different interfaces.

### UDP ports in all-in-one (2.2.0)

The all-in-one configuration enables UDP ports for Jaeger ingestion. Deployments receiving Jaeger UDP traffic through a container need to publish the relevant UDP ports.

### HTTP route prefix behind a proxy (2-configuration)

Set `jaeger_query.base_path` to the prefix that the proxy forwards to Jaeger, such as `/jaeger` when the proxy rewrites several public prefixes to `/jaeger` or the default `/` when it strips the public prefix. Start the value with `/`, omit `..` and duplicate slashes, and leave off the optional trailing slash that Jaeger strips.

```yaml
extensions:
  jaeger_query:
    base_path: /jaeger
```

### UI configuration file and access logging (2-configuration)

Set `jaeger_query.ui.config_file` to the deployed UI's JSON configuration file and enable `jaeger_query.ui.log_access` for UI access logging.

```yaml
extensions:
  jaeger_query:
    ui:
      config_file: /etc/jaeger/ui-config.json
      log_access: true
```

## Build ingestion and forwarding pipelines

### Kafka traces pipelines (2.0.0)

Jaeger v2 can export traces to Kafka and receive them from Kafka through Collector pipeline components.

### Kafka trace payload formats (v2-runtime-model)

The Kafka exporter and receiver both support OTLP, Jaeger, and Zipkin trace payloads. Use matching encodings on the collector and ingester.

### Kafka receiver trace topics (2.16.0)

Replace the Kafka receiver's singular `traces.topic` key with the `traces.topics` list, even when consuming from a single topic.

```yaml
receivers:
  kafka:
    traces:
      topics: [jaeger-spans]
```

### Kafka TLS with plaintext authentication (2.9.0)

Kafka clients using plaintext authentication now honor their TLS settings, so they can send credentials over a TLS connection.

### Storage exporter queues, retries, and Kafka ingester batching

(2.0.0) The v2 storage exporter exposes queue settings in its configuration.

(2.7.0) Configure retries on the storage exporter to control how it handles failed writes.

(2026-10-jaegertracing-jaeger-release-notes) The bundled Kafka ingester configurations enable batching and block when queues fill. The synchronous Elasticsearch configuration also retries failed writes.

### Tail sampling processor (2.0.0)

Jaeger v2 bundles the OpenTelemetry Collector's tail-sampling processor for use in traces pipelines.

### Filter processor (2.6.0)

Jaeger v2 bundles the OpenTelemetry Collector's `filter` processor. Add it to the traces pipeline to drop matching spans or span events before export.

### Attributes processor (v2-runtime-model)

The stock binary includes the `attributes` processor for redacting or rewriting span attributes before export.

### Forward connector (v2-runtime-model)

The stock binary includes the `forward` connector. Declare it under `connectors` and add it as an exporter in the upstream traces pipeline and a receiver in the downstream traces pipeline to pass spans between them.

### No-op components for query-only deployments (2.4.0)

The Jaeger distribution includes the `nop` receiver and exporter. The bundled query-service example uses them to define a pipeline for a query-only deployment.

## Validate and sanitize incoming traces

### OTLP input sanitization (2.0.0)

Jaeger v2 sanitizes invalid UTF-8 and empty service names in incoming OTLP traces.

### Negative span durations (2.7.0)

Jaeger sanitizes spans with negative durations.

### Empty span-name sanitization (2.16.0)

Jaeger now sanitizes empty span names in incoming traces.

### HTTP status for invalid OTLP payloads (2.3.0)

Invalid OTLP payloads handled over HTTP now return `400 Bad Request`. Clients can treat the response as an input error.

### Array-valued tags (2.9.0)

Jaeger accepts array-valued tags that previously failed with an invalid string type error.

## Enable extensions and update telemetry configuration

### Health-check extension (2.0.0)

The supplied v2 configurations enable the health-check extension. Keep it enabled in derived configurations when probes use it.

### Basic authentication extension (1.76.0)

Jaeger now registers the `basicauth` extension in its component factory, making it available in Collector-based Jaeger configurations.

### Expvar HTTP configuration (2.1.0)

The expvar extension uses the Collector's `confighttp` settings for its HTTP server.

### Internal telemetry address configuration (2.3.0)

The bundled configuration replaces the deprecated `address` field under `service.telemetry`. Update copies of the old configuration to use the telemetry settings shipped with this release.

### Production storage cleaner component (2026-09-jaegertracing-jaeger-release-notes)

The production binary excludes the `storage_cleaner` component used by end-to-end tests. Remove it from configurations copied from those tests before deploying with the stock binary.
