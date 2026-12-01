# Media, Search, and Content

[Media uploads, access and file validation](#media-uploads-access-and-file-validation) | [Thumbnails and spatial viewers](#thumbnails-and-spatial-viewers) | [Search engines, indexing and ranking](#search-engines-indexing-and-ranking) | [Catalog listings, variants and dynamic groups](#catalog-listings-variants-and-dynamic-groups) | [Product exports and feeds](#product-exports-and-feeds) | [Translations and snippet storage](#translations-and-snippet-storage) | [CMS content, reviews and sanitization](#cms-content-reviews-and-sanitization)

## Media uploads, access and file validation

### Admin API media downloads

(6.7.13.0)

`GET /api/_action/media/{mediaId}/download` streams the binary or redirects to a download URL, depending on storage and download strategy. Use `GET /api/_action/media/{mediaId}/download/prepare` with `media:read` to determine whether to open an external URL or fetch an authenticated blob.

### Digital product upload restrictions

(6.7.13.0)

The Administration now reads effective private upload MIME metadata from `/api/_info/config`. Configure allowed extensions through `shopware.filesystem.private_allowed_extensions` or `MediaFileExtensionWhitelistEvent` to have the digital product upload UI honor them.

### GLB upload validation

(2026-11-shopware-shopware-release-notes-2)

Upload binary glTF 2.0 models with embedded buffers and images. Invalid containers and external buffer or image URIs fail with `CONTENT__MEDIA_INVALID_FILE`. Embedded `data:` URIs are accepted.

### Immutable media visibility

(2026-11-shopware-shopware-release-notes-3)

Set `media.private` when creating the media entity. Updates can resend the stored value, but changing visibility is rejected. The DAL `Immutable` flag now also enforces immutability for falsy values such as `false`, `0` and `''`.

### Media path and name writes

(2026-11-shopware-shopware-release-notes-3)

Use media upload actions or presigned uploads for files in shop storage. Admin API and Sync API writes of a relative path or `null` to `media.path` or `media_thumbnail.path` return HTTP 400 with `CONTENT__MEDIA_ILLEGAL_PATH`. Use a plain absolute HTTP or HTTPS URL with a host for an external media link or thumbnail. The `media.fileName` field follows upload filename validation (`CONTENT__MEDIA_ILLEGAL_FILE_NAME`), and writes can resend a stored path or name. The Admin API clone action validates these fields in explicit overwrites, including nested associations and extensions, with HTTP 400 and `FRAMEWORK__API_INVALID_CLONE_OVERWRITE` on invalid values. Audit stored paths that fall outside the configured path strategy before deleting or replacing media.

### Passive SVG assets

(6.7.13.0)

The media validator accepts more passive SVG elements and attributes, including inline fonts, safe animation attributes and known editor namespaces. It also accepts public SVG doctypes without internal subsets and embedded raster image data URIs. External references, entity definitions and `foreignObject` are rejected.

### Presigned media upload privileges

(2026-11-shopware-shopware-release-notes-3)

Grant `media:update` for `POST /api/_action/media/presign-upload` and `POST /api/_action/media/{mediaId}/finalize-upload`. Preparing a new media record by omitting `mediaId` also requires `media:create`. Missing privileges return HTTP 403 with `FRAMEWORK__MISSING_PRIVILEGE_ERROR`. If finalization of new media fails, cleanup of the entity and file requires `media:delete`. Otherwise the media entity is left without a file.

### Public HTML media uploads

(2026-11-shopware-shopware-release-notes-3)

The default `shopware.filesystem.allowed_extensions` excludes `html`, so public HTML uploads return `CONTENT__MEDIA_FILE_TYPE_NOT_SUPPORTED`. HTML is still accepted as private media, and previously uploaded public HTML is still served. For an intentional public HTML deployment, add `html` to the allowlist and serve it from a separate domain or with `Content-Security-Policy: sandbox`.

### Remote media timeouts

(2026-10-shopware-shopware-release-notes)

Configure `shopware.media.url_upload_timeout` for remote URL uploads and `shopware.media.external_link_timeout` for external-media checks. Values are in seconds and default to `0.0` for unlimited requests.

### Stable media paths

(2026-09-shopware-shopware-release-notes-1)

Set `shopware.cdn.path_cache_buster: false` to keep paths stable on future media uploads and replacements while retaining the `?ts=` cache buster. Include query strings in the CDN cache key. The default is `true` and existing paths stay as stored.

### Upload extension and content matching

(2026-11-shopware-shopware-release-notes-3)

Both regular and presigned uploads require the extension to match HTML, XHTML, SVG or other XML content. A mismatch returns `CONTENT__MEDIA_INVALID_FILE`.

### UTF-8 metadata for text media

(6.7.13.0)

Server uploads and presigned direct-to-S3 uploads now set `charset=utf-8` on the stored object's `Content-Type` for `text/plain`, `text/csv`, `text/html`, `text/xml`, `application/json` and `application/xml`. Read the bare MIME type from the media entity's `mimeType` field.

### WebVTT media uploads

(2026-09-shopware-shopware-release-notes-2)

6.6.10.24 accepts WebVTT files with the `.vtt` extension.

## Thumbnails and spatial viewers

### Media path and remote thumbnail hooks

(upgrade-guide-6.7)

Write paths and timestamps onto `ResolveRemoteThumbnailUrlExtension::$mediaEntity`. Replace `MediaPathChangedEvent::media()` and `thumbnail()` with `mediaWithMimeType()` and `thumbnailWithMimeType()` respectively before the deprecated entry points are removed.

### Remote thumbnail fallback sizes

(2026-09-shopware-shopware-release-notes-1)

Set `shopware.media.remote_thumbnails.fallback_sizes` to supply remote sizes for media in known folders with `createThumbnails: true` and no configured sizes. Folders with thumbnail creation disabled and media without a known folder receive no fallback URLs.

```yaml
shopware:
    media:
        remote_thumbnails:
            fallback_sizes:
                - { width: 400, height: 400 }
```

### Spatial media extensions

(2026-11-shopware-shopware-release-notes-2)

Implement `Shopware\Core\Content\Media\MediaType\SpatialMediaTypeInterface` to make a media type available to the spatial viewer. `MediaEntity::isSpatial()` detects it in PHP and Twig, including in static galleries. For custom viewer creation, override `SpatialBaseViewerPlugin::createQuickView()` and return `null` to leave the canvas empty. The extension API stabilizes in 6.8.

Customize viewer options in `cms-element-image-gallery.html.twig` through `element_image_gallery_inner_item_spatial_canvas_viewer`, `element_image_gallery_inner_single_spatial_canvas_viewer` and `element_image_gallery_inner_zoom_modal_slider_item_zoom_container_spatial_canvas_viewer`. The AR button and QR code modal appear for spatial objects.

### Thumbnail post-processing

(6.7.13.0)

Subscribe to `Shopware\Core\Content\Media\Event\ThumbnailGeneratedEvent` to process each thumbnail after it is written. The event provides the media ID, thumbnail ID, path, MIME type and `FilesystemOperator` for reading and overwriting the file. Batch generation logs failures and cleans up partial files for the affected media, then continues with the remaining media. Direct calls to `ThumbnailService::updateThumbnails()` propagate failures, including subscriber exceptions.

### Thumbnail regeneration and cleanup

(2026-09-shopware-shopware-release-notes-1)

`bin/console media:generate-thumbnails --force` regenerates existing thumbnails in place and can be combined with `--async`. Purge browser or CDN caches if the old contents persist at the same URLs, and add the optional `$force` parameter to `ThumbnailService::updateThumbnails()` overrides for 6.8.

`bin/console media:delete-local-thumbnails --orphans` removes only unreferenced files. The separate `--force` mode deletes the records and whole thumbnail directory even when remote thumbnails are disabled. The two flags are mutually exclusive.

## Search engines, indexing and ranking

### Elasticsearch product price mapping

(2026-11-shopware-shopware-release-notes-2)

After deployment, run `bin/console es:index` to populate `product.price` in existing indices. Sorting, filtering and aggregating on that field then work with Elasticsearch.

### Language creation with search mapping drift

(2026-11-shopware-shopware-release-notes-2)

Language creation schedules a reindex when a live Elasticsearch or OpenSearch mapping has a known unresolvable conflict. The next indexing run or a manual `bin/console es:index` processes the delayed reindex.

### Minimum search term length

(upgrade-guide-6.7)

Manage the minimum search term length in the database-backed configuration. The search implementation no longer reads its value from `.env`.

### Multi-word product search ranking

(2026-09-shopware-shopware-release-notes-1)

Elasticsearch now gives ordered whole-phrase matches a stronger boost than scattered individual-word matches. Review thresholds based on `core.search.minScore` because scores can shift, and adjust match-type weights via `elasticsearch.search.boost.*`.

### OpenSearch 3 mappings

(upgrade-guide-6.7)

For OpenSearch 3.x, omit an empty `properties` key in object mappings or set it to the JSON object `{}`. The server rejects the array form `[]`.

### Reindex after analyzer changes

(2026-09-shopware-shopware-release-notes-1)

Elasticsearch and OpenSearch mapping updates now schedule an entity reindex into a fresh index when an analyzer or normalizer is missing from the live index's analysis settings.

### Search index shard and replica defaults

(upgrade-guide-6.7)

OpenSearch and Elasticsearch now supply shard and replica defaults. Use `elasticsearch.index_settings.number_of_shards` and `elasticsearch.index_settings.number_of_replicas` to pin counts.

### Storefront Elasticsearch mapping upgrade

(upgrade-guide-6.7)

Run `bin/console es:index` to rebuild mappings before relying on the new Storefront search implementation. Set `useForSorting` on custom `TranslatedField` definitions that need to support Elasticsearch sorting.

## Catalog listings, variants and dynamic groups

### Category index event scope

(6.7.13.0)

After a category write, `CategoryIndexerEvent` carries a narrower ID set based on the affected category and its own descendants. Subscribers that need sibling categories should resolve those explicitly.

### Configurator groups from filtered combinations

(2026-10-shopware-shopware-release-notes)

When restricting which variants a configurator can offer, pass the filtered `AvailableCombinationResult` to `ProductConfiguratorLoader::loadFromCombinations($product, $combinations, $salesChannelContext)` to assemble the groups from that result.

### Dynamic cross-selling and product variants

(2026-09-shopware-shopware-release-notes-1)

Dynamic product group cross-sellings exclude the current product and its entire variant family, including the parent and sibling variants. Manual assignments keep their existing behavior. Adjust the dynamic criteria through `ProductCrossSellingStreamCriteriaEvent` if an extension needs a different result.

### Dynamic product group assignments

(2026-10-shopware-shopware-release-notes)

Editing, removing or moving a condition refreshes `product_stream_mapping` and `product.streamIds`. A group left empty or invalid loses its assignments and exports bound to it fail.

### Dynamic product grouping and stream builder migration

(6.7.13.0)

Set `displayAsGroup` to `false` on a product stream, or turn off **Keep matching variants grouped**, to return matching variants individually. The field defaults to `true`. Use `AbstractProductStreamBuilder::enrichCriteria()` for extensions, since `ProductStreamBuilderInterface` and `buildFilters()` are deprecated for removal in 6.8.

(2026-11-shopware-shopware-release-notes-2)

`AbstractProductStreamBuilder` now implements the legacy `ProductStreamBuilderInterface` and forwards `buildFilters()` to `enrichCriteria()`. Extension implementations can switch base classes while callers still type-hint the deprecated interface.

### Dynamic product groups after category assignment

(2026-11-shopware-shopware-release-notes-1)

Assigning a product to a category now refreshes its dynamic product group membership.

### Empty or invalid groups in runtime product selections

(2026-11-shopware-shopware-release-notes-2)

In category listings, cross-selling and CMS product sliders, an empty dynamic product group selects all products. A group with broken filters selects none and logs a warning.

### Filtered listing presentation

(2026-09-shopware-shopware-release-notes-2)

Filtered listings honor the Storefront presentation configuration in 6.6.10.26.

### Grouped variant price sorting

(upgrade-guide-6.7)

Storefront price sorting for grouped products now uses the lowest matching variant price.

### Locale-aware property sorting contracts

(2026-09-shopware-shopware-release-notes-1)

Move product property option sorting from `AbstractPropertyGroupSorter::sort()` to `sortUsingLocaleCode()` for ICU collation. The old method is removed in 6.8.

(2026-11-shopware-shopware-release-notes-2)

`PropertyGroupCollection::sortByConfig()` remains callable with no arguments in 6.8. Its new optional `localeCode` defaults to `'en_GB'`. Overrides need the compatible optional parameter when updating their signatures.

### Main variant selection under filters

(2026-11-shopware-shopware-release-notes-2)

In filtered listings configured to show a variant, display the main variant only when it satisfies every active filter and another matching variant otherwise. Listings configured to display the parent always show it. `core.listing.findBestVariant` governs search results. Custom preview resolvers can inspect `LoadPreviewExtension::$postFilters`.

### Product availability events

(2026-11-shopware-shopware-release-notes-2)

Subscribe to `Shopware\Core\Content\Product\Events\ProductBackInStockEvent` for IDs whose `available` flag changed from false to true. `ProductNoLongerAvailableEvent` now covers only the reverse transition, so availability invalidation listeners that handle both directions need both subscriptions.

### Product description teaser backfill

(6.7.13.0)

The `product.description_teaser.indexer` now rebuilds missing or stale `descriptionTeaser` values once during the post-update flow. Regular product writes synchronize teasers immediately, and `bin/console dal:refresh:index` skips this backfill.

### Product stream slider availability

(2026-09-shopware-shopware-release-notes-2)

In 6.6.10.24, product stream sliders honor `hideCloseoutProductsWhenOutOfStock`.

### Runtime product listing sortings

(2026-10-shopware-shopware-release-notes)

Subscribe to `Shopware\Core\Content\Product\Events\ProductListingCollectSortingEvent` and call `$event->getSortings()->add($sorting)` with a `ProductSortingEntity`. The sorting becomes available during listing, search and suggest criteria construction.

### Runtime product sortings

(2026-09-shopware-shopware-release-notes-2)

6.6.10.24 applies product sortings registered at runtime.

### Store API visibility of variant parents

(2026-11-shopware-shopware-release-notes-2)

`/store-api/product/{productId}` returns HTTP 404 for a parent with no showable variant. Variants must be active and visible in the sales channel, and out-of-stock closeouts are excluded when `core.listing.hideCloseoutProductsWhenOutOfStock` is active. Manually assigned cross-selling also omits those parents.

## Product exports and feeds

### Product export media URLs

(upgrade-guide-6.7)

Starting in 6.7.14.0, product export body templates receive RFC 3986-encoded media and thumbnail URLs, so remove manual percent encoding from expressions such as `{{ product.cover.media.url }}` to avoid double encoding. The encoding applies to media fields supplied to the body template. For a non-media field such as a URL-valued custom field, apply `sw_encode_url` when encoding is needed.

### Product export paging

(2026-09-shopware-shopware-release-notes-1)

Migrate off `ProductExportResult::getTotal()` and its deprecated `$total` constructor argument to `hasNextBatch()` and `getOffset()`. Export iteration now uses an `autoIncrement` cursor and skips the grand total query. Tune the batch read size with `shopware.product_export.read_buffer_size`, which defaults to 200.

### Product export validation in batch mode

(2026-11-shopware-shopware-release-notes-3)

Batch-mode product export skips validation. Run validation separately if your publishing workflow depends on that check.

### Product feed breadcrumbs

(2026-09-shopware-shopware-release-notes-2)

6.6.10.24 uses a product's configured main category for its export feed breadcrumb.

### Scheduled product export generation

(2026-09-shopware-shopware-release-notes-1)

The scheduler now uses `product_export.nextGenerationAt`, set when the first export chunk starts, independently of `generatedAt` and its cache lifetime. Existing exports fall back to the old timestamp calculation until the next generation. Use `bin/console product-export:generate --force` to regenerate even scheduler-managed exports.

## Translations and snippet storage

### Admin API translation management

(6.7.13.0)

Translation download operations are available under `/api/_action/translation` and use the `system:translation` ACL privilege.

- `GET /api/_action/translation/list` uses `read` and returns `{ total, items: [{ locale, name, lastUpdate, progress }] }` for configured locales.
- `POST /api/_action/translation/install` uses `create`. Send `{"locales":["de-DE"],"activate":false}` to install a locale without activating the created language. Set `all` to `true` to install every configured locale. Language activation defaults to `true`.
- `POST /api/_action/translation/update` uses `update` and refreshes installed locales.
- `DELETE /api/_action/translation/{locale}` uses `delete` and removes downloaded files and metadata. Manage `language`, `locale` and `snippet_set` records through their own entity endpoints.

Install and update return `{ updated, skipped, unavailable }` and process locales synchronously. A failed locale can leave earlier locales installed. The API and `translation:*` CLI share two events. `Shopware\Core\System\Snippet\Event\TranslationLoadedEvent` carries the locale and context after a locale's downloaded translations are installed. `Shopware\Core\System\Snippet\Event\TranslationRemovedEvent` carries the locale after removal.

### Country-agnostic snippets

(upgrade-guide-6.7)

Use language-only translation filenames such as `en` in place of `en-GB` and update corresponding `snippet_set.base_file` values when renaming existing base files. Country-specific files remain compatible. Replace `bin/console snippets:validate` with `bin/console translation:validate`.

### Resolved snippets for headless storefronts

(2026-09-shopware-shopware-release-notes-1)

Experimental `GET /store-api/snippet?prefixes=checkout,account` returns sets of flat, resolved snippet maps with language fallbacks already merged and is planned to stabilize in 6.8. The default language comes from `sw-language-id`, `languageIds` can request several sales channel languages, and `prefixes` accepts up to 50 distinct namespaces. Revalidate the returned `ETag` with `If-None-Match`.

### Restore snippet inheritance

(6.7.13.0)

In **Settings > Snippets**, use **Restore inheritance** on an overridden field and save. This deletes the database override so future changes to the underlying JSON language file flow through.

### Scheduled and per-language translation updates

(6.7.13.0)

The `translation.update` task checks for updates to installed locales daily and downloads changed translations. Set `scheduled_task.run_interval` to adjust the frequency, or disable automatic updates with `bin/console scheduled-task:deactivate translation.update`. With zero installed locales, the task skips the remote request.

(2026-09-shopware-shopware-release-notes-1)

Set `language.translationAutoUpdate` to `false` via the API or turn off **Snippet updates** in the language details to opt that language out of the daily task. The flag defaults to `true` and the task considers only locales with an installed, linked community translation.

### Snippet files on the private filesystem

(2026-11-shopware-shopware-release-notes-2)

Place Administration snippets at `snippets/administration/<source>/<language-or-locale>.json` or Storefront snippets at `snippets/storefront/<source>/<name>.<language-or-locale>.json` relative to `shopware.filesystem.private` (default `files/`). Storefront base files may end in `.base.json`. These files supply the lowest-priority values, and the Storefront source directory names the snippet author and technical name. Use a source name distinct from generated theme directories. Run `cache:clear` after edits, or invalidate `admin-snippet` for Administration files alone.

### Translation files in immutable deployments

(2026-09-shopware-shopware-release-notes-1)

Set `shopware.translation.use_local_filesystem: true`, run `bin/console translation:download` during the build, and ship `var/translation` in the release. The command populates files without creating language or snippet-set records. Set `shopware.translation.scheduled_task.enabled: false` when updates are build-only.

### Translation install modes

(2026-10-shopware-shopware-release-notes)

`bin/console translation:install --offline --locales=es-ES,fr-FR` creates language and snippet-set records from pre-provisioned files without repository or metadata access. Explicit locales are installed as a unit after checking all files. With `--offline --all`, install processes the available locales and reports missing ones. `--all` excludes pseudo-locales such as `ach-UG`, which can still be selected explicitly.

Regular CLI and API installs now restore language and snippet-set records even for current files. The CLI exits nonzero when no requested locale can be installed. The API's `skipped` list reports requested locales installed without a download. Decorators observing installation through `AbstractTranslationLoader::load()` should also decorate `link()`. Installs now use `download()` and `link()`, updates still use `load()`, and `link()` dispatches `TranslationLoadedEvent`.

### Translation system overrides

(2026-09-shopware-shopware-release-notes-1)

Override built-in translations via `shopware.translation` in `config/packages`. Unset options use the shipped defaults, but setting `plugins`, `excluded_locales`, `pseudo_locales`, `plugin_mapping`, or `languages` replaces its entire list, and `[]` clears it. A decorator that fully replaces `AbstractTranslationConfigLoader::load()` bypasses these overrides.

```yaml
shopware:
    translation:
        repository_url: 'https://example.com/translations'
        metadata_url: 'https://example.com/crowdin-metadata.json'
        community_translations_url: 'https://translate.shopware.com'
        documentation_url_snippet_key: 'sw-settings-language.addModal.docsUrl'
        completeness_threshold: 90
        plugins: ['MyPlugin']
        plugin_mapping:
            - { plugin: 'MyPlugin', name: 'MySnippetName' }
        languages:
            - { name: 'Deutsch', locale: 'de-DE' }
```

## CMS content, reviews and sanitization

### HTML sanitizer formatting

(2026-09-shopware-shopware-release-notes-2)

The HTML sanitizer allows `<strong>` and `<em>` in 6.6.10.24.

### Image CMS minimum height

(6.7.13.0)

Apply `config.minHeight.value` in headless rendering only when `config.displayMode.value === 'cover'`, using `340px` as the cover fallback. New image elements start with an empty `minHeight`, and the Administration clears it when switching away from cover mode.

### Product review author and rating requirements

(2026-11-shopware-shopware-release-notes-2)

With `v6.8.0.0` active, Store API review submissions require `points` and DAL writes require `externalUser` and `points` in the range 1–5. The destructive 6.8 migration fills missing authors with the customer's first name or an empty string, and missing ratings with `0`. Treat that sentinel as unrated in readers and supply both fields in review integrations and imports.

### Store API review pagination

(2026-11-shopware-shopware-release-notes-3)

In 6.7.16.0, the Store API review list honors `reviewsPerPage` when paginating reviews.
