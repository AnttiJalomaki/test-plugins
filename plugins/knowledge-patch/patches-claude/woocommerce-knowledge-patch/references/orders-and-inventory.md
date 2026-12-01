# Orders and Inventory

Parenthesized heading labels identify the source batch; the text retains specific dot-release and product qualifications.

## Order lifecycle, item deletion, and stock

### REST order edits adjust stock (9.7.0)

Editing order line items through the REST API now adjusts stock automatically for orders in `processing`, `on-hold`, or `completed` status. Take this into account if the integration also adjusts stock for those edits.

### Failed orders restore reduced stock

In WooCommerce 11.0, moving an order to `failed` restores stock that was reduced for that order. Review custom stock-restoration logic that runs on this status transition. [Failed order stock advisory](https://developer.woocommerce.com/2026/07/17/failed-order-stock-update/)

### Removed order items action timing

WooCommerce 11.0.0 changes the timing of the `woocommerce_removed_order_items` action. Database deletion is deferred until the order’s `save()`, so review callbacks that depend on when the deletion is persisted. [Removed order items advisory](https://developer.woocommerce.com/2026/07/29/removed-order-items-actions/)

### Order item deletion before save (11.1.0)

`WC_Abstract_Order::remove_order_items()` records the IDs present when removal is requested, allowing replacements added before `$order->save()` to survive the save. Extensions with custom order data stores should review their `get_item_ids()` and `delete_items_by_ids()` implementations. [Order item deletion advisory](https://developer.woocommerce.com/2026/08/31/changes-to-order-item-deletion/)

### Reserved order item metadata in the admin

Starting with WooCommerce 11.0.0, the order editor discards reserved order item meta keys entered through **Add meta** when saving. Update any workflow that relies on entering those keys there. [Reserved order item metadata advisory](https://developer.woocommerce.com/2026/08/18/reserved-order-item-meta-admin/)

### Recurring unpaid-order cancellation in 10.1.2 (10.1.0)

The `woocommerce_cancel_unpaid_orders` job uses non-unique scheduled actions so it can requeue itself for the next run. [Scheduling change](https://github.com/woocommerce/woocommerce/pull/60626)

### Checkout evidence validation rollback (10.8.0)

The stable release reverts the checkout evidence validation added to `WC_Order::payment_complete()` during the 10.8 beta cycle. [Validation rollback](https://github.com/woocommerce/woocommerce/pull/64687)

### Shipping checks for orders with deleted products in 10.3.6 (10.3.0)

WooCommerce 10.3.6 lets shipping and order workflows call `needs_shipping()` on orders containing permanently deleted products without a fatal error. [Shipping compatibility](https://github.com/woocommerce/woocommerce/pull/62102)

### Shipping details in the admin order summary (11.1.0)

For virtual-only orders, the admin order summary hides the read-only shipping address and its fallback phone number even when Store API checkout populates shipping data from billing details. [Admin order display](https://github.com/woocommerce/woocommerce/pull/66488) · [Display exceptions](https://github.com/woocommerce/woocommerce/pull/66627)

### Cost of Goods Sold (10.3.0)

Enable **Cost of Goods Sold** in WooCommerce settings to track product and order costs. The feature is now stable in core and exposes cost data through REST and programmatic APIs. [COGS release notes](https://github.com/woocommerce/woocommerce/pull/60847) · [Integration details](https://developer.woocommerce.com/2025/05/21/cost-of-goods-soldcogs-is-ready-to-blossom-out-of-beta-this-summer/)

## Order APIs, checkout drafts, and refunds

### Order details email recipient validation (9.8.0)

The `wc/v3/orders/<id>/actions/send_order_details` REST action rejects an `email` parameter that differs from the billing email already on the order. [Developer advisory](https://developer.woocommerce.com/2025/03/31/changes-to-the-send-order-details-rest-api-endpoint/)

### Order updates reject other record types (10.8.0)

`PUT /wc/v2/orders/{id}` and `PUT /wc/v3/orders/{id}` now reject updates if the ID refers to a record whose type differs from `shop_order`. [Order update validation](https://github.com/woocommerce/woocommerce/pull/64050)

### Checkout drafts in the Orders REST API (10.8.0)

Order queries with the default `status=any` omit checkout drafts. Request `status=checkout-draft` explicitly when an integration needs them. [Checkout draft queries](https://github.com/woocommerce/woocommerce/pull/63743)

```http
GET /wp-json/wc/v3/orders?status=checkout-draft
```

### Store API checkout draft timing (10.9.0)

For new sessions, the Store API creates the persisted draft order later in checkout, closer to order placement. Extensions that look up persisted drafts should handle new sessions where checkout has started and the draft does not yet exist. [Release notes](https://developer.woocommerce.com/2026/06/23/woocommerce-10-9/)

### Refund amount validation (10.7.0)

The API rounds amounts when comparing a refund total against its line items, so a rounding difference can pass validation. [Refund precision](https://github.com/woocommerce/woocommerce/pull/63667)

### Tax totals in inline refunds (10.8.0)

Orders REST API responses now include `total_tax` in inline refund data. The order schema descriptions also clarify which amounts include tax. [Order and refund schema](https://github.com/woocommerce/woocommerce/pull/63692)

### REST API refund allocation validation (2026-11-woocommerce-release-notes)

WooCommerce 11.3 validates refund allocations submitted through the REST API. Test any refund allocation payloads your integration sends before upgrading. [Release notes](https://developer.woocommerce.com/2026/11/11/woocommerce-11-3-0-release-notes/)

### Refunds in the sales API (11.0.0)

Sales API endpoints now include refunds in sales calculations. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

### Order notes and ordering security (10.7.0)

The v4 REST API sanitizes new order notes with `wp_kses_post()`, matching v1 through v3. Custom admin requests to the `product_ordering()` and `term_ordering()` AJAX handlers now require a valid nonce. [Order note sanitization](https://github.com/woocommerce/woocommerce/pull/63661) · [Ordering request validation](https://github.com/woocommerce/woocommerce/pull/63422)

## Customer accounts and withdrawal requests

### Claiming guest orders (11.0.0)

Customers can find previous guest checkout orders and add them to their account by validating their email address. [Release notes](https://developer.woocommerce.com/2026/08/04/woocommerce-11-0/)

### EU order withdrawal requests (11.1.0)

The opt-in order withdrawal form adds a screen under **My Account** where customers can submit a request. WooCommerce logs requests and notifies merchants by email and in the dashboard, and merchants handle withdrawals and any refunds manually. [Release notes](https://developer.woocommerce.com/2026/09/03/wc-11-1-release-notes/)

## Fulfillments and shipment tracking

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

## Order storage, caches, and indexes

### HPOS datastore caching (10.4.0)

High-Performance Order Storage datastore caching is now a standard opt-in feature in WooCommerce 10.4. Enable it to cache frequently accessed order data on stores using HPOS. [HPOS caching](https://github.com/woocommerce/woocommerce/pull/61521)

### HPOS sync-on-read compatibility (10.4.0)

WooCommerce 10.4.2 reverts a sync-on-read optimization that could trigger extra order saves and fire `woocommerce_after_order_object_save` for orders with complex metadata. WooCommerce 10.4.3 keeps order modification dates in sync and disables sync-on-read during Analytics imports and webhook processing to prevent repeated events. [Order save hook fix](https://github.com/woocommerce/woocommerce/pull/62408) · [Webhook and Analytics fix](https://github.com/woocommerce/woocommerce/pull/62532)

### Order count cache refresh filter (10.7.0)

Return true from `woocommerce_pre_refresh_order_count_cache` to skip WooCommerce's order count cache refresh when your extension manages the cache itself. [Order count cache filter](https://developer.woocommerce.com/2026/04/15/woocommerce-10-7/#h-feature-highlight-1)

```php
add_filter( 'woocommerce_pre_refresh_order_count_cache', '__return_true' );
```

### Database changes (10.7.0)

The database update includes `wc_update_1070_disable_hpos_sync_on_read` for the HPOS sync-on-read deprecation. The shipping zone methods table `woocommerce_shipping_zone_methods` gains indexes on `zone_id` and `method_id`. [HPOS database update](https://github.com/woocommerce/woocommerce/pull/63175) · [Shipping zone indexes](https://github.com/woocommerce/woocommerce/pull/63674)

### Order and stock reservation indexes (10.8.0)

The release adds indexes for transaction ID lookups on `wc_orders` and stock reservations on `wc_reserved_stock`. The final `wc_orders_meta.meta_key_value` index includes the `meta_value` column again after its removal during the 10.8 cycle. [New indexes](https://developer.woocommerce.com/2026/05/26/woocommerce-10-8-0-release/#h-storefront-performance) · [Order meta index correction](https://github.com/woocommerce/woocommerce/pull/65162)

## Shipping rates, methods, and tax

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

### Individual shipping zone methods in the REST API (10.4.0)

Use the new REST API `GET` endpoint to retrieve a single shipping zone method by its instance ID. [Shipping zone method endpoint](https://github.com/woocommerce/woocommerce/pull/61957)

### Non-Latin tax classes in the REST API (9.9.0)

The Tax Rate REST API can assign rates to tax classes with non-Latin names, including Arabic names. [Tax Rate API change](https://github.com/woocommerce/woocommerce/pull/57013)
