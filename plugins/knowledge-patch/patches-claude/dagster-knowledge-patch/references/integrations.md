# Integrations

## dbt selection, translation, and asset checks

### Named dbt selectors

*Attribution: 1.10.0.*

Pass `selector="nightly"` to `@dbt_assets` or `build_dbt_manifest_asset_selection` from 1.10.13 to use a named YAML selector. `build_schedule_from_dbt_selection` accepts the same argument from 1.10.19.

### dbt check translation

*Attribution: 1.10.0.*

From 1.10.20, override `DagsterDbtTranslator.get_asset_check_spec` to customize the check spec generated for each dbt test.

### Blocking dbt tests

*Attribution: 1.11.0.*

dbt tests with `severity: error` become blocking asset checks, so enabling retries from asset failure includes the connected model in a retry when its test fails.

### dbt source metadata and upstream keys

*Attribution: 1.13.0.*

From 1.13.1, `DagsterDbtTranslatorSettings.enable_source_metadata` defaults to `True`. dbt source table names can therefore remap upstream asset keys without an explicit opt-in.

### Time-window dbt backfills

*Attribution: 1.10.0-guide.*

From 1.6, `@dbt_assets` with time-window partitions defaults to a single run per backfill. Pass `backfill_policy=BackfillPolicy.multi_run()` to keep splitting the backfill across runs.

### dbt metadata keys in 1.8

*Attribution: upgrade-guide.*

In 1.8, dbt model configuration moves `+meta.dagster_freshness_policy` and `+meta.dagster_auto_materialize_policy` under `+meta.dagster`. Use the nested keys `freshness_policy` and `auto_materialize_policy` when maintaining projects on that release.

### dbt and Sling translator methods

*Attribution: upgrade-guide.*

In 1.7, `DagsterDbtTranslator` and `DagsterSlingTranslator` switch from class methods to instance methods. Remove `@classmethod` from overrides and give them a `self` parameter.

## dbt installation, parsing, and execution metadata

### dbt Core and Fusion

*Attribution: 1.11.0.*

`dagster-dbt` supports dbt Core 1.10 and adds preview support for the Fusion CLI in 1.11.5. The package restores the `dbt-core` dependency for dbt Cloud in 1.11.10 and prefers Fusion when both CLIs are installed.

### dbt Core 1.12 support

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

`dagster-dbt` 0.29.22 supports dbt Core 1.12.

### Installing dbt Core or Fusion

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 0.29.26, `dagster-dbt` makes dbt Core optional via `pip install 'dagster-dbt[dbt-core]'` and uses a Fusion executable found on `PATH` directly. From 0.29.28, `pip install 'dagster-dbt[dbt]'` installs Fusion v2 from PyPI, and the integration reports an error if the `dbt` and `dbt-core` PyPI packages coexist because both provide the `dbt` import namespace.

### dbt Fusion selection of standalone models

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.26, the default asset selection includes Fusion models with no `ref()` or `source()` calls even in environments without `dbt-core`. Non-default selections can still omit those models.

### dbt snapshot column lineage

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.24, `fetch_column_metadata()` emits column lineage for snapshots on dbt 1.12 and later.

### dbt metadata collection fallback

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.26, `fetch_column_metadata()` and `fetch_row_counts()` warn and emit events without the requested metadata on Fusion or when dbt adapter initialization fails.

### dbt materialization statuses

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.26, dbt materializations include the node's dbt status as metadata, and models with no-op, reused, or warn statuses emit materializations. Dagster treats `partial success` and `skipped` as failures.

### SQLGlot for dbt column lineage

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.26, column lineage works with SQLGlot 28.1 and later, and the integration removes its upper bound on `sqlglot`.

### Skipping dbt dependency installation

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.28, set `install_deps=False` on `DbtProject` or `DagsterDbtProjectPreparer`, or `install_deps: false` in a `DbtProjectComponent`'s `project` configuration, to skip `dbt deps` when dbt packages are installed separately.

