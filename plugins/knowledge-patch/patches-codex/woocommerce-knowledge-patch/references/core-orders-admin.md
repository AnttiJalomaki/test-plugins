# Core, Orders, and Admin

## Order lifecycle, stock, and metadata

### REST order edits adjust stock (9.7.0)

Editing order line items through the REST API now adjusts stock automatically for orders in `processing`, `on-hold`, or `completed` status. Take this into account if the integration also adjusts stock for those edits.

### Coupon recalculation on order edits (10.3.0)

WooCommerce reverts the coupon recalculation that ran when an existing order was edited or its status changed. [Coupon advisory](https://developer.woocommerce.com/2025/09/30/developer-advisory-coupon-discount-calculation-is-reverted-in-10-3/)

### Removed order items action timing (developer-advisories)

WooCommerce 11.0.0 changes the timing of the `woocommerce_removed_order_items` action. Database deletion is deferred until the order’s `save()`, so review callbacks that depend on when the deletion is persisted. [Removed order items advisory](https://developer.woocommerce.com/2026/07/29/removed-order-items-actions/)

### Order item deletion before save (11.1.0)

`WC_Abstract_Order::remove_order_items()` records the IDs present when removal is requested, allowing replacements added before `$order->save()` to survive the save. Extensions with custom order data stores should review their `get_item_ids()` and `delete_items_by_ids()` implementations. [Order item deletion advisory](https://developer.woocommerce.com/2026/08/31/changes-to-order-item-deletion/)

### Failed orders restore reduced stock (developer-advisories)

In WooCommerce 11.0, moving an order to `failed` restores stock that was reduced for that order. Review custom stock-restoration logic that runs on this status transition. [Failed order stock advisory](https://developer.woocommerce.com/2026/07/17/failed-order-stock-update/)

### Reserved order item metadata in the admin (developer-advisories)

Starting with WooCommerce 11.0.0, the order editor discards reserved order item meta keys entered through **Add meta** when saving. Update any workflow that relies on entering those keys there. [Reserved order item metadata advisory](https://developer.woocommerce.com/2026/08/18/reserved-order-item-meta-admin/)

### Product save and reorder hooks (developer-advisories)

WooCommerce 11.2 changes product lifecycle hooks for saving and reordering products. Test extensions that rely on callbacks during either operation before upgrading. [Product lifecycle hooks advisory](https://developer.woocommerce.com/2026/08/25/product-lifecycle-hooks/)

### Recurring unpaid-order cancellation in 10.1.2 (10.1.0)

The `woocommerce_cancel_unpaid_orders` job uses non-unique scheduled actions so it can requeue itself for the next run. [Scheduling change](https://github.com/woocommerce/woocommerce/pull/60626)

## Order, customer, and refund REST APIs

### Order details email recipient validation (9.8.0)

The `wc/v3/orders/<id>/actions/send_order_details` REST action rejects an `email` parameter that differs from the billing email already on the order. [Developer advisory](https://developer.woocommerce.com/2025/03/31/changes-to-the-send-order-details-rest-api-endpoint/)

### Order updates reject other record types (10.8.0)

`PUT /wc/v2/orders/{id}` and `PUT /wc/v3/orders/{id}` now reject updates if the ID refers to a record whose type differs from `shop_order`. [Order update validation](https://github.com/woocommerce/woocommerce/pull/64050)

### Checkout drafts in the Orders REST API (10.8.0)

Order queries with the default `status=any` omit checkout drafts. Request `status=checkout-draft` explicitly when an integration needs them. [Checkout draft queries](https://github.com/woocommerce/woocommerce/pull/63743)

```http
GET /wp-json/wc/v3/orders?status=checkout-draft
```

### Tax totals in inline refunds (10.8.0)

Orders REST API responses now include `total_tax` in inline refund data. The order schema descriptions also clarify which amounts include tax. [Order and refund schema](https://github.com/woocommerce/woocommerce/pull/63692)

### Refund amount validation (10.7.0)

The API rounds amounts when comparing a refund total against its line items, so a rounding difference can pass validation. [Refund precision](https://github.com/woocommerce/woocommerce/pull/63667)

### REST API refund allocation validation (2026-11-woocommerce-release-notes)

WooCommerce 11.3 validates refund allocations submitted through the REST API. Test any refund allocation payloads your integration sends before upgrading. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Multisite customer data access (9.7.0)

On newly created WooCommerce sites in a multisite network, cross-site customer data access through affected REST endpoints and the order editor’s customer search requires the `manage_network_users` capability.

### Customers v4 REST API (10.4.0)

The v4 Customers endpoint supports sorting by `name`, `email`, `registered_date`, `orders_count`, and `total_spend`. [Customers v4 endpoint](https://github.com/woocommerce/woocommerce/pull/61336) · [Customer sorting](https://github.com/woocommerce/woocommerce/pull/61507)

### Customer credentials in API requests (10.7.0)

Customer `username` and `password` are always optional when creating customers through the API. WooCommerce generates either value when it's omitted or empty. [Customer API change](https://github.com/woocommerce/woocommerce/pull/63536)

## Customer accounts and order administration

### Claiming guest orders (11.0.0)

Customers can find previous guest checkout orders and add them to their account by validating their email address. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

### EU order withdrawal requests (11.1.0)

The opt-in order withdrawal form adds a screen under **My Account** where customers can submit a request. WooCommerce logs requests and notifies merchants by email and in the dashboard, and merchants handle withdrawals and any refunds manually. [Release notes](https://developer.woocommerce.com/2026/09/03/wc-11-1-release-notes/)

### Shipping details in the admin order summary (11.1.0)

For virtual-only orders, the admin order summary hides the read-only shipping address and its fallback phone number even when Store API checkout populates shipping data from billing details. [Admin order display](https://github.com/woocommerce/woocommerce/pull/66488) · [Display exceptions](https://github.com/woocommerce/woocommerce/pull/66627)

### Customer Account dropdown navigation (10.8.0)

Enable dropdown navigation in the Customer Account block to display account links in a collapsible menu on desktop and mobile. [Customer Account block dropdown](https://github.com/woocommerce/woocommerce/pull/63301)

### Refund and returns policy page (2026-11-woocommerce-release-notes)

Select the store’s refund and returns policy page in WooCommerce settings. WooCommerce labels the selected page in the WordPress Pages list and links to it in structured data. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

## Additional checkout fields and persisted drafts

### Block checkout saves fields during entry (9.8.0)

The Checkout block saves additional field values, order notes, and the selected payment method to the order as shoppers fill out the form. The values persist when the shopper reloads checkout.

### Required checkout checkboxes (9.8.0)

The Additional Checkout Fields API supports required checkboxes and lets extensions customize the error shoppers see when a required checkbox is unchecked. [Required checkbox implementation](https://github.com/woocommerce/woocommerce/pull/53591)

### Experimental additional checkout field rules (9.8.0)

The Store API can evaluate experimental rules that hide additional checkout fields. Both the Store API and frontend forms can evaluate experimental validation rules for those fields. [Visibility rules](https://github.com/woocommerce/woocommerce/pull/55570) · [Validation rules](https://github.com/woocommerce/woocommerce/pull/55047)

### Conditionally required checkout fields (9.9.0)

The Additional Checkout Fields API accepts JSON Schema conditions in PHP to make a field required based on cart, order, or customer data. Checkout omits fields hidden by a rule from the submission. [Conditional checkout field schema](https://developer.woocommerce.com/docs/block-development/cart-and-checkout-blocks/additional-checkout-fields#conditional-visibility-and-validation-via-json-schema)

### Store API checkout draft timing (10.9.0)

For new sessions, the Store API creates the persisted draft order later in checkout, closer to order placement. Extensions that look up persisted drafts should handle new sessions where checkout has started and the draft does not yet exist. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

## Store API requests, security, and quantities

### Cross-origin cart tokens (9.8.0)

Cross-origin browser clients can now read the `Cart-Token` response header.

### Store API batch requests (9.8.0)

All Store API endpoints support batching, and `GET` is now accepted as a subrequest method.

### Store API batch path validation (10.5.3-release)

WooCommerce 10.5.3 closes a nonce-check bypass in the Store API batch endpoint by validating the parsed URL path and restricting subrequests to `/wc/store` routes. Update to 10.5.3 for the fix on the 10.5 release line. [Release notes](https://developer.woocommerce.com/2026/03/02/woocommerce-10-5-3-dot-release/) · [Security advisory for WooCommerce 5.4+](https://developer.woocommerce.com/2026/03/02/store-api-vulnerability-patched-in-woocommerce-5-4/)

### Variation attribute slugs in the Store API (9.8.0)

Store API clients can use an attribute slug to identify a variation attribute in `cart/add-item` requests. [Attribute slug support](https://github.com/woocommerce/woocommerce/pull/55317)

### Product brands in the Store API (9.8.0)

The Store API now supports product brands. [Store API brand support](https://github.com/woocommerce/woocommerce/pull/55305)

### Rate-limit grouping filter (9.8.0)

Extensions can filter the key used to group rate-limited requests, overriding the default IP address or user ID. [Rate-limit grouping filter](https://github.com/woocommerce/woocommerce/pull/55209)

### Store API checkout rate limiting (10.4.0)

When Store API checkout rate limiting is enabled, only `POST` requests to the checkout endpoint count toward the limit. Payment method switches and checkout data updates use `PUT`. [Checkout rate limiting](https://github.com/woocommerce/woocommerce/pull/62076)

### Store API product and review pagination (10.6.0)

The Store API product and product review collection endpoints require `per_page` to be at least `1`. Replace `per_page=0` with a positive page size and fetch the remaining pages using `page`. [Pagination advisory](https://developer.woocommerce.com/2026/02/23/restricting-per_page-for-product-and-productreview-store-api-requests-in-woocommerce-10-6/)

### Cart nonce initialization (10.7.0)

The cart block data store fetches a fresh Store API nonce on initialization and waits for it before issuing POST requests. [Cart nonce handling](https://github.com/woocommerce/woocommerce/pull/62892)

### Fractional quantities in the Store API and blocks (10.1.0)

The Store API and block-based Cart and Checkout accept fractional quantities again when an extension enables them. The Store API honors classic quantity input hooks such as `woocommerce_quantity_input_args`, so extensions can use one hook for both classic and block-based carts. [Fractional quantity support](https://github.com/woocommerce/woocommerce/pull/58693)

## Cart and checkout presentation

### Shareable checkout URLs (10.0.0)

Build a `/checkout-link/` URL with a comma-separated list of `ID:quantity` pairs in `products`, using variation IDs for specific variations. Opening the link adds those items to the cart, applies the optional `coupon` code, and redirects to checkout. [Checkout URL support](https://github.com/woocommerce/woocommerce/pull/58140)

```text
https://example.com/checkout-link/?products=123:2,456:1&coupon=SPRING10
```

### Checkout shipping loading indicators (10.0.0)

The Checkout block shows the shipping options loading state when the shipping country, state, postcode, or city changes. [Checkout loading change](https://github.com/woocommerce/woocommerce/pull/57374)

### Checkout block loading states (10.1.0)

The Checkout block renders the page structure immediately and uses skeletons while dynamic sections such as totals, shipping, and payment options load. Selecting a shipping method or applying a coupon can show a loading state in the affected parts of the order summary. [Checkout block release notes](https://developer.woocommerce.com/2025/08/12/woocommerce-10-1/#h-a-faster-checkout-just-getting-started)

### Cart block loading states (10.2.0)

The Cart block shows skeletons for items, totals, and express payment options while live data loads. Applying a discount or choosing shipping can put individual parts of the cart into a loading state. [Cart block change](https://github.com/woocommerce/woocommerce/pull/59667)

### Shipping moves out of Cart block totals (10.0.0)

The Cart block removes the shipping calculator, so shoppers enter their address to get rates or choose available Local Pickup at checkout. The cart can display a shipping rate the shopper has already selected. [Cart block change](https://github.com/woocommerce/woocommerce/pull/58066)

### HTML in cart item data (10.4.0)

Cart product item data fields now accept HTML tags, so extensions can include markup in item details. [Cart item data change](https://github.com/woocommerce/woocommerce/pull/61437)

### Cart item controls (10.6.0)

The Cart block uses a trash icon beside the quantity picker to remove an item and shows the sale badge next to the item price. [Remove button](https://github.com/woocommerce/woocommerce/pull/62965) · [Sale badge](https://github.com/woocommerce/woocommerce/pull/63012)

### Cart shortcode Undo in 10.4.3 (10.4.0)

WooCommerce 10.4.3 restores the **Undo** link for removed items in the cart shortcode after it stopped restoring items in 10.4.2. [Cart shortcode fix](https://github.com/woocommerce/woocommerce/pull/62529)

### Checkout address autocomplete (10.3.0)

Both the Checkout block and the checkout shortcode support address suggestions from providers supplied by extensions. The WooPayments rollout for eligible accounts under **WooCommerce → Settings → General** was temporarily paused, and 10.3.4 makes autocomplete scripts load only when the feature is explicitly enabled. [10.3 release notes](https://developer.woocommerce.com/2025/10/22/woocommerce-10-3-cogs-comes-to-core-and-mcp-beta/#h-address-autocomplete-for-checkout-blocks-and-shortcode) · [Provider integration](https://developer.woocommerce.com/docs/features/address-autocomplete) · [10.3.4 script loading](https://github.com/woocommerce/woocommerce/pull/61684)

### Cart and Checkout container queries (10.0.0)

Style descendants of the Cart and Checkout blocks with CSS `@container` queries that respond to the enclosing container's width. Existing styles that use JavaScript-generated size classes such as `.is-large` are compatible with 10.0. [Developer advisory](https://developer.woocommerce.com/2025/07/03/cart-and-checkout-block-container-query-support-in-woocommerce-10-0/)

## Shipping rates, tax, and package labels

### Shipping rate descriptions and delivery times (9.7.0)

Set `description` and `delivery_time` on each `WC_Shipping_Rate` through the `woocommerce_package_rates` filter. The shipping options selector in the Cart and Checkout blocks can display both fields. The Cart block sidebar displays the delivery time.

```php
add_filter( 'woocommerce_package_rates', function ( $rates ) {
    foreach ( $rates as $rate ) {
        if ( 'flat_rate' === $rate->method_id ) {
            $rate->description   = 'Standard delivery';
            $rate->delivery_time = '1–3 business days';
        }
    }
    return $rates;
} );
```

### Hide rates when free shipping is available (9.9.0)

Enable the built-in option in the WooCommerce shipping settings to hide other shipping rates when free shipping is available. [Shipping setting](https://github.com/woocommerce/woocommerce/pull/55796)

### Default shipping rate cost in 9.9.4 (9.9.0)

A shipping rate with no cost specified now defaults to `'0'`. [Shipping rate default](https://github.com/woocommerce/woocommerce/pull/58804)

### Flat Rate shipping formulas in 10.1.1 (10.1.0)

WooCommerce 10.1.1 supports formulas in Flat Rate shipping cost settings. [Flat Rate formula support](https://github.com/woocommerce/woocommerce/pull/60348)

### Tax-inclusive shipping prices (10.6.0)

Return `true` from `woocommerce_shipping_prices_include_tax` to treat configured shipping prices as tax-inclusive and keep the total shipping charge fixed across VAT rates. A custom callback can enable this based on the customer’s location. [Shipping tax filter](https://github.com/woocommerce/woocommerce/pull/62944)

```php
add_filter( 'woocommerce_shipping_prices_include_tax', '__return_true' );
```

### Shipping package labels in 10.6.1 (10.6.0)

Shortcode checkout displays **Shipment** for a single package and numbered labels for multiple packages. Use `woocommerce_shipping_package_name` to customize the label. [Package naming change](https://github.com/woocommerce/woocommerce/pull/63649) · [Label customization](https://developer.woocommerce.com/2026/03/12/woocommerce-10-6-1-dot-release/#comment-165750)

### Non-Latin tax classes in the REST API (9.9.0)

The Tax Rate REST API can assign rates to tax classes with non-Latin names, including Arabic names. [Tax Rate API change](https://github.com/woocommerce/woocommerce/pull/57013)

### Individual shipping zone methods in the REST API (10.4.0)

Use the new REST API `GET` endpoint to retrieve a single shipping zone method by its instance ID. [Shipping zone method endpoint](https://github.com/woocommerce/woocommerce/pull/61957)

### Shipping checks for orders with deleted products in 10.3.6 (10.3.0)

WooCommerce 10.3.6 lets shipping and order workflows call `needs_shipping()` on orders containing permanently deleted products without a fatal error. [Shipping compatibility](https://github.com/woocommerce/woocommerce/pull/62102)

## Order Fulfillments beta and access controls

### Order Fulfillments beta (10.2.0)

Enable Order Fulfillments with WP-CLI to track shipments, split an order across fulfillments, and send shipping updates to customers. Use Draft status to prepare a shipment without sending a notification, and use the fulfillment REST API and hooks to integrate custom workflows. [Order Fulfillments beta](https://github.com/woocommerce/woocommerce/discussions/60922)

```bash
wp option update woocommerce_feature_fulfillments_enabled yes
```

### Fulfillment tracking PHP API (beta) (10.7.0)

Update Fulfillments imports to `Automattic\WooCommerce\Admin\Features\Fulfillments`. Use the typed tracking number and shipping provider methods on fulfillment objects. [Fulfillments release notes](https://developer.woocommerce.com/2026/04/15/woocommerce-10-7/#h-more-new-features-and-updates) · [Tracking methods](https://github.com/woocommerce/woocommerce/pull/63573)

```php
$fulfillment->set_tracking_number( '1Z999AA10123456784' );
$fulfillment->set_shipping_provider( 'ups' );
$tracking_number = $fulfillment->get_tracking_number();
$shipping_provider = $fulfillment->get_shipping_provider();
```

### Fulfillment data store and note group (beta) (10.7.0)

Override the fulfillment data store through `woocommerce_data_stores` and use `OrderNoteGroup::FULFILLMENT` for fulfillment order notes. [Data store registration](https://github.com/woocommerce/woocommerce/pull/63485) · [Order note group](https://github.com/woocommerce/woocommerce/pull/63516)

### Custom fulfillment shipping providers (beta) (10.7.0)

Define providers and their tracking URL templates under **Settings → Shipping → Shipping Providers**. Providers are stored in the `wc_fulfillment_shipping_provider` taxonomy and can be selected in the orders list filter. [Shipping provider settings](https://developer.woocommerce.com/2026/04/15/woocommerce-10-7/#h-more-new-features-and-updates)

### Authentication for guest order fulfillments (10.8.0)

The REST API blocks unauthenticated access to fulfillment records for guest orders. [Fulfillment access change](https://github.com/woocommerce/woocommerce/pull/64130)

## Product APIs, CSV transfers, and cost data

### Product variation REST API filters (9.7.0)

The variation list endpoint accepts `include_status` and `exclude_status` to filter by status, plus the boolean filters `virtual` and `downloadable`.

```http
GET /wp-json/wc/v3/products/123/variations?include_status%5B%5D=publish&virtual=true&downloadable=true
```

### REST API variation listing (10.3.0)

List variations through the new REST API route without supplying a parent product ID in the path. [Variations endpoint](https://github.com/woocommerce/woocommerce/pull/60727)

```http
GET /wp-json/wc/v3/variations
```

### Private and draft product names in API responses (10.3.0)

Allow for product names to be omitted from API responses for private or draft products. [Product visibility change](https://github.com/woocommerce/woocommerce/pull/60892)

### Product field visibility in the v4 REST API (10.8.0)

The v4 Products REST API omits download details, cost of goods sold, and purchase notes for callers without product management capabilities. [Product field visibility](https://github.com/woocommerce/woocommerce/pull/63895)

### REST API product catalog (10.4.0)

The `/products/catalog` endpoint is available in REST API v3 when its feature flag is enabled. [Product catalog endpoint](https://github.com/woocommerce/woocommerce/pull/61332)

### Experimental REST API caching coverage (10.6.0)

When experimental REST API caching is enabled, it also applies to the taxes, currencies, countries, and continents endpoints. [10.6 API updates](https://developer.woocommerce.com/2026/03/10/woocommerce-10-6-enhanced-blocks-and-a-faster-dashboard/#h-api-updates)

### Selective product CSV exports (9.9.0)

The product list can export selected products with their variations. Set the `include` query argument through `woocommerce_product_export_product_query_args` to limit the export to specific product IDs from PHP. [Selective export release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-selective-product-exports)

```php
add_filter( 'woocommerce_product_export_product_query_args', function ( $args ) {
    $args['include'] = array( 10, 20, 30 );
    return $args;
} );
```

### HTML in product CSV imports (10.0.0)

The built-in product CSV importer accepts files with HTML in product descriptions and preserves formatting such as tables and bold text with MIME checks enabled. [CSV importer change](https://github.com/woocommerce/woocommerce/pull/58016)

### Hierarchical brand imports in 10.3.5 (10.3.0)

Use `Parent Brand > Child Brand` in the product CSV’s brand field to import a child brand under its parent. [CSV brand hierarchy](https://github.com/woocommerce/woocommerce/pull/61873)

### Product publication webhook (10.8.0)

Use the `product.published` webhook topic to receive an event when a product is published. [Product publication topic](https://github.com/woocommerce/woocommerce/pull/63555)

### Cost of Goods Sold (10.3.0)

Enable **Cost of Goods Sold** in WooCommerce settings to track product and order costs. The feature is now stable in core and exposes cost data through REST and programmatic APIs. [COGS release notes](https://github.com/woocommerce/woocommerce/pull/60847) · [Integration details](https://developer.woocommerce.com/2025/05/21/cost-of-goods-soldcogs-is-ready-to-blossom-out-of-beta-this-summer/)

## Sessions, HPOS, and caches

### Session handler compatibility (10.0.0)

WooCommerce 10.0.1 fixes a session-handler fatal error that could occur on newer PHP versions when code called `wp_nonce_url()` with its default action. WooCommerce 10.0.2 restores the previous behavior of `WC_Session_Handler::init_session_cookie()` for extensions that override the core session handler, including WooPayments. [10.0.1 fix](https://github.com/woocommerce/woocommerce/pull/59479) · [10.0.2 fix](https://github.com/woocommerce/woocommerce/pull/59530)

### Logged-in sessions and persistent carts (10.1.0)

In 10.1.0, logged-in sessions are stored only in the session table, with a maximum retention of 30 days. WooCommerce 10.1.2 restores persistent cart storage in user metadata for logged-in shoppers. [Session advisory](https://developer.woocommerce.com/?p=8768810) · [10.1.2 release notes](https://developer.woocommerce.com/2025/08/27/woocommerce-10-1-2-dot-release/)

### Clearing empty guest sessions (10.3.0)

Opt in to the experimental **Clear Customer Sessions When Empty** feature to remove the WooCommerce session cookie for logged-out shoppers when their session is empty. This lets page caches serve more guest requests. [Session advisory](https://developer.woocommerce.com/2025/10/06/experimental-clearing-empty-sessions-10-3/)

### Custom session handlers in 10.3.3 (10.3.0)

WooCommerce 10.3.3 restores cart compatibility with custom `WC_Session` implementations that lack `get_session_data()`. [Session handler compatibility](https://github.com/woocommerce/woocommerce/pull/61561)

### HPOS datastore caching (10.4.0)

High-Performance Order Storage datastore caching is now a standard opt-in feature in WooCommerce 10.4. Enable it to cache frequently accessed order data on stores using HPOS. [HPOS caching](https://github.com/woocommerce/woocommerce/pull/61521)

### HPOS sync-on-read compatibility (10.4.0)

WooCommerce 10.4.2 reverts a sync-on-read optimization that could trigger extra order saves and fire `woocommerce_after_order_object_save` for orders with complex metadata. WooCommerce 10.4.3 keeps order modification dates in sync and disables sync-on-read during Analytics imports and webhook processing to prevent repeated events. [Order save hook fix](https://github.com/woocommerce/woocommerce/pull/62408) · [Webhook and Analytics fix](https://github.com/woocommerce/woocommerce/pull/62532)

### Order count cache refresh filter (10.7.0)

Return true from `woocommerce_pre_refresh_order_count_cache` to skip WooCommerce's order count cache refresh when your extension manages the cache itself. [Order count cache filter](https://developer.woocommerce.com/2026/04/15/woocommerce-10-7/#h-feature-highlight-1)

```php
add_filter( 'woocommerce_pre_refresh_order_count_cache', '__return_true' );
```

### Layered navigation cache limit (10.8.0)

Layered navigation filter caches are now capped by default to limit their growth in `wp_options`. [Layered navigation cache change](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-storefront-performance)

## Analytics reports, exports, and imports

### Analytics report export hooks (9.8.0)

Use `woocommerce_export_report_controller_map` to register custom report controllers and `woocommerce_export_report_data_endpoint` to add or replace the endpoints that supply export data. [Report export filters](https://github.com/woocommerce/woocommerce/pull/55812)

### Analytics refunds and database backfill (10.2.0)

Full refunds are reflected in the Revenue, Product, and Order reports, including returns, net sales, tax, and shipping totals. The database migration `wc_update_1020_add_old_refunded_order_items_to_product_lookup_table` backfills old refunded line items, and 10.2.1 prevents the update routine from failing when a related order no longer exists. [Refund backfill](https://github.com/woocommerce/woocommerce/pull/58744) · [10.2.1 migration fix](https://github.com/woocommerce/woocommerce/pull/61022)

### Analytics CSV exports with page sizes over 50 (10.2.0)

Analytics CSV exports for variations, customers, taxes, and coupons avoid duplicating rows when the page size exceeds 50. [Analytics release notes](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#h-more-new-features-and-updates)

### Analytics CSV export filters and query parameters (10.7.0)

Background export jobs receive the currency and custom filters from the report's URL query. Export column and row filters let extensions customize individual report types, such as revenue stats. [Analytics export changes](https://github.com/woocommerce/woocommerce/pull/63618)

```php
add_filter( 'woocommerce_report_revenue_stats_export_columns', function ( $columns ) {
    $columns['my_custom_column'] = __( 'My Column', 'my-plugin' );
    return $columns;
} );

add_filter( 'woocommerce_report_revenue_stats_prepare_export_item', function ( $item, $row ) {
    $item['my_custom_column'] = $row['my_data'] ?? '';
    return $item;
}, 10, 2 );
```

### On-demand Analytics REST API loading (10.4.0)

The `wc-admin` and `wc-analytics` REST API namespaces now load on demand. Extensions that rely on these controllers being available on every REST request should test against the new loading behavior. [Analytics REST API advisory](https://developer.woocommerce.com/2025/12/10/developer-advisory-lazy-loading-of-woocommerce-analytics-rest-api/)

### Analytics import preference migration (10.8.0)

The `wc_update_1080_migrate_analytics_import_option` database update restores the scheduled Analytics import preference lost when the option was renamed in WooCommerce 10.5.0. [Analytics preference migration](https://github.com/woocommerce/woocommerce/pull/63808)

### Refunds in the sales API (11.0.0)

Sales API endpoints now include refunds in sales calculations. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

### Retrying historical Analytics imports (11.0.0)

Analytics now surfaces failed historical data imports and lets merchants retry them. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

### Gutenberg 21.2 compatibility in 10.0.4 (10.0.0)

WooCommerce 10.0.4 restores affected Analytics screens on sites running the Gutenberg 21.2 plugin. [Compatibility fix](https://github.com/woocommerce/woocommerce/pull/59846)

## Admin workflows and environment compatibility

### Admin brand colors can affect storefront styles (9.6.1)

In WooCommerce 9.6.1, the new admin palette can change storefront colors in themes that rely on default WooCommerce styles, including notices (`.woocommerce-error`, `.woocommerce-info`, `.woocommerce-message`), classic payment boxes (`.payment_box`), the price slider widget, and link hover states. Upgrade to 9.6.2 to restore the intended theme colors on affected stores.

### Store Notice follows theme switches (9.7.0)

Switching to a block theme automatically disables an active Store Notice. Switching back to a classic theme restores it if it was previously enabled. Manage the notice in the Customizer (`/wp-admin/customize.php`).

### Empty product catalog onboarding (9.8.0)

**Products → All Products** redirects to the **Add product** task when the store has no products. The task lets merchants choose a product type or import sample products.

### Removed onboarding settings keys (9.8.0)

Admin scripts that read `wcSettings.admin.onboarding` must stop relying on its `euCountries` and `local_Info` keys. Both keys were removed.

### Blueprints for store settings (9.9.0)

Import and export core WooCommerce settings under **WooCommerce → Settings → Advanced → Blueprints** or through WP-CLI. Use the existing data import and export tools for products, orders, and customers. [Blueprints documentation](https://woocommerce.com/document/woocommerce-blueprints/)

### Disabled PHP system information in 9.9.4 (9.9.0)

WooCommerce 9.9.4 uses a fallback message when the host disables `php_uname()`, allowing it to run in environments that block the function. [PHP fallback](https://github.com/woocommerce/woocommerce/pull/58734)

### Storefront accessibility and theme support (10.0.0)

The release reports WCAG 2.2 AA conformance for WooCommerce 10.0 with a core WordPress or accessibility-ready theme. It updates semantic markup, form feedback, and keyboard focus in storefront blocks including Cart, Checkout, and Product Gallery. [Accessibility release notes](https://developer.woocommerce.com/2025/07/14/woocommerce-10-0-investing-in-accessibility/#h-frontend-accessibility-improvements)

### Tooltip sanitization in 10.0.3 (10.0.0)

WooCommerce 10.0.3 sanitizes content passed to jQuery tooltips on both admin and storefront pages. [Security update](https://github.com/woocommerce/woocommerce/pull/59830)

### WordPress 6.9 editor compatibility in 10.2.1 (10.2.0)

WooCommerce 10.2.1 moves editor calls from deprecated `core/edit-site` methods to the `core/editor` API and updates template recognition when registering product blocks for WordPress 6.9 and upcoming Gutenberg releases. [Editor compatibility change](https://github.com/woocommerce/woocommerce/pull/61009)

### AMP plugin compatibility in 10.2.1 (10.2.0)

WooCommerce 10.2.1 downgrades Emogrifier to resolve a conflict with the WordPress AMP plugin. The conflict came from incompatible major versions of `sabberworm/php-css-parser`. [AMP compatibility fix](https://github.com/woocommerce/woocommerce/pull/60997) · [Dependency details](https://developer.woocommerce.com/2025/09/17/woocommerce-10-2-a-faster-cart-and-more-ways-to-showcase-products/#comment-98477)

### Right-to-left price display in 10.2.1 (10.2.0)

WooCommerce 10.2.1 restores the correct display direction for prices on right-to-left storefronts affected by the 10.2.0 CSS change. [RTL price fix](https://github.com/woocommerce/woocommerce/pull/61000)

### Database-stored template parts in 10.2.2 (10.2.0)

WooCommerce 10.2.2 prevents a fatal error when plugins modify the default template query parameters and it returns database-stored `wp_template_part` entries. The loader checks for a filesystem `path` before trying to read a template part from disk. [Template part compatibility fix](https://github.com/woocommerce/woocommerce/pull/61171)

### WooCommerce script handles (10.3.0)

Declare WooCommerce script dependencies explicitly using the new `wc-` handles, such as `wc-accounting` and `wc-jquery-payment`. WooCommerce 10.3.3 provides compatibility aliases for legacy frontend and admin handles, 10.3.4 removes their general deprecation notices, and 10.3.5 removes the remaining `accounting` warning from the Price Filter widget. [Handle changes](https://github.com/woocommerce/woocommerce/pull/60536) · [Compatibility aliases](https://github.com/woocommerce/woocommerce/pull/61599) · [Notice removal](https://github.com/woocommerce/woocommerce/pull/61693) · [Price Filter widget](https://github.com/woocommerce/woocommerce/pull/61844)

### Legacy assets in block themes in 10.3.5 (10.3.0)

Block themes using the **Classic Template** or **Product Image Gallery** block can use `remove_theme_support()` to control legacy WooCommerce script and style loading. [Theme asset loading](https://github.com/woocommerce/woocommerce/pull/61837)

### MailPoet forms in block themes in 10.4.2 (10.4.0)

WooCommerce 10.4.2 confines the stateless `Post_Content` renderer behavior to email contexts, restoring MailPoet form rendering on affected block themes. [Renderer compatibility fix](https://github.com/woocommerce/woocommerce/pull/62420)

### Admin dashboard reviews widget (10.5.1)

WooCommerce restores the legacy admin dashboard reviews widget to resolve errors some stores encountered after upgrading to 10.5. [Reviews widget rollback](https://github.com/woocommerce/woocommerce/pull/63168)

### Shop pages edited with Divi Builder (10.5.1)

WooCommerce reverts a 10.5 change that could trigger PHP warnings and prevent products from appearing on shop pages edited with Divi Builder. [Divi compatibility rollback](https://github.com/woocommerce/woocommerce/pull/63202)

### WordPress 7.0 admin compatibility in 10.6.2 (10.6.0)

WooCommerce 10.6.2 corrects WordPress 7.0 layout issues in Analytics, dashboard cards, and order screens, and fixes a re-render loop in the Activity panel. [10.6.2 release notes](https://developer.woocommerce.com/2026/03/31/woocommerce-10-6-2-dot-release/)

### WordPress version requirements (10.8.0)

WooCommerce 10.8 requires WordPress 6.9 or later. On WordPress 7.0, WooCommerce aligns admin controls and notices with core styling, and its legacy Select2 and address autocomplete styles follow the configured admin color scheme. [Minimum version](https://github.com/woocommerce/woocommerce/pull/65211) · [WordPress 7.0 admin styling](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-ready-for-wordpress-7-0)

### Admin network-loss notices (10.8.0)

WooCommerce admin shows a banner when the browser loses its connection and reports save requests that fail because of network loss. [Admin network notices](https://github.com/woocommerce/woocommerce/pull/64334)

### Setup guidance in the admin (10.9.0)

The task list reminder bar was removed from most WooCommerce admin pages. Find setup guidance on the WooCommerce dashboard or in the activity panel. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

### Order notes and ordering security (10.7.0)

The v4 REST API sanitizes new order notes with `wp_kses_post()`, matching v1 through v3. Custom admin requests to the `product_ordering()` and `term_ordering()` AJAX handlers now require a valid nonce. [Order note sanitization](https://github.com/woocommerce/woocommerce/pull/63661) · [Ordering request validation](https://github.com/woocommerce/woocommerce/pull/63422)

## Database migrations and scheduled jobs

### Automatic database updates (9.9.0)

Database updates and migrations run in the background by default on all stores. Return `false` from `woocommerce_enable_auto_update_db` to opt out. [Automatic database update release notes](https://developer.woocommerce.com/2025/06/09/woocommerce-9-9-its-fast-period/#h-automatic-database-updates)

```php
add_filter( 'woocommerce_enable_auto_update_db', '__return_false' );
```

### Order Attribution banner database update (9.8.0)

The database update removes the `woocommerce_order_attribution_install_banner_dismissed` option. The installation banner’s dismissal status is now stored in user meta.

### Database updates (10.0.0)

The 10.0 database update changes the multisite visibility setting via `wc_update_1000_multisite_visibility_setting` and removes the Patterns Toolkit transient via `wc_update_1000_remove_patterns_toolkit_transient`. [Visibility update](https://github.com/woocommerce/woocommerce/pull/58613) · [Transient cleanup](https://github.com/woocommerce/woocommerce/pull/58528)

### Comments table database update (10.3.0)

The 10.3 database upgrade adds a date and type index to the comments table via `wc_update_1030_add_comments_date_type_index`. [Database migration](https://github.com/woocommerce/woocommerce/pull/61288)

### Database updates (10.4.0)

The 10.4 database upgrade runs `wc_update_1040_add_idx_date_paid_status_parent` to add the paid date, status, and parent index and `wc_update_1040_cleanup_legacy_ptk_patterns_fetching` to clean up legacy Patterns Toolkit fetching. [Index migration](https://github.com/woocommerce/woocommerce/pull/61263) · [Pattern cleanup](https://github.com/woocommerce/woocommerce/pull/61749)

### Comments table database update (10.6.0)

The 10.6 database upgrade runs `wc_update_1060_add_woo_idx_comment_approved_type_index` to add an index on comment approval and type. [Database migration](https://github.com/woocommerce/woocommerce/pull/62805)

### Database changes (10.7.0)

The database update includes `wc_update_1070_disable_hpos_sync_on_read` for the HPOS sync-on-read deprecation. The shipping zone methods table `woocommerce_shipping_zone_methods` gains indexes on `zone_id` and `method_id`. [HPOS database update](https://github.com/woocommerce/woocommerce/pull/63175) · [Shipping zone indexes](https://github.com/woocommerce/woocommerce/pull/63674)

### Order and stock reservation indexes (10.8.0)

The release adds indexes for transaction ID lookups on `wc_orders` and stock reservations on `wc_reserved_stock`. The final `wc_orders_meta.meta_key_value` index includes the `meta_value` column again after its removal during the 10.8 cycle. [New indexes](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-storefront-performance) · [Order meta index correction](https://github.com/woocommerce/woocommerce/pull/65162)

### Database updates required by upgrades

**Database update (10.9.0).**

WooCommerce 10.9.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

**Database update (11.0.0).**

Upgrading to WooCommerce 11.0.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

**Database update (2026-11-woocommerce-release-notes).**

Upgrading to WooCommerce 11.3.0 includes a database update. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Action Scheduler 4.0.0 (11.0.0)

WooCommerce 11.0 bundles Action Scheduler 4.0.0. Extensions that use the bundled scheduler should verify their scheduled jobs against this version. [Action Scheduler 4.0.0 changes](https://developer.woocommerce.com/2026/06/17/changes-to-action-scheduler/)
