# Extensions and framework

## Plugin scaffolding, lifecycle and entities

### Failed plugin activation

(Source: `6.7.13.0`.)

A failing post-activation subscriber now causes activation to restore the plugin's persisted `active` flag.

### Plugin entity definitions and migrations

(Source: `upgrade-guide-6.7`.)

Replace plugin `Resources/config/entities.xml` definitions with PHP `EntityDefinition` classes or attribute-based entities. Implement `EntityExtension::getEntityName()` and add foreign-key fields to many-to-many mapping definitions. Keep `MigrationStep::getCreationTimestamp()` between 1 and 2147483647. When uninstalling with `keepUserData=false`, migration records are removed before `uninstall()` runs, so reinstall can replay them after a failed cleanup.
When overriding Core classes, match their newly native-typed PHP properties. For named calls to `dropColumnIfExists()`, `dropForeignKeyIfExists()` and `dropIndexIfExists()` use `columnName`, `foreignKeyName` and `indexName` respectively.

### Plugin metadata writes

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Omit `plugin.path` and `plugin.managedByComposer` from generic Admin API writes. Plugin discovery and extension management own both fields.

### Plugin scaffolding options and attribute entities

(Source: `6.7.13.0`.)

Use `bin/console plugin:create MyPlugin MyNamespace --no-scaffold` to generate the required skeleton and skip optional generators.

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Plugin scaffolding generates attribute-based entities. The scaffolder's `--entities` option now accepts a value.

## Custom fields and extension configuration

### Arrays in static system configuration

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`shopware.system_config` in `config/packages` accepts array values. Set a sales-channel value to `[]` to clear the array inherited from the default scope. A more specific sales-channel value still overrides an empty default.

### Declarative custom fields, search and supported targets

(Source: `6.7.13.0`.)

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

(Source: `6.7.13.0`.)

Insert `<include-in-search>true</include-in-search>` inside the field element to set `includeInSearch` on creation. It defaults to `false` and works in both file-based and inline app XML. Searchable product fields are indexed and can be ranked under **Settings > Search**.

(Source: `upgrade-guide-6.7`.)

Apps can declare custom field sets for `unit` and `newsletter_recipient`. Keep `custom-field-set` names unique within each app manifest.

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Add `<media_folder/>` or `<media_folder_configuration/>` under `<related-entities>` in an app's `Resources/config/custom-fields.xml`. Use the configuration entity for values that should be shared by folders with `useParentConfiguration`.

### Plugin configuration defaults

(Source: `upgrade-guide-6.7`.)

Plugin configuration defaults follow the declared field type. `checkbox` and `bool` yield booleans, `int` and `float` yield their respective numeric types, and other fields yield strings.

### Shopware constraint constructors

(Source: `upgrade-guide-6.7`.)

Pass named constructor arguments where constraints previously took an options array, for example `new CustomerEmailUnique(salesChannelContext: $context)`.

### Symfony XML configuration migration

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Migrate Symfony service, route, and package XML in plugins, bundles, and project configuration before 6.8. Use `ContainerConfigurator` in `services.php`, `RoutingConfigurator` in `routes.php`, or YAML. App manifests, `config.xml`, and `custom-fields.xml` continue to use their existing XML formats.

### System configuration exceptions and definition getters

(Source: `upgrade-guide-6.7`.)

Use the respective `SystemConfigException` factories in place of `InvalidDomainException`, `InvalidKeyException` and `InvalidSettingValueException` before their removal in 6.8. `SystemConfigService::trace()` and `getTrace()` are deprecated no-ops.

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Replace `ConfigurationService::getConfiguration()` and `getResolvedConfiguration()` with `getSystemConfigDefinition()` and `getResolvedSystemConfigDefinition()` before 6.8.

## Framework APIs, dependencies and feature flags

### Core extension method signatures

(Source: `upgrade-guide-6.7`.)

Use `BuilderInterface` for `AbstractElasticsearchDefinition::buildTermQuery()` and `AbstractProductSearchQueryBuilder::build()` and `PromotionCollection` for the promotion gateway result. For sitemap factories accept the optional `string $domainId` argument in `create()`. Add `bool $recursive = false` to `TreeUpdater::batchUpdate()` overrides and forward it to the parent.
`ScheduledTaskHandler` takes a `Psr\Log\LoggerInterface` as its second constructor argument.

### Core namespace aliases

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Update `Shopware\Core\Framework\Plugin\Util\AssetService` imports and service IDs to `Shopware\Core\Framework\Adapter\Asset\AssetService`, and `Shopware\Elasticsearch\Product\SearchConfigLoader` to `Shopware\Core\Framework\DataAbstractionLayer\Search\SearchConfigLoader`. Old class names are aliases through 6.7 and are removed in 6.8. `AssetService` becomes internal in 6.8.

### Credential login extension

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`AccountService::loginByCredentials()` publishes `LoginByCredentialsExtension`. To supply authentication from an external identity provider, subscribe to `onPre()`, assign the authenticated context token to `$extension->result` and call `stopPropagation()`.

### Deprecated Composer dependencies

(Source: `6.7.13.0`.)

Declare `doctrine/inflector`, `symfony/monolog-bridge` or `symfony/proxy-manager-bridge` in your extension's `composer.json` if you use their classes. These packages will be dropped as core dependencies in the next major version.

### Domain exception migration

(Source: `upgrade-guide-6.7`.)

Catch `DataAbstractionLayerException` for prohibited `Entity` property access and `PropertyNotFoundException` for a missing property read through `Entity::get()`. Use `SystemConfigException::configurationNotFound()` and the `SnippetException::filterNotFound()` and `invalidSnippetFile()` factories instead of the removed exception classes.

