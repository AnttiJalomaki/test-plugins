# Migration and Compatibility

## Public API guarantees

### Versioning and support guarantees

(1.0.0)

k6 follows Semantic Versioning 2.0 for its supported public API, with deprecation warnings before breaking changes in major releases. Each major version receives critical fixes for at least two years.

### Stable modules

(1.0.0)

The `k6/browser`, `k6/net/grpc`, and `k6/crypto` modules are stable in v1.0.

## Removed execution controls and command forms

### Removed live execution controls

(2.0.0)

k6 removed the `externally-controlled` executor and the `k6 pause`, `k6 resume`, `k6 scale`, and `k6 status` commands. To run a script that used this executor, switch to one that matches the load profile, such as `ramping-vus` or `constant-arrival-rate`.

### Removed top-level login commands

(2.0.0)

Replace `k6 login cloud` with `k6 cloud login`. Replace `k6 login influxdb` with direct configuration of the InfluxDB output through `K6_INFLUXDB_*` environment variables.

### Explicit Cloud run and upload commands

(2.0.0)

Replace the positional `k6 cloud script.js` form with `k6 cloud run script.js`. Replace the old `--upload-only` invocation with `k6 cloud upload script.js`.

### Run flags on the Cloud parent command

(2.2.0)

Passing a run flag such as `--vus` directly to `k6 cloud` now reports `unknown flag` and exits with a nonzero status.

## Configuration migration

### Cloud configuration in scripts

(2.0.0)

Move Cloud settings from `options.ext.loadimpact` into `options.cloud`.

```javascript
export const options = { cloud: { projectID: 12345, name: 'My Test' } };
```

### Legacy configuration file path

(2.0.0)

Move `{USER_CONFIG_DIR}/loadimpact/config.json` to `{USER_CONFIG_DIR}/k6/config.json` before upgrading. k6 removed automatic migration of that file.

## Module import migration

### Removed experimental Web Crypto import

(1.1.0)

Remove imports from `k6/experimental/webcrypto` and use the global `crypto` object. The global API has been available since v0.58.0 and v1.0.0-rc1.

### Experimental Redis module deprecation

(1.5.0)

`k6/experimental/redis` is deprecated and will be removed in a future release. Migrate to the Redis extension at `k6/x/redis`.

### Stable WebSockets module

(1.6.0)

Change imports from `k6/experimental/websockets` to `k6/websockets` to use the stable module with the same API. The experimental import path is scheduled for removal.

## Metrics output migration

### OpenTelemetry output and deprecated alternatives

(2026-11-grafana-k6-release-notes; 1.4.0)

The stable OpenTelemetry output is selected with `--out opentelemetry`; `experimental-opentelemetry` still works as a deprecated alias (1.4.0).

The built-in `influxdb` and `experimental-prometheus-rw` outputs log a deprecation warning and are scheduled for removal in k6 v3. Use `--out opentelemetry` to migrate to the OpenTelemetry metrics output (2026-11-grafana-k6-release-notes).

```bash
k6 run --out opentelemetry script.js
```

### OpenTelemetry exporter protocol settings

(1.4.0; 2.0.0)

Use `K6_OTEL_EXPORTER_PROTOCOL` to select the exporter protocol; `K6_OTEL_EXPORTER_TYPE` is deprecated (1.4.0). In 2.0.0, k6 removed the OpenTelemetry `exporterType` configuration option. Use `K6_OTEL_EXPORTER_PROTOCOL=grpc` or `K6_OTEL_EXPORTER_PROTOCOL=http/protobuf` in place of `K6_OTEL_EXPORTER_TYPE`.

### Rate exports and the removed format override

(1.3.0; 2.0.0)

Exported Rate metrics use a single counter with a label that distinguishes zero from nonzero samples. Update downstream queries to select the appropriate label value (1.3.0). In 2.0.0, remove `K6_OTEL_SINGLE_COUNTER_FOR_RATE` and migrate queries that use `<metric>.occurred` or `<metric>.total`. Rate exports always use one counter with a `condition` attribute of `zero` or `nonzero`.

### Planned FID metric removal

(1.3.0)

Replace `browser_web_vital_fid` with `browser_web_vital_inp` in thresholds and downstream integrations. k6 plans to warn about FID use starting in v1.4.x and remove the metric in v2.0.

```javascript
export const options = {
  thresholds: {
    browser_web_vital_inp: ['p(95)<200'],
  },
};
```
