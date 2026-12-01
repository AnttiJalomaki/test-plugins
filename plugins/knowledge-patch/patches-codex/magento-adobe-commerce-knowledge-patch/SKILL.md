---
name: magento-adobe-commerce-knowledge-patch
description: Magento / Adobe Commerce
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Magento Open Source / Adobe Commerce

Load this skill when upgrading installations, adapting extensions, operating
services, or updating storefront API clients for Magento Open Source or Adobe
Commerce. The references contain the complete guidance and source attribution.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platform and Operations](references/platform-and-operations.md) | PHP, databases, search, queues, caches, security, Admin, indexing, cron, maintenance, email, FedEx, support dates |
| [Extensions and Frontend](references/extensions-and-frontend.md) | Libraries, storage adapters, editors, dependency injection, extension contracts, CSS, asset integrity, translations |
| [Catalog APIs and GraphQL Runtime](references/catalog-api-and-runtime.md) | Catalog configuration, CSV, REST, SOAP, gallery inheritance, catalog queries, request processing, B2B |
| [GraphQL Cart and Checkout](references/graphql-cart-and-checkout.md) | Cart mutations, stock errors, pickup, pricing, gifts, coupons, checkout agreements, Braintree |
| [GraphQL Customers, Orders, Gifts, and Returns](references/graphql-customers-orders-and-returns.md) | Authentication, addresses, website scope, order history, guest lookup, cancellation, returns, credits, rewards, wishlists |

## Breaking changes and deprecations

### Adobe Commerce platform and integrations

- PHP 8.4 is supported alongside 8.3. PHP 8.2 is compatible for upgrades only;
  sites on 8.1 must move to 8.3 before upgrading.
- Composer moves to 2.8.x and PHPUnit moves from 9 to 10. Composer declares
  `ext-ftp`, used for CSV imports over FTP.
- Use OpenSearch 2.19 for on-premises and cloud infrastructure deployments.
  Elasticsearch 7 and 8 are unsupported despite deprecated Admin entries and
  modules and classes remaining in the codebase.
- Installations using classic mirrored queues must migrate them to quorum
  queues before upgrading RabbitMQ. RabbitMQ 4.x is supported.
- When upgrading MySQL 8.0 to 8.4, disable `restrict_fk_on_non_standard_key`
  to keep foreign keys referencing a non-unique or partial key usable.
  The equivalent server flag is `--skip-restrict-fk-on-non-standard-key`.
- Extensions must account for Monolog 3.x, `wikimedia/less.php` 5.x and Uppy
  4.4.0. TinyMCE 5 is removed.
- `laminas/laminas-file`, `laminas/laminas-mail`, `laminas/laminas-mime` and
  `laminas/laminas-oauth` are replaced by other packages or native PHP functionality.
- Key rotation moves from Admin to the CLI. The CLI also supports re-encrypting
  affected system configuration, payment and custom-field data.
- **System > Support > Data Collector** is removed. Braintree removes Sofort
  and Giropay.

### Magento Open Source extension dependencies and contracts

- `league/flysystem` moves from 2.x to 3.x. Extensions installing their own
  storage adapter must use one compatible with Flysystem 3.
- `php-amqplib/php-amqplib` moves to 3.x. Queue extensions must allow that
  major version in their Composer constraints.
- The legacy jQuery File Uploader library and ExtJS directory are removed.
  Admin customizations referencing them can use Uppy for uploads and jsTree
  for tree widgets. RequireJS is updated to 2.3.7.
- The WYSIWYG editor and Page Builder use TinyMCE 7. Plugins can again return
  widget objects with methods callable by their consumers.
- `Magento\Catalog\Model\ProductRepository` again takes the product
  initialization helper as its second constructor parameter.
- `getShipmentsCollection()` and `getCreditmemosCollection()` return unloaded
  collections. Apply additional filters or ordering before loading them.

### Adobe Commerce API contracts

- `Magento_Sales` endpoints honor the website access assigned to the REST
  admin token's user. `/V1/customers/password` enforces Admin reset constraints.
