---
name: magento-adobe-commerce-knowledge-patch
description: Magento / Adobe Commerce
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Magento / Adobe Commerce compatibility guidance

Load this skill when upgrading platform services, maintaining extensions,
changing Admin operations, or implementing storefront APIs and checkout flows.
Use the topic references for complete guidance and product-specific details.
Reference headings carry source-batch attributions; preserve those product and
release distinctions when applying an item.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platform upgrades and services](references/platform-upgrades-and-services.md) | PHP, Composer, libraries, databases, search, queues, caches, support dates |
| [Administration and operations](references/administration-and-operations.md) | Admin security, maintenance, indexing, cron, extension contracts, assets, catalog, CSV, REST, SOAP, B2B |
| [GraphQL carts and catalog](references/graphql-carts-and-catalog.md) | Execution, catalog queries, configuration, cart mutations, stock, pickup, pricing, coupon protection |
| [GraphQL customers and orders](references/graphql-customers-and-orders.md) | Authentication, addresses, website scope, wishlists, company IDs, order history, guest lookup, cancellation |
| [Payments, gifts, and returns](references/payments-gifts-and-returns.md) | Braintree, checkout agreements, coupons, gifts, credits, returns, rewards, sales email, FedEx |

## Breaking changes, removals, and upgrade requirements

### Adobe Commerce runtime and services

- PHP 8.4 is supported alongside 8.3. PHP 8.2 is compatible for upgrades only;
  sites on 8.1 must move to 8.3 before upgrading.
- Composer moves to 2.8.x and PHPUnit moves from 9 to 10. Composer declares
  `ext-ftp`, used for CSV imports over FTP.
- Extensions must account for Monolog 3.x, `wikimedia/less.php` 5.x and Uppy 4.4.0.
- MariaDB 11.4 LTS and MySQL 8.4 LTS are supported alongside MariaDB 10.6 and
  MySQL 8.0. MySQL defaults to `utf8mb4`.
- When upgrading MySQL 8.0 to 8.4, disable `restrict_fk_on_non_standard_key`
  to keep foreign keys referencing non-unique or partial keys usable.
  The equivalent server flag is `--skip-restrict-fk-on-non-standard-key`.

```ini
[mysqld]
restrict_fk_on_non_standard_key=OFF
```

- Use OpenSearch 2.19 for on-premises and cloud infrastructure deployments.
  Elasticsearch 7 and 8 are unsupported even though deprecated Admin entries,
  modules and classes remain.
- RabbitMQ 4.x is supported. Cloud infrastructure and on-premises installations
  using classic mirrored queues must migrate them to quorum queues before
  upgrading RabbitMQ.

### Removed libraries, tools, and payment methods

- Adobe Commerce removes TinyMCE 5. `laminas/laminas-file`,
  `laminas/laminas-mail`, `laminas/laminas-mime` and `laminas/laminas-oauth`
  are replaced by other packages or native PHP functionality.
- Magento Open Source removes the legacy jQuery File Uploader library and
  ExtJS directory. Admin customizations referencing them can use Uppy for
  uploads and jsTree for tree widgets. The WYSIWYG editor and Page Builder
  use TinyMCE 7.
- Magento Open Source moves `league/flysystem` from 2.x to 3.x; extensions
  installing their own storage adapter must use one compatible with Flysystem 3.
- Magento Open Source moves `php-amqplib/php-amqplib` to 3.x; queue extensions
  must allow that major version in their Composer constraints.
- Adobe Commerce removes **System > Support > Data Collector**.
- Adobe Commerce's Braintree integration removes Sofort and Giropay.

### Adobe Commerce CLI and API contract changes

- Scripts parsing `bin/magento maintenance:status` should expect `enabled` or
  `disabled` in place of `active` or `not active`.
- `bin/magento setup:di:compile` fails for preferences pointing to nonexistent
  or excluded classes.
- GraphQL `updateCartItems` returns error details in a successful response;
  clients must inspect the mutation payload.
- Guest order lookup through `guestOrder` and `guestOrderByToken` uses
  `lastname` in place of `postcode`.
- Expired GraphQL customer tokens return HTTP `401`.
- `OrderTotal.subtotal` is deprecated in favor of `subtotal_excl_tax` and
  `subtotal_incl_tax`.

## Admin security and operations

The following operational changes apply to Adobe Commerce:

- Encryption-key rotation moves from Admin to the CLI. The CLI also supports
  re-encrypting affected system configuration, payment and custom-field data.
- Duo uses Web SDK v4 and Universal Prompt. Update Admin configuration with
  a Client ID and Secret. The default **OTP Window** changes from `1` to `29`.
- New ACL resources from custom modules require explicit grants to existing
  roles. Design values locked with `bin/magento config:set --lock-env` or
  `--lock-conf` can no longer be changed in Admin.
- New indexers default to **Update by Schedule**; existing selections remain.
  Customer Grid updates in scheduled mode appear after cron runs.
- Switching to **Update on Save** drops unused changelog tables and marks
  the index invalid. `MAGENTO_DC_INDEXER__USE_APPLICATION_LOCK=false`
  disables application locking.
- Maintenance mode accepts CIDR ranges in its IP allow list:

```sh
bin/magento maintenance:allow-ips 192.0.2.0/24
```

- Subresource Integrity hashes are stored under `pub/static` by area
  (`adminhtml`, `base`, `frontend`); flushing caches no longer requires
  redeploying static content to restore hashes.
