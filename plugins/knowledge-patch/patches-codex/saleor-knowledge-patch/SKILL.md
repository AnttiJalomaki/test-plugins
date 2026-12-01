---
name: saleor-knowledge-patch
description: Saleor
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Saleor compatibility guidance

Load this skill when updating Saleor integrations, storefronts, apps, or self-hosted deployments.
Use the topic references for complete API changes, conditions, and release attribution.

> [!CAUTION]
> Prerelease guidance for `upcoming-3.24` may change before stable release.
> Items marked as prerelease describe that upcoming release.

## Reference index

| Reference | Topics |
| --- | --- |
| [API, authentication, and search](references/api-auth-and-search.md) | Account privacy, login modes, schema, metadata, bulk limits, filters, search |
| [Apps, webhooks, and extensions](references/apps-webhooks-and-extensions.md) | Installation, permissions, Dashboard extensions, validation, event delivery |
| [Catalog, attributes, and content](references/catalog-attributes-and-content.md) | Models, references, attributes, variants, media, translations, digital products |
| [Checkout, orders, and delivery](references/checkout-orders-and-delivery.md) | Checkout mutations, delivery validation, order settings, prices, stock |
| [Operations and observability](references/operations-and-observability.md) | Environment settings, workers, migrations, telemetry, logs, security updates |
| [Payments, transactions, and discounts](references/payments-transactions-and-discounts.md) | Gateways, payment details, refunds, vouchers, exports, tax configuration |

## Breaking changes and deprecations

### Payment gateway and plugin migration

Replace `mirumee.payments.stripe` with `saleor.payments.stripe`.
Migrate the removed invoicing plugin to an app subscribing to `INVOICE_REQUESTED`; `invoiceRequest` works with that app alone.
Migrate the Adyen and NP Atobarai payment gateway plugins to their corresponding apps.
Remove the deleted `Payment.partial` field from GraphQL selections.

### Upcoming payment gateway removals

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove these plugin IDs from deployment configuration before upgrading:
`mirumee.payments.authorize_net`, `mirumee.payments.razorpay`, `mirumee.payments.braintree`,
`mirumee.payments.dummy`, and `mirumee.payments.dummy_credit_card`.

### App installation permission

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `MANAGE_APPS` from any installed app that has it before upgrading.
App installations requesting this permission are rejected.

### Checkout address arguments

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Use checkout `id` in `checkoutShippingAddressUpdate` and `checkoutBillingAddressUpdate`.
Both mutations drop `checkoutId`.

### Checkout line deletion

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace `checkoutLineDelete` with `checkoutLinesDelete`, passing checkout `id` and `linesIds`.
Remove legacy `token` or `checkoutId` arguments.

```graphql
mutation DeleteCheckoutLines($checkout: ID!, $lines: [ID!]!) {
  checkoutLinesDelete(id: $checkout, linesIds: $lines) {
    __typename
  }
}
```

### Bulk deletion limits

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

All bulk delete mutations default to at most 100 `ids` per call and return `INVALID` above the limit.
Split requests to fit the deployment's `BULK_DELETE_LIMIT` environment setting.

### Order settings and notes

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Read `channel.orderSettings` and write the `orderSettings` input of `channelUpdate`.
The top-level `orderSettings` query field and `orderSettingsUpdate` mutation are removed.
Replace `orderAddNote` with `orderNoteAdd`; remove `OrderAddNote` and `OrderAddNoteInput` references.

### Attribute presentation and empty predicates

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `filterableInStorefront`, `filterableInDashboard`, `availableInGrid`, and `storefrontSearchPosition`
from `Attribute` selections, `AttributeCreateInput`, and `AttributeUpdateInput`, including bulk mutations.
Keep presentation settings in the client or attribute metadata; see the catalog reference for filter and sort removals.
For pages, products, and product variants, `where.attributes` set to `null` or `[]` matches nothing.
Omit the attribute filter when there is no condition to apply.

### Export migration

`exportProducts`, `exportGiftCards`, and `exportVoucherCodes` are deprecated.
Fetch data through GraphQL and format the export in an app or external tool.

### Gift-card and voucher export removal

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

`exportGiftCards` and `exportVoucherCodes`, their input and payload types, and their export-completed subscription types are removed.
Use the `giftCards` and `voucher` queries for export data.
The migration deletes subscriptions to `GIFT_CARD_EXPORT_COMPLETED` and `VOUCHER_CODE_EXPORT_COMPLETED`;
webhooks subscribed only to those events stop firing.

### Password login and account access

With `PasswordLoginMode` set to `DISABLED`, `tokenCreate`, `setPassword`, `passwordChange`,
`requestPasswordReset`, and `tokenRefresh` return errors.
With `CUSTOMERS_ONLY`, staff signing in with a password receive customer permissions only.
The first OIDC provider claim of an existing user invalidates that user's password.
Remove `JWT_EXPIRE` from self-hosted configuration; JWT expiration is enforced without it.

### GraphQL schema requirements

Declare the `_entities` variable as `[_Any!]!`; the list and each representation must be non-null.
`Minute`, `Hour`, and `Day` use `NonNegativeInt`, accepting zero and positive integers.
Negative values in `channelCreate` and `channelUpdate` produce GraphQL errors instead of mutation errors with code `INVALID`.
From 3.23.31, GraphQL subscription operations sent over HTTP are rejected.

