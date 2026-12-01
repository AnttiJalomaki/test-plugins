# Plugins, Authentication, and Observability

## Decision-log fields, labels, and masking

### Mask fields inside decision-log arrays

*Source batch: `1.1.0`.*

Decision-log masking paths can address array elements by zero-based index. This policy removes the `token` field from the first element of `input.users` in the logged decision.

```rego
package system.log

mask contains "/input/users/0/token"
```

### Extra fields in decision logs

*Source batch: `1.9.0`.*

OPA 1.7.0 supports custom decision-log fields and introduces an experimental field for intermediate results. Decision logs can also carry `BatchDecisionID` to correlate decisions from the same batch.

### Rule labels in decision logs

*Source batch: `1.17.0`.*

OPA 1.17.0 puts a merged label map for each successfully evaluated rule in the top-level `rule_labels` array and deduplicates identical maps. More specific annotations win in the order `subpackages` < `package` < `document` < `rule`, and the runtime and Go SDK now process metadata annotations by default.

```rego
# METADATA
# scope: package
# labels:
#   service: authz
#   severity: info
package example

# METADATA
# labels:
#   severity: low
allow if input.role == "admin"
```

For input `{"role":"admin"}`, the log contains `"rule_labels":[{"service":"authz","severity":"low"}]`.

### Trace and request fields in decision-log policies

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 exposes `trace_id`, `span_id`, and `request_context` in the decision-log event passed to policy evaluation, where masking and dropping rules can use them.

### Decision-log policy input and masking

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 includes `metrics` and `error` in the event supplied to decision-log mask and drop policies. Masking supports array-rooted `input` and `result`, and SDK decisions apply masking to the nondeterministic built-in cache.

## Buffer and upload decision logs

### Event-based decision-log buffering

*Source batch: `1.3.0`.*

Set `decision_logs.reporting.buffer_type` to `event` to reduce lock contention under heavy load. The event-based buffer relaxes the default buffer’s memory-footprint guarantees.

```yaml
decision_logs:
  reporting:
    buffer_type: event
```

### Decision-log upload size configuration

*Source batch: `1.5.0`.*

OPA now applies bounds to the decision-log setting `upload_size_limit_bytes`.

### Adaptive decision-log upload sizing

*Source batch: `1.5.0`.*

The decision-log plugin now preserves its adaptive limit for uncompressed batches when uploading decision logs.

### Decision-log event size after compression

*Source batch: `1.6.0`.*

The decision-log plugin checks an individual event against `decision_logs.reporting.upload_size_limit_bytes` after compression. An event can fit the upload limit even if its raw JSON exceeds it.

### Dropped decision logs after uploads

*Source batch: `1.12.0`.*

OPA 1.11.1 fixes a regression introduced in 1.9.0 where the decision-log buffer limit could reset to the 32 KB default upload limit after an upload. Check `counter_decision_logs_dropped_buffer_size_limit_bytes_exceeded` for unexpected event drops.

### Decision-log size buffer after configuration changes

*Source batch: `1.12.0`.*

OPA 1.12.3 fixes a reconfiguration regression in the default `size` buffer that overwrote `decision_logs.reporting.buffer_size_limit_bytes` with `decision_logs.reporting.upload_size_limit_bytes`.

### Immediate decision-log uploads

*Source batch: `1.13.0`.*

Set `decision_logs.reporting.trigger` to `immediate` to send logs as soon as the configured upload chunk size is reached. The configured upload delay still bounds how long a partially filled chunk waits.

```yaml
decision_logs:
  reporting:
    trigger: immediate
```

## Write runtime and plugin logs

### Rotating file logs for runtime and decisions

*Source batch: `1.15.0`.*

Set `server.logger_plugin` for runtime logs and `decision_logs.plugin` for decision logs. Both can use the built-in `file_logger` for rotating JSON logs, and Go builds can register custom logger plugins based on `log/slog.Handler`.

```yaml
server:
  logger_plugin: file_logger
decision_logs:
  plugin: file_logger
plugins:
  file_logger:
    path: /var/log/opa/server.log
    max_size_mb: 100
    max_age_days: 28
    max_backups: 3
    compress: true
    level: info
```

### Plugin-originated logs

*Source batch: `1.17.0`.*

OPA 1.16.0 restores bundle download logs, Rego `print()` output, and other plugin-originated logs that could disappear in OPA 1.15.x.

## Export distributed traces

### Discovery plugin tracing

*Source batch: `1.2.0`.*

With distributed tracing enabled, the discovery plugin emits spans for discovery operations.

### OpenTelemetry resource attributes

*Source batch: `1.2.0`.*