- `updateCartItems` returns error details in a successful response; clients
  must inspect the mutation payload. Stock feedback includes
  `InsufficientStockError` and `CartItemInterface.not_available_message`.
- `OrderTotal.subtotal` is deprecated in favor of `subtotal_excl_tax` and
  `subtotal_incl_tax`.
- Expired customer tokens return HTTP `401`. Guest lookup through `guestOrder`
  and `guestOrderByToken` uses `lastname` in place of `postcode`.
- Zero-total carts expose only the Free payment method.

## Operations quick reference

### Adobe Commerce administration and indexing

- Duo uses Web SDK v4 and Universal Prompt. Update Admin configuration with
  a Client ID and Secret. The default **OTP Window** changes from `1` to `29`.
- New ACL resources from custom modules require explicit grants to existing
  roles. Design values locked through `bin/magento config:set --lock-env` or
  `--lock-conf` can no longer be changed in Admin.
- New indexers default to **Update by Schedule**; existing selections remain.
  Customer Grid updates in scheduled mode appear after cron runs.
- Switching to **Update on Save** drops unused changelog tables and marks
  the index invalid. `MAGENTO_DC_INDEXER__USE_APPLICATION_LOCK=false` disables
  application locking.
- Maintenance mode accepts CIDR ranges in its IP allow list. Parsers of
  `bin/magento maintenance:status` should expect `enabled` or `disabled`
  instead of `active` or `not active`.
- Valkey 8.x and Varnish 7.6.x are supported. Redis cache garbage collection
  uses Lua mode by default; Admin offers **Export VCL for Varnish 7**.
- With asynchronous sales email sending enabled, `async_sending_attempts`
  limits failed-send attempts. Emails skipped while communication is disabled
  are no longer sent when it is re-enabled.
- Configure the separate FedEx Tracking API credentials for REST shipment tracking.

### Magento Open Source workers, sessions, and caches

- Cron maintenance clears `cron_schedule` entries for inactive or removed
  modules. Logging captures stdout and stderr, including separate-process groups.
- Analytics DataExport stages files in an instance-specific location under
  the system temporary directory. Give the worker access to that directory.
- Redis session connections can be retried; the session handler supports
  `colinmollenhour/php-redis-session-abstract` 2.0.0.
- Built-in full-page cache keys ignore marketing query parameters. Varnish
  also ignores tracking parameters such as `gad_source`, `srsltid` and `msclkid`.

## Extension and frontend quick reference

- In Adobe Commerce, `bin/magento setup:di:compile` fails for preferences
  pointing to nonexistent or excluded classes. `bin/magento dev:di:info` can
  inspect a specific area. CLI integrations can use Symfony's
  `CommandLoaderInterface` to defer constructing commands.
- In Magento Open Source, `bin/magento setup:di:compile` generates correct
  interceptor methods for plugins configured with a virtual type, matching
  runtime compilation.
- Adobe Commerce stores Subresource Integrity hashes under `pub/static` by
  area (`adminhtml`, `base`, `frontend`). Cache flushing no longer requires
  redeploying static content to restore hashes.
- Adobe Commerce server-side Less generates source maps in developer mode;
  Grunt maps omit `/pub`. The critical head block emits critical CSS before
  assets, and final CSS excludes styles from disabled modules.
- In Magento Open Source, `bin/magento i18n:collect-phrases -o` collects
  multiline JavaScript and `.phtml` template phrases into the translation file.

## Catalog and data quick reference

- Adobe Commerce's **Apply transliteration for product URL** controls
  transliteration. **Product URL Rewrite Scope** offers **Store view** or
  **Website** when product edits generate rewrites.
- Adobe Commerce enforces a unique `(option_id, store_id)` pair in
  `eav_attribute_option_value`. Single-Store Mode synchronizes the default
  store view's product, category and design values with website scope.
- Adobe Commerce product CSV export preserves datetime time components, and
  import can update them. Product import enforces attribute uniqueness;
  stock-source imports reject nonnumeric quantities that previously became zero.