- Valkey 8.x is supported. Lua mode is enabled by default for Redis cache
  garbage collection. Varnish 7.6.x is supported, with Admin's
  **Export VCL for Varnish 7** action.

For Magento Open Source, cron maintenance removes schedule entries for inactive
or removed modules, and logging captures stdout and stderr, including for groups
that run in separate processes. Analytics DataExport workers need access to the
instance-specific staging location under the system temporary directory.

## Catalog data and REST behavior

- Adobe Commerce `Magento_Sales` endpoints honor the website access assigned
  to the REST admin token's user. `/V1/customers/password` enforces Admin
  reset constraints.
- Adobe Commerce enforces unique `(option_id, store_id)` pairs in
  `eav_attribute_option_value`. Product import enforces attribute uniqueness;
  stock-source CSV imports reject nonnumeric quantities that previously became zero.
- Magento Open Source OAuth 1.0 REST product GET requests support SKUs
  containing a forward slash. REST and SOAP can set category `default_sort_by`.
- For store-view product updates, omitting `media_gallery_entries` or passing
  `{"media_gallery_entries": null}` preserves current gallery inheritance.
  Set an individual gallery-entry field such as `label`, `position`, `disabled`,
  `video_title`, or `video_description` to `null` to restore that field's
  inheritance from global scope.

## GraphQL catalog, carts, and checkout

Adobe Commerce changes include:

- Custom scalar types are supported. Default maximum query complexity rises
  from `300` to `1000`; product queries support multi-field sorting and
  matching result sets beyond 10,000 products.
- `ProductInterface.quantity` returns available stock or `null` according to
  Admin settings. `trackViewedProduct` is exposed to guests and signed-in customers.
- Stock feedback includes `InsufficientStockError` and
  `CartItemInterface.not_available_message`. Zero-total carts expose only
  the Free payment method; `addProductsToCart` matches SKUs case-insensitively.
- `CartItemPrices` adds `original_item_price` before all discounts,
  `original_row_total` and `row_total_including_catalog_discounts_only`.
  `CartPrices` adds `grand_total_excluding_tax`.

Magento Open Source changes include:

- With a `category_uid` product filter, `includeDirectChildrenOnly` limits
  category aggregation to immediate children. Aggregations also honor
  **Catalog > Layered Navigation > Display Category Filter**.
- `setShippingAddressesOnCart` accepts a pickup location without `address`
  or `customer_address_id`.
- `CartItemInterface.is_available` reflects configurable-product availability
  and returns false when requested quantity exceeds salable stock.
- `cart.rules` returns an empty list when no active rule applies.
- Storefronts can use `clearCart` to remove all items from a cart.

`applyCouponsToCart` enforces reCAPTCHA when enabled for the storefront coupon
form. See the cart reference for exact query examples and source attributions.

## GraphQL customers and orders

Adobe Commerce's `generateCustomerToken` distinguishes unconfirmed email
addresses, and `resendConfirmationEmail` resends confirmation.
`customer.addressesV2` paginates saved addresses. Guest orders associate with
registered customers by matching email.

For Adobe Commerce cancellation, registered customers use `cancelOrder`.
Guests use `requestGuestOrderCancel` with an order token, then
`confirmCancelOrder`. `CancelOrderOutput` includes detailed error codes;
customers cannot cancel partially shipped orders. `CustomerOrder.available_actions`
is an enum list that omits `REORDER` when reordering is disabled.

Magento Open Source customer and cart queries verify customer existence on the
requested website, including non-default websites in multi-website installations.

Additional customer and order API guidance is in the customer reference:

- `exchangeExternalCustomerToken` authenticates via an integration token and
  returns a customer token with associated customer data.
- `clearWishlist` removes every wishlist item in one request.
- `updateCustomer`, `updateCustomerV2`, and `contactUs` enforce reCAPTCHA
  when enabled for the corresponding storefront form.
- `OrderTotal.grand_total_excl_tax` returns the order's tax-exclusive grand total.
- Historical order line items retain product details when the purchased product
  subsequently goes out of stock.
- Restored B2B `customer_id` returns the customer ID in company management
  queries and mutations.

## Payments, gifts, returns, and notifications

- Commerce `requestReturn` supports guest returns.
  `OrderItemInterface.quantity_return_requested` counts submitted quantities
  separately from `quantity_returned`; eligibility reflects quantities already
  in the return process.
- For Commerce, use object-valued `storeConfig.printed_card_priceV2`, and query
  products for `gift_wrapping_available` and object-valued `gift_wrapping_price`.
  `GiftCardCartItem` exposes `gift_message` and `gift_wrapping`, with wrapping
  discarded for virtual products.
- `applyGiftCardToCart` returns specific errors for conditions such as expired
  or zero-balance cards and rejects additional cards once the cart total is zero.
- Removing the last cart item clears gift options. At sign-in, a guest cart's
  merge into an existing customer cart resolves gift options by priority, so
  the merged cart can retain existing gift selections.
- Commerce GraphQL mutations and REST updates accept
  `reward_warning_notification` alongside `reward_update_notification`.
- Adobe Commerce `async_sending_attempts` limits failed sales-email attempts
  when asynchronous sending is enabled. Emails skipped while communication
  is disabled are no longer sent when it is re-enabled.
- Adobe Commerce's FedEx integration has separate Tracking API key
  configuration; configure those credentials for REST shipment tracking.