```python
from dagster_dbt import DbtProject

project = DbtProject(project_dir="dbt_project", install_deps=False)
```

## dbt components and project preparation

### dbt component configuration

*Attribution: 1.10.0.*

Replace `DbtProjectComponent`'s `dbt` field with the reworked `project` field and `asset_attributes` with `translation`. Use `translation_settings` to configure the translator and `dagster-dbt project prepare-and-package --components` to package component-backed dbt projects.

### dbt component commands

*Attribution: 1.11.0.*

From 1.11.8, set `DbtProjectComponent.cli_args` to customize the dbt command used during asset execution, with custom template variables supported from 1.11.15. From 1.11.13, `dagster-dbt project prepare-and-package --components .` loads only dbt project components.

### dbt component configuration and manifest parsing

*Attribution: 1.12.0.*

Override `DbtProjectComponent.op_config_schema` from 1.12.2 to customize execution-time configuration, or set `prepare_project_cli_args` on `DbtProject` or `DbtProjectComponent` from 1.12.18 to customize manifest generation. The integration supports dbt Core 1.11 from 1.12.9 and prefers dbt Core for manifest parsing when installed from 1.12.19.

### dbt component Insights

*Attribution: 1.13.0.*

From 1.13.11, add `"insights"` to `DbtProjectComponent`'s `include_metadata` in YAML to enable Dagster+ Insights tracking.

### Downloading dbt manifests

*Attribution: 1.12.0.*

From 1.12.22, use `dg plus integrations dbt download-manifest` to fetch a manifest from Dagster+ for local development.

### Native Snowflake dbt orchestration

*Attribution: 1.13.0.*

From 1.13.15, use the preview `SnowflakeDbtProjectComponent` from `dagster-snowflake` to orchestrate dbt projects natively on Snowflake.

### Backslashes in Snowflake dbt component arguments

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From `dagster-snowflake` 0.29.31, the Snowflake dbt project component preserves backslashes in values such as a dynamic partition key passed through `cli_args`.

## dbt Cloud

### dbt Cloud polling and failure events

*Attribution: 1.11.0.*

Set `DAGSTER_DBT_CLOUD_POLL_INTERVAL` and `DAGSTER_DBT_CLOUD_POLL_TIMEOUT` to control how often and how long Dagster polls dbt Cloud. If a cloud run fails, `DbtCloudWorkspace` emits the relevant asset events before raising the error.

### dbt Cloud components and partitions

*Attribution: 1.12.0.*

From 1.12.20, load a dbt Cloud project as assets with `DbtCloudComponent` or pass `partitions_def` to `@dbt_cloud_assets` for partitioned assets. From 1.12.22, the component can include a polling sensor for dbt Cloud job runs.

### dbt Cloud translation and job pools

*Attribution: 1.13.0.*

From 1.13.4, set `DbtCloudComponent.translation` to customize the assets generated from dbt Cloud models. From 1.13.6, `DbtCloudComponent` and `DbtCloudWorkspace` support a configurable job pool to accommodate dbt Cloud's limit of one concurrent run per job.

### dbt Cloud URL and job deletion

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From `dagster-dbt` 0.29.23, the dbt Cloud client's `access_url` accepts a trailing slash. Job deletion succeeds when the job has already been deleted.

## Legacy dbt loaders

### Legacy dbt loaders default to build

*Attribution: upgrade-guide.*

In 1.4, `load_assets_from_dbt_project` and `load_assets_from_dbt_manifest` become keyword-only and default to `use_build=True`. Pass `use_build=False` to keep running models with `dbt run`.

### Legacy dbt loader groups

*Attribution: upgrade-guide.*

From 1.4, the legacy dbt loaders use the model's dbt group instead of defaulting to its directory. Pass `node_info_to_group_fn=group_from_dbt_resource_props_fallback_to_directory` using the helper from `dagster_dbt` to retain the directory fallback.

### Legacy dbt metadata callbacks

*Attribution: upgrade-guide.*

In 1.4, `node_info_to_definition_metadata_fn` on the legacy dbt loaders replaces default metadata. Merge the defaults into the return value to preserve them.

