# Execution and Operations

## Run admission, pools, and tags

### Queued runs and pool admission

*Attribution: 1.10.0.*

The queued run coordinator is the default and needs a running Dagster daemon to launch runs. Pool-aware run blocking is enabled by default: op granularity admits a run when at least one op can start, and run granularity requires available slots in every pool the run uses.

Set this in `dagster.yaml` to launch runs synchronously through the previous coordinator:

```yaml
run_coordinator:
  module: dagster.core.run_coordinator.sync_in_memory_run_coordinator
  class: SyncInMemoryRunCoordinator
```

### Pool names and supported definitions

*Attribution: 1.10.0.*

Pool names can contain letters, digits, dashes, and underscores. The dbt, dlt, and Sling integrations support pools, and from 1.10.20 a multi-asset check can assign one with `@multi_asset_check(pool="warehouse")`.

### Concurrency pool names

*Attribution: 1.12.0.*

From 1.12.4, pool names can include `/`. From 1.12.15, they can use any non-whitespace characters.

### Editing concurrency limits

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.30, users with the Dagster+ **Edit concurrency limits** permission can change limits on the Concurrency settings page.

### Run tag key requirements

*Attribution: 1.10.0-guide.*

From 1.7, use letters, digits, dashes, underscores, and periods in run tag keys. A key may have a slash-separated prefix, with a limit of 63 characters each for the prefix and main key.

### Code-location run tags

*Attribution: 1.12.0.*

From 1.12.9, runs created with a `remote_job_origin` automatically get the `dagster/code_location` tag, which can be used for filtering and concurrency limits.

### Custom run IDs must be UUIDs

*Attribution: upgrade-guide.*

From 1.7, run creation rejects a custom `run_id` that is not a UUID. Update tests and tooling that supply literal IDs.

### Request headers in custom run coordinators

*Attribution: 1.10.0-guide.*

From the 0.14 switch to Starlette, read request headers on the submission context with `context.get_request_header("X-Amzn-Oidc-Data")` inside `submit_run`.

## Run configuration, resources, and executors

### Job defaults with partial run config

*Attribution: 1.13.0.*

Dagster applies job-level config defaults when a run supplies only part of its config. Supply the values that the run needs to override and let omitted values come from the job defaults.

### Starting steps when upstream outputs are ready

*Attribution: 1.11.0.*

From 1.11.10, set the following executor config to start a downstream step as soon as all its required upstream outputs are ready, even while the upstream step is still running.

```yaml
step_dependency_config:
  require_upstream_step_success: false
```

### Resource initialization failures in custom executors

*Attribution: 1.12-upgrade.*

Executors that run steps in dedicated processes can now retry resource initialization failures. In `Executor.execute`, emit and handle the step failure or retry event after handling the original event so the run can retry or fail instead of staying in `started`.

```python
if event.is_resource_init_failure:
    failure_or_retry_event = self.get_failure_or_retry_event_after_error(
        step_context,
        event.engine_event_data.error,
        active_execution.get_known_state(),
    )
    yield failure_or_retry_event
    active_execution.handle_event(failure_or_retry_event)
```

### Async resource lifecycles

*Attribution: 1.10.0.*

From 1.10.5, `ConfigurableResource` accepts an async generator for `yield_for_execution`. For direct invocation of code that uses such a resource, pass an `event_loop` to the context builder.

```python
from dagster import ConfigurableResource

class AsyncResource(ConfigurableResource):
    async def yield_for_execution(self, context):
        yield self
```

### Resource run property

*Attribution: 1.10.0.*

From 1.10.14, read `context.run` on `InitResourceContext`. The former `context.dagster_run` property is deprecated.

### Configurable resource unions

*Attribution: 1.11.0.*

From 1.11.14, `ConfigurableResource` fields accept union annotations such as `Foo | Bar`.

### Secret resource fields

*Attribution: 1.12.0.*

From 1.12.7, mark a resource field with `dagster__is_secret` to hide its value in the UI.

```python
from dagster import ConfigurableResource
from pydantic import Field

class ApiResource(ConfigurableResource):
    api_token: str = Field(json_schema_extra={"dagster__is_secret": True})
```

### Resource defaults in Launchpad

*Attribution: 1.12.0.*

From 1.12.18, select **Scaffold all default config** in Launchpad to view and edit optional resource defaults, which are now omitted from the initial editor contents.

