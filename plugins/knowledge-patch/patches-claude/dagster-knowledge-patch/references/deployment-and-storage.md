# Deployment and Storage

## Instance storage and migrations

### PostgreSQL event log connections

*Attribution: 1.10.0.*

From 1.10.3, `PostgresEventLogStorage` sets its SQLAlchemy pool's `max_overflow` to `-1`, allowing unlimited overflow connections.

### PostgreSQL driver dependency

*Attribution: 1.12.0.*

From 1.12.18, add `psycopg2-binary` directly to your project if you relied on it as a transitive dependency of `dagster-postgres`.

### Workload identity for PostgreSQL storage

*Attribution: 1.13.0.*

From 1.13.3, set the PostgreSQL `auth_provider` to `azure_wif`, `gcp_wif`, or `aws_wif` and install the matching `dagster-postgres[azure]`, `dagster-postgres[gcp]`, or `dagster-postgres[aws]` extra. The Helm chart exposes workload identity federation through `global.postgresqlAuthWifEnabled`.

### SQLite event log lock timeout

*Attribution: 1.13.0.*

From 1.13.5, the default SQLite `busy_timeout` for `SqliteEventLogStorage` and `ConsolidatedSqliteEventLogStorage` is 30 seconds.

### MySQL storage migration

*Attribution: 1.12.0.*

From 1.12.9, `dagster instance migrate` widens the MySQL columns `bulk_actions.body` and `asset_keys.cached_status_data` from `Text` to `LongText`.

### Storage migrations for partition features

*Attribution: upgrade-guide.*

Run `dagster instance migrate` to enable multidimensional asset partitions and asset versioning on a database upgraded to 1.1.1. The optional 1.2 migration adds storage for dynamic partition keys and primary keys on `kvs`, `daemon_heartbeats`, and `instance_info`.

### Required legacy storage migrations

*Attribution: upgrade-guide.*

Run `dagster instance migrate` after upgrading to 0.10 or 0.11 to update run and event storage. The 0.10 migration disables running schedules, so restart those schedules after completing the upgrade.

### Legacy asset-event serialization

*Attribution: 1.12.0-guide.*

Dagster 1.2 removes query support for asset events stored with the pre-0.9.19 asset-key format. Contact Dagster support for tooling to migrate those legacy events before relying on them in queries.

### Recovering missing asset catalog entries

*Attribution: 1.12.0-guide.*

When upgrading directly from 0.9.22 or earlier to 0.11.0, assets that were never materialized on 0.9.16 or later can disappear from the catalog. Run `dagster instance reindex` or materialize the affected assets again to restore their entries while preserving their event history.

## I/O manager bindings and storage paths

### I/O managers for external asset specs

*Attribution: 1.10.0-guide.*

When replacing a `SourceAsset` with an `AssetSpec` in 1.8 or later, carry over its I/O manager binding with the `dagster/io_manager_key` metadata entry.

```python
from dagster import AssetSpec

upstream = AssetSpec("upstream", metadata={"dagster/io_manager_key": "warehouse_io"})
```

### I/O manager calls for outputs typed as `None` or `Nothing`

*Attribution: 1.12.0-guide.*

From 1.6, Dagster skips `IOManager.handle_output` for outputs typed as `None` or `Nothing`, whether declared with a return annotation or through `Out`. For a dependency used only to order assets, declare `deps` on the downstream asset so Dagster skips `IOManager.load_input` as well.

```python
from dagster import asset

@asset
def upstream() -> None:
    pass

@asset(deps=[upstream])
def downstream() -> None:
    pass
```

### Default job I/O manager from Definitions

*Attribution: 1.13.0-guide.*

From 1.3, a job that leaves `io_manager` unset in its own resource definitions uses the `io_manager` supplied to `Definitions` when one is present. `BindResourcesToJobs` has no effect after this change.

### Filesystem and cloud I/O managers for assets

*Attribution: upgrade-guide.*

In 0.15, `fs_io_manager` replaces `fs_asset_io_manager` as the default for asset jobs and stores asset outputs under asset-key paths. Replace the removed `adls2_pickle_asset_io_manager`, `gcs_pickle_asset_io_manager`, and `s3_pickle_asset_io_manager` with the corresponding managers whose names end in `_pickle_io_manager`.

### Legacy intermediate storage configuration

*Attribution: upgrade-guide.*

In 0.10, migrate pipeline run config from top-level `storage` or `intermediate_storage` to an I/O manager. Bind `fs_io_manager` as the `io_manager` resource and place the filesystem base directory at `resources.io_manager.config.base_dir`.

### Database table names

*Attribution: 1.10.0.*

