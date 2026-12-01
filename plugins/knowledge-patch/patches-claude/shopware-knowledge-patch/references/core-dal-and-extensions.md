# Core, DAL, and Extension Contracts

[Plugin lifecycle, scaffolding and service configuration](#plugin-lifecycle-scaffolding-and-service-configuration) | [Entity results, criteria and repository operations](#entity-results-criteria-and-repository-operations) | [Fields, validation and serialization](#fields-validation-and-serialization) | [Cloning, versions and state machines](#cloning-versions-and-state-machines) | [Custom field declarations](#custom-field-declarations) | [System configuration](#system-configuration) | [Rule Builder and flow conditions](#rule-builder-and-flow-conditions) | [Import and export contracts](#import-and-export-contracts)

## Plugin lifecycle, scaffolding and service configuration

### Core extension method signatures

(upgrade-guide-6.7)

Use `BuilderInterface` for `AbstractElasticsearchDefinition::buildTermQuery()` and `AbstractProductSearchQueryBuilder::build()` and `PromotionCollection` for the promotion gateway result. For sitemap factories accept the optional `string $domainId` argument in `create()`. Add `bool $recursive = false` to `TreeUpdater::batchUpdate()` overrides and forward it to the parent.
`ScheduledTaskHandler` takes a `Psr\Log\LoggerInterface` as its second constructor argument.

### Core namespace aliases

(2026-11-shopware-shopware-release-notes-2)

Update `Shopware\Core\Framework\Plugin\Util\AssetService` imports and service IDs to `Shopware\Core\Framework\Adapter\Asset\AssetService`, and `Shopware\Elasticsearch\Product\SearchConfigLoader` to `Shopware\Core\Framework\DataAbstractionLayer\Search\SearchConfigLoader`. Old class names are aliases through 6.7 and are removed in 6.8. `AssetService` becomes internal in 6.8.

### Failed plugin activation

(6.7.13.0)

A failing post-activation subscriber now causes activation to restore the plugin's persisted `active` flag.

### Minimal plugin scaffolding

(6.7.13.0)

Use `bin/console plugin:create MyPlugin MyNamespace --no-scaffold` to generate the required skeleton and skip optional generators.

### Planned compatibility change attributes

(2026-09-shopware-shopware-release-notes-1)

Core uses attributes such as `ReturnTypeNarrowing`, `NewOptionalParameter`, and `BecomesFinal` under `Shopware\Core\Framework\Deprecation\BCChange` to identify upcoming API changes. Check `CallSiteCompatibilityChange` attributes for calls and `ExtenderCompatibilityChange` attributes for inheritance or overrides. Each supplies the target version and new declaration.

### Plugin entity definitions and migrations

(upgrade-guide-6.7)

Replace plugin `Resources/config/entities.xml` definitions with PHP `EntityDefinition` classes or attribute-based entities. Implement `EntityExtension::getEntityName()` and add foreign-key fields to many-to-many mapping definitions. Keep `MigrationStep::getCreationTimestamp()` between 1 and 2147483647. When uninstalling with `keepUserData=false`, migration records are removed before `uninstall()` runs, so reinstall can replay them after a failed cleanup.
When overriding Core classes, match their newly native-typed PHP properties. For named calls to `dropColumnIfExists()`, `dropForeignKeyIfExists()` and `dropIndexIfExists()` use `columnName`, `foreignKeyName` and `indexName` respectively.

### Plugin entity scaffolding

(2026-11-shopware-shopware-release-notes-3)

Plugin scaffolding generates attribute-based entities. The scaffolder's `--entities` option now accepts a value.

### Removed Core extension points

(upgrade-guide-6.7)

Use `CreateMigrationCommand` and `MigrationQueryGenerator` in place of `CreateSchemaCommand` and `SchemaGenerator`. Replace `AccountService::login()` with `loginByCredentials()` or `loginById()`.
Reference mail action and configuration constants on `SendMailAction`. `AttachmentLoader` and `AttachmentLoaderCriteriaEvent` were removed. Move `STATE_LOGGED_IN` and `STATE_CART_FILLED` references to `CacheStateSubscriber`, and `CURRENCY_COOKIE`, `CONTEXT_CACHE_COOKIE`, `SYSTEM_STATE_COOKIE` and `INVALIDATION_STATES_HEADER` references to `HttpCacheKeyGenerator`.

### Symfony XML configuration migration

(2026-09-shopware-shopware-release-notes-1)

Migrate Symfony service, route, and package XML in plugins, bundles, and project configuration before 6.8. Use `ContainerConfigurator` in `services.php`, `RoutingConfigurator` in `routes.php`, or YAML. App manifests, `config.xml`, and `custom-fields.xml` continue to use their existing XML formats.

## Entity results, criteria and repository operations

### `UnmappedFieldException` namespace

(6.7.13.0)

`DataAbstractionLayerException::unmappedField()` returns `Shopware\Core\Framework\DataAbstractionLayer\Exception\UnmappedFieldException` with the `v6.8.0.0` flag and `Shopware\Core\Framework\DataAbstractionLayer\Dbal\Exception\UnmappedFieldException` with the flag off. Catch both classes while supporting both modes, then use the new namespace after the legacy class is removed.

### DAL entity constructors

(upgrade-guide-6.7)

Remove `parent::__construct()` from custom `EntityDefinition` constructors before the base constructor is removed.

### DAL field exclusions

(6.7.13.0)

`Criteria::excludeFields()` keeps the normal typed entities and associations, with excluded properties left at their defaults. Combining it with `addFields()` or excluding unknown fields or required or write-protected top-level fields raises a `DataAbstractionLayerException`.

With `core.listing.partialDataLoading` enabled, listings now load typed products with `description`, `keywords` and `customSearchKeywords` excluded. `ProductListingLoader::PARTIAL_LISTING_FIELDS` is deprecated for removal in 6.8.

### DAL post-write event context

(6.7.13.0)

Admin API and Sync API DAL post-write events run in system scope, so writes performed by listeners use system privileges. Inspect `$event->getContext()->getSource()` to identify the triggering user or integration. The `Context::SYSTEM_SCOPE_DAL_WRITE_EVENT` marker keeps private media reads subject to normal visibility. For an intentional private media read, use `$context->scope(Context::SYSTEM_SCOPE, ...)` around that read.

### Domain exception migration

(upgrade-guide-6.7)

Catch `DataAbstractionLayerException` for prohibited `Entity` property access and `PropertyNotFoundException` for a missing property read through `Entity::get()`. Use `SystemConfigException::configurationNotFound()` and the `SnippetException::filterNotFound()` and `invalidSnippetFile()` factories instead of the removed exception classes.

### Repository write keys from ID searches

(2026-10-shopware-shopware-release-notes)

Pass `$repository->searchIds($criteria, $context)->getPrimaryKeyData()` to repository operations such as `delete()`. The method converts scalar IDs to `['id' => $id]` rows and preserves composite key rows.

### REST API write indexing

(2026-11-shopware-shopware-release-notes-2)

REST writes honor `indexing-behavior: use-queue-indexing` and `indexing-behavior: disable-indexing` like Sync API writes. Omitting the header uses synchronous indexing.

### Restricted foreign key deletes

(upgrade-guide-6.7)

Restricted foreign key deletes now raise `RestrictDeleteViolationException`, including language, sales channel domain and theme media restrictions that previously used domain-specific exceptions.

### Sales channel repository iteration

(2026-09-shopware-shopware-release-notes-1)

`SalesChannelRepositoryIterator` uses an `autoIncrement` cursor when the entity has that field and the criteria specify no sorting. Criteria with explicit sorting still use offset iteration.

### Search result wrapper types in 6.8

(6.7.13.0)

Use `$result->getEntities()` for collection methods and `{% for entity in searchResult.entities %}` in Twig. In 6.8, `EntitySearchResult` drops its `EntityCollection` parent, and `ProductListingResult` and `ProductReviewResult` become separate from `EntitySearchResult`, so update type hints and instance checks.

- `EntitySearchResult` makes its wrapper fields `readonly` and removes `setPage()`, `setLimit()` and `setCustomFields()`. Direct construction changes argument order.
- Use `ProductListingResult::fromSearchResult()` to build listings. Listing processors can still set listing-specific state, including filters, sorting, stream ID, page and limit.
- Use `ProductReviewResult::fromSearchResult()` and pass review-specific values to the factory, since 6.8 removes the review setters and makes the result immutable.

(2026-09-shopware-shopware-release-notes-1)

The 6.8 search-result migration keeps the `EntitySearchResult` constructor's `$entity` argument and `getEntity()`. Pass the name at construction because the property becomes readonly and `setEntity()` is deprecated. With a non-empty collection, the supplied name must match the collection's entity name.

### Unlimited DAL queries with next-pages totals

(2026-11-shopware-shopware-release-notes-2)

A database-backed DAL search using `Criteria::TOTAL_COUNT_MODE_NEXT_PAGES` without a limit returns all matches after the offset and reports an exact total. Supplying a limit retains the bounded lookahead.

## Fields, validation and serialization

### DAL float ranges

(2026-11-shopware-shopware-release-notes-2)

`FloatField` accepts optional `minValue` and `maxValue` arguments. Writes outside the range throw a `WriteConstraintViolationException`.

### Extending structured DAL JSON fields

(2026-10-shopware-shopware-release-notes)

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

### Extension XML parser

(2026-11-shopware-shopware-release-notes-3)

Use the public `Shopware\Core\Framework\Util\XmlParser` for extension-supplied XML. It rejects document type declarations, and empty, missing or malformed extension XML now raises `UtilException` with `UTIL__XML_PARSING_FAILED` (HTTP 400). The core PHPStan rule `NoXmlUtilsParsingRule` flags direct calls to `XmlUtils::parse()` and `XmlUtils::loadFile()` outside tests.

### Invalid price definition exception

(2026-11-shopware-shopware-release-notes-2)

Use `DataAbstractionLayerException::invalidPriceFieldType()` in place of constructing `InvalidPriceFieldTypeException`. The factory returns the legacy exception in 6.7 and the DAL exception with the same code and message with `v6.8.0.0` enabled.

### Mixed Struct values in custom fields

(2026-09-shopware-shopware-release-notes-2)

In 6.6.10.26, custom field arrays can contain both `Struct` objects and ordinary values and still serialize correctly.

### Plain text writes and search tokenization

(2026-11-shopware-shopware-release-notes-2)

`StringField` and `LongTextField` without `AllowHtml` now preserve literal comparisons and strings such as `I <3 Kisses`, preserve escaped entities and discard script and style bodies. Markup-only input sanitizes to an empty string, which fails required-field validation. Extensions can use `Shopware\Core\Framework\Util\HtmlSanitizer::stripTags()`. Run `bin/console dal:refresh:index` to rebuild stored search keywords with the same handling of stray `<` characters.

### Shopware constraint constructors

(upgrade-guide-6.7)

Pass named constructor arguments where constraints previously took an options array, for example `new CustomerEmailUnique(salesChannelContext: $context)`.

### Typed JSON fields with additional keys

(2026-11-shopware-shopware-release-notes-2)

Allow extension-owned keys in a mapped DAL JSON field with `allowAdditionalProperties: true`. The mapped properties retain their field serializers and additional keys pass through unchanged.

```php
new JsonField('config', 'config', [new IntField('position', 'position')], allowAdditionalProperties: true);
```

## Cloning, versions and state machines

### Clone overwrite permissions

(2026-11-shopware-shopware-release-notes-3)

The Admin API clone action and `CloneBehavior` validate field write protection and permissions on explicit overwrites, including nested associations, translations and extensions. The root clone requires create permission, while associated overwrites require create for new records or update for existing records. Partial association overwrites and `null` to suppress copying are supported. Values copied from the source need no additional association write privilege.

### Cloning entities with `wasModifiedByUser`

(6.7.13.0)

Entity cloning drops the write-protected `wasModifiedByUser` value from the insert, so the clone starts as a fresh, unmodified record. This applies to `POST /api/_action/clone/mail-template/{id}` and to extension entities that use the field.

### Product and promotion duplication

(2026-09-shopware-shopware-release-notes-2)

6.7.14.2 and 6.6.10.27 restore product and promotion duplication while handling protected counts. Duplicated products have the correct variant count, and duplicated promotions start with zero total redemptions and zero redemptions per customer.

### State machine action conflicts

(2026-10-shopware-shopware-release-notes)

If an action from one source state has several destinations, the oldest transition wins. Conflicting writes and resolutions are deprecated. With `v6.8.0.0`, existing duplicates are removed and uniqueness is enforced. Give an extension transition its own action name when it has a different destination.

### Version cleanup event

(2026-09-shopware-shopware-release-notes-1)

Plugins can subscribe to `CleanupVersionEvent` to protect version records from scheduled cleanup. Use `getCleanupTime()` for the same cutoff the task uses.

### Versioned order and category tags

(2026-10-shopware-shopware-release-notes)

Order and category versions copy their tag assignments and merge changes into live on version merge. Reads, filters, aggregations, association routes and nested `tags` writes follow the context version. Direct writes to `order_tag` or `category_tag` target live unless the row carries `orderVersionId` or `categoryVersionId`.

## Custom field declarations

### Declarative custom fields, search and related entities

(6.7.13.0)

Put custom field sets for plugins or apps in `Resources/config/custom-fields.xml` to have them managed on install, update and uninstall. In apps the file takes precedence over inline `<custom-fields>` in `manifest.xml`, which is deprecated for removal in 6.8. The XML DTOs moved from `Shopware\Core\Framework\App\Manifest\Xml\CustomField` to `Shopware\Core\System\CustomField\Xml`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<custom-fields xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/shopware/shopware/trunk/src/Core/System/CustomField/Schema/custom-fields-1.0.xsd">
    <custom-field-set>
        <name>my_plugin_fields</name>
        <label>Product details</label>
        <related-entities><product/></related-entities>
        <fields>
            <text name="my_plugin_material"><label>Material</label></text>
        </fields>
    </custom-field-set>
</custom-fields>
```

(6.7.13.0)

Insert `<include-in-search>true</include-in-search>` inside the field element to set `includeInSearch` on creation. It defaults to `false` and works in both file-based and inline app XML. Searchable product fields are indexed and can be ranked under **Settings > Search**.

(upgrade-guide-6.7)

Apps can declare custom field sets for `unit` and `newsletter_recipient`. Keep `custom-field-set` names unique within each app manifest.

(2026-09-shopware-shopware-release-notes-1)

Add `<media_folder/>` or `<media_folder_configuration/>` under `<related-entities>` in an app's `Resources/config/custom-fields.xml`. Use the configuration entity for values that should be shared by folders with `useParentConfiguration`.

## System configuration

### Arrays in static system configuration

(2026-11-shopware-shopware-release-notes-2)

`shopware.system_config` in `config/packages` accepts array values. Set a sales-channel value to `[]` to clear the array inherited from the default scope. A more specific sales-channel value still overrides an empty default.

### Plugin configuration defaults

(upgrade-guide-6.7)

Plugin configuration defaults follow the declared field type. `checkbox` and `bool` yield booleans, `int` and `float` yield their respective numeric types, and other fields yield strings.

### System configuration definition getters

(2026-11-shopware-shopware-release-notes-2)

Replace `ConfigurationService::getConfiguration()` and `getResolvedConfiguration()` with `getSystemConfigDefinition()` and `getResolvedSystemConfigDefinition()` before 6.8.

### System configuration extensions

(upgrade-guide-6.7)

Use the respective `SystemConfigException` factories in place of `InvalidDomainException`, `InvalidKeyException` and `InvalidSettingValueException` before their removal in 6.8. `SystemConfigService::trace()` and `getTrace()` are deprecated no-ops.

### Tabs in plugin system configuration

(2026-11-shopware-shopware-release-notes-2)

Plugin configuration cards can be grouped into optional tabs. Cards outside a tab appear under **General**. [Configuration example](https://github.com/shopware/shopware/blob/v6.7.16.0/RELEASE_INFO-6.7.md#system-configuration-tabs)

## Rule Builder and flow conditions

### Boolean custom fields in Rule Builder

(2026-11-shopware-shopware-release-notes-3)

Rules can match falsy values on switch and checkbox custom fields, so an unchecked field can be an explicit rule value.

### Descriptions in entity select results

(2026-11-shopware-shopware-release-notes-2)

Pass `descriptionProperty`, `descriptionFormatter` and optional `descriptionFormatterArgs` to `sw-entity-single-select` or `sw-entity-multi-select`, or supply them to `RuleConfig::entitySelectField()`. The formatter names a registered filter. The `breadcrumb` filter joins breadcrumb segments with ` / ` by default.

```php
$ruleConfig->entitySelectField('categoryIds', CategoryDefinition::ENTITY_NAME, true, [
    'descriptionProperty' => 'breadcrumb',
    'descriptionFormatter' => 'breadcrumb',
]);
```

### Event data collection inheritance

(2026-09-shopware-shopware-release-notes-2)

Use composition for extensions of `Shopware\Core\Framework\Event\EventData\EventDataCollection`. The class becomes `final` in 6.8.

### Generic Rule Builder category conditions

(upgrade-guide-6.7)

`cartLineItemInCategory` now uses `sw-condition-generic`, and `sw-condition-line-item-in-category`, `sw-condition-line-item-purchase-price` and `sw-condition-is-net-select` are deprecated for removal in 6.8.

### Order age rule

(2026-11-shopware-shopware-release-notes-2)

`orderDaysSincePlaced` compares `orderDate` with the current date in calendar days. For orders placed within the last 30 days, set `operator: '<='` and `daysPassed: 30`. PHP extensions can evaluate `Shopware\Core\Content\Flow\Rule\OrderDaysSincePlacedRule` in a `FlowRuleScope`.

### Product stream filter blocks

(upgrade-guide-6.7)

Move overrides of `sw_product_stream_filter` and `sw_product_stream_filter_container` to `sw_condition_base` and `sw_condition_base_content` respectively before 6.8.

### Rule Builder condition errors

(upgrade-guide-6.7)

Custom condition components should read errors from the `rule_condition` entity error store and inherit `currentError` from `sw-condition-base`. The per-condition `conditionValue*Error` properties, `generic-condition.mixin.ts`'s `currentError` and the type selector's `hasError` prop were removed.

### Rule Builder conditions on non-product items

(2026-10-shopware-shopware-release-notes)

6.7.15.1 restores evaluation of custom, credit and extension line items based on the data they carry. This also applies to negated rules and conditions that match all items.

### Rule Builder line item matching

(6.7.13.0)

A line item condition's `getConfig()` now controls whether the **all / at least one** toggle is shown via `isMatchAny`.

### Rule Builder purchase price type

(6.7.13.0)

`LineItemPurchasePriceRule` (`cartLineItemPurchasePrice`) now stores `type` with value `gross` or `net`. Update integrations that write the old `isNet` boolean. The Administration now renders this condition with `sw-condition-generic`.

### Rule comparison behavior

(upgrade-guide-6.7)

For a missing birthday and an operator other than `OPERATOR_EMPTY`, `CustomerBirthdayRule::match()` returns whether the operator is negative. An unsupported operator in `LineItemCustomFieldRule::match()` raises `RuleException::unsupportedOperator()`. Stop extending `RuleComparison` before it becomes final in 6.8, when `date()` and `datetime()` also widen `$ruleValue` to `\DateTime|string|array`.

### Rules for items without a list price

(2026-11-shopware-shopware-release-notes-2)

In **Item with price/list price ratio**, only **Is not equal to** and **Is empty** match a line item without a list price. Replace **Is equal to 0** with **Is empty** if the rule is meant to select items without a list price.

## Import and export contracts

### Customer import numbering

(2026-10-shopware-shopware-release-notes)

Customer imports reject `customerNumber` values that fail the resolved sales channel's number range pattern and put the rows in the invalid-records file. Custom increment storages can implement `AbstractIncrementStorage::increaseToAtLeast()` to advance their state without lowering higher values.

### Import/export profile identifiers

(upgrade-guide-6.7)

Use `getTechnicalName()`, `setTechnicalName()` and `--profile-technical-name` in place of the former profile name APIs and command option. Overrides of `ImportExportFactory::create()` must accept the optional `bool $useBatchImport` argument.

### Import/export profile translations

(2026-11-shopware-shopware-release-notes-2)

Use the technical profile name in place of translated labels. With `v6.8.0.0` active, constructors for `ImportExportProfileTranslationDefinition`, `ImportExportProfileTranslationEntity` and `ImportExportProfileTranslationCollection` throw. Profiles can now be created in any content language, so remove references to the deprecated `sw-import-export.profile.addNewProfileTooltipLanguage` snippet.
