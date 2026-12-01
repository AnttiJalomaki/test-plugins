# Upgrades and API migration

## Runtime requirements and API lifecycle

### Runtime and integration requirements

Dagster 1.9 drops Python 3.8 support and requires `pydantic>=2`. Upgrade both in environments that still use Python 3.8 and Pydantic 1.

*Source: `upgrade-guide`.*

`dagster` supports Python 3.13 from 1.11.2, includes `tzdata` from 1.11.7, supports Protobuf 6.x from 1.11.8, and drops the `click<8.2` cap in 1.11.14. `dagster-pandera` adds Pandera 0.24.0 support and drops 0.23.1 and earlier, and `dagster-deltalake` and `dagster-deltalake-polars` require `deltalake>=1.0.0` from 1.11.13.

*Source: `1.11.0`.*

From 1.12.2, Dagster requires Python 3.10 or later. `dg plus deploy` supports Python 3.13 and 3.14 from 1.12.8, and core and most libraries support 3.14 from 1.12.9.

*Source: `1.12.0`.*

Dagster 1.13.30 requires Python 3.11 or later. Dagster+ Serverless stops publishing Python 3.10 base images, and existing Python 3.10 PEX code locations continue running on the last Python 3.10 base image.

*Source: `2026-11-dagster-io-dagster-release-notes`.*

Dagster 1.13.28 supports Protobuf 7.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Yanked webserver release

Use 1.12.17 or later in the 1.12 series if upgrading past 1.12.15. The yanked 1.12.16 release omitted the UI from the published `dagster-webserver` package.

*Source: `1.12.0`.*

### Integration package support

`dagster-blueprints` was removed, and `dagster-sdf` moved to community support.

*Source: `1.10.0`.*

### API lifecycle decorators

Replace `@experimental` with `@preview` or `@beta`. The lifecycle also includes `@superseded`, with corresponding annotations and warnings.

*Source: `1.10.0`.*

## Definitions, dependencies, and external asset specs

### External asset helpers removed

`external_asset_from_spec` and `external_assets_from_specs` were removed. Pass specs directly to `Definitions`, or build an `AssetsDefinition` from the specs if you need an asset definition object.

```python
from dagster import AssetSpec, Definitions

defs = Definitions(assets=[AssetSpec("upstream")])
```

*Source: `1.13-upgrade`.*

### Asset dependencies require a sequence

Wrap a single `AssetKey` passed to `deps` in a sequence. Use `AssetDep` for dependencies that need configuration such as a partition mapping.

```python
from dagster import AssetDep, asset

@asset(deps=[AssetDep("upstream")])
def downstream():
    ...
```

*Source: `1.13-upgrade`.*

### Duplicate asset specifications

From 1.10.18, supplying different `AssetSpec` objects with the same key to asset definitions or `Definitions` emits a warning. Make the key unique or supply a single spec before upgrading to 1.11, where the conflict becomes an error.

*Source: `1.10.0`.*

### Transforming asset specs in Definitions

In 1.10.19, `Definitions.map_asset_specs` dropped its `selection` argument. Use `Definitions.map_resolved_asset_specs` to transform a selection.

```python
from dagster import AssetSelection

updated_defs = defs.map_resolved_asset_specs(
    lambda spec: spec.replace_attributes(group_name="reporting"),
    selection=AssetSelection.assets("daily_sales"),
)
```

*Source: `1.10.0`.*

### Definitions lookup and resolution

From 1.10.19, `Definitions.get_all_asset_specs()` returns specs only for assets supplied directly as `AssetSpec` or `AssetsDefinition` objects, and `get_assets_def()` returns a directly supplied definition without resolving it. `get_job_def()` warns when a job is unresolved or missing.

*Source: `1.10.0`.*

`Definitions.get_all_asset_specs()` was removed. Use `defs.resolve_all_asset_specs()` to retrieve the resolved specs.

*Source: `1.13-upgrade`.*

### Definitions validation at code location load

