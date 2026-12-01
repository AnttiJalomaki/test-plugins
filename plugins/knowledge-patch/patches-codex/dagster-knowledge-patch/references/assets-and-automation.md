# Assets and automation

## Asset values, hooks, and virtual assets

### Values from materialization results

Pass `value` to `MaterializeResult` to invoke the asset's I/O manager, and use `MaterializeResult[T]` to annotate the value type.

```python
from dagster import MaterializeResult, asset

@asset
def daily_sales() -> MaterializeResult[int]:
    return MaterializeResult(value=42)
```

*Source: `1.11.0`.*

### Loading dependency values on demand

From 1.11.3, declare an upstream asset in `deps` and use `AssetExecutionContext.load_asset_value` to load its value from its I/O manager inside the asset function.

```python
from dagster import AssetExecutionContext, AssetKey, asset

@asset(deps=[daily_sales])
def doubled_sales(context: AssetExecutionContext) -> int:
    return context.load_asset_value(AssetKey("daily_sales")) * 2
```

*Source: `1.11.0`.*

### Asset-level hooks

Pass success or failure hooks through `@asset(hooks={on_failure})` to attach them to an individual asset.

*Source: `1.11.0`.*

### Virtual assets

Set `is_virtual=True` on `AssetSpec` or `@asset` to model a view or other derived asset that reflects upstream changes without its own materialization. The preview supports staleness calculations, execution planning, and declarative automation. For dbt views, opt in with `DagsterDbtTranslatorSettings(enable_dbt_views_as_virtual_assets=True)`.

```python
from dagster import AssetSpec, Definitions

defs = Definitions(assets=[
    AssetSpec("sales"),
    AssetSpec("sales_view", deps=["sales"], is_virtual=True),
])
```

*Source: `1.13.0`.*

## Selections, groups, and kinds

### External assets in selections

Replace `include_sources` with `include_external_assets` across the `AssetSelection` APIs. For example, `AssetSelection.all(include_external_assets=True)` includes external assets.

*Source: `1.10.0`.*

### Unified selection expressions

Asset selections can combine lineage traversal, attribute filters, and Boolean operators across the Asset Catalog, alerts, insights, saved selections, and component YAML. A run's Gantt view has analogous op selection, and from 1.11.12 job and automation selections support `*` when searching across code locations.

*Source: `1.11.0`.*

### Asset selection by job, automation, and asset type

From 1.13.1, use selectors such as `job:daily_sales`, `sensor:sales_ingest`, `schedule:nightly`, and `automation_type:schedule` or `automation_type:sensor`. From 1.13.4, schedule and sensor selectors also match assets in targeted jobs. From 1.13.9, use `is:external` or `is:materializable` to filter by asset type.

*Source: `1.13.0`.*

### Selection by partition definition type

From 1.12.21, use an asset selection such as `partitions:"static"` to select assets by their partition definition type.

*Source: `1.12.0`.*

### Hierarchical asset groups

From 1.13.9, use slash-delimited groups such as `group_name="marketing/ads"` to show nested groups in the asset graph. Select a hierarchy with a wildcard such as `group:"marketing/*"`.

*Source: `1.13.0`.*

### Asset kind limit

From 1.12.7, an asset can have up to ten kinds. The previous limit was three.

*Source: `1.12.0`.*

## Asset checks and blocking behavior

### Check evaluations from ops

From 1.10.6, an op can yield `AssetCheckEvaluation` to record an asset check outside an asset context. An op using `DbtCliResource.cli(...)` can also yield these evaluations when checks are included in the dbt asset lineage.

*Source: `1.10.0`.*

### Blocking results, omitted outputs, and missing results

In 1.10.20, `AssetCheckSpec(blocking=True)` became public. A blocking failure can stop dependent work while the same step continues to emit independent materializations and check results. Return from the compute function after emitting the failure if the step itself should stop.

*Source: `1.10.0`.*

From 1.11.11, downstream steps stay skipped when a `skippable=True` asset omits its output, even if it emits a blocking check result.

*Source: `1.11.0`.*

From 1.13.6, downstream assets can proceed if a blocking check emits no result, such as a dbt test omitted by cautious indirect selection. A failed blocking check fails the step and run.

*Source: `1.13.0`.*

### Schedule requests for asset checks

From 1.11.4, a schedule can return a `RunRequest` that selects a subset of asset checks.

*Source: `1.11.0`.*

### Partition-aware asset checks

From 1.12.14, set `partitions_def` on `@asset_check` or `AssetCheckSpec` to run a check against a specific partition. Use the same partition definition as the target asset.

```python
from dagster import AssetCheckResult, DailyPartitionsDefinition, asset, asset_check

daily = DailyPartitionsDefinition(start_date="2025-01-01")

@asset(partitions_def=daily)
def sales():
    return 42

@asset_check(asset=sales, partitions_def=daily)
def sales_check():
    return AssetCheckResult(passed=True)
```

