# CLI, Cloud, and Configuration

## Selecting scenarios and execution shortcuts

### Run selected scenarios (2026-09-grafana-k6-release-notes)

Use `--scenario` with comma-separated configured names on `k6 run`, `k6 cloud run`, or `k6 archive`. Selected scenarios keep their settings and archives retain the selection. Leave load shortcuts such as `--vus` and `--duration` unset. k6 warns and skips thresholds scoped to excluded scenarios while keeping global thresholds and other filters.

```bash
k6 run --scenario homepage,contacts script.js
```

### Run one iteration per scenario (2026-09-grafana-k6-release-notes)

Use `--once` on `k6 run`, `k6 cloud run`, or `k6 archive` to run a single iteration with one VU using `shared-iterations`, preserving the scenario's function and browser settings. It accepts scripts with at most one scenario by default. Combine it with `--scenario` to run each selected scenario once.

```bash
k6 run --once --scenario homepage,contacts script.js
```

### Standalone VU override (2.1.0)

`k6 run script.js --vus 5` now overrides script-defined scenarios with a warning and runs a `shared-iterations` scenario with five VUs and five total iterations when used as a standalone execution shortcut.

### Ramping-VU startup failures (2026-09-grafana-k6-release-notes)

A failure to start a VU in a ramping-VU scenario now stops the test with an error.

## Feature flags and configuration layers

### Feature flags and native Trend histograms (2.1.0)

Enable flags on `k6 run` or `k6 cloud run` with `--features` (comma-separated or repeated), `K6_FEATURES`, or the `features` key in `config.json`. Enabled flags appear as metric tags and carry over to archives and Cloud workers.

```bash
k6 features --json
k6 run --features native-histograms script.js
```

`k6 features` lists flags and their lifecycle stages. The experimental `native-histograms` flag switches Trend metrics to native histograms.

### Experimental run-tag merging (2.2.0)

Run `k6 run --features merge-run-tags script.js` to merge run tags by key across config layers. Tags in `options.tags` survive when `--tag` or `K6_TAGS` adds other keys, and the higher-priority layer wins on conflicting keys.

### Experimental frozen environment (2.2.0)

Run `k6 run --features freeze-env script.js` to freeze `__ENV`. Attempts to modify it in strict mode throw a `TypeError`.

## Cloud stacks, projects, tests, and load zones

### Cloud stack configuration

**1.6.0:**

Select a default stack during `k6 cloud login` so Cloud runs can resolve the stack's default project when `projectID` is omitted. Override the stack for a run with `K6_CLOUD_STACK_ID` or `options.cloud.stackID`. An explicit project must belong to the selected stack, and k6 plans to require stack information for Cloud runs in v2.

```bash
k6 cloud login --token "$MY_TOKEN" --stack my-stack-slug
K6_CLOUD_STACK_ID=12345 k6 cloud run script.js
```

**2.0.0:**

All `k6 cloud` commands require a configured stack, including `k6 cloud upload`. For noninteractive `k6 cloud login`, pass `--token` and `--stack` together.

### Cloud project listing (2.0.0)

`k6 cloud project list` prints a table. Use `k6 cloud project list --format=json` for scripts that consume the project list.

### Cloud load-test listing (2.1.0)

`k6 cloud test list` selects a project from `--project-id`, then `K6_CLOUD_PROJECT_ID` (Cloud config `projectID`), then the configured stack's default project. It prints a table by default, and `--json` emits a JSON array.

```bash
k6 cloud test list --project-id 12345 --json
```

### Cloud load-zone listing (2.2.0)

`k6 cloud load-zone list` shows public and private load zones for the configured stack in a table. Use `k6 cloud load-zone list --json` to get a JSON array.

## Local execution, secrets, and Cloud run credentials

### Cloud secret defaults by release line

**2.0.0:**

With `k6 cloud run --local-execution`, `secrets.get()` can fetch Cloud-managed secrets by default. Opt out with `k6 cloud run --local-execution --no-cloud-secrets script.js`.

**1.8.1:**

The Cloud secret source defaults to off for `k6 cloud run --local-execution` in v1.8.1. Scripts can use their explicitly configured secret sources again, resolving the `no secret source with name "default" is configured` error.

### Reusing a Cloud run during local execution (2.0.0)

Set `K6_CLOUD_PUSH_REF_ID` to reuse an existing Cloud run, for example `K6_CLOUD_PUSH_REF_ID="$RUN_ID" k6 cloud run --local-execution script.js`.

### Cloud secret lookup on reused runs (2.2.0)

If Cloud secret lookup fails during a local-execution run reused via `K6_CLOUD_PUSH_REF_ID`, the error now points to `K6_CLOUD_SECRETS_TOKEN` and `K6_CLOUD_SECRETS_ENDPOINT`.

### Scoped Cloud push credentials (2.2.0)

An orchestrator that provisions a Cloud run can pass its scoped credentials to `k6 cloud run --local-execution` using `K6_CLOUD_METRICS_PUSH_URL` and `K6_CLOUD_TEST_RUN_TOKEN`.

### Cloud logs during local execution (2.2.0)

`k6 cloud run --local-execution` now streams k6 logs to the Cloud run by default and emits a `k6 dropped N log messages` warning if the Cloud log buffer overflows. Opt out with `k6 cloud run --local-execution --no-cloud-logs script.js`.

## Runtime status and exit codes

### Opt-in HTTP API server (2.0.0)

Supply an address to start the HTTP API server, for example `k6 run --address=localhost:6565 script.js`. `K6_ADDRESS=localhost:6565` also enables it.

### Read the execution result through the REST API (2026-09-grafana-k6-release-notes)

`GET /v1/status` exposes `data.attributes.execution_result`. It is `null` until the exit code is known, then contains an `exit_code` field that monitoring tools can read while the process is still alive under `--linger`.

```bash
curl -s http://localhost:6565/v1/status | jq '.data.attributes.execution_result'
```

### Cloud run abort exit codes (2.0.0)

Cloud runs aborted by the system, a limit, a script error, the user, or a timeout now exit with code `97`. Threshold aborts use `99`.

### Explicit failure execution status (1.6.0)

A run explicitly failed with `exec.test.fail()` now receives the execution status `ExecutionStatusMarkedAsFailed`.

## Installation and local configuration

### TypeScript from standard input (1.4.0)

k6 can now execute TypeScript source supplied on standard input.

### WinGet support (1.4.0)

k6 now supports Windows installation through WinGet.

### Owner-only configuration permissions (2.1.0)

k6 writes its config file with mode `0600` in a directory with mode `0700`. Existing configs get the new permissions on the next write, for example on the next `k6 cloud login`.