From 1.8, constructing `Definitions` can succeed even when definitions conflict or a resource dependency is missing. Dagster raises these errors when it loads the code location, and tests can surface them earlier with `Definitions.validate_loadable(defs)`.

*Source: `1.13.0-guide`.*

### I/O managers for external asset specs

When replacing a `SourceAsset` with an `AssetSpec` in 1.8 or later, carry over its I/O manager binding with the `dagster/io_manager_key` metadata entry.

```python
from dagster import AssetSpec

upstream = AssetSpec("upstream", metadata={"dagster/io_manager_key": "warehouse_io"})
```

*Source: `1.10.0-guide`.*

## Freshness API migration

### Freshness imports and legacy policy arguments

Use `from dagster.deprecated import FreshnessPolicy` to keep using the policy renamed `LegacyFreshnessPolicy`. The `freshness_policy` argument on `@asset` and `AssetSpec` now accepts the new policy type, and 1.11.14 adds support for that field to `ResolvedAssetSpec` and related resolvers.

*Source: `1.11.0`.*

In 1.11, pass an existing legacy policy with `legacy_freshness_policy=` in `@asset`, `@asset_check`, `AssetSpec.replace_attributes()`, `AssetSpec.merge_attributes()`, `AssetsDefinition.from_op()`, and `AssetsDefinition.from_graph()`. For policies keyed by output name, both `AssetsDefinition` factories renamed `freshness_policies_by_output_name=` to `legacy_freshness_policies_by_output_name=`.

```python
from dagster import AssetsDefinition

orders_asset = AssetsDefinition.from_op(
    orders_op,
    legacy_freshness_policies_by_output_name={"result": legacy_policy},
)
```

*Source: `1.11.0-guide`.*

Replace imports from `dagster.preview.freshness` with top-level `dagster` imports when upgrading to 1.12.

```python
from dagster import FreshnessPolicy, apply_freshness_policy
```

*Source: `1.12-upgrade`.*

`AssetsDefinition` drops `legacy_freshness_policies_by_output_name`, and `AssetOut`, `load_assets_from_modules`, `load_assets_from_current_module`, `load_assets_from_package_module`, and `load_assets_from_package_name` drop `legacy_freshness_policy`. Replace those legacy settings with freshness checks or automation conditions.

*Source: `1.13-upgrade`.*

### Legacy freshness configuration

Use `FreshnessPolicy` for new freshness definitions because the `build_*_freshness_checks` helpers are superseded. `DagsterDbtTranslator` and `DagsterSlingTranslator` removed `get_freshness_policy` and automatic loading of legacy policies from integration configuration.

*Source: `1.12.0`.*

### Observable source asset arguments

`@observable_source_asset` no longer accepts `legacy_freshness_policy` or `auto_observe_interval_minutes`. Configure automation with `automation_condition=` or use a schedule or sensor.

*Source: `1.13-upgrade`.*

## Resources, contexts, and callable annotations

### Async resource lifecycles

From 1.10.5, `ConfigurableResource` accepts an async generator for `yield_for_execution`. For direct invocation of code that uses such a resource, pass an `event_loop` to the context builder.

```python
from dagster import ConfigurableResource

class AsyncResource(ConfigurableResource):
    async def yield_for_execution(self, context):
        yield self
```

*Source: `1.10.0`.*

### Resource run property

From 1.10.14, read `context.run` on `InitResourceContext`. The former `context.dagster_run` property is deprecated.

*Source: `1.10.0`.*

### Configurable resource unions

From 1.11.14, `ConfigurableResource` fields accept union annotations such as `Foo | Bar`.

*Source: `1.11.0`.*

### Secret resource fields

From 1.12.7, mark a resource field with `dagster__is_secret` to hide its value in the UI.

```python
from dagster import ConfigurableResource
from pydantic import Field

class ApiResource(ConfigurableResource):
    api_token: str = Field(json_schema_extra={"dagster__is_secret": True})
```

*Source: `1.12.0`.*

### Resource defaults in Launchpad

