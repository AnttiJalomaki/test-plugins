# SPI and Plugin Development

Load the sections relevant to the task. Batch attributions identify when each change applies; related migrations keep their earlier and later behavior together.

## Connector lifecycle, discovery, and event listeners

### Connector event listener SPI removal (469)

Connector plugins must remove their `Connector.getEventListeners()` overrides. Connector-level event listeners were removed from the SPI.

### Connector memory requirement SPI removal (471)

Remove overrides of `Connector.getInitialMemoryRequirement()` when updating a connector plugin to SPI 471.

### Event listener SPI removals (477)

Remove `EventListener.splitCompleted` overrides and migrate consumers off `totalBytes` and `totalRows` in `io.trino.spi.eventlistener.QueryStatistics`.

### Node discovery SPI (477)

Replace the deprecated `NodeManager.getCurrentNode` with `ConnectorContext.getCurrentNode`. Remove uses of `NodeManager.getEnvironment`, which was removed.

### Other SPI removals (477)

Remove references to the unused SPI `CatalogHandle` class and the `@Experimental` annotation.

### Connector shutdown SPI (478)

Provide a `Connector.shutdown()` implementation when building against SPI 478. The interface no longer supplies a default implementation.

## Column metadata and materialized views

### Column addition SPI (472)

Connector plugins must use `ConnectorMetadata.addColumn(ConnectorSession, ConnectorTableHandle, ColumnMetadata, ColumnPosition)`. The deprecated three-argument overload was removed.

### Materialized view refresh SPI (477)

Update `ConnectorMetadata.beginRefreshMaterializedView` and `ConnectorMetadata.finishRefreshMaterializedView` implementations to omit table handles from other catalogs. Remove overrides of `ConnectorMetadata.refreshMaterializedView` and migrate away from the deprecated `ConnectorMetadata.delegateMaterializedViewRefreshToConnector`.

### Column defaults in SPI metadata copies (479)

`ColumnMetadata.builderFrom` preserves the original column's default value.

### SPI materialized view freshness (480)

Use `MaterializedViewFreshness#getLastKnownFreshTime` in place of the deprecated `getLastFreshTime`.

### SPI column metadata (480)

Handle `ColumnMetadata.comment` and `ColumnMetadata.extraInfo` as `Optional<String>`.

### Iceberg write summaries and SPI return type (2026-10-trino-release-notes)

