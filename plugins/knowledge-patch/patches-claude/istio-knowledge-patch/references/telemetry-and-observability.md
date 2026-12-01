# Telemetry and observability

## Workload labels and waypoint telemetry

### Workload names in telemetry

(1.25.0) Set `service.istio.io/workload-name` on a `Pod` or `WorkloadEntry` to override its reported telemetry workload name. A `WorkloadEntry` created by a `WorkloadGroup` can now fall back to the group name.

### Application metric label precedence

(1.30.0) When populating `source_app` and `destination_app`, Istio checks `app` first, then `app.kubernetes.io/name`, then `service.istio.io/canonical-name`.

### Ambient cross-network telemetry

(1.29.0) Set `AMBIENT_ENABLE_BAGGAGE=true` on Istiod to enable waypoint-generated baggage for source and destination metric labels across networks. This alpha feature is off by default for waypoints, while ztunnel response baggage is on by default and controlled by `ENABLE_RESPONSE_BAGGAGE` on ztunnel.

### Baggage telemetry with TLS or PROXY

(1.30.0) Routes with TLS or PROXY traffic policies now skip baggage-based peer metadata discovery. Expect potentially incomplete peer telemetry on those routes in multicluster deployments.

### Waypoint telemetry for cross-namespace Services

(2026-11-istio-release-notes) In 1.30.8 and 1.31.4, a `Telemetry` resource in the waypoint's namespace selected by `targetRefs` or `selector` applies to Services the waypoint handles in other namespaces.

## Tracing providers and propagation

### Separate upstream gateway tracing spans

In 1.26.0, set `PILOT_SPAWN_UPSTREAM_SPAN_FOR_GATEWAY=true` on istiod to separate tracing spans for the server and client sides of a gateway request; the setting defaults to `false`.

In 1.28.0, gateway requests produce separate upstream trace spans by default. Set `PILOT_SPAWN_UPSTREAM_SPAN_FOR_GATEWAY=false` on Istiod to restore the previous behavior.

### Disable trace context propagation

(1.30.0) Set `disableContextPropagation: true` in a `Telemetry` tracing rule to stop forwarding trace context headers while continuing to report spans.

```yaml
spec:
  tracing:
  - disableContextPropagation: true
```

### OpenTelemetry service attributes

(1.30.0) Set `serviceAttributeEnrichment: OTEL_SEMANTIC_CONVENTIONS` on the `OpenTelemetryTracingProvider` in `MeshConfig` to derive `service.name` using the OpenTelemetry Kubernetes conventions. Injection also sets `service.namespace`, `service.version`, and `service.instance.id` in `OTEL_RESOURCE_ATTRIBUTES` and enables the Environment resource detector.

### Waypoint trace workload tags

(1.29.0) Waypoint spans now include `istio.source_workload`, `istio.source_namespace`, `istio.destination_workload`, and `istio.destination_namespace`. They also expose the hop-specific tags `istio.downstream.workload`, `istio.downstream.namespace`, `istio.upstream.workload`, and `istio.upstream.namespace`.

### Formatter tracing tags

(1.29.0) Tracing custom tags in the `Telemetry` API now support the `Formatter` type for deriving tag values from proxy format expressions.

### Zipkin B3 and W3C propagation

(1.28.0) Set `trace_context_option: USE_B3_WITH_W3C_PROPAGATION` on the Zipkin provider in `MeshConfig.extensionProviders`. The proxy extracts B3 first, falls back to W3C `traceparent`, and injects both formats upstream.

### Zipkin export timeout and headers

(1.29.0) The Zipkin provider in `MeshConfig.extensionProviders` now accepts `timeout` for requests to the collector and `headers` for custom HTTP headers. Header values can be supplied directly or read from environment variables.

## Metrics and synchronization

### Per-pod stats timing and accepted durations

(1.28.0) Use the pod annotations `sidecar.istio.io/statsFlushInterval` and `sidecar.istio.io/statsEvictionInterval` to control when a sidecar flushes and evicts stats.

(2026-09-istio-release-notes) In 1.30.5 and 1.31.1, the `sidecar.istio.io/statsFlushInterval` pod annotation accepts values such as `1m` and `250ms` without generating an invalid Envoy bootstrap.

### Remaining circuit-breaker capacity metrics

Tracking of remaining circuit-breaker capacity is disabled by default (1.29.0). For temporary legacy tracking, the upgrade guidance specifies `DISABLE_TRACK_REMAINING_CB_METRICS=false` on Istiod. Istio's compatibility version setting can also restore legacy tracking (upgrade-1.29).

### Native Prometheus histograms

(2026-11-istio-release-notes) In 1.32.0, the pilot-agent metrics merger passes through Prometheus protobuf when the scraper requests it, preserving native histograms. `istio_agent_scrape_format_total` counts scrapes by negotiated format.

### Remote-cluster synchronization metric

(1.29.0) The Istiod gauge `istiod_remote_cluster_sync_status` reports the synchronization status of remote clusters.

## Access logs and file output

### Empty values in file access logs

(1.26.0) Set `omit_empty_values` on the `EnvoyFileAccessLog` provider to omit empty values from file access logs.

### Envoy file output buffering

(1.29.0) `ProxyConfig` now supports configuring the Envoy file flush interval and buffer settings.

### Deprecated Envoy logs

(1.25.0) Envoy skips deprecated log messages by default. Set `ENVOY_SKIP_DEPRECATED_LOGS=false` to enable them.