```python
from dagster_dbt import (
    default_metadata_from_dbt_resource_props,
    load_assets_from_dbt_manifest,
)

def model_metadata(props):
    return {**default_metadata_from_dbt_resource_props(props), "owner": "analytics"}

dbt_assets = load_assets_from_dbt_manifest(
    manifest="target/manifest.json",
    node_info_to_definition_metadata_fn=model_metadata,
)
```

### dbt subprocess logs with the new CLI resource

*Attribution: upgrade-guide.*

From 1.4, the legacy dbt loaders send dbt stdout to compute logs when using the new `DbtCliResource`. Enable compute log storage on the instance to view that output.

## Shared component customization

### Integration component override points

*Attribution: 1.11.0.*

From 1.11.14, override `get_asset_spec` to customize translation in Airbyte, Fivetran, Power BI, Sling, dlt, and dbt project components. Airbyte and Fivetran components also expose `execute()` for runtime customization, and `DbtProjectComponent` exposes `get_asset_check_spec`.

### Airbyte and Fivetran resource keys

*Attribution: 1.11.0.*

From 1.11.14, `AirbyteWorkspaceComponent` and `FivetranAccountComponent` can coexist with other definitions that bind `io_manager`, `airbyte`, or `fivetran` resource keys.

## Airbyte

### Airbyte deployment support

*Attribution: 1.11.0.*

From 1.11.10, `@airbyte_assets` and `AirbyteWorkspaceComponent` support OSS and Enterprise deployments. Use `AirbyteWorkspaceComponent` in place of `AirbyteCloudWorkspaceComponent`.

### Airbyte status and asset builder

*Attribution: 1.13-upgrade.*

Use `AirbyteJobStatusType` in place of the removed `AirbyteState` enum. Remove `legacy_freshness_policy` and `auto_materialize_policy` arguments from `build_airbyte_assets()` calls.

### Airbyte workspace controls

*Attribution: 1.12.0.*

From 1.12.2, `AirbyteWorkspace` accepts `poll_previous_running_sync`, `max_items_per_page`, `poll_interval`, `poll_timeout`, and `cancel_on_termination` to control sync polling, listing, and cancellation.

### Airbyte retries on transient API failures

*Attribution: 1.13.16.*

Airbyte API requests now honor `request_max_retries` after transient failures during a sync. A single transient request failure can be retried before the sync fails.

### Airbyte connection provisioning

*Attribution: 1.10.0-guide.*

The 1.6 guide ends publication of `dagster-managed-elements` and deprecates `AirbyteManagedElementReconciler` and `dagster_airbyte.managed.*`. Move code-managed Airbyte connections to Airbyte’s Terraform provider.

## Fivetran

### Fivetran workspace migration

*Attribution: 1.10.0.*

Replace the deprecated `FivetranResource` with `FivetranWorkspace` from 1.10.15. A paused connector is skipped with a warning by `FivetranWorkspace.sync_and_poll(...)`, and 1.10.21 adds the `dagster-fivetran snapshot` command to capture a workspace to a file for subsequent loading.

### Fivetran observability and retries

*Attribution: 1.12.0.*

Pass `request_backoff_factor` to `FivetranWorkspace` from 1.12.11 to enable exponential backoff on request failures, and use `retry_on_reschedule` from 1.12.20 to retry rescheduled syncs and resyncs. The 1.12.20 polling sensor emits materializations for syncs triggered outside Dagster.

### Fivetran column metadata

*Attribution: 1.13.0.*

From 1.13.7, enable `fetch_column_metadata` in the Fivetran component to fetch column-level metadata for synced tables.

## dlt and Sling

### dlt translator argument

*Attribution: 1.10.0-guide.*

From 1.9, pass a custom translator to `@dlt_assets` with `dagster_dlt_translator=` in place of `dlt_dagster_translator=`.

### dlt backfill policy

*Attribution: 1.10.0.*

From 1.10.7, `dlt_assets` accepts a backfill policy and defaults to a single run.

