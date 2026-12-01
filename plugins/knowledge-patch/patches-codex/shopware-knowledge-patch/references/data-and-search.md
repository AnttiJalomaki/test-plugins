# Data and search

## DAL entities, writes, validation and result wrappers

### `UnmappedFieldException` namespace

(Source: `6.7.13.0`.)

`DataAbstractionLayerException::unmappedField()` returns `Shopware\Core\Framework\DataAbstractionLayer\Exception\UnmappedFieldException` with the `v6.8.0.0` flag and `Shopware\Core\Framework\DataAbstractionLayer\Dbal\Exception\UnmappedFieldException` with the flag off. Catch both classes while supporting both modes, then use the new namespace after the legacy class is removed.

### Aggregation names, range keys and JSON paths

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.7.14.1, keep backticks, question marks, colons, and control characters out of aggregation names and range aggregation keys. These characters cause HTTP 400 with `FRAMEWORK__INVALID_AGGREGATION_QUERY`.

(Source: `2026-11-shopware-shopware-release-notes-3`.)

6.7.16.1 also rejects single and double quotes, double-hyphen and block-comment markers, backslashes and semicolons in aggregation names and range keys with `FRAMEWORK__INVALID_AGGREGATION_QUERY` (HTTP 400). JSON paths in filters, sorting and aggregations reject block-comment markers and control characters. Clients see `InvalidArgumentException` (HTTP 500) in 6.7 and `FRAMEWORK__DBAL_INVALID_IDENTIFIER` (HTTP 400) in 6.8.

### Clone overwrite permissions

(Source: `2026-11-shopware-shopware-release-notes-3`.)

The Admin API clone action and `CloneBehavior` validate field write protection and permissions on explicit overwrites, including nested associations, translations and extensions. The root clone requires create permission, while associated overwrites require create for new records or update for existing records. Partial association overwrites and `null` to suppress copying are supported. Values copied from the source need no additional association write privilege.

### Cloning entities with `wasModifiedByUser`

(Source: `6.7.13.0`.)

Entity cloning drops the write-protected `wasModifiedByUser` value from the insert, so the clone starts as a fresh, unmodified record. This applies to `POST /api/_action/clone/mail-template/{id}` and to extension entities that use the field.

### DAL entity constructors

(Source: `upgrade-guide-6.7`.)

Remove `parent::__construct()` from custom `EntityDefinition` constructors before the base constructor is removed.

### DAL field exclusions

(Source: `6.7.13.0`.)

`Criteria::excludeFields()` keeps the normal typed entities and associations, with excluded properties left at their defaults. Combining it with `addFields()` or excluding unknown fields or required or write-protected top-level fields raises a `DataAbstractionLayerException`.

With `core.listing.partialDataLoading` enabled, listings now load typed products with `description`, `keywords` and `customSearchKeywords` excluded. `ProductListingLoader::PARTIAL_LISTING_FIELDS` is deprecated for removal in 6.8.

### DAL float ranges

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`FloatField` accepts optional `minValue` and `maxValue` arguments. Writes outside the range throw a `WriteConstraintViolationException`.

### DAL post-write event context

(Source: `6.7.13.0`.)

Admin API and Sync API DAL post-write events run in system scope, so writes performed by listeners use system privileges. Inspect `$event->getContext()->getSource()` to identify the triggering user or integration. The `Context::SYSTEM_SCOPE_DAL_WRITE_EVENT` marker keeps private media reads subject to normal visibility. For an intentional private media read, use `$context->scope(Context::SYSTEM_SCOPE, ...)` around that read.

### DAL validation of attribute entities

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`bin/console dal:validate` now validates attribute entities under the same rules as `EntityDefinition` classes, including rejecting many-to-one cascade deletes. Diagnostics name the entity class, so update CI filters that assumed `AttributeEntityDefinition`. Validation also checks for inheritance helper columns on associations.

### Invalid price definition exception

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Use `DataAbstractionLayerException::invalidPriceFieldType()` in place of constructing `InvalidPriceFieldTypeException`. The factory returns the legacy exception in 6.7 and the DAL exception with the same code and message with `v6.8.0.0` enabled.

### Mixed Struct values in custom fields

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.6.10.26, custom field arrays can contain both `Struct` objects and ordinary values and still serialize correctly.

### MySQL 8.4 foreign-key validation

(Source: `6.7.13.0`.)

