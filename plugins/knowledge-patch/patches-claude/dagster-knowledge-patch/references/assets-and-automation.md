# Assets and Automation

## Asset definitions, dependencies, and values

### Values from materialization results

*Attribution: 1.11.0.*

Pass `value` to `MaterializeResult` to invoke the asset's I/O manager, and use `MaterializeResult[T]` to annotate the value type.

```python
from dagster import MaterializeResult, asset

@asset
def daily_sales() -> MaterializeResult[int]:
    return MaterializeResult(value=42)
```

### Loading dependency values on demand

*Attribution: 1.11.0.*

From 1.11.3, declare an upstream asset in `deps` and use `AssetExecutionContext.load_asset_value` to load its value from its I/O manager inside the asset function.

```python
from dagster import AssetExecutionContext, AssetKey, asset

@asset(deps=[daily_sales])
def doubled_sales(context: AssetExecutionContext) -> int:
    return context.load_asset_value(AssetKey("daily_sales")) * 2
```

### Virtual assets

*Attribution: 1.13.0.*

Set `is_virtual=True` on `AssetSpec` or `@asset` to model a view or other derived asset that reflects upstream changes without its own materialization. The preview supports staleness calculations, execution planning, and declarative automation. For dbt views, opt in with `DagsterDbtTranslatorSettings(enable_dbt_views_as_virtual_assets=True)`.

```python
from dagster import AssetSpec, Definitions

defs = Definitions(assets=[
    AssetSpec("sales"),
    AssetSpec("sales_view", deps=["sales"], is_virtual=True),
])
```

### Abstract collection input annotations

*Attribution: 1.13.0.*

From 1.13.4, op and asset inputs can use `typing.Mapping` and `typing.Sequence` annotations, for example `rows: Sequence[str]`.

### Asset-level hooks

*Attribution: 1.11.0.*

Pass success or failure hooks through `@asset(hooks={on_failure})` to attach them to an individual asset.

### Asset kind limit

*Attribution: 1.12.0.*

From 1.12.7, an asset can have up to ten kinds. The previous limit was three.

### Hierarchical asset groups

*Attribution: 1.13.0.*

From 1.13.9, use slash-delimited groups such as `group_name="marketing/ads"` to show nested groups in the asset graph. Select a hierarchy with a wildcard such as `group:"marketing/*"`.

### Asset graph sync status

*Attribution: upgrade-guide.*

From 1.8, the asset graph no longer marks an asset **Unsynced** solely because a parent carries that label. Check the upstream assets when diagnosing stale data.

## Definition validation and transformation

### Definitions validation at code location load

*Attribution: 1.13.0-guide.*

From 1.8, constructing `Definitions` can succeed even when definitions conflict or a resource dependency is missing. Dagster raises these errors when it loads the code location, and tests can surface them earlier with `Definitions.validate_loadable(defs)`.

### Duplicate asset specifications

*Attribution: 1.10.0.*

From 1.10.18, supplying different `AssetSpec` objects with the same key to asset definitions or `Definitions` emits a warning. Make the key unique or supply a single spec before upgrading to 1.11, where the conflict becomes an error.

### Partition mapping validation

*Attribution: 1.10.0.*

`Definitions.validate_loadable` and `dagster definitions validate` now reject invalid partition mappings before a run launches. For example, a `TimeWindowPartitionMapping` between time-based partition definitions with different time zones fails validation.

### Transforming asset specs in Definitions

*Attribution: 1.10.0.*

In 1.10.19, `Definitions.map_asset_specs` dropped its `selection` argument. Use `Definitions.map_resolved_asset_specs` to transform a selection.

```python
from dagster import AssetSelection

updated_defs = defs.map_resolved_asset_specs(
    lambda spec: spec.replace_attributes(group_name="reporting"),
    selection=AssetSelection.assets("daily_sales"),
)
```

### Definitions lookup and resolution

*Attribution: 1.10.0.*

From 1.10.19, `Definitions.get_all_asset_specs()` returns specs only for assets supplied directly as `AssetSpec` or `AssetsDefinition` objects, and `get_assets_def()` returns a directly supplied definition without resolving it. `get_job_def()` warns when a job is unresolved or missing.

## Asset selections

### External assets in selections

*Attribution: 1.10.0.*

Replace `include_sources` with `include_external_assets` across the `AssetSelection` APIs. For example, `AssetSelection.all(include_external_assets=True)` includes external assets.

### Unified selection expressions

*Attribution: 1.11.0.*

Asset selections can combine lineage traversal, attribute filters, and Boolean operators across the Asset Catalog, alerts, insights, saved selections, and component YAML. A run's Gantt view has analogous op selection, and from 1.11.12 job and automation selections support `*` when searching across code locations.

### Selection by partition definition type

*Attribution: 1.12.0.*

From 1.12.21, use an asset selection such as `partitions:"static"` to select assets by their partition definition type.

### Asset selection by job, automation, and asset type

*Attribution: 1.13.0.*

