# Telemetry and Observability

## Tracing provider migrations and span configuration

### OpenCensus and Lightstep migration

The Istio 1.25 upgrade guide records the removal of OpenCensus tracing support after Envoy removed its OpenCensus tracing extension (upgrade-1.25). The 1.26 upgrade guide schedules removal of the Lightstep and OpenCensus telemetry providers (upgrade-1.26). The 1.27 upgrade guide confirms removal of both providers (upgrade-1.27). Migrate configurations using either to the OpenTelemetry provider before upgrading.

### Separate gateway tracing spans

(1.26.0) Set `PILOT_SPAWN_UPSTREAM_SPAN_FOR_GATEWAY=true` on istiod to separate tracing spans for the server and client sides of a gateway request; the setting defaults to `false` in this release.

(1.28.0) Gateway requests produce separate upstream trace spans by default. Set `PILOT_SPAWN_UPSTREAM_SPAN_FOR_GATEWAY=false` on Istiod to restore the previous behavior.

### Disable trace context propagation (1.30.0)

Set `disableContextPropagation: true` in a `Telemetry` tracing rule to stop forwarding trace context headers while continuing to report spans.

```yaml
spec:
  tracing:
  - disableContextPropagation: true
```

### OpenTelemetry service attributes (1.30.0)

Set `serviceAttributeEnrichment: OTEL_SEMANTIC_CONVENTIONS` on the `OpenTelemetryTracingProvider` in `MeshConfig` to derive `service.name` using the OpenTelemetry Kubernetes conventions. Injection also sets `service.namespace`, `service.version`, and `service.instance.id` in `OTEL_RESOURCE_ATTRIBUTES` and enables the Environment resource detector.

### Zipkin B3 and W3C propagation (1.28.0)

Set `trace_context_option: USE_B3_WITH_W3C_PROPAGATION` on the Zipkin provider in `MeshConfig.extensionProviders`. The proxy extracts B3 first, falls back to W3C `traceparent`, and injects both formats upstream.

### Zipkin export timeout and headers (1.29.0)

The Zipkin provider in `MeshConfig.extensionProviders` now accepts `timeout` for requests to the collector and `headers` for custom HTTP headers. Header values can be supplied directly or read from environment variables.

### Formatter tracing tags (1.29.0)

Tracing custom tags in the `Telemetry` API now support the `Formatter` type for deriving tag values from proxy format expressions.

### Waypoint trace workload tags (1.29.0)

Waypoint spans now include `istio.source_workload`, `istio.source_namespace`, `istio.destination_workload`, and `istio.destination_namespace`. They also expose the hop-specific tags `istio.downstream.workload`, `istio.downstream.namespace`, `istio.upstream.workload`, and `istio.upstream.namespace`.

## Workload labels and multicluster telemetry

### Workload names in telemetry (1.25.0)

Set `service.istio.io/workload-name` on a `Pod` or `WorkloadEntry` to override its reported telemetry workload name. A `WorkloadEntry` created by a `WorkloadGroup` can now fall back to the group name.

### Application metric label precedence (1.30.0)

When populating `source_app` and `destination_app`, Istio checks `app` first, then `app.kubernetes.io/name`, then `service.istio.io/canonical-name`.

### mTLS with telemetry labels disabled (1.27.0)

Setting `PILOT_ENABLE_TELEMETRY_LABEL=false` or `PILOT_ENDPOINT_TELEMETRY_LABEL=false` now preserves the configured mTLS behavior.

### Ambient cross-network telemetry (1.29.0)

Set `AMBIENT_ENABLE_BAGGAGE=true` on Istiod to enable waypoint-generated baggage for source and destination metric labels across networks. This alpha feature is off by default for waypoints, while ztunnel response baggage is on by default and controlled by `ENABLE_RESPONSE_BAGGAGE` on ztunnel.

### Baggage telemetry with TLS or PROXY (1.30.0)

Routes with TLS or PROXY traffic policies now skip baggage-based peer metadata discovery. Expect potentially incomplete peer telemetry on those routes in multicluster deployments.

### Waypoint telemetry for cross-namespace Services (2026-11-istio-release-notes)

In 1.30.8 and 1.31.4, a `Telemetry` resource in the waypoint's namespace selected by `targetRefs` or `selector` applies to Services the waypoint handles in other namespaces.

### Native Prometheus histograms (2026-11-istio-release-notes)

In 1.32.0, the pilot-agent metrics merger passes through Prometheus protobuf when the scraper requests it, preserving native histograms. `istio_agent_scrape_format_total` counts scrapes by negotiated format.

### Remote-cluster synchronization metric (1.29.0)

The Istiod gauge `istiod_remote_cluster_sync_status` reports the synchronization status of remote clusters.

## Metric timing, compression, and capacity

### Per-pod stats timing and duration values

(1.28.0) Use the pod annotations `sidecar.istio.io/statsFlushInterval` and `sidecar.istio.io/statsEvictionInterval` to control when a sidecar flushes and evicts stats.

(2026-09-istio-release-notes) In 1.30.5 and 1.31.1, the `sidecar.istio.io/statsFlushInterval` pod annotation accepts values such as `1m` and `250ms` without generating an invalid Envoy bootstrap.

### Metric expiry and eviction migration

(1.28.0) Replace metric-expiry settings with `StatsEviction` in the proxy bootstrap configuration.

(upgrade-1.28) Istio 1.28 removes the Pilot environment variables `METRIC_ROTATION_INTERVAL` and `METRIC_GRACEFUL_DELETION_INTERVAL`. Use the `sidecar.istio.io/statsEvictionInterval` pod annotation in their place.

### Envoy stats compression configuration

(1.29.0; upgrade-1.29) Istio 1.29 removes the `sidecar.istio.io/statsCompression` annotation. Move its settings to `ProxyConfig.statsCompression`, using `proxy.istio.io/config` for per-pod overrides. HTTP compression of the Envoy metrics endpoint is enabled by default and offers Brotli, gzip, and Zstandard based on the encodings the client accepts. To disable compression for one pod, set this annotation on the pod:

```yaml
metadata:
  annotations:
    proxy.istio.io/config: |
      statsCompression: false
```

### Remaining circuit-breaker capacity metrics

(1.29.0; upgrade-1.29) Tracking of remaining circuit-breaker capacity is disabled by default. Set `DISABLE_TRACK_REMAINING_CB_METRICS=false` on Istiod to keep tracking it, following the explicit upgrade instruction. Istio's compatibility version setting can also restore legacy tracking.

## Access logs, file buffering, and dashboards

### Empty values in file access logs (1.26.0)

Set `omit_empty_values` on the `EnvoyFileAccessLog` provider to omit empty values from file access logs.

### Envoy file output buffering (1.29.0)

`ProxyConfig` now supports configuring the Envoy file flush interval and buffer settings.

### Deprecated Envoy logs (1.25.0)

Envoy skips deprecated log messages by default. Set `ENVOY_SKIP_DEPRECATED_LOGS=false` to enable them.

### Grafana dashboard minimum version (upgrade-1.25)

The dashboards bundled with Istio 1.25 require Grafana 7.2 or later.

### Regenerate bundled Grafana dashboards (upgrade-1.27)

Regenerate Istio's bundled Grafana dashboards after upgrading to 1.27 to pick up the explicit dashboard UIDs that keep links between dashboards stable.