`bin/console dal:validate` flags foreign keys that reference anything other than a complete primary or unique key, which MySQL 8.4 rejects with `restrict_fk_on_non_standard_key=ON`. Reference every column of the target key, often including `version_id`. To temporarily exempt a specific constraint, run `bin/console dal:validate --tolerate-foreign-key=<constraint_name>`.

### MySQL 8.4 migration DDL

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Use `MigrationStep::executeDdlStatement()` for raw DDL in extension migrations to get the same one-time retry as built-in DDL helpers when MySQL bug 118151 triggers the non-standard foreign-key guard. The retry relaxes `restrict_fk_on_non_standard_key`. The helper is marked `@internal` pending the upstream fix.

### Plain text writes and search tokenization

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`StringField` and `LongTextField` without `AllowHtml` now preserve literal comparisons and strings such as `I <3 Kisses`, preserve escaped entities and discard script and style bodies. Markup-only input sanitizes to an empty string, which fails required-field validation. Extensions can use `Shopware\Core\Framework\Util\HtmlSanitizer::stripTags()`. Run `bin/console dal:refresh:index` to rebuild stored search keywords with the same handling of stray `<` characters.

### Product and promotion duplication

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.7.14.2 and 6.6.10.27 restore product and promotion duplication while handling protected counts. Duplicated products have the correct variant count, and duplicated promotions start with zero total redemptions and zero redemptions per customer.

### Repository write keys from ID searches

(Source: `2026-10-shopware-shopware-release-notes`.)

Pass `$repository->searchIds($criteria, $context)->getPrimaryKeyData()` to repository operations such as `delete()`. The method converts scalar IDs to `['id' => $id]` rows and preserves composite key rows.

### Restricted foreign key deletes

(Source: `upgrade-guide-6.7`.)

Restricted foreign key deletes now raise `RestrictDeleteViolationException`, including language, sales channel domain and theme media restrictions that previously used domain-specific exceptions.

### Sales channel repository iteration

(Source: `2026-09-shopware-shopware-release-notes-1`.)

`SalesChannelRepositoryIterator` uses an `autoIncrement` cursor when the entity has that field and the criteria specify no sorting. Criteria with explicit sorting still use offset iteration.

### Search result wrappers and entity names

(Source: `6.7.13.0`.)

Use `$result->getEntities()` for collection methods and `{% for entity in searchResult.entities %}` in Twig. In 6.8, `EntitySearchResult` drops its `EntityCollection` parent, and `ProductListingResult` and `ProductReviewResult` become separate from `EntitySearchResult`, so update type hints and instance checks.

- `EntitySearchResult` makes its wrapper fields `readonly` and removes `setPage()`, `setLimit()`, `setCustomFields()`. Direct construction changes argument order; retain `$entity` as described below.
- Use `ProductListingResult::fromSearchResult()` to build listings. Listing processors can still set listing-specific state, including filters, sorting, stream ID, page and limit.
- Use `ProductReviewResult::fromSearchResult()` and pass review-specific values to the factory, since 6.8 removes the review setters and makes the result immutable.

(Source: `2026-09-shopware-shopware-release-notes-1`.)

The 6.8 search-result migration keeps the `EntitySearchResult` constructor's `$entity` argument and `getEntity()`. Pass the name at construction because the property becomes readonly and `setEntity()` is deprecated. With a non-empty collection, the supplied name must match the collection's entity name.

### Structured JSON mappings and additional properties

(Source: `2026-10-shopware-shopware-release-notes`.)

In `EntityExtension::modifyFields()`, retrieve an existing `JsonField` by property name and add a mapping with `addPropertyMapping()`.

```php
public function modifyFields(FieldCollection $collection): void
{
    $hitCount = $collection->get('hitCount');
    if ($hitCount instanceof JsonField) {
        $hitCount->addPropertyMapping(new JsonField('landing_page', 'landing_page', [
            new IntField('maxSearchCount', 'maxSearchCount'),
        ]));
    }
}
```

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Allow extension-owned keys in a mapped DAL JSON field with `allowAdditionalProperties: true`. The mapped properties retain their field serializers and additional keys pass through unchanged.

```php
new JsonField('config', 'config', [new IntField('position', 'position')], allowAdditionalProperties: true);
```

### Unlimited DAL queries with next-pages totals

(Source: `2026-11-shopware-shopware-release-notes-2`.)

A database-backed DAL search using `Criteria::TOTAL_COUNT_MODE_NEXT_PAGES` without a limit returns all matches after the offset and reports an exact total. Supplying a limit retains the bounded lookahead.

### Version cleanup event

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Plugins can subscribe to `CleanupVersionEvent` to protect version records from scheduled cleanup. Use `getCleanupTime()` for the same cutoff the task uses.

