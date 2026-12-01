# Catalog, assets, and search

## Asset compatibility, storage, and delivery

### Asset MIME allow-lists

*Source: `official-changelog-2025-current`; `2026-09-vendure-core-release-notes`.*

The `file-type` update to `^21.3.1` fixes a file parsing denial of service and changes four MIME types. In explicit `assetOptions.permittedFileTypes` entries, replace `audio/x-flac` with `audio/flac`, `video/x-matroska` with `video/matroska`, `application/x-apache-arrow` with `application/vnd.apache.arrow.file`, and `application/x-parquet` with `application/vnd.apache.parquet` to keep those uploads working.

Version 3.7.3 ships `file-type` `^21.3.1` in both core and the asset server plugin.

### Asset translation migration

*Source: `official-changelog-2025-current`.*

Use `migrateAssetTranslationData()` when migrating existing asset translations for the 3.6 upgrade. Version 3.6.4 skips the asset translation migration on an empty database.

### Asset storage and uploads

*Source: `official-changelog-2025-current`.*

From 3.6.0, an `AssetStorageStrategy` can specify encoding. Version 3.6.5 accepts SVGs previously rejected by content-type validation, and 3.7.1 saves and serves assets with their correct `Content-Type`.

### Asset response headers

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The asset server adds `X-Content-Type-Options: nosniff` and `Content-Security-Policy` to every asset response, and sends SVG, HTML, and XML as `Content-Disposition: attachment`. Link directly for a download or embed SVG with `<img src>` to display it on a page.

### Resized SVG assets

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

When no `format` is specified, the Asset Server Plugin caches resized SVGs with a `.png` filename and serves them as `image/png`.

### Channel context for streamed assets

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Creating an asset from a file stream uses the default channel context.

### Asset translations on creation

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`createAssets` returns translated asset fields such as `name` when the input supplies `translations` and omits custom fields.

### Channel-scoped asset updates

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, editing assets on a Product, ProductVariant, or Collection preserves assets assigned to other channels, including a featured asset that belongs to another channel.

## Product options, facets, and channels

### Shared product options

*Source: `official-changelog-2025-current`.*

From 3.6.0, `ProductOptionGroup` and `ProductOption` are shared and channel-aware. CSV imports support shared groups, and the Dashboard manages groups on a dedicated page.

### Catalog channel assignment

*Source: `official-changelog-2025-current`.*

In 3.6.1, `assignProductsToChannel` assigns the product entity itself to the channel. Version 3.7.1 also assigns facets to the channel on product CSV re-import, and 3.7.2 assigns newly created variants to all channels of the parent product.

### Channel assignment of variant options

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, `assignProductVariantsToChannel` also assigns the associated product options and option groups so `ProductOption.group` resolves in the target channel. Product assignment skips soft-deleted options, and `createProductVariants` and `updateProductVariants` reject their IDs.

### Admin facet value operations

*Source: `official-changelog-2025-current`.*

From 3.4.0, the Admin API supports looking up a single value with `facetValue` and creating or updating individual facet values directly.

### Root collection channel

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, the root Collection is created only in the default channel, even if the first request after startup uses a different channel.

## Stock writes, allocation, and concurrency

### Channel stock writes

*Source: `official-changelog-2025-current`.*

Version 3.6.5 seeds a `StockLevel` on variant channel assignment and limits Dashboard variant updates to the stock levels the operator edited. In 3.7.2, numeric `stockOnHand` goes to the active channel's stock location, and the Dashboard supports transferring stock when deleting a location.

### Stock allocation and shortfalls

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `DefaultStockLocationStrategy` caps allocations at the sum of `stockOnHand - stockAllocated - outOfStockThreshold` across stock locations. Subscribe to `StockShortfallEvent` to backorder, refund, or notify when an order receives only part of its requested allocation or none at all.

### Stock row locks and absolute updates

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, the saleable-stock check and allocation lock `StockLevel` rows, with unlocked reads and one warning per process on SQLite and SQL.js. `StockMovementService.adjustProductVariantStock()` uses its own transaction and a locked read so that concurrent absolute updates store the later value.

### Custom stock strategies

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, overrides of `BaseStockLocationStrategy.init()` must call `super.init(injector)`, and `StockAllocationStrategy.shouldAllocateStock()` must be deterministic and side-effect-free because it can run multiple times per transition. Custom strategies can use `StockLevelService.lockStockLevelsForVariants()`, `StockLevelService.getLockedStockLevelsForVariant()`, and `StockLevelLockOptions` to use the core locking mechanism.

## Search and collection indexing

### Search and list filters

*Source: `official-changelog-2025-current`.*

From 3.6.0, the default search plugin accepts `collectionIds` and `collectionSlugs`, and from 3.4.0 the Elasticsearch plugin supports `groupBySKU` for multi-vendor search. The 3.5.0 tax-rate list supports filters on `zoneId` and `categoryId`.

### SQLite search currency

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

SQLite search results now use the request currency when filtering the search index.

### Collection filter job timing

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The `apply-collection-filters` job is queued after the collection transaction commits, so the worker can read the committed collection.

### Bulk variant search indexing

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The default search index now includes every variant passed to `updateVariantsById` or `updateVariants`. This fixes incomplete search results after adding more than 50 variants to a collection in one update.