From 1.13.1, use selectors such as `job:daily_sales`, `sensor:sales_ingest`, `schedule:nightly`, and `automation_type:schedule` or `automation_type:sensor`. From 1.13.4, schedule and sensor selectors also match assets in targeted jobs. From 1.13.9, use `is:external` or `is:materializable` to filter by asset type.

## Freshness policies and conditions

### Freshness policy migration

*Attribution: 1.11.0.*

Use `from dagster.deprecated import FreshnessPolicy` to keep using the policy renamed `LegacyFreshnessPolicy`. The `freshness_policy` argument on `@asset` and `AssetSpec` now accepts the new policy type, and 1.11.14 adds support for that field to `ResolvedAssetSpec` and related resolvers.

### Legacy freshness policy arguments

*Attribution: 1.11.0-guide.*

In 1.11, pass an existing legacy policy with `legacy_freshness_policy=` in `@asset`, `@asset_check`, `AssetSpec.replace_attributes()`, `AssetSpec.merge_attributes()`, `AssetsDefinition.from_op()`, and `AssetsDefinition.from_graph()`. For policies keyed by output name, both `AssetsDefinition` factories renamed `freshness_policies_by_output_name=` to `legacy_freshness_policies_by_output_name=`.

```python
from dagster import AssetsDefinition

orders_asset = AssetsDefinition.from_op(
    orders_op,
    legacy_freshness_policies_by_output_name={"result": legacy_policy},
)
```

### Freshness API imports

*Attribution: 1.12-upgrade.*

Replace imports from `dagster.preview.freshness` with top-level `dagster` imports when upgrading to 1.12.

```python
from dagster import FreshnessPolicy, apply_freshness_policy
```

### Legacy freshness configuration

*Attribution: 1.12.0.*

Use `FreshnessPolicy` for new freshness definitions because the `build_*_freshness_checks` helpers are superseded. `DagsterDbtTranslator` and `DagsterSlingTranslator` removed `get_freshness_policy` and automatic loading of legacy policies from integration configuration.

### Freshness daemon default

*Attribution: 1.12-upgrade.*

The `FreshnessDaemon` evaluates freshness policies by default. To disable it, set this in `dagster.yaml`.

```yaml
freshness:
  enabled: false
```

### Freshness conditions

*Attribution: 1.12.0.*

From 1.12.1, use `AutomationCondition.freshness_passed()`, `AutomationCondition.freshness_warned()`, or `AutomationCondition.freshness_failed()` to make freshness status part of an automation condition.

### Freshness policies across code locations

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.21, a freshness policy appears in the asset catalog and is evaluated by the freshness daemon even when another code location defines the same asset without a policy.

## Declarative automation and sensors

### Incremental migration to automation conditions

*Attribution: upgrade-guide.*

In 1.8, `AutoMaterializePolicy` and `AutoMaterializeRule` are deprecated. Replace `auto_materialize_policy=` on `@asset` and `AssetSpec` with `automation_condition=`. Existing policies and new conditions can coexist while you migrate individual assets.

### Default asset automation sensor

*Attribution: 1.13.0-guide.*

From 1.8, each code location gets a `default_automation_condition_sensor` for `AutoMaterializePolicy` and `AutomationCondition` evaluations. Find evaluation history on the sensor page and keep the asset daemon running to process evaluations.

### Multi-asset sensor deprecation

*Attribution: upgrade-guide.*

The 1.9 guide deprecates `@multi_asset_sensor` for removal in 2.0. Use `AutomationCondition` for asset automation that can be expressed declaratively.

### Automation conditions for data versions and run tags

*Attribution: 1.10.0.*

Use `AutomationCondition.data_version_changed()` to trigger on data-version changes. From 1.10.6, `AutomationCondition.executed_with_tags()` filters updates by tags on the originating runs, with `tag_keys` filtering corrected in 1.10.10.

### Tag filters over new materializations

*Attribution: 1.11.0.*

In 1.11.11, `AutomationCondition.all_new_updates_have_run_tags` and `AutomationCondition.any_new_update_has_run_tags` test the tags on all or any materializing runs since the previous tick. The 1.11.12 release adds `AutomationCondition.all_new_executed_with_tags` for filtering new materializations by run tag.

### Initial automation evaluation after partition changes

*Attribution: 1.10.0.*

Changing an asset's partitions definition makes `AutomationCondition.initial_evaluation()` true for all its partitions. Editing the condition tree alone no longer triggers this reset.

### Automation sensor backfills

*Attribution: 1.10.0-guide.*

From 1.9, `AutomationConditionSensorDefinition` uses an asset’s `BackfillPolicy` when a tick requests multiple partitions of that asset. Set `allow_backfills=False` to keep issuing individual run requests, and use `target` in place of `asset_selection`.

```python
from dagster import AssetSelection, AutomationConditionSensorDefinition

sensor = AutomationConditionSensorDefinition(
    "automation_sensor",
    target=AssetSelection.assets("daily_sales"),
    allow_backfills=False,
)
```