### Event data collection inheritance

(Source: `2026-09-shopware-shopware-release-notes-2`.)

Use composition for extensions of `Shopware\Core\Framework\Event\EventData\EventDataCollection`. The class becomes `final` in 6.8.

### Extension XML parser

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Use the public `Shopware\Core\Framework\Util\XmlParser` for extension-supplied XML. It rejects document type declarations, and empty, missing or malformed extension XML now raises `UtilException` with `UTIL__XML_PARSING_FAILED` (HTTP 400). The core PHPStan rule `NoXmlUtilsParsingRule` flags direct calls to `XmlUtils::parse()` and `XmlUtils::loadFile()` outside tests.

### Major feature flags and individual previews

(Source: `2026-11-shopware-shopware-release-notes-2`.)

`V6_8_0_0=1` enables its subfeatures, including `JSON_LD_DATA` and `CACHE_REWORK`. Preview encoded media URL paths with `MEDIA_URL_PATH_ENCODING=1`, proportional taxes on percentage prices and split line items with `PROPORTIONAL_CART_TAXES=1`, or earlier persisted-cart deletion with `DELETE_CART_AFTER_ORDER_CREATION=1`. An explicit per-feature value overrides the major flag, for example `CACHE_REWORK=0`. Set `major` only on a subfeature and name its version-shaped parent. Any truthy `FEATURE_ALL` now enables every registered feature.

### Planned compatibility change attributes

(Source: `2026-09-shopware-shopware-release-notes-1`.)

Core uses attributes such as `ReturnTypeNarrowing`, `NewOptionalParameter`, and `BecomesFinal` under `Shopware\Core\Framework\Deprecation\BCChange` to identify upcoming API changes. Check `CallSiteCompatibilityChange` attributes for calls and `ExtenderCompatibilityChange` attributes for inheritance or overrides. Each supplies the target version and new declaration.

### Removed Core extension points

(Source: `upgrade-guide-6.7`.)

Use `CreateMigrationCommand` and `MigrationQueryGenerator` in place of `CreateSchemaCommand` and `SchemaGenerator`. Replace `AccountService::login()` with `loginByCredentials()` or `loginById()`.
Reference mail action and configuration constants on `SendMailAction`. `AttachmentLoader` and `AttachmentLoaderCriteriaEvent` were removed. Move `STATE_LOGGED_IN` and `STATE_CART_FILLED` references to `CacheStateSubscriber`, and `CURRENCY_COOKIE`, `CONTEXT_CACHE_COOKIE`, `SYSTEM_STATE_COOKIE` and `INVALIDATION_STATES_HEADER` references to `HttpCacheKeyGenerator`.

### Scheduled task handler migration

(Source: `6.7.13.0`.)

Handlers tagged `messenger.message_handler` receive a `ScheduledTaskExecutor` from the container. Call `setScheduledTaskExecutor()` if you instantiate a handler manually, such as in tests. The inline fallback and the protected `markTaskRunning()`, `markTaskFailed()` and `rescheduleTask()` methods are deprecated for removal in 6.8. For custom timing, implement `Shopware\Core\Framework\MessageQueue\ScheduledTask\DynamicallyScheduledTaskHandler` with `getNextExecutionTime(ScheduledTask $task, ScheduledTaskEntity $taskEntity): ?\DateTimeInterface`. Return `null` to use the normal `now + runInterval` schedule.

```php
$handler = new MyScheduledTaskHandler($scheduledTaskRepository, $logger);
$handler->setScheduledTaskExecutor(new ScheduledTaskExecutor($scheduledTaskRepository, $logger, $clock));
$handler($task);
```

### Service definitions gated by a major flag

(Source: `2026-11-shopware-shopware-release-notes-2`.)

Tag services scheduled for removal with `shopware.inactiveFeature` to remove them from the container when the flag is active. Deprecated aliases with an announced removal version are also removed in that mode. With a custom `APP_BUILD_DIR`, give each major mode its own directory. Restart workers or reboot the kernel after changing the flag.

```xml
<tag name="shopware.inactiveFeature" flag="v6.8.0.0"/>
```

## App scripts, packages and lifecycle

### App package file locations

(Source: `2026-11-shopware-shopware-release-notes-3`.)

Keep app icons, payment, shipping and flow action icons, and rule condition scripts inside the app directory. Paths outside it are treated as missing. CMS blocks must resolve inside the app's `cms/blocks` directory or install and update fail. Catch `Shopware\Core\Framework\App\Exception\AppCmsExtensionException` on 6.7 and `Shopware\Core\Framework\App\AppException` starting with 6.8.

### App translation fallback

(Source: `2026-11-shopware-shopware-release-notes-2`.)

When an app lacks the shop's default locale, translated app texts fall back to the main region of the same language, another region of that language, `en-GB`, then the first supplied translation. This applies to flows, Administration modules, custom fields, rules and document types, so a missing default-language flow label no longer prevents installation.

### Failed app activation

(Source: `2026-11-shopware-shopware-release-notes-2`.)

When activation fails, Shopware rolls back the app lifecycle handlers.

### Script response factories by hook

(Source: `6.7.13.0`.)

`Shopware\Core\Framework\Script\Api\ScriptResponseFactoryFacade::render()` is deprecated for removal in 6.8. Type `services.response` as the core facade for Admin API and Store API hooks. Use `Shopware\Storefront\Framework\Script\Api\StorefrontScriptResponseFactoryFacade` for Storefront hooks that render Twig. The deprecated method requires the Storefront bundle and a `SalesChannelContext` in 6.7.
