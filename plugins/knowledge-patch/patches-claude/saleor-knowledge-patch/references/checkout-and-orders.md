# Checkout and orders

## Checkout creation, addresses, lines, and notes

### Checkout address update IDs

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Use the checkout `id` argument in `checkoutShippingAddressUpdate` and `checkoutBillingAddressUpdate`. Both mutations drop the `checkoutId` argument.

### Checkout line deletion

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace `checkoutLineDelete` with `checkoutLinesDelete`. Pass the checkout `id` and a `linesIds` list, and remove any legacy `token` or `checkoutId` argument.

```graphql
mutation DeleteCheckoutLines($checkout: ID!, $lines: [ID!]!) {
  checkoutLinesDelete(id: $checkout, linesIds: $lines) {
    __typename
  }
}
```

### Empty checkout creation

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Omit `lines` in `checkoutCreate` to create a checkout with no line items.

### Checkout shipping eligibility

*Source batch: `3.21.0`.*

`checkoutShippingAddressUpdate` accepts addresses for checkouts that require no shipping. `Checkout.shippingMethods` and `Checkout.availableShippingMethods` exclude external methods whose currency differs from the checkout currency.

### Checkout notes and subscriptions

*Source batch: `3.21.0`.*

Write a checkout note with `checkoutCustomerNoteUpdate` and read it from `Checkout.customerNote`. The `checkoutCreated`, `checkoutUpdated`, `checkoutFullyPaid`, and `checkoutMetadataUpdated` subscriptions support filters.

### Checkout note field

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace selections of the removed `Checkout.note` with `Checkout.customerNote`.

### Metadata in create and update inputs

*Source batch: `3.21.0`.*

Set `metadata` and `privateMetadata` through `CheckoutCreateInput`, `DraftOrderCreateInput` (used by `draftOrderCreate` and `draftOrderUpdate`), `OrderUpdateInput`, `GiftCardCreateInput`, and `GiftCardUpdateInput`. `checkoutLinesUpdate` also accepts `metadata` on each line input.

## Delivery calculation and shipping snapshots

### Explicit checkout delivery options

*Source batch: `3.23.0`.*

Call `deliveryOptionsCalculate` when the storefront needs fresh delivery options from `SHIPPING_LIST_METHODS_FOR_CHECKOUT` and `CHECKOUT_FILTER_SHIPPING_METHODS`. Pass the returned `CheckoutDelivery` ID as `deliveryMethodId` to `checkoutDeliveryMethodUpdate`, where `ShippingMethod` IDs are deprecated. Read the selected option from `Checkout.delivery` in place of the deprecated `Checkout.shippingMethod` and `Checkout.deliveryMethod`.

### Stale and invalid delivery methods

*Source batch: `3.23.0`.*

Check `Checkout.problems` after changes such as editing the shipping address or applying a voucher. `CheckoutProblemDeliveryMethodStale` triggers revalidation at `checkoutComplete`, and the storefront can revalidate it sooner with `deliveryOptionsCalculate`. `CheckoutProblemDeliveryMethodInvalid` blocks completion until `checkoutDeliveryMethodUpdate` assigns a valid option.

### Order shipping method metadata snapshots

*Source batch: `3.23.0`.*

Checkout-to-order conversion and draft-order finalization copy public and private shipping method metadata onto the order. The order's `shippingMethod.metadata` retains the saved values when the original method is later edited or deleted.

### Checkout payloads after delivery deletion

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.38, checkout payload generation tolerates deletion of the assigned delivery. [Change details](https://github.com/saleor/saleor/pull/19821)

### Order shipping methods field

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Read `Order.shippingMethods` in place of the removed `Order.availableShippingMethods`.

### Shipping changes emit order-type-specific events

*Source batch: `3.21.0`.*

`orderUpdateShipping` emits `DRAFT_ORDER_UPDATED` for a draft order. Clearing an editable order's shipping method with `shippingMethod: null` emits `ORDER_UPDATED`.

## Prices, taxes, discounts, and vouchers

### Checkout line undiscounted prices

*Source batch: `3.21.0`.*

`CheckoutLine.undiscountedUnitPrice` and `undiscountedTotalPrice` use normalized checkout prices while those prices are current. After expiry they use the variant's channel listing price.

### Order base-price refresh

*Source batch: `3.21.0`.*

Order updates use stored base prices permanently for `UNCONFIRMED` orders. `DRAFT` orders refresh their base prices after 24 hours by default.

### Discount schema changes

*Source batch: `3.21.0`.*

Read line-level discounts from `OrderLine.discounts` (`OrderLineDiscount`) and the order discount total from `OrderDiscount.total`. `OrderDiscount.amount` and `DraftOrderInput.discount` are deprecated. `TaxableObjectDiscount` now exposes `type`.

### Voucher propagation and manual line discounts

*Source batch: `3.21.0`.*

`useLegacyLineVoucherPropagation` controls legacy propagation for applicable voucher types. Manual line discounts take precedence over line-level vouchers.

### Draft-order voucher input

*Source batch: `3.23.0`.*

Use `voucherCode` in `DraftOrderInput` and `DraftOrderCreateInput` in place of the deprecated `voucher` field.

### Voucher rejection details

*Source batch: `2026-10-saleor-saleor-release-notes`.*

From 3.23.39, read `CheckoutError.voucherDetails` to explain why a checkout rejected a voucher. [Change details](https://github.com/saleor/saleor/pull/19872)

### Order payment status refresh

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.34 refreshes an order's charge and authorization statuses when its prices are recalculated.

### Order totals after a dropped tax calculation

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.35 protects order totals from falling back to untaxed base prices when a tax calculation is dropped.

### Tax rate fetching removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove calls to `shopFetchTaxRates` and references to its `ShopFetchTaxRates` type. Configure taxes through mutations such as `taxConfigurationUpdate`.

## Order administration and search

### Order language inputs

*Source batch: `3.21.0`.*

Set `languageCode` in `DraftOrderInput`, `DraftOrderCreateInput`, or `OrderUpdateInput` when creating or updating an order through the corresponding mutation.

### Channel order settings

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Read settings from `channel.orderSettings` and write them through the `orderSettings` input of `channelUpdate`. The top-level `orderSettings` query field and the `orderSettingsUpdate` mutation are removed.

### Order note mutation

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace `orderAddNote` with `orderNoteAdd`. Remove references to `OrderAddNote` and `OrderAddNoteInput`.

### Order and draft order filters and search

*Source batch: `3.22.0`.*

Use `where` for structured filters and `search` for full-text queries as the `filter` argument is deprecated. Order and draft order filters cover voucher codes, invoice presence and creation date, fulfillment status, payment method details, totals, product types, and billing and shipping addresses. Search ranks matches across order numbers, customers, addresses, products, and events. Orders can also be sorted by status. Dashboard supports the new order filters in 3.22.0, with draft order support scheduled for a later patch.

```graphql
query {
  orders(first: 5, search: "1001") {
    edges {
      node { id }
    }
  }
}
```

### Staff notifications for completed draft orders

*Source batch: `2026-10-saleor-saleor-release-notes`.*

Starting in 3.23.39, completing a draft order with `draftOrderComplete` sends a new-order notification when staff notifications are enabled. [Change details](https://github.com/saleor/saleor/pull/19864)