Iceberg includes the commit summary in event listener output metadata for `MERGE`, `UPDATE`, and `DELETE`. Connector implementations must update `ConnectorMetadata.finishMerge()` to return `Optional<ConnectorOutputMetadata>`. [#30934](https://github.com/trinodb/trino/issues/30934)

## Pages, providers, and memory accounting

### Page-source migration and removal

**473 — Connector page-source SPI.**

Implement `ConnectorPageSource.getNextSourcePage()` to return a `SourcePage`. `ConnectorPageSource.getNextPage()` is deprecated for removal.

**477 — Page-source SPI removal.**

Remove implementations of the deprecated `ConnectorPageSource.getNextPage()` method when updating to SPI 477.

### Page source memory accounting SPI (482)

Connector page sources can report their memory usage through the engine-provided `MemoryContext`.

### Removed provider SPI methods (482)

Update implementations that relied on deprecated methods of `ConnectorPageSourceProvider`, `ConnectorPageSinkProvider`, or `TableFunctionProcessorProvider`. Those methods were removed in this release.

### SPI page provider memory accounting (2026-10-trino-release-notes)

Report memory shared by page sources through the `MemoryContext` parameter passed to `ConnectorPageSourceProviderFactory.createPageSourceProvider()`. `ConnectorPageSourceProvider.getMemoryUsage()` was removed, and `ConnectorPageSinkProvider.createMergeSink()` now requires a `MemoryContext`. [#29955](https://github.com/trinodb/trino/issues/29955) [#29956](https://github.com/trinodb/trino/issues/29956)

## Blocks and type representations

### `LazyBlock` SPI removal (475)

`LazyBlock` was removed from the connector SPI.

### Block size estimation in the SPI (476)

`Block.getSizeInBytes()` returns an estimate of the full data size of the block.

### Type value access SPI (477)

Drop the `ConnectorSession` parameter when calling or implementing `Type.getObjectValue`.

### Type append deprecation and removed Type methods

**478 — Type append SPI.**

`io.trino.spi.type.Type.appendTo` is deprecated.

**481 — Removed `Type` SPI methods.**

Update connector implementations and callers that use `Type.getObject` or `Type.appendTo`. Both methods were removed from the `Type` interface.

### Non-callback SPI block entry builders (479)

`RowBlockBuilder` and `ArrayBlockBuilder` support building entries without an entry-writing callback.

### SPI type parameters (480)

Replace `TypeSignatureParameter` with `TypeParameter` and migrate away from `ParameterKind` to `TypeParameter.Type`, `TypeParameter.Numeric`, and `TypeParameter.Variable`. Replace `NamedType`, `NamedTypeSignature`, and `NamedTypeParameter` with `TypeParameter.Type`.

### Raw block access (483)

All SPI block types expose raw array and offset accessors.

### Block validity bitmaps (483)

The block SPI now uses bit-packed validity bitmaps for nulls. Update plugins that construct blocks directly to use the bitmap representation or the block builder API.

### SPI block types (2026-10-trino-release-notes)

Update direct `BooleanType` block access and construction from `ByteArrayBlock` to `BitArrayBlock`. `DictionaryBlock.compact()` and `compactRelatedBlocks()` now return `Block` and may return a simpler representation. [#30299](https://github.com/trinodb/trino/issues/30299) [#30536](https://github.com/trinodb/trino/issues/30536)

### SPI JSON and interval representations (2026-10-trino-release-notes)

Replace `Slice` with `io.trino.json.Json` in plugins that use native JSON values. Day-time intervals use microseconds, and plugins must recompile for the changed values of `StandardTypes.INTERVAL_DAY_TO_SECOND` and `StandardTypes.INTERVAL_YEAR_TO_MONTH`. [#30341](https://github.com/trinodb/trino/issues/30341) [#6754](https://github.com/trinodb/trino/issues/6754)

## Splits, predicates, and expression pushdown

### Split information SPI (478)

Remove calls to and overrides of `ConnectorSplit.getSplitInfo` when updating to SPI 478. The deprecated method has been removed.

### `COALESCE` pushdown (481)

The connector SPI supports pushing down `COALESCE` expressions. The PostgreSQL connector can evaluate these expressions in the underlying database.

### Lambda pushdown SPI (482)

Connector expression pushdown supports lambda expressions.

### Dynamic filter SPI (482)

Update `ConnectorSplitManager.getSplits` to receive the set of dynamic filter columns in place of `DynamicFilter`. `ConnectorSplitSource.getNextBatch` receives the current predicate in a `DynamicFilterSnapshot`.

### Partition and split pruning SPI (482)

Use `ConnectorExpressionEvaluator` for expression evaluation during partition and split pruning. The predicate was removed from `Constraint`.

## Functions, access control, and cache plugins

### SPI access checks for table branches (481)

Account for the new `tableBranch` parameter when implementing table-level `ConnectorAccessControl.checkCanXxx` methods.

### Scalar method SPI (482)

Use `@StaticMethod` to register a scalar function on a named type as `T::method(args)` and `@InstanceMethod` to register one on its receiver as `expr.method(args)`.

### Connector table function descriptions (482-update-2)

Connector authors can supply an optional description for a table function through the SPI. [#29830](https://github.com/trinodb/trino/issues/29830)

### SPI security principal migration (2026-10-trino-release-notes)

Use `TrinoPrincipal.getPrincipalName()` to preserve user name case because `getName()` is deprecated. `TrinoPrincipal` and `RoleGrant` no longer support JSON serialization. [#30567](https://github.com/trinodb/trino/issues/30567) [#30610](https://github.com/trinodb/trino/issues/30610)

### SPI cache plugins (2026-10-trino-release-notes)

Plugins can provide file caching for connectors through the blob cache manager SPI. [#29184](https://github.com/trinodb/trino/issues/29184)
