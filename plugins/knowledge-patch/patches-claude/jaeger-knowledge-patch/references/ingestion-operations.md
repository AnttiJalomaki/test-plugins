# Ingestion and Operations

## Forwarding and processing traces

### Trace forwarding from a host agent or sidecar

(v2-runtime-model)

Run `jaeger` with an OTLP receiver and exporter to forward traces from a host agent or sidecar. Use the standard OpenTelemetry Collector at that tier if the same process needs to handle metrics or logs as well.

### UDP ports in all-in-one

(2.2.0)

The all-in-one configuration enables UDP ports for Jaeger ingestion. Deployments receiving Jaeger UDP traffic through a container need to publish the relevant UDP ports.

### Filter processor

(2.6.0)

Jaeger v2 bundles the OpenTelemetry Collector's `filter` processor. Add it to the traces pipeline to drop matching spans or span events before export.

### Attributes processor

(v2-runtime-model)

The stock binary includes the `attributes` processor for redacting or rewriting span attributes before export.

### Forward connector

(v2-runtime-model)

The stock binary includes the `forward` connector. Declare it under `connectors` and add it as an exporter in the upstream traces pipeline and a receiver in the downstream traces pipeline to pass spans between them.

### Tail sampling processor

(2.0.0)

Jaeger v2 bundles the OpenTelemetry Collector's tail-sampling processor for use in traces pipelines.

## Kafka pipelines and payloads

### Kafka traces pipelines

(2.0.0)

Jaeger v2 can export traces to Kafka and receive them from Kafka through Collector pipeline components.

### Kafka trace payload formats

(v2-runtime-model)

The Kafka exporter and receiver both support OTLP, Jaeger, and Zipkin trace payloads. Use matching encodings on the collector and ingester.

### Kafka receiver trace topics

(2.16.0)

Replace the Kafka receiver's singular `traces.topic` key with the `traces.topics` list, even when consuming from a single topic.

```yaml
receivers:
  kafka:
    traces:
      topics: [jaeger-spans]
```

### Kafka TLS with plaintext authentication

(2.9.0)

Kafka clients using plaintext authentication now honor their TLS settings, so they can send credentials over a TLS connection.

### Kafka ingester queue and retry settings

(2026-10-jaegertracing-jaeger-release-notes)

The bundled Kafka ingester configurations enable batching and block when queues fill. The synchronous Elasticsearch configuration also retries failed writes.

### Kafka ingester metrics port

(2.3.0)

The bundled Kafka ingester configuration changes its metrics port to avoid a collision with the collector. Update the ingester's scrape target when adopting this configuration.

## Storage export queues and failed writes

### Storage exporter queue configuration

(2.0.0)

The v2 storage exporter exposes queue settings in its configuration.

### Storage exporter retry configuration

(2.7.0)

Configure retries on the storage exporter to control how it handles failed writes.

### Experimental dead-letter output for Elasticsearch writes

(2026-10-jaegertracing-jaeger-release-notes)

Use `jaeger_storage_exporter` as a connector to route spans permanently rejected by Elasticsearch bulk writes to a dead-letter pipeline. The synchronous writer reports those terminal bulk rejections in a typed error.

## Input validation and sanitization

### OTLP input sanitization

(2.0.0)

Jaeger v2 sanitizes invalid UTF-8 and empty service names in incoming OTLP traces.

### Empty span-name sanitization

(2.16.0)

Jaeger now sanitizes empty span names in incoming traces.

### Negative span durations

(2.7.0)

Jaeger sanitizes spans with negative durations.

### HTTP status for invalid OTLP payloads

(2.3.0)

Invalid OTLP payloads handled over HTTP now return `400 Bad Request`. Clients can treat the response as an input error.

### Array-valued tags

(2.9.0)

Jaeger accepts array-valued tags that previously failed with an invalid string type error.

## Health, diagnostics, and storage cleanup

### Health-check extension

(2.0.0)

The supplied v2 configurations enable the health-check extension. Keep it enabled in derived configurations when probes use it.

### pprof extension

(2.6.0)

Jaeger v2 bundles the `pprof` extension. Enable it under `service.extensions` to expose runtime profiles such as CPU and heap profiles.

### zPages diagnostics

(v2-runtime-model)

Declare the bundled `zpages` extension under `extensions` and enable it in `service.extensions` to inspect Collector state.

### Expvar HTTP configuration

(2.1.0)

The expvar extension uses the Collector's `confighttp` settings for its HTTP server.

### Storage cleaner environment override

(2.7.0)

An environment variable can override the storage cleaner.

### Production storage cleaner component

(2026-09-jaegertracing-jaeger-release-notes)

The production binary excludes the `storage_cleaner` component used by end-to-end tests. Remove it from configurations copied from those tests before deploying with the stock binary.

## Internal telemetry and self-tracing

### Internal telemetry address configuration

(2.3.0)

The bundled configuration replaces the deprecated `address` field under `service.telemetry`. Update copies of the old configuration to use the telemetry settings shipped with this release.

### Build-info version

(2.1.0)

Jaeger v2 reports only the version number in its build-info version field.

### Internal tracing environment

(2.1.0)

Jaeger honors environment variables when creating its internal tracer, so environment-based tracing settings can apply to Jaeger's own spans.

### V2 query-extension tracing

(2.11.0)

The Jaeger v2 query extension now honors `enabletracing`. Set it to `true` to trace query requests.

### Query tracing for static UI assets

(2.2.0)

Requests for static UI assets are excluded from query-service tracing.

### Collector-based self-tracing

(2.17.0)

Jaeger supports safe self-tracing through the OpenTelemetry Collector telemetry factory.

### UI trace export

(2.20.0)

The UI can export its own traces to Jaeger over OTLP.

## Monitoring metric changes and dashboards

### Counter metric suffixes

(2.0.0; 2.10.0)

OpenTelemetry counter metrics carry a `_total` suffix (2.0.0); update queries and alerts that refer to the earlier counter names. The duplicated suffix on affected metric names was removed in 2.10.0: update queries, dashboards, and alerts using `_total_total` to use a single `_total`.

### Timer duration buckets

(2.17.0)

Jaeger now parses timer bucket boundaries as durations when it initializes metrics.

### Breaking Collector metrics changes

(2.18.0-update-2)

The OpenTelemetry Collector upgrade changes the metrics Jaeger emits. Check dashboard queries and alert rules against the metrics exposed by 2.18.0 when upgrading.

### Jaeger v2 alerts

(2.9.0)

The release includes alert rules for monitoring Jaeger 2.x deployments.

### Metrics exporter dashboard

(2.15.0)

The release includes a Grafana dashboard for monitoring metrics from the metrics exporter.

### Experimental SPM dashboard generator

(2.17.0-update-2)

The SPM Grafana dashboard has a Go SDK generator. When changing the bundled dashboard, update the Go definition and regenerate the dashboard so it passes the sync check.

## Trace anonymizer

### Trace anonymizer lookup time window

(2.2.0)

The trace anonymizer accepts a time window when fetching a trace by ID.

### Trace anonymizer span limit

(2026-10-jaegertracing-jaeger-release-notes)

The trace anonymizer still writes its UI trace file when it reaches `max-spans-count`.