OPA supports additional OpenTelemetry resource attributes so exported traces can carry deployment-specific metadata.

### OpenTelemetry HTTP collectors and batching

*Source batch: `1.3.0`.*

Set `distributed_tracing.type` to `http` to send traces to an HTTP collector. Distributed tracing configuration also exposes finer-grained controls for the batch span processor.

```yaml
distributed_tracing:
  type: http
```

### Exclude paths from tracing

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

Use `distributed_tracing.exclude_paths` in OPA 1.21.0 to omit selected request paths from distributed tracing.

## Export metrics

### Bundle loading histogram buckets

*Source batch: `1.0.0`.*

Set custom bucket boundaries for `bundle_loading_duration_ns` in OPA's Prometheus configuration to get finer resolution around the bundle load times you want to measure.

### Count outbound `http.send` requests

*Source batch: `1.9.0`.*

Evaluation metrics include a counter for network requests made by `http.send`, so callers can track outbound traffic separately from built-in evaluations.

### Prometheus metrics over OTLP

*Source batch: `1.17.0`.*

OPA 1.16.0 can export Prometheus metrics through OTLP.

### Custom headers for OTLP metrics

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

The OPA 1.21.0 OTLP metrics exporter supports custom request headers for collectors that require them.

### Decision-log Prometheus metrics

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 exports decision-log buffer size and upload counters through the logs plugin, and decision-log status and drop counters through the status plugin.

### Resource attributes for exported metrics

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 supports resource attributes on OTLP metrics exports.

## Authenticate outbound requests and configure TLS

### Bearer authentication on redirects

*Source batch: `1.2.0`.*

The REST bearer authentication plugin skips adding the `Authorization` header to requests made in response to redirects.

### AWS SSO credentials for REST services

*Source batch: `1.5.0`.*

OPA's REST client can use the AWS SSO credentials provider for AWS-authenticated service requests.

### Azure Key Vault signing for client assertions

*Source batch: `1.5.0`.*

OPA's REST client can sign client assertions through Azure Key Vault, so the signing key can stay in Key Vault.

### Per-request work in custom HTTP authentication plugins

*Source batch: `1.15.0`.*

OPA caches the result of `HTTPAuthPlugin.NewClient()` once per REST client instance. Move per-request authentication and side effects such as request counting to `Prepare()`.

### TLS client certificate reload interval

*Source batch: `1.15.0`.*

Use `cert_reread_interval_seconds` in the REST client certificate configuration to control how often OPA rereads the certificate and key. By default, OPA rereads them on every request.

### Server TLS policy for outbound REST connections

*Source batch: `1.15.0`.*

REST TLS configurations inherit the minimum TLS version and cipher suites configured for the OPA server.

### Web identity credentials for AWS Assume Role

*Source batch: `1.15.0`.*

The REST client's AWS signing configuration accepts service-account web identity credentials as the source credentials for Assume Role.

### Outbound User-Agent format

*Source batch: `1.18.0`.*

OPA now sends `Open-Policy-Agent/<version> (<os>, <arch>)` as its default `User-Agent` for bundles, discovery, decision logs, status, `http.send`, and AWS KMS/ECR. Update log filters and WAF rules that match the old `Open Policy Agent/` prefix.

## Configure discovery and plugin lifecycle

### Environment substitution in configuration and discovery

*Source batch: `1.9.0`.*

OPA 1.7.0 preserves unresolved environment substitutions and applies substitution to discovery configuration after policy evaluation. Starting in 1.8.0, a variable explicitly set to an empty string is treated as set.

### Discovery polling after configuration changes

*Source batch: `1.12.0`.*

OPA 1.12.3 fixes reconfiguration of `discovery.polling.min_delay_seconds` and `discovery.polling.max_delay_seconds`, which could otherwise delay discovery updates far beyond the configured interval.

### Disable a named inter-query built-in cache

*Source batch: `1.15.0`.*

OPA 1.14.0 adds a configuration option to disable a named inter-query built-in cache.

### Handle bundle trigger errors directly

*Source batch: `1.0.0`.*

Callers that manually trigger the bundle plugin can handle errors returned by its trigger method.

### Status plugin shutdown timeout

*Source batch: `1.5.0`.*

The status plugin now honors the graceful shutdown timeout when OPA shuts down.

### Plugin manager deadlock during configuration

*Source batch: `1.15.0`.*

OPA 1.14.1 and 1.15.0 fix an intermittent plugin manager deadlock during `opa.configure`.

### Plugin shutdown hang

*Source batch: `1.17.0`.*

OPA 1.16.1 fixes a plugin manager regression that could hang the service during shutdown.
