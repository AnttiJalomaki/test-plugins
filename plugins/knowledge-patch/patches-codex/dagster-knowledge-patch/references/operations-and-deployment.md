# Operations and deployment

## Run coordination, concurrency, and execution

### Queued runs and pool admission

The queued run coordinator is the default and needs a running Dagster daemon to launch runs. Pool-aware run blocking is enabled by default: op granularity admits a run when at least one op can start, and run granularity requires available slots in every pool the run uses.

Set this in `dagster.yaml` to launch runs synchronously through the previous coordinator:

```yaml
run_coordinator:
  module: dagster.core.run_coordinator.sync_in_memory_run_coordinator
  class: SyncInMemoryRunCoordinator
```

*Source: `1.10.0`.*

### Pool names and supported definitions

Pool names can contain letters, digits, dashes, and underscores. The dbt, dlt, and Sling integrations support pools, and from 1.10.20 a multi-asset check can assign one with `@multi_asset_check(pool="warehouse")`.

*Source: `1.10.0`.*

From 1.12.4, pool names can include `/`. From 1.12.15, they can use any non-whitespace characters.

*Source: `1.12.0`.*

### Code-location run tags

From 1.12.9, runs created with a `remote_job_origin` automatically get the `dagster/code_location` tag, which can be used for filtering and concurrency limits.

*Source: `1.12.0`.*

### Starting steps when upstream outputs are ready

From 1.11.10, set the following executor config to start a downstream step as soon as all its required upstream outputs are ready, even while the upstream step is still running.

```yaml
step_dependency_config:
  require_upstream_step_success: false
```

*Source: `1.11.0`.*

### Resource initialization failures in custom executors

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

*Source: `1.12-upgrade`.*

### Request headers in custom run coordinators

From the 0.14 switch to Starlette, read request headers on the submission context with `context.get_request_header("X-Amzn-Oidc-Data")` inside `submit_run`.

*Source: `1.10.0-guide`.*

### Run worker failure diagnostics

From 1.13.26, when run monitoring fails a started run because its worker failed, it includes the worker's debug information, such as a Kubernetes `OOMKilled` termination reason.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Editing concurrency limits

From 1.13.30, users with the Dagster+ **Edit concurrency limits** permission can change limits on the Concurrency settings page.

*Source: `2026-11-dagster-io-dagster-release-notes`.*

## Instance storage, migrations, and authentication

### PostgreSQL event log connections

From 1.10.3, `PostgresEventLogStorage` sets its SQLAlchemy pool's `max_overflow` to `-1`, allowing unlimited overflow connections.

*Source: `1.10.0`.*

### MySQL storage migration

From 1.12.9, `dagster instance migrate` widens the MySQL columns `bulk_actions.body` and `asset_keys.cached_status_data` from `Text` to `LongText`.

*Source: `1.12.0`.*

### PostgreSQL driver dependency

From 1.12.18, add `psycopg2-binary` directly to your project if you relied on it as a transitive dependency of `dagster-postgres`.

*Source: `1.12.0`.*

### Workload identity for PostgreSQL storage

From 1.13.3, set the PostgreSQL `auth_provider` to `azure_wif`, `gcp_wif`, or `aws_wif` and install the matching `dagster-postgres[azure]`, `dagster-postgres[gcp]`, or `dagster-postgres[aws]` extra. The Helm chart exposes workload identity federation through `global.postgresqlAuthWifEnabled`.

*Source: `1.13.0`.*

### SQLite event log lock timeout

From 1.13.5, the default SQLite `busy_timeout` for `SqliteEventLogStorage` and `ConsolidatedSqliteEventLogStorage` is 30 seconds.

*Source: `1.13.0`.*

### Storage migrations for partition features

Run `dagster instance migrate` to enable multidimensional asset partitions and asset versioning on a database upgraded to 1.1.1. The optional 1.2 migration adds storage for dynamic partition keys and primary keys on `kvs`, `daemon_heartbeats`, and `instance_info`.

