# CLI, Configuration, and Execution

## Scenario selection and load shortcuts

### Run selected scenarios

(2026-09-grafana-k6-release-notes)

Use `--scenario` with comma-separated configured names on `k6 run`, `k6 cloud run`, or `k6 archive`. Selected scenarios keep their settings and archives retain the selection. Leave load shortcuts such as `--vus` and `--duration` unset. k6 warns and skips thresholds scoped to excluded scenarios while keeping global thresholds and other filters.

```bash
k6 run --scenario homepage,contacts script.js
```

### Run one iteration per scenario

(2026-09-grafana-k6-release-notes)

Use `--once` on `k6 run`, `k6 cloud run`, or `k6 archive` to run a single iteration with one VU using `shared-iterations`, preserving the scenario's function and browser settings. It accepts scripts with at most one scenario by default. Combine it with `--scenario` to run each selected scenario once.

```bash
k6 run --once --scenario homepage,contacts script.js
```

### Standalone VU override

(2.1.0)

`k6 run script.js --vus 5` now overrides script-defined scenarios with a warning and runs a `shared-iterations` scenario with five VUs and five total iterations when used as a standalone execution shortcut.

### Ramping-VU startup failures

(2026-09-grafana-k6-release-notes)

A failure to start a VU in a ramping-VU scenario now stops the test with an error.

## Feature flags and experimental configuration behavior

### Feature flags and native Trend histograms

(2.1.0)

Enable flags on `k6 run` or `k6 cloud run` with `--features` (comma-separated or repeated), `K6_FEATURES`, or the `features` key in `config.json`. Enabled flags appear as metric tags and carry over to archives and Cloud workers.

```bash
k6 features --json
k6 run --features native-histograms script.js
```

`k6 features` lists flags and their lifecycle stages. The experimental `native-histograms` flag switches Trend metrics to native histograms.

### Experimental run-tag merging

(2.2.0)

Run `k6 run --features merge-run-tags script.js` to merge run tags by key across config layers. Tags in `options.tags` survive when `--tag` or `K6_TAGS` adds other keys, and the higher-priority layer wins on conflicting keys.

### Experimental frozen environment

(2.2.0)

Run `k6 run --features freeze-env script.js` to freeze `__ENV`. Attempts to modify it in strict mode throw a `TypeError`.

## End-of-test summaries

### End-of-test summary modes

(1.0.0)

The end-of-test summary groups metrics by scenario, group, and category. The default `compact` mode shows the essentials, and `full` shows more detail.

```bash
k6 run --summary-mode=full script.ts
```

### Group ordering in full summaries

(1.1.0)

The `full` end-of-test summary displays groups in script order and indents nested group results according to their depth.

### Disabled summary mode

(1.3.0)

Use `--summary-mode=disabled` or `K6_SUMMARY_MODE=disabled` to suppress the end-of-test summary. The `--no-summary` flag and `K6_NO_SUMMARY` environment variable are deprecated.

```bash
k6 run --summary-mode=disabled script.js
```

### Legacy summary mode deprecation

(1.3.0)

Switch `--summary-mode=legacy` configurations to `compact` or `full`. k6 plans to remove `legacy` in v2.0.

### Opt-in machine-readable summaries

(1.5.0)

Set `--new-machine-readable-summary` or `K6_NEW_MACHINE_READABLE_SUMMARY=true` to opt into the new data format for `--summary-export` and `handleSummary()`. The format is scheduled to become the default in v2.

```bash
k6 run --new-machine-readable-summary --summary-export=summary.json script.js
```

### Summary callback timeout

(2.2.0)

Set `handleSummaryTimeout` in script options or `K6_HANDLE_SUMMARY_TIMEOUT` in the environment to change the time limit for `handleSummary()`.

```javascript
export const options = { handleSummaryTimeout: '5m' };
```

## Execution status and the HTTP API

### Explicit failure execution status

(1.6.0)

A run explicitly failed with `exec.test.fail()` now receives the execution status `ExecutionStatusMarkedAsFailed`.

### Opt-in HTTP API server

(2.0.0)

Supply an address to start the HTTP API server, for example `k6 run --address=localhost:6565 script.js`. `K6_ADDRESS=localhost:6565` also enables it.

### Read the execution result through the REST API

(2026-09-grafana-k6-release-notes)

`GET /v1/status` exposes `data.attributes.execution_result`. It is `null` until the exit code is known, then contains an `exit_code` field that monitoring tools can read while the process is still alive under `--linger`.

```bash
curl -s http://localhost:6565/v1/status | jq '.data.attributes.execution_result'
```

## Local configuration and input

### TypeScript from standard input

(1.4.0)

k6 can now execute TypeScript source supplied on standard input.

### Owner-only configuration permissions

(2.1.0)

k6 writes its config file with mode `0600` in a directory with mode `0700`. Existing configs get the new permissions on the next write, for example on the next `k6 cloud login`.
