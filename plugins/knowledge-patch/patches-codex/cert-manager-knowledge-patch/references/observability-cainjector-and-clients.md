# Observability, cainjector, and Clients

## Monitoring queries and endpoints

### ACME request metrics use an `action` label

*Source batches: `1.19`.*

`certmanager_acme_client_request_count` and `certmanager_acme_client_request_duration_seconds` replace `path` with `action`. Update dashboard and alert queries that filter or group by `path`. [Metric label change](https://github.com/cert-manager/cert-manager/pull/8109)

### Monitoring port names and fixed endpoints

*Source batches: `1.18`; `1.21`.*

In v1.18, the metrics Service and ServiceMonitor now reference ports by name. Use the Service port name when customizing a ServiceMonitor endpoint.

Remove `prometheus.servicemonitor.targetPort`, `prometheus.servicemonitor.path`, and `prometheus.podmonitor.path` before upgrading because Helm rejects these keys. Update custom monitors that reference the old controller Service port `tcp-prometheus-servicemonitor` to use `http-metrics` and scrape `/metrics`. [Chart change](https://github.com/cert-manager/cert-manager/pull/8952)

### Stable Prometheus metrics label

*Source batches: `1.20`.*

When Helm-based Prometheus monitoring is enabled, the metrics label now has the fixed value `cert-manager`. Adjust selectors that used a namespace- or release-derived value. [Monitoring change](https://github.com/cert-manager/cert-manager/pull/8162)

### Certificate validity metrics

*Source batches: `1.18`.*

`certmanager_certificate_not_before_timestamp_seconds` and `certmanager_certificate_not_after_timestamp_seconds` expose the start and end of certificate validity as Unix timestamps in seconds.

### ACME challenge status metric

*Source batches: `1.19`.*

Use `certmanager_certificate_challenge_status` to monitor certificate challenge status in Prometheus. [Metric addition](https://github.com/cert-manager/cert-manager/pull/7736)

### ClusterIssuer metrics in namespace-scoped deployments

*Source batches: `1.21-update-2`.*

The ClusterIssuer metrics collector now respects the enabled-controller configuration and stays off in namespace-only deployments. [Collector fix](https://github.com/cert-manager/cert-manager/pull/8822)

## Logs and Secret events

### Structured log messages

*Source batches: `1.17`.*

Some cert-manager messages changed to structured logging. Update filters and alerts that match the affected log strings literally.

### Version and commit in startup logs

*Source batches: `1.19-update-2`.*

The controller, webhook, and cainjector log their version and Git commit at startup. Use these logs to identify the build running in each Pod. [Logging change](https://github.com/cert-manager/cert-manager/pull/8072)

### Secret informer events and cosmetic logs

*Source batches: `1.21-update-2`; `1.21.0`.*

v1.21.1 fixes a v1.21.0 regression that dropped informer events for Secrets managed outside cert-manager and produced repeated log messages. [Secret watch fix](https://github.com/cert-manager/cert-manager/pull/9037)

For Secrets without a cert-manager label, v1.21.0 can repeatedly log `OnAdd missing Object`, `OnUpdate missing ObjectOld`, or `OnDelete missing Object`. These messages are cosmetic, and the Issuer and ClusterIssuer controllers are unaffected by this issue. [Known issue](https://github.com/cert-manager/cert-manager/issues/8994)

## CA injection

### CA bundle merging lifecycle

*Source batches: `1.17`; `1.19`; `1.21`.*

In v1.17, set `CAInjectorMerging=true` on cainjector to merge new CA certificates into the existing injected bundle. This lets both CAs remain trusted during issuer rotation.

In v1.19, `CAInjectorMerging` graduates to beta, so cainjector merges new CA certificates into the existing injected bundle by default. To restore replacement behavior, pass `--feature-gates=CAInjectorMerging=false` to cainjector. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8017)

In v1.21, `CAInjectorMerging` graduates to GA and CA bundle merging is always enabled. Remove `CAInjectorMerging=false` from cainjector’s feature-gate settings. [Feature gate change](https://github.com/cert-manager/cert-manager/pull/8583)

### Cainjector always uses server-side apply

*Source batches: `1.21`.*

Cainjector uses server-side apply unconditionally and deprecates the `ServerSideApply` feature gate. [Cainjector change](https://github.com/cert-manager/cert-manager/pull/8692)

### Namespaces excluded from cainjector’s Secret watch

*Source batches: `1.21`.*

Pass `--ignore-namespaces=example` to cainjector to exclude a namespace when it watches Secrets used as injection sources. [Cainjector flag](https://github.com/cert-manager/cert-manager/pull/8614)

## Go clients

### Deprecated ObjectReference removed

*Source batches: `1.21`.*

Go clients using the deprecated `ObjectReference` declaration must update those references when adopting the v1.21 API. [API removal](https://github.com/cert-manager/cert-manager/pull/8625)

### Typed server-side apply

*Source batches: `1.19`.*

Go clients can use the generated `applyconfigurations` to build type-safe server-side apply requests for cert-manager resources. [Client API change](https://github.com/cert-manager/cert-manager/pull/7866)
