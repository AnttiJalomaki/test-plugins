# Apps, Webhooks, and Extensions

## App installation and permissions

### App installation requirements (3.23.0)

Supply `appName` and `manifestUrl` in `AppInstallInput` when calling `appInstall`. Both fields are now required by the schema, and the manifest's `tokenTargetUrl` is optional.

### App installation rejects `MANAGE_APPS`

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `MANAGE_APPS` from any installed app that has it before upgrading. App installations that request this permission are rejected in 3.24.

### Omitted and empty app permissions

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Null or omitted `permissions` creates an app with no permissions in `appCreate` and preserves the existing permissions in `appUpdate`. Pass `permissions: []` to `appUpdate` to clear them.

### App deprecation status

Starting in 3.23.38, apps can declare their deprecation status. [Change details](https://github.com/saleor/saleor/pull/19814)

## Dashboard extensions

### Dashboard extension targets and mounts (3.22.0)

Set an app extension's target to `NEW_TAB` to open it in a browser tab or `WIDGET` to embed it as an iframe in Dashboard. New mount points include categories, collections, gift cards, draft orders, discounts, vouchers, and models.

### App extension fields and validation (3.23.0)

Use `mountName`, `targetName`, and `settings` in place of `mount`, `target`, and `options` on the GraphQL types `AppExtension` and `AppManifestExtension`. Manifest installation accepts strings for `mount` and `target` and JSON for `options`, with extension validation handled by Dashboard.

## Plugin API migration

### Removed plugin APIs (3.21.0)

Replace `mirumee.payments.stripe` with `saleor.payments.stripe` and migrate the removed invoicing plugin to an app subscribing to `INVOICE_REQUESTED`. `invoiceRequest` now works with that app alone. The plugin manager removes `perform_mutation` and `change_user_address`.

## Synchronous response validation and failure handling

### Synchronous webhook response validation (3.21.0)

Synchronous responses are checked for types, string lengths, and numeric bounds. Invalid shipping responses are logged and discarded so processing can continue. Invalid tax or payment responses interrupt checkout or order processing and record the error in `Checkout.tax_error`, `Order.tax_error`, or `TransactionEvent.message` as applicable.

- Shipping events include `CHECKOUT_FILTER_SHIPPING_METHODS`, `ORDER_FILTER_SHIPPING_METHODS`, and `SHIPPING_LIST_METHODS_FOR_CHECKOUT`.
- Tax events include `CHECKOUT_CALCULATE_TAXES` and `ORDER_CALCULATE_TAXES`.
- Payment events include `LIST_STORED_PAYMENT_METHODS`, `PAYMENT_GATEWAY_INITIALIZE_SESSION`, `TRANSACTION_INITIALIZE_SESSION`, `TRANSACTION_PROCESS_SESSION`, and transaction charge, cancellation, and refund requests.

### JSON Schema for synchronous webhooks (3.22.0)

Use the schemas in `saleor/json_schemas.py` to validate app responses against the same JSON Schema definitions used by synchronous webhooks.

### Synchronous webhook circuit breaker (3.21.0)

The breaker is disabled by default and can temporarily block an app that exceeds the synchronous webhook error threshold. Use dry-run mode to evaluate the policy and choose which event types to monitor or block.

### Webhook delivery diagnostics (3.21.0)

Long responses on `EventDeliveryAttempt` are truncated.

## Webhook activation and payload generation

### Webhooks for deactivated apps (3.22.0)

Deactivated apps stop receiving webhook deliveries.

### App and webhook management commands

In 3.22.77 and 3.23.46, use `./manage.py app_list` to list apps. Use the `app_set_active` and `webhook_set_active` management commands to change the active status of apps and webhooks, respectively. [3.22.77](https://github.com/saleor/saleor/pull/19981) · [3.23.46](https://github.com/saleor/saleor/pull/19982)

### Synchronous webhooks during order event delivery (3.23.0)

An asynchronous order event calls synchronous webhooks such as `ORDER_CALCULATE_TAXES` and `ORDER_FILTER_SHIPPING_METHODS` only if its subscription requests data that needs them. Order, draft-order, and fulfillment event payloads are built in a background task.

### Webhook payload generation

From 3.23.42, use the per-webhook `payloadGeneration` setting to opt a webhook out of deferred payload generation. [Change details](https://github.com/saleor/saleor/pull/19916)

## Queries and mutations that skip integrations

### List queries skip synchronous tax and shipping integrations (3.21.0)

`checkouts`, `checkoutLines`, and `me.checkouts` skip tax calculation, external shipping-method listing, and shipping-method filtering webhooks and plugins. `orders`, `draftOrders`, and `me.orders` skip order tax calculation and shipping-method filtering integrations.

### No-op mutations skip webhooks (3.21.0)

`draftOrderUpdate` and `orderUpdate` emit `DRAFT_ORDER_UPDATED` and `ORDER_UPDATED`, respectively, only when they make changes. Related mutations also skip `CHECKOUT_FILTER_SHIPPING_METHODS` and `ORDER_FILTER_SHIPPING_METHODS` when there is no change to process, such as when a missing address leaves no methods to filter.

## Order, variant, and product type events

### Shipping changes emit order-type-specific events (3.21.0)

`orderUpdateShipping` emits `DRAFT_ORDER_UPDATED` for a draft order. Clearing an editable order's shipping method with `shippingMethod: null` emits `ORDER_UPDATED`.

### Variant metadata events (3.21.0)

When `ProductVariantUpdateInput` includes `metadata` or `privateMetadata`, `productVariantUpdate` emits both `PRODUCT_VARIANT_METADATA_UPDATED` and `PRODUCT_VARIANT_UPDATED` to their subscribers.

### Product type lifecycle webhooks

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Subscribe to `PRODUCT_TYPE_CREATED`, `PRODUCT_TYPE_UPDATED`, and `PRODUCT_TYPE_DELETED` to receive product type lifecycle events.

### Stock webhook subscriptions after variant deletion

From 3.23.39, stock webhook subscriptions can resolve when the associated variant has been deleted. [Change details](https://github.com/saleor/saleor/pull/19810)

Source batches: `3.21.0`, `3.22.0`, `3.23.0`, `upcoming-3.24`, `2026-10-saleor-saleor-release-notes`, `2026-11-saleor-saleor-release-notes`.
