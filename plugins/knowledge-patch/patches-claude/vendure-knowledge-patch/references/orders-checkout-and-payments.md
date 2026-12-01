# Orders, checkout, and payments

## Cart mutations and public method lists

### Shop API cart operations

*Source: `official-changelog-2025-current`.*

Version 3.4.0 adds `addItemsToOrder` to add multiple items to a cart in one mutation. Version 3.6.0 adds a Shop API mutation to change the order currency.

### Public payment and shipping methods

*Source: `official-changelog-2025-current`.*

Query `activePaymentMethods` and `activeShippingMethods` for the public method lists introduced in 3.2.0. Both queries expose custom fields as of 3.3.3.

## Coupon compatibility and promotion accounting

### Coupon matching and payment result

*Source: `official-changelog-2025-current`.*

Version 3.7.0 compares promotion coupon codes case-insensitively. Resolve case-only collisions between promotions before upgrading, and handle `CouponRemovedDuringCheckoutError` in the Shop API's `AddPaymentToOrderResult`.

### Promotion usage accounting

*Source: `official-changelog-2025-current`.*

Seller orders and draft orders are excluded from usage counts as of 3.5.3 and 3.6.5 respectively. Version 3.6.3 enforces caps for automatically applied promotions and protects coupon usage limits during concurrent checkouts.

### Promotions that apply no discount

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, a promotion that applies no discount consumes neither `usageLimit` nor `perCustomerUsageLimit` because it is left off the order. Promotions with side effects, such as a free gift, still attach to the order.

### Required conditions on promotion updates

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`updatePromotion` validates required action conditions whenever the input includes `conditions` or `actions`. For example, a `buy_x_get_y_free` action needs its corresponding condition. You can still rename or disable a saved promotion with a missing condition by omitting both fields.

### Promotion effects on order lines

*Source: `official-changelog-2025-current`.*

In 3.5.4, removing a coupon clears its adjustments, and promotion side effects run before the `OrderLine` is saved. Version 3.7.1 validates minimum thresholds in promotion conditions.

### Recalculating item promotions

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Recalculating an unchanged order now produces consistent totals when an item-level promotion uses an order total condition such as `minimum_order_amount`.

## Order calculation, tax, and shipping

### Order calculation strategies

*Source: `official-changelog-2025-current`.*

Use `OrderTaxCalculationStrategy` from 3.6.0 to customize tax calculation and `OrderLineDiscountDistributionStrategy` from 3.7.0 to control discount proration. Custom `OrderMergeStrategy` implementations can run asynchronously from 3.6.0.

### Order tax and shipping

*Source: `official-changelog-2025-current`.*

Tax zone determination uses only the shipping address from 3.3.5, and from 3.4.0 `taxSummary` throws if the surcharges relation is missing. Version 3.5.6 clears stale shipping lines for removed methods, and 3.7.1 uses the tax-inclusive shipping amount for cancellations when `pricesIncludeTax` is enabled.

### Shipping method deletion and unassignment

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Deleting a shipping method preserves existing order shipping lines. Unassigning a method from a channel recalculates active orders.

### Seller orders and channel context

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Seller orders apply price adjustments in the seller’s channel. Splitting an order preserves its shipping lines, reapplies shipping promotions to seller orders, and preserves the transaction when switching to the seller’s channel context.

### Surcharges changed in blocking events

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, saving an order preserves surcharges replaced by a blocking `OrderLineEvent` handler. In 3.8.1, order totals use freshly loaded surcharges, including additions or removals made in blocking event handlers.

## Order transitions, merging, and custom fields

### Cancelling orders awaiting additional payment

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

Cancel all order lines before moving an order from `ArrangingAdditionalPayment` to `Cancelled` so allocated stock is released. The transition fails while any line remains uncancelled.

### Order atomicity

*Source: `official-changelog-2025-current`.*

`OrderService.mergeOrders` is atomic and concurrency-safe from 3.5.6. State-machine transitions roll back on hook failure from 3.6.3.

### Order-line custom field updates

*Source: `official-changelog-2025-current`.*

Updates to order lines merge custom fields from 3.4.0. Admin API order-line operations can use non-public custom fields from 3.1.3.

### Relation custom fields on merged orders

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Order merges preserve relation-valued `OrderLine` custom fields.

### Events and order interceptors

*Source: `official-changelog-2025-current`.*

`removeAllItemsFromOrder` calls the `OrderInterceptor.willRemoveItemFromOrder` hook from 3.3.4, and order modification publishes an `OrderEvent` from 3.4.0. Collection moves emit `CollectionEvent` from 3.4.2, and update events in `VendureEntityEvent` carry the post-update entity from 3.5.4.

## Payment providers and transitions

### Mollie Payments API

*Source: `official-changelog-2025-current`.*

For `MolliePlugin` in 3.4.0, install `@mollie/api-client@4.3.3` for the move to the Payments API. Version 3.5.3 allows overriding `immediateCapture` at plugin level.

### Stripe payment extensions

*Source: `official-changelog-2025-current`.*

The payments plugin exports `StripeService` from 3.4.0 for custom payment flows, and the Stripe handler passes metadata to `createPayment` from 3.3.8.

### Payment state transitions

*Source: `official-changelog-2025-current`.*

From 3.4.0, payment state transitions use the channel-specific context with the default channel as a fallback. The payments plugin accounts for `ArrangingAdditionalPayment` from 3.5.1.
