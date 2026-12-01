# Operator, Integrations, and Observability

## LokiStack identity and object storage

### Managed GCP Workload Identity (3.4.0)

The Loki Operator supports managed GCP Workload Identity for authenticating workloads to GCP.

### Swift TLS CA in the Operator (3.5.0)

Operator-managed Loki stacks can specify a CA for verifying the Swift object store's TLS certificate. [Swift CA configuration](https://github.com/grafana/loki/issues/15260)

### Operator S3 endpoint configuration (3.6.0)

LokiStack S3 secrets support virtual-host-style requests. Use an endpoint URL without a path because the Operator rejects endpoints that contain one. [S3 addressing](https://github.com/grafana/loki/issues/17363) · [Endpoint validation](https://github.com/grafana/loki/issues/19356)

## LokiStack ingestion, resources, and deletion

### OTLP attribute dropping in LokiStack (3.5.0)

The Operator supports configuring which OTLP attributes to drop. The release flags this as a breaking change, so review existing LokiStack OTLP configuration before upgrading. [OTLP configuration change](https://github.com/grafana/loki/issues/15857)

### Log level in Operator-managed deployments (3.4.0-update-2)

The Operator includes the log-level attribute in structured metadata so it can be used in query filters.

### Time sharding in Operator-managed deployments (3.5.0)

The Operator enables time-based stream sharding in the Loki configuration it generates.

### Delete workers in Operator size presets (3.5.0)

Every Operator size preset now sets a nonzero worker count for processing log deletions.

### Operator resource limits (3.6.0)

The Operator can use resource request values as container limits for LokiStack workloads. [Resource limits](https://github.com/grafana/loki/issues/17484)

## Operator networking, policies, and images

### Operator NetworkPolicies and OpenShift exception

(3.6.0) The Operator can deploy NetworkPolicies with a LokiStack. [LokiStack network policies](https://github.com/grafana/loki/issues/19099)

(3.7.0) On OpenShift 4.20, supply any NetworkPolicies your LokiStack needs. The Operator skips automatic NetworkPolicy deployment on that version. [OpenShift NetworkPolicy handling](https://github.com/grafana/loki/issues/19680)

### Optional Operator ingress (3.7.0)

Disable Operator-managed ingress when another component supplies ingress for the stack. [Ingress option](https://github.com/grafana/loki/issues/19382)

### Operator policies for OPA v1 (3.6.0-update-2)

The Operator’s OPA policies use v1-compatible syntax. [OPA policy update](https://github.com/grafana/loki/issues/18795)

### Operator image sources (3.4.0-update-2)

Operator release images are published to Docker Hub. The Operator uses the upstream registry for its `kube-rbac-proxy` image.

## Log collection integrations

### Lambda-promtail deprecation scope (3.5.0)

Lambda-promtail is outside the scope of the Promtail deprecation.

### Lambda-promtail relabeling (3.4.0)

Use Prometheus-style relabeling rules in lambda-promtail to rewrite labels or drop entries before forwarding them to Loki.

### Lambda-promtail S3 notifications and ownership checks

(3.4.0) The lambda-promtail Terraform module accepts an S3 key prefix filter for bucket notifications. Set it to invoke the Lambda only for objects under the chosen prefix.

(3.4.0) Lambda-promtail no longer verifies S3 bucket ownership when fetching logs.

### Promtail Kubernetes discovery (3.4.0-update-2)

With API-level node filtering enabled, Promtail fetches pod metadata only for pods running on the current node.

### Fluentd compression and Fluent Bit metadata

(3.6.0) Set this directive in the Fluentd Loki output to compress push bodies. [Fluentd output change](https://github.com/grafana/loki/issues/18995)

```text
compress gzip
```

(3.6.0) The Fluent Bit v4 `out_loki` output plugin supports sending structured metadata with log entries. [Fluent Bit output change](https://github.com/grafana/loki/issues/17200)

### Docker logging driver architecture and publication

(3.4.0) The Loki Docker logging driver is available for ARM64 hosts.

(3.7.4) Loki resumed publishing its Docker logging plugin with this release. [Plugin publishing](https://github.com/grafana/loki/issues/22818)

## Tracing, metrics, and ruler diagnostics

### OpenTelemetry tracing (3.6.0)

Loki uses OpenTelemetry for tracing and accepts `JAEGER_*` environment variables for exporting traces in Jaeger format. [Tracing change](https://github.com/grafana/loki/pull/17859)

### Analytics client TLS (3.4.0)

The analytics client accepts TLS configuration for its outgoing connections.

### Overrides exporter in Helm (3.4.0)

The Helm chart can deploy the overrides exporter to expose tenant limits as metrics.

### Optional Thanos dashboard (3.6.0-update-2)

The Loki mixin lets deployments omit the Thanos dashboard when generating dashboards. [Dashboard option](https://github.com/grafana/loki/issues/18749)

### Ruler query tags (3.4.0)

Queries made by the ruler carry the rule name and rule type as query tags, so operators can attribute query activity to individual rules.

### Ruler remote-write validation (3.7.0)

The ruler validates its remote-write configuration. Check these settings if the ruler rejects the configuration after upgrade. [Remote-write validation](https://github.com/grafana/loki/issues/19920)

## Operational UI

### Operational UI deployment, plugin, and routing

(3.5.0-update-2) The Loki Helm chart can optionally deploy the distributed operational UI for cluster administration. The UI can be served behind a reverse proxy. [Distributed UI](https://github.com/grafana/loki/issues/16097) · [Helm deployment](https://github.com/grafana/loki/issues/16317) · [Reverse proxy support](https://github.com/grafana/loki/issues/16364)

(3.6.0) Install the Loki Operational app plugin for the browser UI. The chart's UI switch enables the supporting APIs on the queriers, and the gateway routes UI requests to those queriers. [Operational UI plugin](https://grafana.com/grafana/plugins/grafana-lokioperational-app/) · [Routing change](https://github.com/grafana/loki/issues/19390)

(3.6.0-update-2) The Helm chart’s native Kubernetes ingress can expose the operational UI endpoints for deployments without an NGINX gateway. [Native ingress routing](https://github.com/grafana/loki/issues/18400)

### Tenant-aware label analysis (3.7.0-update-2)

The UI forwards the organization ID to the series endpoint when analyzing labels, so the analysis can use the requested tenant's series. [Label analysis routing](https://github.com/grafana/loki/issues/19862)