### dlt component partitions and backfills

*Attribution: 1.13.0.*

From 1.13.9, set `partitions_def` and `backfill_policy` on `DltLoadCollectionComponent` to partition the assets it defines and control how backfills are grouped into runs.

### Sling translation and component post-processors

*Attribution: 1.10.0.*

Use `translation` in place of `asset_attributes` on `SlingReplicationCollectionComponent`. From 1.10.21, move `asset_post_processors` on that component or `AirflowInstanceComponent` to the top-level `post_processors` field.

### Sling component connections

*Attribution: 1.11.0.*

Pass `connections` directly to `SlingReplicationCollectionComponent`, using Sling's `env.yaml` format for the YAML field. The `sling` YAML field and `resource` Python argument are deprecated.

## Tableau and other BI tools

### Tableau materialization APIs

*Attribution: 1.10.0.*

From 1.10.14, `build_tableau_materializable_assets_definition` can materialize data sources with extracts. In 1.10.21, use `tableau_assets` for subsettable workspace asset definitions and `TableauCloudWorkspace.refresh_and_poll` to materialize them. Custom translators must migrate off the removed `get_*_asset_key` methods.

### Tableau workbook selection and events

*Attribution: 1.11.0.*

Filter workbooks with `WorkbookSelectorFn` and materialize individual Tableau assets from 1.11.2. From 1.11.4, `refresh_and_poll` inside `@tableau_assets` emits observation events for sheets and dashboards.

### Tableau component refresh and selection

*Attribution: 1.12.0.*

Use `TableauComponent` for workspace assets, with opt-in refreshes for embedded and published data sources from 1.12.3. From 1.12.4, the asset key prefix includes the workbook, and from 1.12.15 the component supports `workbook_selector` and `project_selector`.

### Looker, Power BI, and Sigma definition loading

*Attribution: 1.13-upgrade.*

`DagsterLookerResource`, `PowerBIWorkspace`, and `SigmaOrganization` lost their `build_defs()` methods, so pass the loaded specs to `Definitions` and supply translator instances to the loaders. Update custom translators to override `get_asset_spec(...)` and derive keys from the returned spec, replacing removed key helpers such as Looker's `get_asset_key`, `get_dashboard_asset_key`, `get_explore_asset_key`, and `get_view_asset_key`.

```python
from dagster import Definitions

looker_defs = Definitions(
    assets=load_looker_asset_specs(
        looker_resource, dagster_looker_translator=MyLookerTranslator()
    )
)
powerbi_defs = Definitions(
    assets=load_powerbi_asset_specs(
        powerbi_workspace, dagster_powerbi_translator=MyPowerBITranslator()
    )
)
sigma_defs = Definitions(
    assets=load_sigma_asset_specs(
        sigma_organization, dagster_sigma_translator=MySigmaTranslator()
    )
)
```

### BI components and storage metadata

*Attribution: 1.12.0.*

`LookerComponent`, `SigmaComponent`, and `OmniComponent` are available, with optional persistent derived table assets for Looker from 1.12.9. From 1.12.18, Looker, Omni, Power BI, Sigma, and Tableau assets populate `dagster/table_name`, and Looker and Tableau assets populate `dagster/storage_kind` from the upstream connection.

### Looker Liquid dependency

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

`dagster-looker` 0.29.22 requires `python-liquid>=2.2.1`. Update any lockfile or dependency constraint that still pins a version below 2.

## Databricks

### Databricks credential strategies

*Attribution: 1.13.0.*

From 1.13.2, pass a Databricks SDK `CredentialsStrategy` implementation through `DatabricksClientResource(credentials_strategy=...)` for custom or federated authentication.

### Databricks Pipes tasks

*Attribution: 1.11.0.*

Use `PipesDatabricksServerlessClient` for serverless jobs from 1.11.5, including Spark Python and Python Wheel tasks from 1.11.13. From 1.11.15, `PipesDatabricksClient` supports `notebook_task`.

### Databricks Asset Bundles

*Attribution: 1.11.0.*