*Source: `upgrade-guide`.*

### Required legacy storage migrations

Run `dagster instance migrate` after upgrading to 0.10 or 0.11 to update run and event storage. The 0.10 migration disables running schedules, so restart those schedules after completing the upgrade.

*Source: `upgrade-guide`.*

## Code servers, development, and diagnostics

### gRPC message size

From 1.10.10, the default limit for requests and responses is 100 MB. Set `DAGSTER_GRPC_MAX_RX_BYTES` and `DAGSTER_GRPC_MAX_SEND_BYTES` on the gRPC client and server processes to adjust the receive and send limits.

*Source: `1.10.0`.*

### Development port range on Windows

From 1.10.13, set `DAGSTER_PORT_RANGE=20000-30000` to restrict the ports `dagster dev` can open for subprocesses on Windows.

*Source: `1.10.0`.*

### gRPC timeouts

The `dagster code-server start` entrypoint now honors `DAGSTER_GRPC_SENSOR_TIMEOUT_SECONDS`. From 1.11.16, set `DAGSTER_GRPC_PROXY_HEARTBEAT_TTL_SECONDS` to override the proxy heartbeat TTL of 30 seconds.

*Source: `1.11.0`.*

### Development database pools

From 1.12.19, `dg dev` and `dagster dev` accept database pool flags including `--db-pool-recycle` and `--db-pool-pre-ping`.

*Source: `1.12.0`.*

### TLS for CLI gRPC targets

From 1.13.24, the CLI honors `--use-ssl` when connecting to a gRPC code server selected with `--grpc-port` or `--grpc-socket`.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Project loading with the legacy development server

From 1.13.24, `dagster dev --use-legacy-code-server-behavior` forwards `--package-name` and `--autoload-defs-module-name` to the webserver and daemon.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Daemon workspace configuration

From 0.14, the daemon requires the same `workspace.yaml` as the webserver. Keep both copies in sync when managing them outside Helm. The daemon checks for changes every 60 seconds, and you can reload the webserver's copy from the Workspace tab.

*Source: `upgrade-guide`.*

### Code location Python executables

The `python_environment` workspace wrapper was deprecated in 0.10 and removed in 0.11. Put `executable_path` directly in the entry that loads the code.

```yaml
load_from:
  - python_package:
      package_name: analytics
      executable_path: /opt/analytics/venv/bin/python
```

*Source: `upgrade-guide`.*

### Event error size limit

From 1.11.3, event error messages and stack traces are truncated at 500 KB by default. Set `DAGSTER_EVENT_ERROR_FIELD_SIZE_LIMIT` to change the limit.

*Source: `1.11.0`.*

### Code server metric replica identity

From 1.13.8, the `server_instance_id` tag on `code_server.*` metrics identifies the serving gRPC process. For a replicated code location it identifies the replica that answered the most recent metrics ping.

*Source: `1.13.0`.*

### Code location startup retries

From 1.13.28, opt in to retries for code locations that fail to start, including image pull failures and startup timeouts, using `code_location_start_retry` in the agent configuration or `workspace.codeLocationStartRetry` in Helm values.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## GraphQL clients, selections, and pagination

### GraphQL client authentication

From 1.10.6, `DagsterGraphQLClient(auth=...)` forwards the authentication argument to its `RequestsHTTPTransport`.

*Source: `1.10.0`.*

### GraphQL asset selection

From 1.11.3, pass `asset_selection` to `DagsterGraphQLClient.submit_job_execution`. From 1.11.9, querying `assetsOrError` with `assetKeys: []` returns an empty result.

*Source: `1.11.0`.*

### GraphQL run log pagination

From 1.11.10, `logsForRun` and `eventConnection` return up to 1,000 log entries per query by default. Use the response `cursor` to request the next page.

*Source: `1.11.0`.*

### GraphQL behind a path prefix

From 1.13.4, set `DagsterGraphQLClient`'s `path_prefix` to the mount path when the webserver is served through a reverse proxy under a subpath.

*Source: `1.13.0`.*