From 1.10.19, `DbIOManager` honors `"table"` in output or asset metadata, so a table can have a different name from the asset key. For an asset, set `@asset(metadata={"table": "daily_sales"})`.

### Table storage metadata

*Attribution: 1.13.0.*

From 1.13.4, set the backing storage system with `TableMetadataSet(storage_kind="snowflake")`.

### S3 I/O manager key prefix

*Attribution: 1.13.0.*

From 1.13.1, `PickledObjectS3IOManager` uses an empty S3 key prefix when the caller omits it. Provide a prefix explicitly to group objects under a particular path.

### Universal Pathlib storage options

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.28, `UPathIOManager.storage_options` works with `universal-pathlib` 0.3.0 and later, including for I/O managers that use it such as `PolarsDeltaIOManager`.

## Daemons and code location configuration

### Daemon workspace configuration

*Attribution: upgrade-guide.*

From 0.14, the daemon requires the same `workspace.yaml` as the webserver. Keep both copies in sync when managing them outside Helm. The daemon checks for changes every 60 seconds, and you can reload the webserver's copy from the Workspace tab.

### Code location Python executables

*Attribution: upgrade-guide.*

The `python_environment` workspace wrapper was deprecated in 0.10 and removed in 0.11. Put `executable_path` directly in the entry that loads the code.

```yaml
load_from:
  - python_package:
      package_name: analytics
      executable_path: /opt/analytics/venv/bin/python
```

### Development database pools

*Attribution: 1.12.0.*

From 1.12.19, `dg dev` and `dagster dev` accept database pool flags including `--db-pool-recycle` and `--db-pool-pre-ping`.

### Development port range on Windows

*Attribution: 1.10.0.*

From 1.10.13, set `DAGSTER_PORT_RANGE=20000-30000` to restrict the ports `dagster dev` can open for subprocesses on Windows.

### Project loading with the legacy development server

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.24, `dagster dev --use-legacy-code-server-behavior` forwards `--package-name` and `--autoload-defs-module-name` to the webserver and daemon.

### Code location startup retries

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.28, opt in to retries for code locations that fail to start, including image pull failures and startup timeouts, using `code_location_start_retry` in the agent configuration or `workspace.codeLocationStartRetry` in Helm values.

## Helm and Kubernetes deployment

### Helm webserver value names

*Attribution: upgrade-guide.*

For the 1.4 Helm chart, migrate the top-level `dagit` block to `dagsterWebserver`. Rename `ingress.dagit` to `ingress.dagsterWebserver` and `ingress.readOnlyDagit` to `ingress.readOnlyDagsterWebserver`.

### Helm webserver name overrides

*Attribution: 1.10.0-guide.*

When upgrading an existing Helm deployment to 1.4 with `dagit.nameOverride` set, change the override or recreate the Deployment to apply fields that Kubernetes cannot patch in place.

### Helm scheduler and launcher configuration

*Attribution: upgrade-guide.*

In 0.10, replace `scheduler.k8sEnabled` with `scheduler.type` and place settings for the selected scheduler under `scheduler.config`. Move the old top-level `celery` and `k8sRunLauncher` settings into `runLauncher.config.celeryK8sRunLauncher` and `runLauncher.config.k8sRunLauncher`, respectively.

### Helm broker configuration for Celery

*Attribution: 1.12.0-guide.*

From 0.10.0, the Helm chart defaults to `K8sRunLauncher` and disables its bundled brokers. To keep using `CeleryK8sRunLauncher`, select it explicitly and enable RabbitMQ or Redis in Helm values.

```yaml
runLauncher:
  type: CeleryK8sRunLauncher
rabbitmq:
  enabled: true
```

### Celery Kubernetes run namespace

*Attribution: 1.10.0-guide.*

From 1.3, the Helm chart’s `CeleryK8sRunLauncher` launches run pods in the Helm release namespace. Set `celeryK8sRunLauncher.jobNamespace: default` in Helm values to retain the old namespace.

### Helm daemon defaults

*Attribution: 1.10.0-guide.*

From 1.2, the Helm deployment defaults to launching up to four queued runs at a time subject to concurrency limits, and evaluates up to four schedules and four sensors in parallel. It also honors `dagster/max_retries` run tags and treats runs that remain in `STARTING` for more than five minutes as hanging.

### Helm images and concurrency

*Attribution: 1.12.0.*

The Helm chart accepts container images by digest and gains a `concurrency` setting for pools in 1.12.9.

### Helm user code configuration in run pods

*Attribution: 1.11.0-guide.*

From 0.15, runs launched through the Helm deployment inherit secrets, ConfigMaps, and volumes from their user code deployment by default. Set `includeConfigInLaunchedRuns.enabled` to `false` on the user code deployment if its namespace or service account makes that configuration unavailable to the run pod.

