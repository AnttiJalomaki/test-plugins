# Outputs and Observability

## End-of-test summaries

### Summary modes and group ordering

**1.0.0:**

The end-of-test summary groups metrics by scenario, group, and category. The default `compact` mode shows the essentials, and `full` shows more detail.

```bash
k6 run --summary-mode=full script.ts
```

**1.1.0:**

The `full` end-of-test summary displays groups in script order and indents nested group results according to their depth.

### Disabled summary mode (1.3.0)

Use `--summary-mode=disabled` or `K6_SUMMARY_MODE=disabled` to suppress the end-of-test summary. The `--no-summary` flag and `K6_NO_SUMMARY` environment variable are deprecated.

```bash
k6 run --summary-mode=disabled script.js
```

### Legacy summary mode deprecation (1.3.0)

Switch `--summary-mode=legacy` configurations to `compact` or `full`. k6 plans to remove `legacy` in v2.0.

### Opt-in machine-readable summaries (1.5.0)

Set `--new-machine-readable-summary` or `K6_NEW_MACHINE_READABLE_SUMMARY=true` to opt into the new data format for `--summary-export` and `handleSummary()`. The format is scheduled to become the default in v2.

```bash
k6 run --new-machine-readable-summary --summary-export=summary.json script.js
```

### Summary callback timeout (2.2.0)

Set `handleSummaryTimeout` in script options or `K6_HANDLE_SUMMARY_TIMEOUT` in the environment to change the time limit for `handleSummary()`.

```javascript
export const options = { handleSummaryTimeout: '5m' };
```

## OpenTelemetry output and transport

### Stable OpenTelemetry output (1.4.0)

Use `--out opentelemetry` to select the stable OpenTelemetry output. `experimental-opentelemetry` still works as a deprecated alias.

```bash
k6 run --out opentelemetry script.js
```

### Exporter protocol configuration

**1.4.0:**

Use `K6_OTEL_EXPORTER_PROTOCOL` to select the exporter protocol. `K6_OTEL_EXPORTER_TYPE` is deprecated.

**2.0.0:**

k6 removed the OpenTelemetry `exporterType` configuration option. Use `K6_OTEL_EXPORTER_PROTOCOL=grpc` or `K6_OTEL_EXPORTER_PROTOCOL=http/protobuf` in place of `K6_OTEL_EXPORTER_TYPE`.

### TLS default for experimental metric outputs (1.2.0)

The experimental OpenTelemetry and Prometheus outputs now default to TLS 1.3. The receiving endpoint must support TLS 1.3 when using this default.

### OpenTelemetry HTTP Basic Auth (2.1.0)

For the OpenTelemetry HTTP exporter, set `K6_OTEL_HTTP_EXPORTER_USERNAME` and `K6_OTEL_HTTP_EXPORTER_PASSWORD`, or set `username` and `password` in the output config.

```bash
K6_OTEL_EXPORTER_PROTOCOL=http/protobuf K6_OTEL_HTTP_EXPORTER_USERNAME=user K6_OTEL_HTTP_EXPORTER_PASSWORD="$OTEL_PASSWORD" k6 run --out opentelemetry script.js
```

### OTLP/HTTP response size limit (1.8.0)

The OTLP/HTTP exporters cap response bodies from receiving endpoints at 4 MiB.

## Prometheus remote-write configuration

### Prometheus remote-write TLS floor (1.6.0)

Set `K6_PROMETHEUS_RW_TLS_MIN_VERSION` to control the minimum TLS version for the experimental Prometheus remote-write output.

```bash
K6_PROMETHEUS_RW_TLS_MIN_VERSION=1.3 k6 run script.js -o experimental-prometheus-rw
```

### Static Prometheus remote-write labels (2026-09-grafana-k6-release-notes)

Set `K6_PROMETHEUS_RW_LABELS` to comma-separated `key=value` pairs to attach static labels to every time series sent by the Prometheus remote-write output.

```bash
K6_PROMETHEUS_RW_LABELS='environment=production,server=srv1' k6 run --out experimental-prometheus-rw script.js
```

### Prometheus remote-write session credentials (2026-11-grafana-k6-release-notes)

Set `K6_PROMETHEUS_RW_SIGV4_TOKEN` alongside the SigV4 region, access key, and secret key to sign remote-write requests with temporary session credentials.

### Prometheus remote-write proxy (2026-11-grafana-k6-release-notes)

The Prometheus remote-write output now supports sending requests through a configured proxy.

## InfluxDB proxy paths

### InfluxDB output behind a reverse proxy (2026-09-grafana-k6-release-notes)

The InfluxDB output now supports URL path prefixes. For example, use `k6 run --out influxdb=https://host/influxdb/database script.js` to send metrics through the `/influxdb` proxy path.

## Metric export shapes and threshold behavior

### Rate export format and query migration

**1.3.0:**

Exported Rate metrics now use a single counter with a label that distinguishes zero from nonzero samples. Update downstream queries to select the appropriate label value.

**2.0.0:**

Remove `K6_OTEL_SINGLE_COUNTER_FOR_RATE` and migrate queries that use `<metric>.occurred` or `<metric>.total`. Rate exports always use one counter with a `condition` attribute of `zero` or `nonzero`.

### Gauge extrema in Cloud output v2 (1.8.0)

Cloud output v2 corrects swapped Gauge minimum and maximum values, so peak and floor queries return the corresponding extrema.

### Counter rate over zero duration (2.2.0)

A Counter's `rate` stays unset when the observed duration is zero, preventing spurious `rate` threshold failures caused by an infinite value.

### Threshold percentile validation (2.1.0)

Percentile aggregations such as `p(95)` require a value from `0` through `100`. A value outside that range or `NaN` now fails threshold parsing.

### HTTPS proxy request timings (2026-09-grafana-k6-release-notes)

For HTTPS requests through an HTTPS proxy, k6 now reports corrected `http_req_sending` and `http_req_duration` values. Thresholds on these metrics can see lower values after upgrading.

## Logging, dashboards, and tracing

### Deep object logging (1.5.0)

`console.log()` traverses nested objects and arrays. It displays functions and classes as `[object Function]` and circular references as `[Circular]`.

### Binary values in console logs (1.6.0)

`console.log()` displays `ArrayBuffer` contents as hexadecimal bytes and typed arrays with their type, length, and element values, including when nested in objects.

### Nanosecond log timestamps (2026-09-grafana-k6-release-notes)

Use `--log-ns-timestamps` with JSON logs or with plain-text logs when `--no-color` is set.

```bash
k6 --log-ns-timestamps --log-format=json run script.js
```

### Browser error filtering in Cloud logs (2.1.0)

Filter Cloud logs by `module=browser` to find browser API failures.

### Built-in web dashboard (2.0.0)

The web dashboard ships in the core binary. Enable it with `k6 run --out=web-dashboard script.js`.

### Experimental execution tracing (2026-11-grafana-k6-release-notes)

Enable `native-tracing` with a traces output to emit `k6.run` → `scenario` → `vu` → `iteration` spans, with browser spans nested under the iteration. Failed iterations record errors, and iterations cut short at scenario end are marked interrupted.

```bash
k6 run --features=native-tracing --traces-output=otel=http://localhost:4318 script.js
```