From 1.12.18, select **Scaffold all default config** in Launchpad to view and edit optional resource defaults, which are now omitted from the initial editor contents.

*Source: `1.12.0`.*

### Asset and op context types

In 1.9, `AssetExecutionContext` stopped inheriting from `OpExecutionContext`, so `isinstance(context, OpExecutionContext)` no longer matches an asset context. Use `AssetExecutionContext | OpExecutionContext` to annotate helpers that accept both.

*Source: `1.10.0-guide`.*

### Abstract collection input annotations

From 1.13.4, op and asset inputs can use `typing.Mapping` and `typing.Sequence` annotations, for example `rows: Sequence[str]`.

*Source: `1.13.0`.*

### Custom signatures on callable objects

From 1.13.24, when a callable object provides `__signature__`, Dagster uses it to interpret annotated resource parameters for assets and sensors.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Output partition context properties

From 1.8, replace `OpExecutionContext.asset_partition_key_for_output()`, `asset_partition_keys_for_output()`, `asset_partition_key_range_for_output()`, and `asset_partitions_time_window_for_output()` with `context.partition_key`, `context.partition_keys`, `context.partition_key_range`, and `context.partition_time_window`, respectively.

*Source: `upgrade-guide`.*

### Standard datetimes in public APIs

From 1.8, values such as the bounds of `context.partition_time_window` are timezone-aware standard Python datetimes. Code that calls Pendulum methods can convert a bound first with `pendulum.instance(window_start)`.

*Source: `1.13.0-guide`.*

## I/O manager and versioning migration

### I/O manager calls for outputs typed as `None` or `Nothing`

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

*Source: `1.12.0-guide`.*

### Default job I/O manager from Definitions

From 1.3, a job that leaves `io_manager` unset in its own resource definitions uses the `io_manager` supplied to `Definitions` when one is present. `BindResourcesToJobs` has no effect after this change.

*Source: `1.13.0-guide`.*

### Op job memoization removed

Dagster 1.8 removes `MemoizableIOManager`, `VersionStrategy`, `SourceHashVersionStrategy`, `OpVersionContext`, `ResourceVersionContext`, and `MEMOIZED_RUN_TAG`. Use asset `code_version`, data versions, and automation conditions for version-aware execution.

*Source: `upgrade-guide`.*

### Filesystem and cloud I/O managers for assets

In 0.15, `fs_io_manager` replaces `fs_asset_io_manager` as the default for asset jobs and stores asset outputs under asset-key paths. Replace the removed `adls2_pickle_asset_io_manager`, `gcs_pickle_asset_io_manager`, and `s3_pickle_asset_io_manager` with the corresponding managers whose names end in `_pickle_io_manager`.

*Source: `upgrade-guide`.*

### Legacy intermediate storage configuration

In 0.10, migrate pipeline run config from top-level `storage` or `intermediate_storage` to an I/O manager. Bind `fs_io_manager` as the `io_manager` resource and place the filesystem base directory at `resources.io_manager.config.base_dir`.

*Source: `upgrade-guide`.*

## Run identifiers and historical asset events

### Custom run IDs must be UUIDs

From 1.7, run creation rejects a custom `run_id` that is not a UUID. Update tests and tooling that supply literal IDs.

*Source: `upgrade-guide`.*

### Run tag key requirements

From 1.7, use letters, digits, dashes, underscores, and periods in run tag keys. A key may have a slash-separated prefix, with a limit of 63 characters each for the prefix and main key.

*Source: `1.10.0-guide`.*

### Legacy asset-event serialization

Dagster 1.2 removes query support for asset events stored with the pre-0.9.19 asset-key format. Contact Dagster support for tooling to migrate those legacy events before relying on them in queries.

*Source: `1.12.0-guide`.*

### Recovering missing asset catalog entries

When upgrading directly from 0.9.22 or earlier to 0.11.0, assets that were never materialized on 0.9.16 or later can disappear from the catalog. Run `dagster instance reindex` or materialize the affected assets again to restore their entries while preserving their event history.

*Source: `1.12.0-guide`.*
