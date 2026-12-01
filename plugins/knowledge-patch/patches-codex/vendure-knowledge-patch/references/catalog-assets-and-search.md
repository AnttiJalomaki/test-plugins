# Catalog, Assets, and Search

## Catalog entities and channel assignment

### Shared product options [^o]

From 3.6.0, `ProductOptionGroup` and `ProductOption` are shared and channel-aware. CSV imports support shared groups, and the Dashboard manages groups on a dedicated page.

### Catalog channel assignment [^o]

In 3.6.1, `assignProductsToChannel` assigns the product entity itself to the channel. Version 3.7.1 also assigns facets to the channel on product CSV re-import, and 3.7.2 assigns newly created variants to all channels of the parent product.

### Channel assignment of variant options [^t]

In 3.8.1, `assignProductVariantsToChannel` also assigns the associated product options and option groups so `ProductOption.group` resolves in the target channel. Product assignment skips soft-deleted options, and `createProductVariants` and `updateProductVariants` reject their IDs.

### Root collection channel [^t]

In 3.8.1, the root Collection is created only in the default channel, even if the first request after startup uses a different channel.

### Admin facet value operations [^o]

From 3.4.0, the Admin API supports looking up a single value with `facetValue` and creating or updating individual facet values directly.

### Channel-scoped asset updates [^t]

In 3.8.1, editing assets on a Product, ProductVariant, or Collection preserves assets assigned to other channels, including a featured asset that belongs to another channel.

## Stock allocation and updates

### Channel stock writes [^o]

Version 3.6.5 seeds a `StockLevel` on variant channel assignment and limits Dashboard variant updates to the stock levels the operator edited. In 3.7.2, numeric `stockOnHand` goes to the active channel's stock location, and the Dashboard supports transferring stock when deleting a location.

### Stock allocation and shortfalls [^t]

In 3.7.4, `DefaultStockLocationStrategy` caps allocations at the sum of `stockOnHand - stockAllocated - outOfStockThreshold` across stock locations. Subscribe to `StockShortfallEvent` to backorder, refund, or notify when an order receives only part of its requested allocation or none at all.

### Stock row locks and absolute updates [^t]

In 3.7.4, the saleable-stock check and allocation lock `StockLevel` rows, with unlocked reads and one warning per process on SQLite and SQL.js. `StockMovementService.adjustProductVariantStock()` uses its own transaction and a locked read so that concurrent absolute updates store the later value.

### Custom stock strategies [^t]

In 3.7.4, overrides of `BaseStockLocationStrategy.init()` must call `super.init(injector)`, and `StockAllocationStrategy.shouldAllocateStock()` must be deterministic and side-effect-free because it can run multiple times per transition. Custom strategies can use `StockLevelService.lockStockLevelsForVariants()`, `StockLevelService.getLockedStockLevelsForVariant()`, and `StockLevelLockOptions` to use the core locking mechanism.

## Asset uploads, headers, and translations

### Asset MIME allow-lists [^o] [^s]

The `file-type` update to `^21.3.1` fixes a file parsing denial of service and changes four MIME types. In explicit `assetOptions.permittedFileTypes` entries, replace `audio/x-flac` with `audio/flac`, `video/x-matroska` with `video/matroska`, `application/x-apache-arrow` with `application/vnd.apache.arrow.file`, and `application/x-parquet` with `application/vnd.apache.parquet` to keep those uploads working. The update was initially described as unreleased; version 3.7.3 ships `file-type` `^21.3.1` in both core and the asset server plugin.

### Asset storage and uploads [^o]

From 3.6.0, an `AssetStorageStrategy` can specify encoding. Version 3.6.5 accepts SVGs previously rejected by content-type validation, and 3.7.1 saves and serves assets with their correct `Content-Type`.

### Asset response headers [^s]

The asset server adds `X-Content-Type-Options: nosniff` and `Content-Security-Policy` to every asset response, and sends SVG, HTML, and XML as `Content-Disposition: attachment`. Link directly for a download or embed SVG with `<img src>` to display it on a page.

### Channel context for streamed assets [^s]

Creating an asset from a file stream uses the default channel context.

### Asset translation migration [^o]

Use `migrateAssetTranslationData()` when migrating existing asset translations for the 3.6 upgrade. Version 3.6.4 skips the asset translation migration on an empty database.

### Asset translations on creation [^n]

`createAssets` returns translated asset fields such as `name` when the input supplies `translations` and omits custom fields.

### Resized SVG assets [^n]

When no `format` is specified, the Asset Server Plugin caches resized SVGs with a `.png` filename and serves them as `image/png`.

## Search and collection indexing

### Search and list filters [^o]

From 3.6.0, the default search plugin accepts `collectionIds` and `collectionSlugs`, and from 3.4.0 the Elasticsearch plugin supports `groupBySKU` for multi-vendor search. The 3.5.0 tax-rate list supports filters on `zoneId` and `categoryId`.

### SQLite search currency [^s]

SQLite search results now use the request currency when filtering the search index.

### Bulk variant search indexing [^n]

The default search index now includes every variant passed to `updateVariantsById` or `updateVariants`. This fixes incomplete search results after adding more than 50 variants to a collection in one update.

### Collection filter job timing [^s]

The `apply-collection-filters` job is queued after the collection transaction commits, so the worker can read the committed collection.

[^o]: Source: `official-changelog-2025-current`. Versions are stated in the individual guidance.
[^s]: Source: `2026-09-vendure-core-release-notes` (3.7.3).
[^t]: Source: `2026-10-vendure-core-release-notes`. Version-specific guidance identifies 3.7.4 or 3.8.1 where supplied.
[^n]: Source: `2026-11-vendure-core-release-notes` (3.8.2).