### Custom signatures on callable objects

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.24, when a callable object provides `__signature__`, Dagster uses it to interpret annotated resource parameters for assets and sensors.

### Shell helper environment

*Attribution: 1.11.0-guide.*

From 1.2, `dagster-shell` functions `execute` and `execute_shell_command` inherit the calling op’s environment by default. Pass `env={}` to either function to run with an empty environment.

### Celery worker application modules

*Attribution: 1.12.0-guide.*

From 0.8.6, pass `-A` when starting a worker with `dagster-celery` or `celery`. Use `dagster_celery_k8s.app` for `celery_k8s_job_executor` or `dagster_celery_docker.app` for `celery_docker_executor`.

```bash
dagster-celery worker start -A dagster_celery_k8s.app
```

### Legacy Dask executor local configuration

*Attribution: upgrade-guide.*

In 0.8, move the previous `dagster_dask.dask_executor` configuration under its `local` key.

## Backfills and run recovery

### Backfill submission defaults

*Attribution: 1.10.0.*

The backfill daemon accepts thread-pool settings in `dagster.yaml` from 1.10.15. From 1.10.19 it defaults to `use_threads=True` and `num_workers=4`, and the Helm chart supports configuring the pool.

### Backfill re-execution

*Attribution: 1.10.0.*

Use Runs > Backfills to re-execute a backfill for the original partitions or use **Re-execute from failure** to target failed partitions in a new backfill. From 1.10.15, turn on **Enable retries from asset failure** in user settings to retry only failed or skipped assets when re-executing a run that targeted a multi-asset.

### Asset backfill run configuration

*Attribution: 1.11.0.*

From 1.11.7, supply run config when launching an asset backfill. From 1.11.8, the config only needs to cover the selected assets.

### Asset backfill validation and cleanup

*Attribution: 1.11.0.*

From 1.11.9, submitting a backfill for a non-subsettable multi-asset requires selecting all of its assets. From 1.11.11, a failing backfill cancels its in-progress runs before terminating.

### Asset backfill failure status

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.21, an asset backfill finishes as failed if all its runs have ended and any targeted partitions still lack a materialization status. When a run materializes some partitions and fails on others, the failed partitions also leave the in-progress state.

### Job backfill retries

*Attribution: 1.13.0.*

From 1.13.5, job backfills retry transient daemon errors, including an unreachable code server. Use `DAGSTER_MAX_BACKFILL_RETRIES` to configure the retry limit for job and asset backfills. Dagster falls back to `DAGSTER_MAX_ASSET_BACKFILL_RETRIES` if the new variable is unset.

### Transient ECS capacity failures

*Attribution: 1.13.0.*

From 1.13.4, ECS stop reasons `InsufficientFreeAddressesInSubnet` and `Task provisioning failed` are treated as transient and retried.

### ECS run worker resumption

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-aws` 0.29.25, the ECS run launcher can resume run workers. Enable run monitoring and set a positive `max_resume_run_attempts` in `dagster.yaml`.

```yaml
run_monitoring:
  enabled: true
  max_resume_run_attempts: 2
