# Observability and Reliability

## Prometheus endpoints and queries

### Fixed Prometheus endpoint path and port

*Attribution: 1.21.*

Remove `prometheus.servicemonitor.targetPort`, `prometheus.servicemonitor.path`, and `prometheus.podmonitor.path` before upgrading because Helm rejects these keys. Update custom monitors that reference the old controller Service port `tcp-prometheus-servicemonitor` to use `http-metrics` and scrape `/metrics`. [Chart change](https://github.com/cert-manager/cert-manager/pull/8952)

### Named ports for monitoring resources

*Attribution: 1.18.*

The metrics Service and ServiceMonitor now reference ports by name. Use the Service port name when customizing a ServiceMonitor endpoint.

### Stable Prometheus metrics label

*Attribution: 1.20.*

When Helm-based Prometheus monitoring is enabled, the metrics label now has the fixed value `cert-manager`. Adjust selectors that used a namespace- or release-derived value. [Monitoring change](https://github.com/cert-manager/cert-manager/pull/8162)

### ACME request metrics use an `action` label

*Attribution: 1.19.*

`certmanager_acme_client_request_count` and `certmanager_acme_client_request_duration_seconds` replace `path` with `action`. Update dashboard and alert queries that filter or group by `path`. [Metric label change](https://github.com/cert-manager/cert-manager/pull/8109)

### Certificate validity metrics

*Attribution: 1.18.*

`certmanager_certificate_not_before_timestamp_seconds` and `certmanager_certificate_not_after_timestamp_seconds` expose the start and end of certificate validity as Unix timestamps in seconds.

### ACME challenge status metric

*Attribution: 1.19.*

Use `certmanager_certificate_challenge_status` to monitor certificate challenge status in Prometheus. [Metric addition](https://github.com/cert-manager/cert-manager/pull/7736)

### ClusterIssuer metrics in namespace-scoped deployments

*Attribution: 1.21-update-2.*

The ClusterIssuer metrics collector now respects the enabled-controller configuration and stays off in namespace-only deployments. [Collector fix](https://github.com/cert-manager/cert-manager/pull/8822)

## Logs and error diagnostics

### Structured log messages

*Attribution: 1.17.*

Some cert-manager messages changed to structured logging. Update filters and alerts that match the affected log strings literally.

### Version and commit in startup logs

*Attribution: 1.19-update-2.*

The controller, webhook, and cainjector log their version and Git commit at startup. Use these logs to identify the build running in each Pod. [Logging change](https://github.com/cert-manager/cert-manager/pull/8072)

### Secret watch events and cosmetic logs

*Attribution: 1.21-update-2.*

v1.21.1 fixes a v1.21.0 regression that dropped informer events for Secrets managed outside cert-manager and produced repeated log messages. [Secret watch fix](https://github.com/cert-manager/cert-manager/pull/9037)

*Attribution: 1.21.0.*

For Secrets without a cert-manager label, v1.21.0 can repeatedly log `OnAdd missing Object`, `OnUpdate missing ObjectOld`, or `OnDelete missing Object`. These messages are cosmetic, and the Issuer and ClusterIssuer controllers are unaffected by this issue. [Known issue](https://github.com/cert-manager/cert-manager/issues/8994)

### ACME Issuer HTTP errors

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

In v1.21.2, ACME Issuer conditions and Kubernetes Events show bounded ACME problem documents or, for other HTTP errors, just the status code. Consult the controller logs for the full error. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### Vault Issuer HTTP errors

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

In v1.21.2, a non-Vault HTTP response from `spec.vault.server` is reported by status code alone in the Issuer's Ready condition and Kubernetes Events. Vault error messages are truncated before being stored. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

### HTTP-01 self-check diagnostics

*Attribution: 2026-09-cert-manager-cert-manager-release-notes.*

In v1.21.2, look in the controller's debug logs for the fetched response body when investigating an HTTP-01 self-check failure. `Challenge.status.reason` reports the failure with the body omitted. [v1.21.2 release notes](https://github.com/cert-manager/cert-manager/releases/tag/v1.21.2)

## Webhook serving certificate recovery

### Serving certificate recovery after host resume

*Attribution: 1.21.*

The webhook recovers missed serving certificate renewals within one minute of resuming after system suspend or VM live migration. [Webhook fix](https://github.com/cert-manager/cert-manager/pull/8464)