## Checkout and order quick reference

### Calculate and select delivery

Call `deliveryOptionsCalculate` for fresh options from `SHIPPING_LIST_METHODS_FOR_CHECKOUT` and `CHECKOUT_FILTER_SHIPPING_METHODS`.
Pass the returned `CheckoutDelivery` ID as `deliveryMethodId` to `checkoutDeliveryMethodUpdate`; `ShippingMethod` IDs are deprecated there.
Read `Checkout.delivery` instead of the deprecated `Checkout.shippingMethod` and `Checkout.deliveryMethod`.

### Distinguish stale and invalid delivery methods

Check `Checkout.problems` after changes such as editing the shipping address or applying a voucher.
`CheckoutProblemDeliveryMethodStale` triggers revalidation at `checkoutComplete`; `deliveryOptionsCalculate` can revalidate sooner.
`CheckoutProblemDeliveryMethodInvalid` blocks completion until `checkoutDeliveryMethodUpdate` assigns a valid option.

### Persist customer addresses

Pass `saveBillingAddress` or `saveShippingAddress` with the corresponding valid address in `checkoutCreate`,
`checkoutBillingAddressUpdate`, `checkoutShippingAddressUpdate`, `draftOrderCreate`, or `draftOrderUpdate`, where applicable.
These flags control address-book writes on completion for signed-in customers.
The default saves at checkout completion and skips saving at draft-order completion.
Click & Collect skips saving the shipping address regardless of the flag.

### Resolve stock through warehouse-channel links

Set `useLegacyShippingZoneStockAvailability: false` in `ShopSettingsInput` to use direct warehouse-channel links.
Existing installations default to `true`, continuing to filter stock by shipping zone and destination.
The `address` argument on `ProductVariant.stocks`, `ProductVariant.quantityAvailable`, and `Product.isAvailable` is deprecated and ignored in direct-link mode.
See the checkout reference for affected stock validation, reservation, allocation, filtering, and webhook payload behavior.

## Payments and integration quick reference

### Structured payment methods and minor units

Payment apps can supply `PaymentMethodDetails` through mutations or webhooks.
Move payment details stored in `TransactionItem` metadata to the structured object.
Transactions created before 3.22 have no structured details; new transactions have them when the payment app supplies them.
Use `Money.fractionalAmount` and `Money.fractionDigits` for payment providers that use minor units.
Supply the required transaction ID in `OrderGrantRefundCreateInput.transactionId`.

### Synchronous webhook validation

Use `saleor/json_schemas.py` to validate responses against the same JSON Schema definitions used by synchronous webhooks.
Invalid shipping responses are logged and discarded so processing can continue.
Invalid tax or payment responses interrupt checkout or order processing and record the error in
`Checkout.tax_error`, `Order.tax_error`, or `TransactionEvent.message`, as applicable.
The synchronous webhook circuit breaker is disabled by default; use dry-run mode to evaluate its policy.

### Integration invocation and deferred payloads

`checkouts`, `checkoutLines`, and `me.checkouts` skip tax calculation, external shipping-method listing, and shipping-method filtering webhooks and plugins.
`orders`, `draftOrders`, and `me.orders` skip order tax calculation and shipping-method filtering integrations.
An asynchronous order event calls synchronous webhooks only if its subscription requests data that needs them.
From 3.23.42, use per-webhook `payloadGeneration` to opt a webhook out of deferred payload generation.

### App installation and extension fields

Supply required `appName` and `manifestUrl` in `AppInstallInput`; the manifest's `tokenTargetUrl` is optional.
On `AppExtension` and `AppManifestExtension`, use `mountName`, `targetName`, and `settings` in place of `mount`, `target`, and `options`.
Manifest installation accepts strings for `mount` and `target` and JSON for `options`; Dashboard handles extension validation.

## Catalog, search, and operations quick reference

### Models and reference attributes

Dashboard calls Pages Models and Page Types Model Types; GraphQL retains `Page` and `PageType`.
Use `SINGLE_REFERENCE` for one referenced object; `AttributeEntityType` accepts `CATEGORY` and `COLLECTION` targets.
For product and model references, configure allowed product types or model types to limit selection.
Use `Product.productVariants` in place of deprecated `Product.variants`.

### Structured filters and search ranking

For orders and draft orders, use `where` for structured filters and `search` for full-text queries; `filter` is deprecated.
Product, order, gift card, checkout, page, and user search support prefix and accent-insensitive matching,
`AND`, `OR`, unary `-`, and quoted phrases such as `"dark roast" OR espresso`.
Exact matches rank ahead of prefixes by default; override with `sortBy` or select `RANK` for relevance.
Checkout search reflects indexed edits after a background task processes changed checkouts each minute, oldest first.

### Telemetry and deployment settings

Move self-hosted OpenTracing deployments to an OpenTelemetry-compatible collector for OTLP traces and metrics.
The public telemetry stream omits low-level spans such as individual SQL queries.
Use `GS_MEDIA_PRIVATE_BUCKET_NAME` instead of `GS_MEDIA_BUCKET_NAME` for private storage such as webhook delivery payloads.
SQS workers use `celery[sqs]` instead of a direct `pycurl` dependency.
In 3.22.68, JSON logs expose severity as `level`; update parsers and filters that read `levelname`.