### Declarative automation for asset jobs

*Attribution: 1.13.16.*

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

### History in automation evaluations

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.21, evaluations of `since`, `newly_true`, and `newly_missing` display the historical values that determined the result. Inspect the evaluation to see when a latch was set or reset, or how an operand changed between ticks.

## Asset checks and execution dependencies

### Check evaluations from ops

*Attribution: 1.10.0.*

From 1.10.6, an op can yield `AssetCheckEvaluation` to record an asset check outside an asset context. An op using `DbtCliResource.cli(...)` can also yield these evaluations when checks are included in the dbt asset lineage.

### Blocking checks in multi-assets

*Attribution: 1.10.0.*

In 1.10.20, `AssetCheckSpec(blocking=True)` became public. A blocking failure can stop dependent work while the same step continues to emit independent materializations and check results. Return from the compute function after emitting the failure if the step itself should stop.

### Skipped assets with blocking checks

*Attribution: 1.11.0.*

From 1.11.11, downstream steps stay skipped when a `skippable=True` asset omits its output, even if it emits a blocking check result.

### Missing blocking check results

*Attribution: 1.13.0.*

From 1.13.6, downstream assets can proceed if a blocking check emits no result, such as a dbt test omitted by cautious indirect selection. A failed blocking check fails the step and run.

### Partition-aware asset checks

*Attribution: 1.12.0.*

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

### Independent automation for partitioned checks

*Attribution: 1.13.0.*

From 1.13.12, a partitioned asset check with its own automation condition can be requested on a tick that omits materializing the checked asset.

### Schedule requests for asset checks

*Attribution: 1.11.0.*

From 1.11.4, a schedule can return a `RunRequest` that selects a subset of asset checks.

## Partition definitions, keys, and history

### Custom partition definitions

*Attribution: 1.10.0-guide.*

From 1.9, loading a `Definitions` object with a custom `PartitionsDefinition` subclass raises an error. Use a built-in partitions definition, such as `DynamicPartitionsDefinition` for keys maintained at runtime.

### Calendar exclusions

*Attribution: 1.11.0.*

From 1.11.8, pass `exclusions` to a time-window partitions definition to skip windows on a custom calendar.

### Invalid partition definitions and events

*Attribution: 1.12.0.*

From 1.12.7, a backfill fails if a materialization supplies a partition key for an unpartitioned asset or omits the key for a partitioned asset. From 1.12.9, `dagster definitions validate` rejects time-window definitions that map multiple windows to the same partition key.

### Multi-partition execution context

*Attribution: 1.12.0.*

From 1.12.20, use `context.multi_partition_key` to get a `MultiPartitionKey` in a multi-partition run from an op, asset, or asset check.

### Output partition context properties

*Attribution: upgrade-guide.*

From 1.8, replace `OpExecutionContext.asset_partition_key_for_output()`, `asset_partition_keys_for_output()`, `asset_partition_key_range_for_output()`, and `asset_partitions_time_window_for_output()` with `context.partition_key`, `context.partition_keys`, `context.partition_key_range`, and `context.partition_time_window`, respectively.

### Standard datetimes in public APIs

*Attribution: 1.13.0-guide.*

From 1.8, values such as the bounds of `context.partition_time_window` are timezone-aware standard Python datetimes. Code that calls Pendulum methods can convert a bound first with `pendulum.instance(window_start)`.

### Ranges of multidimensional partitions

*Attribution: 1.13.0-guide.*

From 1.7, `MultiPartitionsDefinition.get_partition_keys_in_range()` returns the Cartesian product of the keys within the requested range in each dimension. A single range of alphabetically sorted composite keys can produce different results.

### Ellipses in partition keys

*Attribution: 1.11.0-guide.*

From 0.14, partition keys cannot contain `...` because the UI uses it to delimit partition ranges.

### Subsettable multi-assets with mixed partitions

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.24, Dagster can resolve a job selecting a `@multi_asset(can_subset=True)` with different partition definitions across its specs when an unselected dependency is converted to an external asset.

### Time partitions in the launch UI

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

From 1.13.25, the launch partition picker for a time-partitioned asset shows the most recent 90 days by default. Choose the option to show all partitions when launching an older partition.

### Asset check history after wipes

*Attribution: 1.13.0.*

From 1.13.11, wiping an asset or its partitions also clears the corresponding asset check history.

### Wiping and deleting dynamic partitions

*Attribution: 2026-09-dagster-io-dagster-release-notes.*

From 1.13.21, the Dagster+ action to wipe and delete dynamic partitions together also applies to multi-partitioned assets that use the dynamic partitions definition as a dimension.

## Job and schedule ownership

### Ownership on asset jobs and generated schedules

*Attribution: 1.13.0.*

Set `owners` on `define_asset_job` from 1.13.3, with owner strings validated when the job is defined from 1.13.4. From 1.13.7, `build_schedule_from_partitioned_job` accepts its own `owners` argument. From 1.13.8, team owner names for jobs, schedules, and sensors can contain special characters.