- In Magento Open Source, with **Share Customer Accounts** set to **Global**,
  importing a customer updates the existing account for that email address.
  Customer `created_at` exports use store timezone.
- In a store-view product update, omitting `media_gallery_entries` or passing
  `{"media_gallery_entries": null}` in product data preserves current gallery
  inheritance. Setting an individual gallery-entry field such as `label` or
  `position` to `null` restores that field's inheritance from global scope.
- Adobe Commerce B2B sitemap generation respects public shared-catalog and
  category permissions. REST shared-catalog assignments appear after partial
  indexing; `sales_clean_quotes` preserves quotes used in purchase orders.

## GraphQL quick reference

### Catalog and request behavior

- Adobe Commerce supports custom scalar types; default maximum query
  complexity rises from `300` to `1000`. Product queries support multi-field
  sorting and matching result sets beyond 10,000 products.
- Adobe Commerce `ProductInterface.quantity` returns available stock or
  `null` according to Admin settings. `trackViewedProduct` is exposed to
  guests and signed-in customers.
- In Magento Open Source, when `products` is filtered by `category_uid`, set
  `includeDirectChildrenOnly` to limit category aggregation to immediate children.
- Magento Open Source header processors run once, after the header value
  passes validation.
  Responses omit `private_content_version` when sessions are disabled.
- New queries expose encoded `uid` values for the applied customer group,
  customer segments, and cart rules. B2B company management queries and
  mutations have the restored `customer_id` field.

### Cart mutations, gifts, and pricing

- Magento Open Source's `clearCart` removes all items from a cart.
  `setShippingAddressesOnCart` accepts a pickup location without `address`
  or `customer_address_id`.
- Magento Open Source's `CartItemInterface.is_available` reflects configurable
  product availability and is false when requested quantity exceeds salable stock.
  `cart.rules` returns an empty list when no active rule applies.
- Adobe Commerce's `addProductsToCart` matches SKUs case-insensitively.
  `CartPrices` adds `grand_total_excluding_tax`.
- Select `OrderTotal.grand_total_excl_tax` for an order's tax-exclusive grand total.
- `applyGiftCardToCart` returns specific errors for conditions such as expired
  or zero-balance cards and rejects additional cards once the cart total is zero.
- Removing the final cart item clears gift options. On sign-in, a guest cart
  merging into an existing customer cart resolves gift options by priority,
  so the merged cart can retain existing gift selections.
- `applyCouponsToCart` enforces reCAPTCHA when enabled for the storefront coupon form.

### Customers, orders, and returns

- `exchangeExternalCustomerToken` authenticates via an integration token and
  returns a customer token together with associated customer data.
- `updateCustomer`, `updateCustomerV2`, and `contactUs` enforce reCAPTCHA
  when enabled for the corresponding storefront form.
- Magento Open Source customer and cart queries verify customer existence on
  the requested website, including non-default websites.
- Adobe Commerce's `customer.addressesV2` paginates saved addresses.
  `OrderAddress` includes custom attributes in guest order responses as well.
- Adobe Commerce registered customers use `cancelOrder`. Guests use
  `requestGuestOrderCancel` with an order token, then `confirmCancelOrder`.
  Customers cannot cancel partially shipped orders.
- Commerce's `requestReturn` supports guest returns. Return eligibility
  reflects quantities already in the return process.
- Historical order items retain product details when purchased products
  subsequently go out of stock. `clearWishlist` removes every wishlist item
  in one request.

## Braintree checkout quick reference

- In Adobe Commerce, PayPal and Google Pay Express calculate shipping methods
  from the wallet address and display choices in the modal. Merchants can
  enable or disable the separate review page.
- Apple Pay and Google Pay Express show itemized cart amounts in the modal.
  PayPal shipments send carrier and tracking number to buyer and merchant
  PayPal accounts.
- Bundled Braintree SDKs move to PHP 6.21.0 and JavaScript 3.112.0. PayPal
  button rendering receives `data-page-type` to identify the originating page.
