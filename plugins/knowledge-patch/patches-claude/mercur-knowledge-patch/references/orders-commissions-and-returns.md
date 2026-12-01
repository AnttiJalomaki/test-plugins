# Orders, Commissions, and Returns

## Payout provider and workflow migration

### Stripe Connect replacement (2026-11-mercurjs-mercur-release-notes)

Replace `@mercurjs/payout-stripe-connect` with `@mercurjs/stripe-connector-plugin` and configure the payout module to use `@mercurjs/stripe-connector-plugin/providers/payout-stripe-connect`. If you also use the plugin's payment provider, add `pp_stripe-connector_<id>` to your regions.

### Payout workflow and provider API (2026-11-mercurjs-mercur-release-notes)

Use `createOrderPayoutsWorkflow` in place of `createPayoutWorkflow`. In custom `IPayoutProvider` implementations, rename `createPayoutAccount` to `createAccount` and implement `retrieveAccount` and `reversePayout`, both now required.

### Core payout lifecycle (2026-11-mercurjs-mercur-release-notes)

Core uses one provider per marketplace, one payout per seller order, and one reversal per subsequent refund. A connector or project integration schedules payout runs, which reevaluate `on_hold` orders. The migration updates existing `PayoutStatus.CANCELED` rows to `PayoutStatus.ABORTED`.

### Pluggable payout providers (2.0.0)

Mercur 2.0 includes `@mercurjs/payout-stripe-connect` and allows projects to supply a different payout provider. The bundled provider creates and onboards seller payout accounts, manages KYC/KYB data, processes payouts from orders automatically, and handles payout lifecycle webhooks.

## Settlements, payout state, and response fields

### Stripe settlements (2026-11-mercurjs-mercur-release-notes)

The Stripe connector plugin supplies scheduled jobs and nets payouts, reversals, and operator adjustments in settlements per seller and currency. Operators can manage the integration from Integrations → Stripe and Settings → Stripe, and vendors can filter their settlements by status, bank payout, and period end.

### Pending payouts and provider idempotency (2026-10-mercurjs-mercur-release-notes)

In v2.3.7, `createPayouts` writes a `pending` row before calling the provider and defaults `idempotency_key` to the payout ID. `payout.created` fires while the row is pending, so consumers should check `status` before treating the payout as sent. Run the migration that adds `processing` to the allowed database values for `payout.status`.

### Payout account data (2026-10-mercurjs-mercur-release-notes)

Run the v2.3.6 migrations to add a database default for `PayoutAccount.data`. Payout account creation without `data` returns HTTP `400`.

### Admin payout and onboarding response fields (2026-11-mercurjs-mercur-release-notes)

The Admin payout list omits `data`, and stored `source_payment` retains only `id` and `latest_charge`. Default Admin seller and payout-account responses omit `onboarding.data`.

## Commission calculation and payment administration

### Commissions and seller payouts (0.9.0)

Mercur applies marketplace commissions to order payouts and supports a commission rate of `0%`. Seller payouts integrate with Stripe Connect.

### Commission administration (1.0.0)

Marketplace commissions can be managed through an API and the Admin dashboard.

### Commission providers (2026-09-mercurjs-mercur-release-notes)

Implement `ICommissionProvider` to supply custom commission calculations and use the `setCommissionContext` hook to pass extra context. The default `system` provider uses the existing commission calculation.

### Marketplace administration and payments (2.0.0)

The Admin API exposes `order-groups` list and detail operations, plus `commission-rates` and `payouts` resources. Commission workflows support batch rules and refreshing an order's commission lines. Vendors can capture or refund order payments and track payouts in Finance.

### Payout reversals (1.0.0)

Mercur supports creating payout reversals.

### Credits on split orders and payouts (2026-11-mercurjs-mercur-release-notes)

Mercur allocates cart credit lines across seller orders and holds payouts for fully credit-covered orders. In v2.4.1 it caps payouts at the captured net amount and adds back credit lines other than store credit.

## Split checkout, capture, and recovery

### Multi-vendor checkout and fulfillment (0.9.0)

Checkout splits a cart containing items from multiple sellers into vendor orders and handles promotions during the split. Vendors can manage orders and fulfillments in the Vendor panel.

### Per-order payments for split orders (2026-10-mercurjs-mercur-release-notes)