```

### Run worker failure diagnostics

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, when run monitoring fails a started run because its worker failed, it includes the worker's debug information, such as a Kubernetes `OOMKilled` termination reason.

## Schedules and sensors

### Moving off legacy cron schedulers

*Attribution: 1.13.0-guide.*

For the 0.10 migration from `SystemCronScheduler` or `K8sScheduler`, stop each running schedule before switching to avoid leaving behind cron jobs. Remove the `scheduler` entry from `dagster.yaml` and start the `dagster-daemon` service to use `DagsterDaemonScheduler`.

```bash
dagster schedule stop --location my_code_location nightly_job
```

### Default schedule timezone

*Attribution: upgrade-guide.*

From 0.11, schedules with no explicit timezone run in UTC. Set `execution_timezone` to the intended timezone for schedules that previously followed the system timezone.

### Partition backfill settings removed

*Attribution: upgrade-guide.*

From 0.11, submitting a partition backfill in the UI requires `dagster-daemon`. Remove `backfill.daemon_enabled` from `dagster.yaml` and `dagsterDaemon.backfill.enabled` from Helm values.

### Step errors in run failure sensors

*Attribution: 1.13.0.*

From 1.13.9, a run failure sensor's context exposes the originating step error when a step failure caused the run to fail.

### Oversized sensor run requests

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, a sensor tick fails if it requests a run larger than the instance's run size limit. The error names the offending run requests, which are omitted from tick history.

## Kubernetes execution

### Kubernetes step-job ownership

*Attribution: 1.11.0.*

From 1.11.3, set `enable_owner_references: true` in the Kubernetes executor config to have Kubernetes garbage-collect step jobs and pods when the run pod is deleted.

### Kubernetes job helper configuration

*Attribution: 1.10.0-guide.*

From 1.2, `k8s_job_op` and `execute_k8s_job` no longer inherit the enclosing Dagster job’s `dagster-k8s/config` tag. Specify Kubernetes settings directly through `container_config`, `pod_template_spec_metadata`, `pod_spec_config`, or `job_metadata` in op config or function arguments.

## gRPC and event diagnostics

### gRPC message size

*Attribution: 1.10.0.*

From 1.10.10, the default limit for requests and responses is 100 MB. Set `DAGSTER_GRPC_MAX_RX_BYTES` and `DAGSTER_GRPC_MAX_SEND_BYTES` on the gRPC client and server processes to adjust the receive and send limits.

### gRPC timeouts

*Attribution: 1.11.0.*

The `dagster code-server start` entrypoint now honors `DAGSTER_GRPC_SENSOR_TIMEOUT_SECONDS`. From 1.11.16, set `DAGSTER_GRPC_PROXY_HEARTBEAT_TTL_SECONDS` to override the proxy heartbeat TTL of 30 seconds.

### TLS for CLI gRPC targets

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.24, the CLI honors `--use-ssl` when connecting to a gRPC code server selected with `--grpc-port` or `--grpc-socket`.

### Event error size limit

*Attribution: 1.11.0.*

From 1.11.3, event error messages and stack traces are truncated at 500 KB by default. Set `DAGSTER_EVENT_ERROR_FIELD_SIZE_LIMIT` to change the limit.

### Code server metric replica identity

*Attribution: 1.13.0.*

From 1.13.8, the `server_instance_id` tag on `code_server.*` metrics identifies the serving gRPC process. For a replicated code location it identifies the replica that answered the most recent metrics ping.

## GraphQL clients and pagination

### GraphQL client authentication

*Attribution: 1.10.0.*

From 1.10.6, `DagsterGraphQLClient(auth=...)` forwards the authentication argument to its `RequestsHTTPTransport`.

### GraphQL behind a path prefix

*Attribution: 1.13.0.*

From 1.13.4, set `DagsterGraphQLClient`'s `path_prefix` to the mount path when the webserver is served through a reverse proxy under a subpath.

### GraphQL asset selection

*Attribution: 1.11.0.*

From 1.11.3, pass `asset_selection` to `DagsterGraphQLClient.submit_job_execution`. From 1.11.9, querying `assetsOrError` with `assetKeys: []` returns an empty result.

### GraphQL run log pagination

*Attribution: 1.11.0.*

From 1.11.10, `logsForRun` and `eventConnection` return up to 1,000 log entries per query by default. Use the response `cursor` to request the next page.

### Bounded GraphQL run selections

*Attribution: 1.13.0.*

From 1.13.11, use `limit` on the GraphQL `Run.assetSelection` and `Run.assetCheckSelection` fields to fetch previews. Read `assetSelectionCount` and `assetCheckSelectionCount` for the full selection sizes.

### GraphQL query limits

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, GraphQL event-log, tick, and run-record queries clamp oversized `limit` values to the server-side default. Paginate to retrieve the remaining rows.

## Dagster+ alerts and usage

### YAML-managed alert policies

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.21, edit, disable, or delete YAML-managed Dagster+ alert policies in the file and sync the changes. You can still mute them in the UI, and the in-app YAML editor shows only UI-managed policies. Sync preserves policies created in the UI, and policies that predate 1.13.21 require manual deletion in the UI.

### Deployment capacity alerts

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.23, Dagster+ alert policies can evaluate queued or in-progress run counts over a rolling window. Use an aggregation such as max to alert on the peak count in the window.

### Dagster+ run count metrics

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.28, `Runs in progress` and `Runs queued` capture short bursts that can now trigger alerts, and requests without an aggregation use Max. Use `Runs in progress` in place of the deprecated `Run concurrency` metric.

### Default alerts for new organizations

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.27, the only alert policy created by default for a new Dagster+ organization is `[Dagster Plus] Run Exceeds 24 Hours`. Create a credit-limit policy if the organization needs one.

### Dagster+ credit accounting

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

Dagster+ charges credits for step executions and for asset materialization events.