### Versioned order and category tags

(Source: `2026-10-shopware-shopware-release-notes`.)

Order and category versions copy their tag assignments and merge changes into live on version merge. Reads, filters, aggregations, association routes and nested `tags` writes follow the context version. Direct writes to `order_tag` or `category_tag` target live unless the row carries `orderVersionId` or `categoryVersionId`.

## Product selection, indexing and search

### Administration search without an Elasticsearch indexer

(Source: `2026-09-shopware-shopware-release-notes-1`.)

With Administration Elasticsearch enabled, `POST /api/_admin/es-search` searches unindexed entity types through the DAL. Extensions can make an entity discoverable using `searchTypeService.upsertType()` or a module's `defaultSearchConfiguration` without shipping an `AbstractAdminIndexer`.

### Category index event scope

(Source: `6.7.13.0`.)

After a category write, `CategoryIndexerEvent` carries a narrower ID set based on the affected category and its own descendants. Subscribers that need sibling categories should resolve those explicitly.

### Configurator groups from filtered combinations

(Source: `2026-10-shopware-shopware-release-notes`.)

When restricting which variants a configurator can offer, pass the filtered `AvailableCombinationResult` to `ProductConfiguratorLoader::loadFromCombinations($product, $combinations, $salesChannelContext)` to assemble the groups from that result.

### Dynamic cross-selling and product variants

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Dynamic product group cross-sellings exclude the current product and its entire variant family, including the parent and sibling variants. Manual assignments keep their existing behavior. Adjust the dynamic criteria through `ProductCrossSellingStreamCriteriaEvent` if an extension needs a different result.

### Dynamic product group assignments and runtime selection

(Source: `2026-10-shopware-shopware-release-notes`.)

Editing, removing or moving a condition refreshes `product_stream_mapping` and `product.streamIds`. A group left empty or invalid loses its assignments and exports bound to it fail.

(Source: `2026-11-shopware-shopware-release-notes-1`.)

Assigning a product to a category now refreshes its dynamic product group membership.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

In category listings, cross-selling and CMS product sliders, an empty dynamic product group selects all products. A group with broken filters selects none and logs a warning.

### Dynamic product group builders and variant grouping

(Source: `6.7.13.0`.)

Set `displayAsGroup` to `false` on a product stream, or turn off **Keep matching variants grouped**, to return matching variants individually. The field defaults to `true`. Use `AbstractProductStreamBuilder::enrichCriteria()` for extensions, since `ProductStreamBuilderInterface` and `buildFilters()` are deprecated for removal in 6.8.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`AbstractProductStreamBuilder` now implements the legacy `ProductStreamBuilderInterface` and forwards `buildFilters()` to `enrichCriteria()`. Extension implementations can switch base classes while callers still type-hint the deprecated interface.

### Elasticsearch product price mapping

(Source: `2026-11-shopware-shopware-release-notes-2`.)

After deployment, run `bin/console es:index` to populate `product.price` in existing indices. Sorting, filtering and aggregating on that field then work with Elasticsearch.

### Filtered listing presentation

(Source: `2026-09-shopware-shopware-release-notes-2`.)

Filtered listings honor the Storefront presentation configuration in 6.6.10.26.

### Grouped variant price sorting

(Source: `upgrade-guide-6.7`.)

Storefront price sorting for grouped products now uses the lowest matching variant price.

### Language creation with search mapping drift

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Language creation schedules a reindex when a live Elasticsearch or OpenSearch mapping has a known unresolvable conflict. The next indexing run or a manual `bin/console es:index` processes the delayed reindex.

### Locale-aware property sorting

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Move product property option sorting from `AbstractPropertyGroupSorter::sort()` to `sortUsingLocaleCode()` for ICU collation. The old method is removed in 6.8.

### Main variant selection under filters

(Source: `2026-11-shopware-shopware-release-notes-2`.)

In filtered listings configured to show a variant, display the main variant only when it satisfies every active filter and another matching variant otherwise. Listings configured to display the parent always show it. `core.listing.findBestVariant` governs search results. Custom preview resolvers can inspect `LoadPreviewExtension::$postFilters`.

### Minimum search term length

(Source: `upgrade-guide-6.7`.)

Manage the minimum search term length in the database-backed configuration. The search implementation no longer reads its value from `.env`.

### Multi-word product search ranking

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Elasticsearch now gives ordered whole-phrase matches a stronger boost than scattered individual-word matches. Review thresholds based on `core.search.minScore` because scores can shift, and adjust match-type weights via `elasticsearch.search.boost.*`.

