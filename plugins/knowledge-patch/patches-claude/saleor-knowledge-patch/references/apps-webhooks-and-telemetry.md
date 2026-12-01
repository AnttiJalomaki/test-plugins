# Apps, webhooks, and telemetry

## App installation and Dashboard extensions

### App installation requirements

*Source batch: `3.23.0`.*

Supply `appName` and `manifestUrl` in `AppInstallInput` when calling `appInstall`. Both fields are now required by the schema, and the manifest's `tokenTargetUrl` is optional.

### Dashboard extension targets and mounts

*Source batch: `3.22.0`.*

Set an app extension's target to `NEW_TAB` to open it in a browser tab or `WIDGET` to embed it as an iframe in Dashboard. New mount points include categories, collections, gift cards, draft orders, discounts, vouchers, and models.

### App extension fields and validation

*Source batch: `3.23.0`.*

Use `mountName`, `targetName`, and `settings` in place of `mount`, `target`, and `options` on the GraphQL types `AppExtension` and `AppManifestExtension`. Manifest installation accepts strings for `mount` and `target` and JSON for `options`, with extension validation handled by Dashboard.

### App deprecation status

*Source batch: `2026-10-saleor-saleor-release-notes`.*

Starting in 3.23.38, apps can declare their deprecation status. [Change details](https://github.com/saleor/saleor/pull/19814)

## Synchronous webhook execution and validation

### Synchronous webhook circuit breaker

*Source batch: `3.21.0`.*

The breaker is disabled by default and can temporarily block an app that exceeds the synchronous webhook error threshold. Use dry-run mode to evaluate the policy and choose which event types to monitor or block.

### Synchronous webhook response validation

*Source batch: `3.21.0`.*

Synchronous responses are checked for types, string lengths, and numeric bounds. Invalid shipping responses are logged and discarded so processing can continue. Invalid tax or payment responses interrupt checkout or order processing and record the error in `Checkout.tax_error`, `Order.tax_error`, or `TransactionEvent.message` as applicable.

- Shipping events include `CHECKOUT_FILTER_SHIPPING_METHODS`, `ORDER_FILTER_SHIPPING_METHODS`, and `SHIPPING_LIST_METHODS_FOR_CHECKOUT`.
- Tax events include `CHECKOUT_CALCULATE_TAXES` and `ORDER_CALCULATE_TAXES`.
- Payment events include `LIST_STORED_PAYMENT_METHODS`, `PAYMENT_GATEWAY_INITIALIZE_SESSION`, `TRANSACTION_INITIALIZE_SESSION`, `TRANSACTION_PROCESS_SESSION`, and transaction charge, cancellation, and refund requests.

### JSON Schema for synchronous webhooks

*Source batch: `3.22.0`.*

Use the schemas in `saleor/json_schemas.py` to validate app responses against the same JSON Schema definitions used by synchronous webhooks.

### List queries skip synchronous tax and shipping integrations

*Source batch: `3.21.0`.*

`checkouts`, `checkoutLines`, and `me.checkouts` skip tax calculation, external shipping-method listing, and shipping-method filtering webhooks and plugins. `orders`, `draftOrders`, and `me.orders` skip order tax calculation and shipping-method filtering integrations.

### No-op mutations skip webhooks

*Source batch: `3.21.0`.*

`draftOrderUpdate` and `orderUpdate` emit `DRAFT_ORDER_UPDATED` and `ORDER_UPDATED`, respectively, only when they make changes. Related mutations also skip `CHECKOUT_FILTER_SHIPPING_METHODS` and `ORDER_FILTER_SHIPPING_METHODS` when there is no change to process, such as when a missing address leaves no methods to filter.

### Synchronous webhooks during order event delivery

*Source batch: `3.23.0`.*

An asynchronous order event calls synchronous webhooks such as `ORDER_CALCULATE_TAXES` and `ORDER_FILTER_SHIPPING_METHODS` only if its subscription requests data that needs them. Order, draft-order, and fulfillment event payloads are built in a background task.

## Event delivery, payloads, and app operations

### Webhooks for deactivated apps

*Source batch: `3.22.0`.*

Deactivated apps stop receiving webhook deliveries.

### Webhook delivery diagnostics

*Source batch: `3.21.0`.*

Long responses on `EventDeliveryAttempt` are truncated.

### Webhook payload generation

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.42, use the per-webhook `payloadGeneration` setting to opt a webhook out of deferred payload generation. [Change details](https://github.com/saleor/saleor/pull/19916)

### Variant metadata events

*Source batch: `3.21.0`.*

When `ProductVariantUpdateInput` includes `metadata` or `privateMetadata`, `productVariantUpdate` emits both `PRODUCT_VARIANT_METADATA_UPDATED` and `PRODUCT_VARIANT_UPDATED` to their subscribers.

### Product type lifecycle webhooks

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Subscribe to `PRODUCT_TYPE_CREATED`, `PRODUCT_TYPE_UPDATED`, and `PRODUCT_TYPE_DELETED` to receive product type lifecycle events.

### Stock webhook subscriptions after variant deletion

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.39, stock webhook subscriptions can resolve when the associated variant has been deleted. [Change details](https://github.com/saleor/saleor/pull/19810)

### App and webhook management commands

*Source batch: `2026-11-saleor-saleor-release-notes`.*

In 3.22.77 and 3.23.46, use `./manage.py app_list` to list apps. Use the `app_set_active` and `webhook_set_active` management commands to change the active status of apps and webhooks, respectively. [3.22.77](https://github.com/saleor/saleor/pull/19981) · [3.23.46](https://github.com/saleor/saleor/pull/19982)

## Tracing, metrics, and logs

### OpenTelemetry replaces OpenTracing

*Source batch: `3.21.0`.*

Move self-hosted OpenTracing deployments to an OpenTelemetry-compatible collector for OTLP traces and metrics. The public telemetry stream omits low-level spans such as individual SQL queries, and W3C Trace Context propagates traces across the storefront, API, and synchronous apps.

### GraphQL field usage metric

*Source batch: `3.23.0`.*

The OpenTelemetry metric `saleor.graphql.field.usage` counts resolver calls for deprecated fields and fields that opt in with `monitor_usage=True` on `BaseField`.

### OpenTelemetry auto-instrumentation

*Source batch: `2026-11-saleor-saleor-release-notes`.*

3.23.46 adds OpenTelemetry auto-instrumentation to the 3.23 series. [Change details](https://github.com/saleor/saleor/pull/19987)

### JSON log severity field

*Source batch: `2026-09-saleor-saleor-release-notes`.*

In 3.22.68, JSON logs expose severity as `level`. Update log parsers and filters that read `levelname`.
