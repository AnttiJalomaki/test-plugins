# Observability and Decision Logs

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## Decision-log buffering and uploads

### Event-based decision-log buffering

*Source batch: 1.3.0.*

Set `decision_logs.reporting.buffer_type` to `event` to reduce lock contention under heavy load. The event-based buffer relaxes the default buffer’s memory-footprint guarantees.

```yaml
decision_logs:
  reporting:
    buffer_type: event
```

### Decision-log upload size configuration

*Source batch: 1.5.0.*

OPA now applies bounds to the decision-log setting `upload_size_limit_bytes`.

### Adaptive decision-log upload sizing

*Source batch: 1.5.0.*

The decision-log plugin now preserves its adaptive limit for uncompressed batches when uploading decision logs.

### Decision-log event size after compression

*Source batch: 1.6.0.*

The decision-log plugin checks an individual event against `decision_logs.reporting.upload_size_limit_bytes` after compression. An event can fit the upload limit even if its raw JSON exceeds it.

### Buffer limits after uploads and configuration changes

*Source batch: 1.12.0.*

OPA 1.11.1 fixes a regression introduced in 1.9.0 where the decision-log buffer limit could reset to the 32 KB default upload limit after an upload. Check `counter_decision_logs_dropped_buffer_size_limit_bytes_exceeded` for unexpected event drops.

OPA 1.12.3 fixes a reconfiguration regression in the default `size` buffer that overwrote `decision_logs.reporting.buffer_size_limit_bytes` with `decision_logs.reporting.upload_size_limit_bytes`.

### Immediate decision-log uploads

*Source batch: 1.13.0.*

Set `decision_logs.reporting.trigger` to `immediate` to send logs as soon as the configured upload chunk size is reached. The configured upload delay still bounds how long a partially filled chunk waits.

```yaml
decision_logs:
  reporting:
    trigger: immediate
```

## Masking, labels, and event fields

### Array masking and mask/drop policy input

*Source batch: 1.1.0.*

Decision-log masking paths can address array elements by zero-based index. This policy removes the `token` field from the first element of `input.users` in the logged decision.

```rego
package system.log

mask contains "/input/users/0/token"
```

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 exposes `trace_id`, `span_id`, and `request_context` in the decision-log event passed to policy evaluation, where masking and dropping rules can use them.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 includes `metrics` and `error` in the event supplied to decision-log mask and drop policies. Masking supports array-rooted `input` and `result`, and SDK decisions apply masking to the nondeterministic built-in cache.

### Rule labels in logs and API responses

*Source batch: 1.17.0.*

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

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

In OPA 1.21.0, pass `rule_labels=true` on GET or POST requests to the Data API (`/v1/data`) or Query API (`/v1/query`) to include the evaluated rules' merged metadata labels in the top-level `rule_labels` response field.

```sh
curl -H 'Content-Type: application/json' --data '{"input":{"role":"admin"}}'   'http://localhost:8181/v1/data/example/allow?rule_labels=true'
```

### Extra fields in decision logs

*Source batch: 1.9.0.*

OPA 1.7.0 supports custom decision-log fields and introduces an experimental field for intermediate results. Decision logs can also carry `BatchDecisionID` to correlate decisions from the same batch.

## File logs and access-log levels

### Rotating file logs for runtime and decisions

*Source batch: 1.15.0.*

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

*Source batch: 1.17.0.*

OPA 1.16.0 restores bundle download logs, Rego `print()` output, and other plugin-originated logs that could disappear in OPA 1.15.x.

### HTTP access-log level

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

In OPA 1.22.0, `--log-level-request` sets the level of the HTTP server's “Received request.” and “Sent response.” entries. It defaults to `info`. Set it to `debug` to hide these entries at the general `info` level.

```sh
opa run --server --log-level=info --log-level-request=debug
```

### Diagnostic API access logs

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 logs diagnostic API access at `debug` level only.

## Distributed tracing

### Discovery plugin tracing

*Source batch: 1.2.0.*

With distributed tracing enabled, the discovery plugin emits spans for discovery operations.

### OpenTelemetry resource attributes

*Source batch: 1.2.0.*

OPA supports additional OpenTelemetry resource attributes so exported traces can carry deployment-specific metadata.

### OpenTelemetry HTTP collectors and batching

*Source batch: 1.3.0.*

Set `distributed_tracing.type` to `http` to send traces to an HTTP collector. Distributed tracing configuration also exposes finer-grained controls for the batch span processor.

```yaml
distributed_tracing:
  type: http
```

### Exclude paths from tracing

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

Use `distributed_tracing.exclude_paths` in OPA 1.21.0 to omit selected request paths from distributed tracing.

## Prometheus and OTLP metrics

### Bundle loading histogram buckets

*Source batch: 1.0.0.*

Set custom bucket boundaries for `bundle_loading_duration_ns` in OPA's Prometheus configuration to get finer resolution around the bundle load times you want to measure.

### Count outbound `http.send` requests

*Source batch: 1.9.0.*

Evaluation metrics include a counter for network requests made by `http.send`, so callers can track outbound traffic separately from built-in evaluations.

### OTLP export, collector headers, and resource attributes

*Source batch: 1.17.0.*

OPA 1.16.0 can export Prometheus metrics through OTLP.

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

The OPA 1.21.0 OTLP metrics exporter supports custom request headers for collectors that require them.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 supports resource attributes on OTLP metrics exports.

### Decision-log Prometheus metrics

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 exports decision-log buffer size and upload counters through the logs plugin, and decision-log status and drop counters through the status plugin.
