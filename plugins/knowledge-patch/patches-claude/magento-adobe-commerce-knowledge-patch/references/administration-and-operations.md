# Administration and operations

## Admin security, configuration, and removed tools

### Support Data Collector removal (2.4.8-adobe-commerce)

The **System > Support > Data Collector** tool is removed.

### Encryption-key management (2.4.8-adobe-commerce)

Key rotation moves from Admin to the CLI. The CLI also supports re-encrypting affected system configuration, payment and custom-field data.

### Admin two-factor authentication (2.4.8-adobe-commerce)

Duo moves to Web SDK v4 and Universal Prompt. Update the Admin configuration with a Client ID and Secret. The default **OTP Window** changes from `1` to `29`.

### Admin access and configuration locks (2.4.8-adobe-commerce)

New ACL resources from custom modules require explicit grants to existing roles. Design configuration values locked through `bin/magento config:set --lock-env` or `--lock-conf` can no longer be changed in Admin.

### Required regions during upgrades (2.4.8-magento-open-source)

When an upgrade adds a country with required states or regions, it adds that country to `general/region/state_required` and preserves the existing selections.

## Maintenance, indexing, cron, and workers

### Maintenance CLI (2.4.8-adobe-commerce)

Maintenance mode accepts CIDR ranges in its IP allow list. Scripts parsing `bin/magento maintenance:status` should expect `enabled` or `disabled` in place of `active` or `not active`.

```sh
bin/magento maintenance:allow-ips 192.0.2.0/24
```

### Scheduled indexing (2.4.8-adobe-commerce)

New indexers default to **Update by Schedule**. Existing mode selections are preserved, and Customer Grid updates in scheduled mode appear after cron runs. Switching to **Update on Save** drops unused changelog tables and marks the index invalid. `MAGENTO_DC_INDEXER__USE_APPLICATION_LOCK=false` now disables application locking.

### Cron cleanup and diagnostics (2.4.8-magento-open-source)

Cron maintenance clears entries in `cron_schedule` for jobs from inactive or removed modules. Cron logging captures stdout and stderr, including for groups that run in separate processes.

### Analytics export temporary files (2.4.8-magento-open-source)

Analytics DataExport stages files in an instance-specific location under the system temporary directory. Give the worker access to that directory.

## Extension CLI, dependency injection, and PHP contracts

### Extension CLI and dependency injection (2.4.8-adobe-commerce)

`bin/magento setup:di:compile` fails for preferences that point to nonexistent or excluded classes. `bin/magento dev:di:info` can inspect a specific area. CLI integrations can use Symfony's `CommandLoaderInterface` to defer constructing commands.

### Virtual types in plugin configuration (2.4.8-magento-open-source)

`bin/magento setup:di:compile` generates the correct interceptor methods for plugins configured with a virtual type, matching runtime compilation.

### Product repository constructor (2.4.8-magento-open-source)

`Magento\Catalog\Model\ProductRepository` again takes the product initialization helper as its second constructor parameter. Subclasses can use that constructor signature.

### Page-cache extension properties (2.4.8-magento-open-source)

Subclasses of `Magento\Framework\App\PageCache\Version` can again access its cookie-related constructor properties, which are protected.

### Order shipment and credit memo collections (2.4.8-magento-open-source)

`getShipmentsCollection()` and `getCreditmemosCollection()` return unloaded collections. Apply additional filters or ordering before loading them.

## Static assets, themes, and translations

### Static asset integrity (2.4.8-adobe-commerce)

Subresource Integrity hashes are stored under `pub/static` by area (`adminhtml`, `base`, `frontend`), so flushing caches no longer requires redeploying static content to restore hashes.

### Theme and static CSS output (2.4.8-adobe-commerce)

Server-side Less compilation generates source maps in developer mode, and Grunt-generated maps omit the `/pub` prefix. The new critical head block emits critical CSS before assets. Final CSS excludes styles from disabled modules.

### Phrase collection (2.4.8-magento-open-source)

`bin/magento i18n:collect-phrases -o` now collects multiline JavaScript phrases and phrases from `.phtml` templates into the translation file.

## Catalog configuration and CSV data

### Product URL configuration (2.4.8-adobe-commerce)

Under **Stores > Configuration > Catalog > Catalog > Search Engine Optimization**, **Apply transliteration for product URL** controls transliteration. **Product URL Rewrite Scope** lets merchants choose **Store view** or **Website** when product edits generate rewrites.

### Catalog layouts and attribute data (2.4.8-adobe-commerce)

Product layouts can be customized by attribute set. `eav_attribute_option_value` now enforces a unique `(option_id, store_id)` pair. Enabling Single-Store Mode synchronizes the default store view's product, category and design values with website scope.

### CSV value handling (2.4.8-adobe-commerce)

Product CSV export preserves the time component of datetime attributes, and import can update it. With **Fields Enclosure** enabled, values in `additional_attributes` are double-quoted. Product import enforces attribute uniqueness, and stock-source CSV imports reject nonnumeric quantities that previously became zero.

### Global customer account CSV imports (2.4.8-magento-open-source)

With **Share Customer Accounts** set to **Global**, importing a customer updates the existing account for that email address. CSV exports render customer `created_at` values in the store timezone.

## REST, SOAP, and B2B administration

### REST request scope and validation (2.4.8-adobe-commerce)

`Magento_Sales` endpoints honor the website access assigned to the REST admin token's user. `/V1/customers/password` enforces the Admin reset constraints, and order comments can set a status belonging to the order's current state. The tier-price API rejects duplicate website and customer-group price entries that Admin would reject.

### REST product lookups with slash-containing SKUs (2.4.8-magento-open-source)

OAuth 1.0 REST product GET requests can look up SKUs containing a forward slash.

### Category writes through web APIs (2.4.8-magento-open-source)

REST and SOAP can set a category's `default_sort_by`. Category URL keys created via REST can preserve special characters.

### REST product gallery inheritance (2026-05-magento-open-source-adobe-commerce-release-notes)

In a store-view product update, omitting `media_gallery_entries` or passing `{"media_gallery_entries": null}` in the product data preserves the gallery's current inheritance. Set an individual field such as `label`, `position`, `disabled`, `video_title`, or `video_description` to `null` within its gallery entry to restore that field's inheritance from global scope.

### Commerce B2B catalog and purchase-order behavior (2.4.8-adobe-commerce)

Sitemap generation respects public shared-catalog and category permissions. Shared-catalog assignments made via REST appear after partial indexing, and `sales_clean_quotes` preserves quotes used in purchase orders. GraphQL company creation accepts `custom_attributes` for the company administrator.
