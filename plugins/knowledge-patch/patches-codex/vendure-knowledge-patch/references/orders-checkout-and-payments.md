# Orders, Checkout, Tax, and Payments

## Cart mutations and public methods

### Shop API cart operations [^o]

Version 3.4.0 adds `addItemsToOrder` to add multiple items to a cart in one mutation. Version 3.6.0 adds a Shop API mutation to change the order currency.

### Public payment and shipping methods [^o]

Query `activePaymentMethods` and `activeShippingMethods` for the public method lists introduced in 3.2.0. Both queries expose custom fields as of 3.3.3.

## Coupon matching, promotion conditions, and usage

### Coupon matching and payment result [^o]

Version 3.7.0 compares promotion coupon codes case-insensitively. Resolve case-only collisions between promotions before upgrading, and handle `CouponRemovedDuringCheckoutError` in the Shop API's `AddPaymentToOrderResult`.

### Promotion usage accounting [^o]

Seller orders and draft orders are excluded from usage counts as of 3.5.3 and 3.6.5 respectively. Version 3.6.3 enforces caps for automatically applied promotions and protects coupon usage limits during concurrent checkouts.

### Promotion effects on order lines [^o]

In 3.5.4, removing a coupon clears its adjustments, and promotion side effects run before the `OrderLine` is saved. Version 3.7.1 validates minimum thresholds in promotion conditions.

### Promotions that apply no discount [^t]

In 3.7.4, a promotion that applies no discount consumes neither `usageLimit` nor `perCustomerUsageLimit` because it is left off the order. Promotions with side effects, such as a free gift, still attach to the order.

### Required conditions on promotion updates [^n]

`updatePromotion` validates required action conditions whenever the input includes `conditions` or `actions`. For example, a `buy_x_get_y_free` action needs its corresponding condition. You can still rename or disable a saved promotion with a missing condition by omitting both fields.

### Recalculating item promotions [^n]

Recalculating an unchanged order now produces consistent totals when an item-level promotion uses an order total condition such as `minimum_order_amount`.

## Calculation, shipping, and seller orders

### Order calculation strategies [^o]

Use `OrderTaxCalculationStrategy` from 3.6.0 to customize tax calculation and `OrderLineDiscountDistributionStrategy` from 3.7.0 to control discount proration. Custom `OrderMergeStrategy` implementations can run asynchronously from 3.6.0.

### Order tax and shipping [^o]

Tax zone determination uses only the shipping address from 3.3.5, and from 3.4.0 `taxSummary` throws if the surcharges relation is missing. Version 3.5.6 clears stale shipping lines for removed methods, and 3.7.1 uses the tax-inclusive shipping amount for cancellations when `pricesIncludeTax` is enabled.

### Surcharges changed in blocking events [^t]

In 3.7.4, saving an order preserves surcharges replaced by a blocking `OrderLineEvent` handler. In 3.8.1, order totals use freshly loaded surcharges, including additions or removals made in blocking event handlers.

### Seller orders and channel context [^s]

Seller orders apply price adjustments in the seller’s channel. Splitting an order preserves its shipping lines, reapplies shipping promotions to seller orders, and preserves the transaction when switching to the seller’s channel context.

### Shipping method deletion and unassignment [^s]

Deleting a shipping method preserves existing order shipping lines. Unassigning a method from a channel recalculates active orders.

## Atomicity and cancellation

### Order atomicity [^o]

`OrderService.mergeOrders` is atomic and concurrency-safe from 3.5.6. State-machine transitions roll back on hook failure from 3.6.3.

### Cancelling orders awaiting additional payment [^n]

Cancel all order lines before moving an order from `ArrangingAdditionalPayment` to `Cancelled` so allocated stock is released. The transition fails while any line remains uncancelled.

## Order-line custom fields, interceptors, and events

### Order-line custom field updates [^o]

Updates to order lines merge custom fields from 3.4.0. Admin API order-line operations can use non-public custom fields from 3.1.3.

### Relation custom fields on merged orders [^s]

Order merges preserve relation-valued `OrderLine` custom fields.

### Events and order interceptors [^o]

`removeAllItemsFromOrder` calls the `OrderInterceptor.willRemoveItemFromOrder` hook from 3.3.4, and order modification publishes an `OrderEvent` from 3.4.0. Collection moves emit `CollectionEvent` from 3.4.2, and update events in `VendureEntityEvent` carry the post-update entity from 3.5.4.

### Blocking event handler ordering [^n]

Two handlers can declare the same ordering constraint using `after` on one and `before` on the other. A cycle spanning three or more handlers raises `Circular dependency detected`, names the handlers, and leaves the rejected handler unregistered.

[^o]: Source: `official-changelog-2025-current`. Versions are stated in the individual guidance.
[^s]: Source: `2026-09-vendure-core-release-notes` (3.7.3).
[^t]: Source: `2026-10-vendure-core-release-notes`. Version-specific guidance identifies 3.7.4 or 3.8.1 where supplied.
[^n]: Source: `2026-11-vendure-core-release-notes` (3.8.2).
