# Checkout, Orders, and Delivery

## Checkout creation, addresses, and line deletion

### Empty checkout creation

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Omit `lines` in `checkoutCreate` to create a checkout with no line items.

### Customer address-book persistence (3.21.0)

Pass `saveBillingAddress` or `saveShippingAddress` with the corresponding valid address in `checkoutCreate`, `checkoutBillingAddressUpdate`, `checkoutShippingAddressUpdate`, `draftOrderCreate`, or `draftOrderUpdate`, where applicable. These flags control address-book writes on completion for signed-in customers. The default is to save at checkout completion and skip saving at draft-order completion. Click & Collect skips saving the shipping address regardless of the flag.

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

## Checkout notes and subscriptions

### Checkout notes and subscriptions (3.21.0)

Write a checkout note with `checkoutCustomerNoteUpdate` and read it from `Checkout.customerNote`. The `checkoutCreated`, `checkoutUpdated`, `checkoutFullyPaid`, and `checkoutMetadataUpdated` subscriptions support filters.

### Checkout note field

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace selections of the removed `Checkout.note` with `Checkout.customerNote`.

## Delivery calculation, validation, and snapshots

### Explicit checkout delivery options (3.23.0)

Call `deliveryOptionsCalculate` when the storefront needs fresh delivery options from `SHIPPING_LIST_METHODS_FOR_CHECKOUT` and `CHECKOUT_FILTER_SHIPPING_METHODS`. Pass the returned `CheckoutDelivery` ID as `deliveryMethodId` to `checkoutDeliveryMethodUpdate`, where `ShippingMethod` IDs are deprecated. Read the selected option from `Checkout.delivery` in place of the deprecated `Checkout.shippingMethod` and `Checkout.deliveryMethod`.

### Stale and invalid delivery methods (3.23.0)

Check `Checkout.problems` after changes such as editing the shipping address or applying a voucher. `CheckoutProblemDeliveryMethodStale` triggers revalidation at `checkoutComplete`, and the storefront can revalidate it sooner with `deliveryOptionsCalculate`. `CheckoutProblemDeliveryMethodInvalid` blocks completion until `checkoutDeliveryMethodUpdate` assigns a valid option.

### Checkout shipping eligibility (3.21.0)

`checkoutShippingAddressUpdate` accepts addresses for checkouts that require no shipping. `Checkout.shippingMethods` and `Checkout.availableShippingMethods` exclude external methods whose currency differs from the checkout currency.

### Order shipping method metadata snapshots (3.23.0)

Checkout-to-order conversion and draft-order finalization copy public and private shipping method metadata onto the order. The order's `shippingMethod.metadata` retains the saved values when the original method is later edited or deleted.

### Order shipping methods field

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Read `Order.shippingMethods` in place of the removed `Order.availableShippingMethods`.

### Checkout payloads after delivery deletion

From 3.23.38, checkout payload generation tolerates deletion of the assigned delivery. [Change details](https://github.com/saleor/saleor/pull/19821)

## Order settings, notes, language, and notifications

### Channel order settings

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Read settings from `channel.orderSettings` and write them through the `orderSettings` input of `channelUpdate`. The top-level `orderSettings` query field and the `orderSettingsUpdate` mutation are removed.

### Order note mutation

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Replace `orderAddNote` with `orderNoteAdd`. Remove references to `OrderAddNote` and `OrderAddNoteInput`.

### Order language inputs (3.21.0)

Set `languageCode` in `DraftOrderInput`, `DraftOrderCreateInput`, or `OrderUpdateInput` when creating or updating an order through the corresponding mutation.

### Staff notifications for completed draft orders

Starting in 3.23.39, completing a draft order with `draftOrderComplete` sends a new-order notification when staff notifications are enabled. [Change details](https://github.com/saleor/saleor/pull/19864)

## Checkout prices and order recalculation

### Checkout line undiscounted prices (3.21.0)

`CheckoutLine.undiscountedUnitPrice` and `undiscountedTotalPrice` use normalized checkout prices while those prices are current. After expiry they use the variant's channel listing price.

### Order base-price refresh (3.21.0)

Order updates use stored base prices permanently for `UNCONFIRMED` orders. `DRAFT` orders refresh their base prices after 24 hours by default.

### Order payment status refresh

3.23.34 refreshes an order's charge and authorization statuses when its prices are recalculated.

### Order totals after a dropped tax calculation

3.23.35 protects order totals from falling back to untaxed base prices when a tax calculation is dropped.

## Stock availability and allocation

### Direct warehouse-channel stock availability (3.23.0)

Set `useLegacyShippingZoneStockAvailability: false` in `ShopSettingsInput` to resolve stock through direct warehouse-channel links. The setting is exposed on `Shop` and defaults to `true` for existing installations, which continue to filter stock by shipping zone and destination. It affects checkout stock validation and reservations, order and fulfillment allocation, product availability filters, and warehouse selection in checkout and fulfillment webhook payloads. The `address` argument on `ProductVariant.stocks`, `ProductVariant.quantityAvailable`, and `Product.isAvailable` is deprecated and ignored in direct-link mode.

### Stock deallocation (3.21.0)

Deallocation handles multiple lines in an order that share a variant and reduces existing allocations even when inventory tracking has since been disabled.

### Stock quantities shared by multiple warehouses

From 3.23.39, availability calculations count stock from each warehouse even when multiple warehouses hold the same quantity. This prevents false out-of-stock errors in that case. [Change details](https://github.com/saleor/saleor/pull/19877)

Source batches: `3.21.0`, `3.23.0`, `upcoming-3.24`, `2026-09-saleor-saleor-release-notes`, `2026-10-saleor-saleor-release-notes`.
