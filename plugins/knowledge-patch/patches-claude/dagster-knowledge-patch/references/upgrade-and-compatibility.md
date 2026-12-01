# Upgrade and Compatibility

## Removed APIs and lifecycle changes

### External asset helpers removed

*Attribution: 1.13-upgrade.*

`external_asset_from_spec` and `external_assets_from_specs` were removed. Pass specs directly to `Definitions`, or build an `AssetsDefinition` from the specs if you need an asset definition object.

```python
from dagster import AssetSpec, Definitions

defs = Definitions(assets=[AssetSpec("upstream")])
```

### Asset dependencies require a sequence

*Attribution: 1.13-upgrade.*

Wrap a single `AssetKey` passed to `deps` in a sequence. Use `AssetDep` for dependencies that need configuration such as a partition mapping.

```python
from dagster import AssetDep, asset

@asset(deps=[AssetDep("upstream")])
def downstream():
    ...
```

### Asset spec resolver

*Attribution: 1.13-upgrade.*

`Definitions.get_all_asset_specs()` was removed. Use `defs.resolve_all_asset_specs()` to retrieve the resolved specs.

### Observable source asset arguments

*Attribution: 1.13-upgrade.*

`@observable_source_asset` no longer accepts `legacy_freshness_policy` or `auto_observe_interval_minutes`. Configure automation with `automation_condition=` or use a schedule or sensor.

### Legacy freshness arguments on asset definitions and loaders

*Attribution: 1.13-upgrade.*

`AssetsDefinition` drops `legacy_freshness_policies_by_output_name`, and `AssetOut`, `load_assets_from_modules`, `load_assets_from_current_module`, `load_assets_from_package_module`, and `load_assets_from_package_name` drop `legacy_freshness_policy`. Replace those legacy settings with freshness checks or automation conditions.

### API lifecycle decorators

*Attribution: 1.10.0.*

Replace `@experimental` with `@preview` or `@beta`. The lifecycle also includes `@superseded`, with corresponding annotations and warnings.

### Asset and op context types

*Attribution: 1.10.0-guide.*

In 1.9, `AssetExecutionContext` stopped inheriting from `OpExecutionContext`, so `isinstance(context, OpExecutionContext)` no longer matches an asset context. Use `AssetExecutionContext | OpExecutionContext` to annotate helpers that accept both.

### Op job memoization removed

*Attribution: upgrade-guide.*

Dagster 1.8 removes `MemoizableIOManager`, `VersionStrategy`, `SourceHashVersionStrategy`, `OpVersionContext`, `ResourceVersionContext`, and `MEMOIZED_RUN_TAG`. Use asset `code_version`, data versions, and automation conditions for version-aware execution.

### Remote step launchers

*Attribution: 1.10.0-guide.*

In 1.9, `DataBricksPysparkStepLauncher`, `EmrPySparkStepLauncher`, and custom `StepLauncher` subclasses were deprecated for removal in 2.0. Use Dagster Pipes to launch and observe external compute.

### Integration package support

*Attribution: 1.10.0.*

`dagster-blueprints` was removed, and `dagster-sdf` moved to community support.

## Runtime and dependency compatibility

### Python 3.11 minimum

*Attribution: 2026-11-dagster-io-dagster-release-notes.*

Dagster 1.13.30 requires Python 3.11 or later. Dagster+ Serverless stops publishing Python 3.10 base images, and existing Python 3.10 PEX code locations continue running on the last Python 3.10 base image.

### Python compatibility

*Attribution: 1.12.0.*

From 1.12.2, Dagster requires Python 3.10 or later. `dg plus deploy` supports Python 3.13 and 3.14 from 1.12.8, and core and most libraries support 3.14 from 1.12.9.

### Python and Pydantic requirements

*Attribution: upgrade-guide.*

Dagster 1.9 drops Python 3.8 support and requires `pydantic>=2`. Upgrade both in environments that still use Python 3.8 and Pydantic 1.

### Runtime and integration dependencies

*Attribution: 1.11.0.*

`dagster` supports Python 3.13 from 1.11.2, includes `tzdata` from 1.11.7, supports Protobuf 6.x from 1.11.8, and drops the `click<8.2` cap in 1.11.14. `dagster-pandera` adds Pandera 0.24.0 support and drops 0.23.1 and earlier, and `dagster-deltalake` and `dagster-deltalake-polars` require `deltalake>=1.0.0` from 1.11.13.

### Protobuf 7 support

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

Dagster 1.13.28 supports Protobuf 7.

### Kubernetes client 37 support

*Attribution: 2026-10-dagster-io-dagster-release-notes.*

`dagster-k8s` 0.29.28 supports version 37 of the `kubernetes` client.

### Airlift Python support

*Attribution: 1.13.0.*

From 1.13.7, `dagster-airlift` supports Python 3.12, 3.13, and 3.14.

### Yanked webserver release

*Attribution: 1.12.0.*

Use 1.12.17 or later in the 1.12 series if upgrading past 1.12.15. The yanked 1.12.16 release omitted the UI from the published `dagster-webserver` package.