From 1.11.8, the preview `DatabricksAssetBundleComponent` can represent Databricks tasks as assets and submit them through Dagster.

### Databricks job components

*Attribution: 1.12.0.*

From 1.12.9, `DatabricksWorkspaceComponent` discovers jobs as assets, and from 1.12.19 it cancels the job when its Dagster run terminates. In 1.12.19, `DatabricksAssetBundleComponent` gains job-level subsetting and uses the Databricks CLI to resolve variable references to job and task names.

### One-off Databricks task submission

*Attribution: 1.13.0-guide.*

The 1.2 Databricks integration upgrade deprecates `create_databricks_job_op`. Use `create_databricks_submit_run_op` for one-off task runs.

### Pipes for existing Databricks jobs

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-databricks` 0.29.28, the preview `run_job()` method on `PipesDatabricksClient` and `PipesDatabricksServerlessClient` triggers an existing Databricks job by ID using Pipes.

### Databricks Jobs API options

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

`dagster-databricks` 0.29.28 raises the `databricks-sdk` upper bound to `<0.156.0`, allowing newer Jobs API options such as `performance_target` through `submit_args`.

## Pipes message transport and cloud execution

### Concurrent Pipes message streams

*Attribution: 1.13.0.*

From 1.13.1, the preview `PipesCompositeMessageReader` can read multiple concurrent message streams in one Pipes session. Databricks `run_multi_task` calls through either `PipesDatabricksClient` or `PipesDatabricksServerlessClient` give each task its own message destination by default.

### Kubernetes Pipes log streaming and retries

*Attribution: 1.10.0.*

`PipesK8sClient` reconnects to the pod log stream every 3600 seconds and retries log streaming errors up to five times. Set `DAGSTER_PIPES_K8S_CONSUME_POD_LOGS_REQUEST_TIMEOUT` or `DAGSTER_PIPES_K8S_CONSUME_POD_LOGS_RETRIES` to override those defaults. From 1.10.19, Pipes execution errors can trigger the configured retry policy.

### Retaining Kubernetes Pipes pods

*Attribution: 1.13.0.*

From 1.13.5, pass `delete_pod_on_completion=False` to `PipesK8sClient.run` to keep the pod after the run for inspection.

### Failed Kubernetes Pipes init containers

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From `dagster-k8s` 0.29.24, a Pipes run whose pod has a failing init container fails with the container's error as soon as the failure is detected.

### Pipes cloud integrations

*Attribution: 1.12.0.*

Pass `key_prefix="pipes/contexts"` to `PipesS3ContextInjector` to choose the S3 key prefix for context files. `PipesAzureMLClient` supports Azure ML execution, and Pipes adds Azure Blob Storage support.

### EMR Serverless Spark UI refresh

*Attribution: 1.13.0.*

From 1.13.12, use `PipesEMRServerlessClient.dashboard_refresh_interval` to control how often the Spark dashboard URLs are refreshed. The default interval was increased to keep URLs from expiring prematurely during long runs.

### Prefect deployments and tasks

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

The preview `dagster-prefect` integration in 0.29.22 uses Dagster Pipes to launch Prefect deployments and background tasks from an asset, with partition mapping and cancellation forwarding.

### Prefect Pipes message transport

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From `dagster-prefect` 0.29.25, the clients read Pipes messages from the Prefect logs API by default, removing the need for shared message storage. In flows or tasks that open their own Pipes session, pass `message_writer=PipesPrefectLogsMessageWriter()` to the session opener.

## Warehouses, DataFrames, and cloud resources

### BigQuery write modes

*Attribution: 1.12.0.*

From 1.12.19, configure `BigQueryIOManager` with `write_mode="append"`, `write_mode="replace"`, or `write_mode="truncate"`.

### Empty DataFrame writes

*Attribution: 1.13.0.*

From 1.13.8, the BigQuery, Snowflake, and DuckDB I/O managers log a warning and skip the table write when an asset returns an empty DataFrame.

### Partition keys in warehouse I/O managers

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

From library version 0.29.31, BigQuery and Snowflake I/O managers handle partition keys containing apostrophes or backslashes.

### Snowflake pandas timestamp storage

*Attribution: 1.10.0-guide.*

From `dagster-snowflake` 0.19.0, the pandas I/O manager writes timestamps as `TIMESTAMP_NTZ(9)`. Temporarily set `store_timestamps_as_strings=True` on the I/O manager while migrating string columns with `TO_TIMESTAMP_NTZ`.

```sql
ALTER TABLE events ADD COLUMN recorded_at_ts TIMESTAMP_NTZ(9);
UPDATE events SET recorded_at_ts = TO_TIMESTAMP_NTZ(recorded_at);
```

### Snowflake query result modes

*Attribution: 1.10.0-guide.*

From 1.2, `SnowflakeResource.execute_query` and `execute_queries` require `fetch_results=True` when `use_pandas_result=True`. With both flags enabled, `execute_queries` returns a list of DataFrames, one per query.

### Snowflake Insights partition batches

*Attribution: 1.10.0.*

`schedule_batch_size_hrs` now makes the sensor created by `create_snowflake_insights_asset_and_schedule` submit one run covering a partition range per batch.

### Snowflake partner attribution

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.26, Dagster sets `SF_PARTNER_ID` by default for Snowflake partner attribution through third-party libraries. From `dagster-sling` 0.29.27, Snowflake connections defined with `connection_string` also identify Dagster as the partner application when `application` is unset.

### Snowflake dependency minimums

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

`dagster-snowflake` 0.29.28 requires `snowflake-snowpark-python>=1.37.0` and `snowflake-connector-python>=3.14.0`. Older Snowpark releases fail to import with setuptools 82 or newer.

### Delta Lake integration changes

*Attribution: 1.10.0.*

The Polars I/O manager requires `deltalake>=0.25.0` from 1.10.5, and `PolarsDeltaIOManager` writes with the Rust engine by default. From 1.10.16, supply a string for the `dagster-deltalake` `ClientConfig.timeout` property.

### ClickHouse integration

*Attribution: 1.13.0.*

From 1.13.3, `dagster-clickhouse` provides native ClickHouse integration with resources and components. The `dagster-clickhouse-pandas` and `dagster-clickhouse-polars` packages provide DataFrame I/O managers.

### Declarative cloud resources

*Attribution: 1.12.0.*

The AWS integration adds YAML components for its resources in 1.12.12. From 1.12.19, use `AzureBlobStorageResourceComponent`, `ADLS2ResourceComponent`, `BigQueryResourceComponent`, `GCSResourceComponent`, `GCSFileManagerResourceComponent`, or `DataprocResourceComponent` for their respective resources.

### Legacy GCS resource returns the client

*Attribution: upgrade-guide.*

From 0.8.3, `gcs_resource` returns the storage client directly. With the resource bound as `gcs`, replace `context.resources.gcs.client` with `context.resources.gcs`.

## Data quality, sync, notifications, and notebooks

### Great Expectations validation factory

*Attribution: 1.10.0-guide.*

From 1.9, `dagster-ge` requires `great_expectations>=0.17.15`. Update calls to `ge_validation_op_factory` to use the former `ge_validation_op_factory_v3` signature.

### Soda Core asset checks

*Attribution: 1.13.0.*

From 1.13.4, install the preview `dagster-soda` library to run Soda Core data quality checks with `SodaScanComponent`.

### Census and Polytomic components

*Attribution: 1.12.0.*

Use `CensusComponent` from 1.12.2 to sync Census connections through Dagster assets. Use `PolytomicComponent` from 1.12.13 to represent bulk sync schemas as external assets.

### Power Automate messages

*Attribution: 1.10.0.*

`dagster-msteams` can send Adaptive Card messages to Power Automate flows.

### Dagstermill notebook requirements

*Attribution: 1.13.0.*

From 1.13.5, `dagstermill` requires `papermill>=2.0.0` and gives notebook kernels 120 seconds to start by default.