*Source: `1.12.0`.*

### Independent automation for partitioned checks

From 1.13.12, a partitioned asset check with its own automation condition can be requested on a tick that omits materializing the checked asset.

*Source: `1.13.0`.*

### Asset check history after wipes

From 1.13.11, wiping an asset or its partitions also clears the corresponding asset check history.

*Source: `1.13.0`.*

## Automation conditions and evaluation history

### Incremental migration to automation conditions

In 1.8, `AutoMaterializePolicy` and `AutoMaterializeRule` are deprecated. Replace `auto_materialize_policy=` on `@asset` and `AssetSpec` with `automation_condition=`. Existing policies and new conditions can coexist while you migrate individual assets.

*Source: `upgrade-guide`.*

### Multi-asset sensor deprecation

The 1.9 guide deprecates `@multi_asset_sensor` for removal in 2.0. Use `AutomationCondition` for asset automation that can be expressed declaratively.

*Source: `upgrade-guide`.*

### Default asset automation sensor

From 1.8, each code location gets a `default_automation_condition_sensor` for `AutoMaterializePolicy` and `AutomationCondition` evaluations. Find evaluation history on the sensor page and keep the asset daemon running to process evaluations.

*Source: `1.13.0-guide`.*

### Automation conditions for data versions and run tags

Use `AutomationCondition.data_version_changed()` to trigger on data-version changes. From 1.10.6, `AutomationCondition.executed_with_tags()` filters updates by tags on the originating runs, with `tag_keys` filtering corrected in 1.10.10.

*Source: `1.10.0`.*

### Tag filters over new materializations

In 1.11.11, `AutomationCondition.all_new_updates_have_run_tags` and `AutomationCondition.any_new_update_has_run_tags` test the tags on all or any materializing runs since the previous tick. The 1.11.12 release adds `AutomationCondition.all_new_executed_with_tags` for filtering new materializations by run tag.

*Source: `1.11.0`.*

### Initial automation evaluation after partition changes

Changing an asset's partitions definition makes `AutomationCondition.initial_evaluation()` true for all its partitions. Editing the condition tree alone no longer triggers this reset.

*Source: `1.10.0`.*

### Freshness conditions

From 1.12.1, use `AutomationCondition.freshness_passed()`, `AutomationCondition.freshness_warned()`, or `AutomationCondition.freshness_failed()` to make freshness status part of an automation condition.

*Source: `1.12.0`.*

### Declarative automation for asset jobs

In preview, pass `automation_condition=` to `define_asset_job` to launch a single job run when the condition becomes true. Wrap an asset-level condition with `AutomationCondition.any_job_root_assets_match(...)` or `AutomationCondition.all_job_root_assets_match(...)` to control how many of the job's root assets must match, and view evaluations on the job's **Automation** tab.

```python
from dagster import AutomationCondition, Definitions, asset, define_asset_job

@asset
def daily_sales():
    return 42

job = define_asset_job(
    "refresh_sales",
    selection="daily_sales",
    automation_condition=AutomationCondition.any_job_root_assets_match(
        AutomationCondition.on_missing(),
    ),
)

defs = Definitions(assets=[daily_sales], jobs=[job])
```

*Source: `1.13.16`.*

### Automation sensor backfills

From 1.9, `AutomationConditionSensorDefinition` uses an asset’s `BackfillPolicy` when a tick requests multiple partitions of that asset. Set `allow_backfills=False` to keep issuing individual run requests, and use `target` in place of `asset_selection`.

```python
from dagster import AssetSelection, AutomationConditionSensorDefinition

sensor = AutomationConditionSensorDefinition(
    "automation_sensor",
    target=AssetSelection.assets("daily_sales"),
    allow_backfills=False,
)
```

*Source: `1.10.0-guide`.*

### History in automation evaluations

From 1.13.21, evaluations of `since`, `newly_true`, and `newly_missing` display the historical values that determined the result. Inspect the evaluation to see when a latch was set or reset, or how an operand changed between ticks.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Asset graph sync status

From 1.8, the asset graph no longer marks an asset **Unsynced** solely because a parent carries that label. Check the upstream assets when diagnosing stale data.

*Source: `upgrade-guide`.*

## Freshness evaluation

### Freshness daemon default

The `FreshnessDaemon` evaluates freshness policies by default. To disable it, set this in `dagster.yaml`.

```yaml
freshness:
  enabled: false
```

*Source: `1.12-upgrade`.*

### Freshness policies across code locations

From 1.13.21, a freshness policy appears in the asset catalog and is evaluated by the freshness daemon even when another code location defines the same asset without a policy.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

## Partition definitions, validation, and UI

### Partition mapping validation

