# Cloud and Secrets

## Stack and project selection

### Required Cloud stack

(2.0.0)

All `k6 cloud` commands require a configured stack, including `k6 cloud upload`. For noninteractive `k6 cloud login`, pass `--token` and `--stack` together.

### Default Cloud stack

(1.6.0)

Select a default stack during `k6 cloud login` so Cloud runs can resolve the stack's default project when `projectID` is omitted. Override the stack for a run with `K6_CLOUD_STACK_ID` or `options.cloud.stackID`. An explicit project must belong to the selected stack, and k6 plans to require stack information for Cloud runs in v2.

```bash
k6 cloud login --token "$MY_TOKEN" --stack my-stack-slug
K6_CLOUD_STACK_ID=12345 k6 cloud run script.js
```

## Listing Cloud resources

### Cloud project listing

(2.0.0)

`k6 cloud project list` prints a table. Use `k6 cloud project list --format=json` for scripts that consume the project list.

### Cloud load-test listing

(2.1.0)

`k6 cloud test list` selects a project from `--project-id`, then `K6_CLOUD_PROJECT_ID` (Cloud config `projectID`), then the configured stack's default project. It prints a table by default, and `--json` emits a JSON array.

```bash
k6 cloud test list --project-id 12345 --json
```

### Cloud load-zone listing

(2.2.0)

`k6 cloud load-zone list` shows public and private load zones for the configured stack in a table. Use `k6 cloud load-zone list --json` to get a JSON array.

## Local execution and reused runs

### Reusing a Cloud run during local execution

(2.0.0)

Set `K6_CLOUD_PUSH_REF_ID` to reuse an existing Cloud run, for example `K6_CLOUD_PUSH_REF_ID="$RUN_ID" k6 cloud run --local-execution script.js`.

### Scoped Cloud push credentials

(2.2.0)

An orchestrator that provisions a Cloud run can pass its scoped credentials to `k6 cloud run --local-execution` using `K6_CLOUD_METRICS_PUSH_URL` and `K6_CLOUD_TEST_RUN_TOKEN`.

### Cloud logs during local execution

(2.2.0)

`k6 cloud run --local-execution` now streams k6 logs to the Cloud run by default and emits a `k6 dropped N log messages` warning if the Cloud log buffer overflows. Opt out with `k6 cloud run --local-execution --no-cloud-logs script.js`.

### Browser error filtering in Cloud logs

(2.1.0)

Filter Cloud logs by `module=browser` to find browser API failures.

### Cloud run abort exit codes

(2.0.0)

Cloud runs aborted by the system, a limit, a script error, the user, or a timeout now exit with code `97`. Threshold aborts use `99`.

## Secret sources and branch-specific defaults

### Cloud secrets during local execution

(2.0.0)

With `k6 cloud run --local-execution`, `secrets.get()` can fetch Cloud-managed secrets by default. Opt out with `k6 cloud run --local-execution --no-cloud-secrets script.js`.

### Cloud secret source default for local execution

(1.8.1)

The Cloud secret source defaults to off for `k6 cloud run --local-execution` in v1.8.1. Scripts can use their explicitly configured secret sources again, resolving the `no secret source with name "default" is configured` error.

### Cloud secret lookup on reused runs

(2.2.0)

If Cloud secret lookup fails during a local-execution run reused via `K6_CLOUD_PUSH_REF_ID`, the error now points to `K6_CLOUD_SECRETS_TOKEN` and `K6_CLOUD_SECRETS_ENDPOINT`.

### URL-based secret sources

(1.5.0)

k6 can fetch secrets from an HTTP endpoint configured as a URL-based secret source. A mock implementation is available for testing.

### Secret source environment variable

(1.7.0)

Set `K6_SECRET_SOURCE` to the same value you would pass to `--secret-source`.

```bash
K6_SECRET_SOURCE="$SECRET_SOURCE_SPEC" k6 run script.js
```