### Bounded GraphQL run selections

From 1.13.11, use `limit` on the GraphQL `Run.assetSelection` and `Run.assetCheckSelection` fields to fetch previews. Read `assetSelectionCount` and `assetCheckSelectionCount` for the full selection sizes.

*Source: `1.13.0`.*

### GraphQL query limits

From 1.13.26, GraphQL event-log, tick, and run-record queries clamp oversized `limit` values to the server-side default. Paginate to retrieve the remaining rows.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## Helm deployment settings and migrations

### Helm images and concurrency

The Helm chart accepts container images by digest and gains a `concurrency` setting for pools in 1.12.9.

*Source: `1.12.0`.*

### Kubernetes CA and Service overrides

From 1.12.20, set `k8sApiCaBundlePath` in the Dagster or Dagster+ Kubernetes Agent Helm chart to use a custom Kubernetes API CA. Set `service_spec_config` on a code-location server to override its Kubernetes Service spec, for example to make it headless.

```yaml
service_spec_config:
  clusterIP: "None"
```

*Source: `1.12.0`.*

### Run pod configuration inheritance

From 0.15, runs launched through the Helm deployment inherit secrets, ConfigMaps, and volumes from their user code deployment by default. Set `includeConfigInLaunchedRuns.enabled` to `false` on the user code deployment if its namespace or service account makes that configuration unavailable to the run pod.

```yaml
includeConfigInLaunchedRuns:
  enabled: false
```

*Source: `1.11.0-guide`.*

From 1.13.7, with `includeConfigInLaunchedRuns.enabled` set in Helm, run pods inherit `nodeSelector`, `tolerations`, and `podSecurityContext` from user deployment configuration.

*Source: `1.13.0`.*

### Helm user-code replicas

From 1.13.9, set `replicaCount` on a user-code deployment in Helm to run multiple replicas. Replicas share a gRPC server ID so requests reaching different replicas keep the same code location identity.

*Source: `1.13.0`.*

### Helm webserver value names

For the 1.4 Helm chart, migrate the top-level `dagit` block to `dagsterWebserver`. Rename `ingress.dagit` to `ingress.dagsterWebserver` and `ingress.readOnlyDagit` to `ingress.readOnlyDagsterWebserver`.

*Source: `upgrade-guide`.*

### Helm webserver name overrides

When upgrading an existing Helm deployment to 1.4 with `dagit.nameOverride` set, change the override or recreate the Deployment to apply fields that Kubernetes cannot patch in place.

*Source: `1.10.0-guide`.*

### Celery Kubernetes run namespace

From 1.3, the Helm chart’s `CeleryK8sRunLauncher` launches run pods in the Helm release namespace. Set `celeryK8sRunLauncher.jobNamespace: default` in Helm values to retain the old namespace.

*Source: `1.10.0-guide`.*

### Helm daemon defaults

From 1.2, the Helm deployment defaults to launching up to four queued runs at a time subject to concurrency limits, and evaluates up to four schedules and four sensors in parallel. It also honors `dagster/max_retries` run tags and treats runs that remain in `STARTING` for more than five minutes as hanging.

*Source: `1.10.0-guide`.*

### Helm broker configuration for Celery

From 0.10.0, the Helm chart defaults to `K8sRunLauncher` and disables its bundled brokers. To keep using `CeleryK8sRunLauncher`, select it explicitly and enable RabbitMQ or Redis in Helm values.

```yaml
runLauncher:
  type: CeleryK8sRunLauncher
rabbitmq:
  enabled: true
```

*Source: `1.12.0-guide`.*

### Helm scheduler and launcher configuration

In 0.10, replace `scheduler.k8sEnabled` with `scheduler.type` and place settings for the selected scheduler under `scheduler.config`. Move the old top-level `celery` and `k8sRunLauncher` settings into `runLauncher.config.celeryK8sRunLauncher` and `runLauncher.config.k8sRunLauncher`, respectively.

*Source: `upgrade-guide`.*