`Definitions.validate_loadable` and `dagster definitions validate` now reject invalid partition mappings before a run launches. For example, a `TimeWindowPartitionMapping` between time-based partition definitions with different time zones fails validation.

*Source: `1.10.0`.*

### Calendar exclusions

From 1.11.8, pass `exclusions` to a time-window partitions definition to skip windows on a custom calendar.

*Source: `1.11.0`.*

### Multi-partition execution context

From 1.12.20, use `context.multi_partition_key` to get a `MultiPartitionKey` in a multi-partition run from an op, asset, or asset check.

*Source: `1.12.0`.*

### Invalid partition definitions and events

From 1.12.7, a backfill fails if a materialization supplies a partition key for an unpartitioned asset or omits the key for a partitioned asset. From 1.12.9, `dagster definitions validate` rejects time-window definitions that map multiple windows to the same partition key.

*Source: `1.12.0`.*

### Custom partition definitions

From 1.9, loading a `Definitions` object with a custom `PartitionsDefinition` subclass raises an error. Use a built-in partitions definition, such as `DynamicPartitionsDefinition` for keys maintained at runtime.

*Source: `1.10.0-guide`.*

### Ellipses in partition keys

From 0.14, partition keys cannot contain `...` because the UI uses it to delimit partition ranges.

*Source: `1.11.0-guide`.*

### Ranges of multidimensional partitions

From 1.7, `MultiPartitionsDefinition.get_partition_keys_in_range()` returns the Cartesian product of the keys within the requested range in each dimension. A single range of alphabetically sorted composite keys can produce different results.

*Source: `1.13.0-guide`.*

### Subsettable multi-assets with mixed partitions

From 1.13.24, Dagster can resolve a job selecting a `@multi_asset(can_subset=True)` with different partition definitions across its specs when an unselected dependency is converted to an external asset.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Wiping and deleting dynamic partitions

From 1.13.21, the Dagster+ action to wipe and delete dynamic partitions together also applies to multi-partitioned assets that use the dynamic partitions definition as a dimension.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Time partitions in the launch UI

From 1.13.25, the launch partition picker for a time-partitioned asset shows the most recent 90 days by default. Choose the option to show all partitions when launching an older partition.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## Job configuration and ownership

### Job defaults with partial run config

Dagster applies job-level config defaults when a run supplies only part of its config. Supply the values that the run needs to override and let omitted values come from the job defaults.

*Source: `1.13.0`.*

### Ownership on asset jobs and generated schedules

Set `owners` on `define_asset_job` from 1.13.3, with owner strings validated when the job is defined from 1.13.4. From 1.13.7, `build_schedule_from_partitioned_job` accepts its own `owners` argument. From 1.13.8, team owner names for jobs, schedules, and sensors can contain special characters.

*Source: `1.13.0`.*

## Backfill submission, retries, and status

### Backfill submission defaults

The backfill daemon accepts thread-pool settings in `dagster.yaml` from 1.10.15. From 1.10.19 it defaults to `use_threads=True` and `num_workers=4`, and the Helm chart supports configuring the pool.

*Source: `1.10.0`.*

### Backfill re-execution

Use Runs > Backfills to re-execute a backfill for the original partitions or use **Re-execute from failure** to target failed partitions in a new backfill. From 1.10.15, turn on **Enable retries from asset failure** in user settings to retry only failed or skipped assets when re-executing a run that targeted a multi-asset.

*Source: `1.10.0`.*

### Asset backfill run configuration

From 1.11.7, supply run config when launching an asset backfill. From 1.11.8, the config only needs to cover the selected assets.

*Source: `1.11.0`.*

### Asset backfill validation and cleanup

From 1.11.9, submitting a backfill for a non-subsettable multi-asset requires selecting all of its assets. From 1.11.11, a failing backfill cancels its in-progress runs before terminating.

*Source: `1.11.0`.*

### Job backfill retries

From 1.13.5, job backfills retry transient daemon errors, including an unreachable code server. Use `DAGSTER_MAX_BACKFILL_RETRIES` to configure the retry limit for job and asset backfills. Dagster falls back to `DAGSTER_MAX_ASSET_BACKFILL_RETRIES` if the new variable is unset.

*Source: `1.13.0`.*

### Asset backfill failure status

From 1.13.21, an asset backfill finishes as failed if all its runs have ended and any targeted partitions still lack a materialization status. When a run materializes some partitions and fails on others, the failed partitions also leave the in-progress state.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

## Sensor errors and run requests

### Step errors in run failure sensors

From 1.13.9, a run failure sensor's context exposes the originating step error when a step failure caused the run to fail.

*Source: `1.13.0`.*

### Oversized sensor run requests

From 1.13.26, a sensor tick fails if it requests a run larger than the instance's run size limit. The error names the offending run requests, which are omitted from tick history.

*Source: `2026-10-dagster-io-dagster-release-notes`.*