```yaml
includeConfigInLaunchedRuns:
  enabled: false
```

### Kubernetes run pod inheritance

*Attribution: 1.13.0.*

From 1.13.7, with `includeConfigInLaunchedRuns.enabled` set in Helm, run pods inherit `nodeSelector`, `tolerations`, and `podSecurityContext` from user deployment configuration.

### Kubernetes configuration merge defaults

*Attribution: 1.10.0-guide.*

From 1.7, raw Kubernetes configuration supplied at multiple scopes is merged deeply by default. Lists are appended and dictionaries are merged, so a job-level list can retain entries from the instance configuration.

### Kubernetes CA and Service overrides

*Attribution: 1.12.0.*

From 1.12.20, set `k8sApiCaBundlePath` in the Dagster or Dagster+ Kubernetes Agent Helm chart to use a custom Kubernetes API CA. Set `service_spec_config` on a code-location server to override its Kubernetes Service spec, for example to make it headless.

```yaml
service_spec_config:
  clusterIP: "None"
```

### Helm user-code replicas

*Attribution: 1.13.0.*

From 1.13.9, set `replicaCount` on a user-code deployment in Helm to run multiple replicas. Replicas share a gRPC server ID so requests reaching different replicas keep the same code location identity.

### Kubernetes images on ARM64

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

The 1.13.23 release publishes the `dagster-k8s`, `dagster-celery-k8s`, and `user-code-example` images for both `amd64` and `arm64`.

## ECS deployment and service discovery

### ECS launch and deployment settings

*Attribution: 1.12.0.*

From 1.12.9, attach the `ecs/container_overrides` tag to a job or run to pass container-level overrides such as GPU requirements to `EcsRunLauncher`. From 1.12.11, the ECS agent's default timeout for code-location deployments is ten minutes.

### ECS registry credentials

*Attribution: 1.13.0.*

From 1.13.3, configure `repository_credentials` on `EcsUserCodeLauncher` at the agent or deployment level to supply registry credentials to code locations.

### ECS agent service discovery permission

*Attribution: 1.13.0-guide.*

The 1.4 upgrade guide adds `tag:GetResources` to the ECS agent’s IAM policy to enable service discovery through the AWS Resource Groups Tagging API. An agent missing this permission logs a deprecation warning and lists ECS services and their tags individually.

### Cross-account ECS service discovery

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.24, the Dagster+ ECS agent registers code-server tasks directly with Cloud Map when the namespace is in another AWS account. The agent reconciles registrations every 300 seconds by default. Set `service_discovery_reconcile_interval` to change the interval in seconds.

```yaml
service_discovery_reconcile_interval: 60
```

## Azure and Serverless deployment

### Azure sovereign cloud endpoints

*Attribution: 1.13.0.*

From 1.13.4, set `endpoint_suffix` on ADLS2 or Blob Storage utilities, resources, components, and the Azure Blob compute log manager to use a sovereign cloud endpoint. The Helm setting for `AzureBlobComputeLogManager` is `endpointSuffix`.

### Azure Container Apps Hybrid launcher

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, the published `dagster-cloud-agent` image includes the launcher for Dagster+ Hybrid on Azure Container Apps.

### Serverless fast deploy image fallback

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.23, Dagster+ fast deploys build a Docker image when the target is Serverless on Kubernetes or a Harbor registry. Set `DAGSTER_CLOUD_DISABLE_PEX_DOCKER_REDIRECT` to opt out.

### Serverless fast deploy without a project package

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.30, Dagster+ Serverless fast deploy supports projects whose code is not installed as a package.

### Serverless code location startup

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.30, Dagster+ Serverless code locations can take more than three minutes to load and still deploy.

### Serverless pip trust roots

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

The 1.13.28 Dagster+ Serverless base and user-code images ship pip 26.2.2, which removes trust for the compromised eMudhra/emSign CA roots when installing packages in images built on `dagster-cloud-serverless-base`.

## Dagster+ identity and administration

### Service users

*Attribution: 1.12.0.*

From 1.12.7, Dagster+ Pro service users can authenticate API requests independently of individual user accounts.

### SCIM group membership filter

*Attribution: 1.13.0.*

Dagster+ SCIM Groups queries can find groups containing a given user with a filter such as `members.value eq "user-id"`.

### Dagster+ audit log events

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.28, the audit log records organization settings changes, user removals, team and custom role changes, and deployment agent type changes. It also records SCIM API token creation and revocation, SCIM enablement changes, and SCIM-provisioned group and user changes.

### Copying asset materializations between deployments

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From 1.13.30, `dagster-cloud deployment copy-materializations` copies the latest asset materializations from one deployment to another and preserves their original timestamps.