### OpenSearch 3 mappings

(Source: `upgrade-guide-6.7`.)

For OpenSearch 3.x, omit an empty `properties` key in object mappings or set it to the JSON object `{}`. The server rejects the array form `[]`.

### Product availability events

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Subscribe to `Shopware\Core\Content\Product\Events\ProductBackInStockEvent` for IDs whose `available` flag changed from false to true. `ProductNoLongerAvailableEvent` now covers only the reverse transition, so availability invalidation listeners that handle both directions need both subscriptions.

### Product description teaser backfill

(Source: `6.7.13.0`.)

The `product.description_teaser.indexer` now rebuilds missing or stale `descriptionTeaser` values once during the post-update flow. Regular product writes synchronize teasers immediately, and `bin/console dal:refresh:index` skips this backfill.

### Product stream slider availability

(Source: `2026-09-shopware-shopware-release-notes-2`.)

In 6.6.10.24, product stream sliders honor `hideCloseoutProductsWhenOutOfStock`.

### Property collection sorting locale

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`PropertyGroupCollection::sortByConfig()` remains callable with no arguments in 6.8. Its new optional `localeCode` defaults to `'en_GB'`. Overrides need the compatible optional parameter when updating their signatures.

### Reindex after analyzer changes

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Elasticsearch and OpenSearch mapping updates now schedule an entity reindex into a fresh index when an analyzer or normalizer is missing from the live index's analysis settings.

### Runtime product sorting registration

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.24 applies product sortings registered at runtime.

(Source: `2026-10-shopware-shopware-release-notes`.)

Subscribe to `Shopware\Core\Content\Product\Events\ProductListingCollectSortingEvent` and call `$event->getSortings()->add($sorting)` with a `ProductSortingEntity`. The sorting becomes available during listing, search and suggest criteria construction.

### Search index shard and replica defaults

(Source: `upgrade-guide-6.7`.)

OpenSearch and Elasticsearch now supply shard and replica defaults. Use `elasticsearch.index_settings.number_of_shards` and `elasticsearch.index_settings.number_of_replicas` to pin counts.

### Storefront Elasticsearch mapping upgrade

(Source: `upgrade-guide-6.7`.)

Run `bin/console es:index` to rebuild mappings before relying on the new Storefront search implementation. Set `useForSorting` on custom `TranslatedField` definitions that need to support Elasticsearch sorting.

## Product exports and import profiles

### Import/export profile identifiers and translations

(Source: `upgrade-guide-6.7`.)

Use `getTechnicalName()`, `setTechnicalName()` and `--profile-technical-name` in place of the former profile name APIs and command option. Overrides of `ImportExportFactory::create()` must accept the optional `bool $useBatchImport` argument.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Use the technical profile name in place of translated labels. With `v6.8.0.0` active, constructors for `ImportExportProfileTranslationDefinition`, `ImportExportProfileTranslationEntity` and `ImportExportProfileTranslationCollection` throw. Profiles can now be created in any content language, so remove references to the deprecated `sw-import-export.profile.addNewProfileTooltipLanguage` snippet.

### Product export media URLs

(Source: `upgrade-guide-6.7`.)

Starting in 6.7.14.0, product export body templates receive RFC 3986-encoded media and thumbnail URLs, so remove manual percent encoding from expressions such as `{{ product.cover.media.url }}` to avoid double encoding. The encoding applies to media fields supplied to the body template. For a non-media field such as a URL-valued custom field, apply `sw_encode_url` when encoding is needed.

### Product export paging

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Migrate off `ProductExportResult::getTotal()` and its deprecated `$total` constructor argument to `hasNextBatch()` and `getOffset()`. Export iteration now uses an `autoIncrement` cursor and skips the grand total query. Tune the batch read size with `shopware.product_export.read_buffer_size`, which defaults to 200.

### Product export validation in batch mode

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Batch-mode product export skips validation. Run validation separately if your publishing workflow depends on that check.

### Product feed breadcrumbs

(Source: `2026-09-shopware-shopware-release-notes-2`.)

6.6.10.24 uses a product's configured main category for its export feed breadcrumb.

### Scheduled product export generation

(Source: `2026-09-shopware-shopware-release-notes-1`.)

The scheduler now uses `product_export.nextGenerationAt`, set when the first export chunk starts, independently of `generatedAt` and its cache lifetime. Existing exports fall back to the old timestamp calculation until the next generation. Use `bin/console product-export:generate --force` to regenerate even scheduler-managed exports.