Capturing a cart payment gives each seller order its own payment collection and captured payment for its share of the same charge. Use the standard Medusa refund and cancellation routes or workflows, with refunds capped at the order's share. Canceling before capture preserves the authorization for the cart's other orders. The split applies to captures made starting in v2.3.6.

### Cart completion retries (2026-10-mercurjs-mercur-release-notes)

Completing the same cart again returns its existing order group, so a checkout retry reuses the orders created by the original completion.

### Split-order checkout recovery (2026-11-mercurjs-mercur-release-notes)

In v2.4.1, a retry reuses any order group left behind by a crash before checkout finished. Failed completion cancels or refunds the payment, including payments captured by webhook.

### Vendor payment list scope (2026-11-mercurjs-mercur-release-notes)

`GET /vendor/payments` lists payments through the order's payment collection. Shared, uncaptured cart-stage payments are excluded.

### Cart and order-group responses (2026-11-mercurjs-mercur-release-notes)

`POST /store/carts/:id/complete` returns the seller orders, and Mercur copies `cart.metadata` into `order_group.metadata`. Store cart routes return `items.offer` and `items.offer.seller`, and `POST /store/carts` ignores an empty `currency_code`.

## Order status, format, and group queries

### Initial status for split orders (2026-09-mercurjs-mercur-release-notes)

Use the `setOrderStatus` hook on `completeCartWithSplitOrdersWorkflow` to set the initial status of each seller order, such as `requires_action` when sellers must accept orders first. Both panels provide a status filter and lock fulfillment, editing, returns, exchanges, claims, captures, and refunds for orders in `requires_action`.

### Order completion after shipping creation (1.0.0)

Mercur marks an order as completed after shipping is created.

### Order format (1.0.0)

The order representation changes in 1.0.0. Check integrations that parse order data when upgrading.

### Order-set queries (1.0.0)

Order sets can be listed and filtered by a member order's ID. Order-set results include statuses.

### Admin order-group filters and search (2026-10-mercurjs-mercur-release-notes)

`GET /admin/order-groups?payment_status=captured` filters by the status derived from payment collections. Combining `id` and `seller_id` intersects the filters. Filtered results report each group's full `seller_count` and `total`, and groups can be sorted by `display_id`.

Searches such as `264`, `#264`, and `#G258` match a group or child order display ID. The Customer, Store, and Sales channel filter selectors search on the server.

### Store order-group item fields (2026-11-mercurjs-mercur-release-notes)

`GET /store/order-groups` accepts the default field selection and returns `400` for explicit requests for `orders.items.variant.product`. Use `orders.items.product_handle` and `orders.items.product_title`.

## Shipping profiles and options

### Operator-owned shipping profiles (2026-09-mercurjs-mercur-release-notes)

Starting in v2.3.4, the marketplace operator manages shipping profiles, and vendors can read and select them. Mercur removes vendor `POST` and `DELETE` operations on `/vendor/shipping-profiles`, the `seller_id` filter on `GET /admin/shipping-profiles`, and the `shipping-profile-seller-link`.

### Removing cart shipping methods (1.0.0)

A shipping method can be removed after it has been added to a cart.

### Shipping-option rules (1.0.0)

Shipping options support rules that govern when the option applies.

### Seller return shipping options (1.0.0)

Return workflows support seller-specific shipping options.

## Return requests and workflow hooks

### Order returns (0.9.0)

Customers can submit order return requests. Vendors manage returns through their own return workflow.

### Customer returns list (1.0.0)

Customers can list their returns.

### Duplicate return requests (1.0.0)

Mercur blocks duplicate order return requests.

### Payment, return, commission, payout, and delivery hooks (2026-10-mercurjs-mercur-release-notes)

Subscribe to `paymentCaptured` and `paymentRefunded` on the respective workflows, or use `returnReceived` and `commissionLinesUpserted` for return receipt and commission updates. Use `payoutCreated` on `createPayoutWorkflow` and `fulfillmentDelivered` on `markOrderFulfillmentAsDeliveredWorkflow`.

## Tax and external commerce integration

### Stripe Tax (0.9.0)

Mercur provides a Stripe Tax provider for tax calculation.

### Magento 2 connector (2026-11-mercurjs-mercur-release-notes)

Install `@mercurjs/magento2-connector-plugin` in Mercur and `mercurjs/magento2-connector` via Composer in Magento. The connector uses HMAC-signed webhooks with retry and redelivery, authorizes at checkout, captures on Magento invoicing, and mirrors storefront refunds to Mercur. The Admin settings page is `/settings/magento`.