### Kubernetes images on ARM64

The 1.13.23 release publishes the `dagster-k8s`, `dagster-celery-k8s`, and `user-code-example` images for both `amd64` and `arm64`.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

## Schedule and backfill daemon migration

### Moving off legacy cron schedulers

For the 0.10 migration from `SystemCronScheduler` or `K8sScheduler`, stop each running schedule before switching to avoid leaving behind cron jobs. Remove the `scheduler` entry from `dagster.yaml` and start the `dagster-daemon` service to use `DagsterDaemonScheduler`.

```bash
dagster schedule stop --location my_code_location nightly_job
```

*Source: `1.13.0-guide`.*

### Default schedule timezone

From 0.11, schedules with no explicit timezone run in UTC. Set `execution_timezone` to the intended timezone for schedules that previously followed the system timezone.

*Source: `upgrade-guide`.*

### Partition backfill settings removed

From 0.11, submitting a partition backfill in the UI requires `dagster-daemon`. Remove `backfill.daemon_enabled` from `dagster.yaml` and `dagsterDaemon.backfill.enabled` from Helm values.

*Source: `upgrade-guide`.*

## Dagster+ identity, alerts, accounting, and audit

### Service users

From 1.12.7, Dagster+ Pro service users can authenticate API requests independently of individual user accounts.

*Source: `1.12.0`.*

### SCIM group membership filter

Dagster+ SCIM Groups queries can find groups containing a given user with a filter such as `members.value eq "user-id"`.

*Source: `1.13.0`.*

### YAML-managed alert policies

From 1.13.21, edit, disable, or delete YAML-managed Dagster+ alert policies in the file and sync the changes. You can still mute them in the UI, and the in-app YAML editor shows only UI-managed policies. Sync preserves policies created in the UI, and policies that predate 1.13.21 require manual deletion in the UI.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Deployment capacity alerts

From 1.13.23, Dagster+ alert policies can evaluate queued or in-progress run counts over a rolling window. Use an aggregation such as max to alert on the peak count in the window.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Dagster+ credit accounting

Dagster+ charges credits for step executions and for asset materialization events.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Default alerts for new organizations

From 1.13.27, the only alert policy created by default for a new Dagster+ organization is `[Dagster Plus] Run Exceeds 24 Hours`. Create a credit-limit policy if the organization needs one.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Dagster+ audit log events

From 1.13.28, the audit log records organization settings changes, user removals, team and custom role changes, and deployment agent type changes. It also records SCIM API token creation and revocation, SCIM enablement changes, and SCIM-provisioned group and user changes.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Dagster+ run count metrics

From 1.13.28, `Runs in progress` and `Runs queued` capture short bursts that can now trigger alerts, and requests without an aggregation use Max. Use `Runs in progress` in place of the deprecated `Run concurrency` metric.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Copying asset materializations between deployments

From 1.13.30, `dagster-cloud deployment copy-materializations` copies the latest asset materializations from one deployment to another and preserves their original timestamps.

*Source: `2026-11-dagster-io-dagster-release-notes`.*

## Dagster+ Serverless deployment

### Serverless fast deploy image fallback

From 1.13.23, Dagster+ fast deploys build a Docker image when the target is Serverless on Kubernetes or a Harbor registry. Set `DAGSTER_CLOUD_DISABLE_PEX_DOCKER_REDIRECT` to opt out.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Serverless pip trust roots

The 1.13.28 Dagster+ Serverless base and user-code images ship pip 26.2.2, which removes trust for the compromised eMudhra/emSign CA roots when installing packages in images built on `dagster-cloud-serverless-base`.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Serverless fast deploy without a project package

From 1.13.30, Dagster+ Serverless fast deploy supports projects whose code is not installed as a package.

*Source: `2026-11-dagster-io-dagster-release-notes`.*

### Serverless code location startup

From 1.13.30, Dagster+ Serverless code locations can take more than three minutes to load and still deploy.

*Source: `2026-11-dagster-io-dagster-release-notes`.*
