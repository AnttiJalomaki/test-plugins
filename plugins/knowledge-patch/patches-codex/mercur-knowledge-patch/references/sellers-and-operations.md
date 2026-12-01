# Sellers and marketplace operations

## Seller onboarding, lifecycle, and access

### Seller onboarding and team access

(0.9.0) Sellers can register and go through onboarding. Seller teams can invite members and use role-based access.

### Seller lifecycle administration and permissions

(1.0.0) Mercur adds a seller management API. The platform can invite sellers to join and suspend existing sellers.

(2026-11-mercurjs-mercur-release-notes) Use the lifecycle endpoints for `status` and `status_reason`, which were removed from `POST /admin/sellers/:id`. Changes to `is_premium` require `sellers.premium:edit`, and vendor access to payment and professional details uses `GET /vendor/sellers/:id` with `store:view`. Suspended or terminated sellers can access only `GET /vendor/sellers/me` in the Vendor API.

### Seller email fallback

(1.0.0) When no seller email is set, Mercur uses the member's email address.

### Vendor store access and currencies

(2026-09-mercurjs-mercur-release-notes) Since v2.3.3, pre-seller members can read vendor stores during onboarding. In v2.3.5, `GET /vendor/stores` returns the supported currencies used by the Vendor panel's onboarding Currency selector on Medusa 2.20.

### Opt-in seller roles and permissions

(2026-09-mercurjs-mercur-release-notes) Starting in v2.3.4, enable RBAC explicitly if your marketplace uses seller roles and permissions.

```ts
withMercur({ featureFlags: { rbac: true } })
```

### Seller region assignments

(2026-11-mercurjs-mercur-release-notes) Set the default region for new sellers under Settings → Store, and assign existing sellers explicitly from the seller page or with `POST /admin/sellers/:id/regions` and `{ "add": ["reg_…"] }`. `GET /vendor/regions` lists assigned regions only, `GET /vendor/regions/:id` returns `404` for unassigned regions, and setting vendor offer or shipping prices there returns `400`.

### Supported countries

(1.0.0) The supported-country list changes in 1.0.0. Verify that the new list covers the countries configured for your marketplace.

## Vendor authorization and response fields

### API routes

(0.9.0) Mercur exposes routes for chart data and sales channels. The vendor API supports file uploads and accepts query parameters on category requests.

### Vendor variant ownership checks

(2026-09-mercurjs-mercur-release-notes) `POST` and `DELETE` on `/vendor/products/:id/variants/:variant_id` return `404` for a variant outside the product named in the path.

### Vendor customer group membership checks

(2026-09-mercurjs-mercur-release-notes) Every customer ID in `add` and `remove` must be linked to the seller. `POST /vendor/customer-groups/:id/customers` returns `404` if any ID fails that check.

### Vendor API seller authorization

(2026-10-mercurjs-mercur-release-notes) Seller authorization applies to nested `fields` selections, product drafts, payment captures on split carts, and offer or inventory requests that reference items or locations.

### Vendor ownership and request validation

(2026-11-mercurjs-mercur-release-notes) Vendor routes check seller ownership across sales channels, collections, promotions, shipping options, price lists, returns, claims, exchanges, and reservations. Vendor order edits ignore client-supplied prices, vendor uploads accept images only, and vendor stock-location validators drop `address_id`.

### Authentication for plugin vendor routes

(2026-10-mercurjs-mercur-release-notes) To make a plugin vendor route skip vendor authentication, export the following from the route module.

```ts
export const AUTHENTICATE = false
```

### Invite tokens and response fields

(2026-11-mercurjs-mercur-release-notes) Member invites store single-purpose token hashes in `member_invite.token_hash`, and only create and resend responses return the token. Store `fields` selections exclude invite tokens, member emails, and bank and tax details. `GET /vendor/feature-flags` exposes an allowlist.

### Admin payout and onboarding response fields

(2026-11-mercurjs-mercur-release-notes) The Admin payout list omits `data`, and stored `source_payment` retains only `id` and `latest_charge`. Default Admin seller and payout-account responses omit `onboarding.data`.

## Split checkout, orders, and payments

### Multi-vendor checkout and fulfillment

(0.9.0) Checkout splits a cart containing items from multiple sellers into vendor orders and handles promotions during the split. Vendors can manage orders and fulfillments in the Vendor panel.

### Order format

(1.0.0) The order representation changes in 1.0.0. Check integrations that parse order data when upgrading.

### Order completion after shipping creation

(1.0.0) Mercur marks an order as completed after shipping is created.

### Initial status for split orders

(2026-09-mercurjs-mercur-release-notes) Use the `setOrderStatus` hook on `completeCartWithSplitOrdersWorkflow` to set the initial status of each seller order, such as `requires_action` when sellers must accept orders first. Both panels provide a status filter and lock fulfillment, editing, returns, exchanges, claims, captures, and refunds for orders in `requires_action`.

### Offer-derived cart line prices

(2026-09-mercurjs-mercur-release-notes) In v2.3.5, `POST /store/carts/:id/line-items` returns `400` if the request includes `unit_price` or `compare_at_unit_price`. Remove both fields from storefront and integration requests, as Mercur derives line prices from the offer.

### Per-order payments for split orders

(2026-10-mercurjs-mercur-release-notes) Capturing a cart payment gives each seller order its own payment collection and captured payment for its share of the same charge. Use the standard Medusa refund and cancellation routes or workflows, with refunds capped at the order's share. Canceling before capture preserves the authorization for the cart's other orders. The split applies to captures made starting in v2.3.6.

### Checkout retries and recovery

(2026-10-mercurjs-mercur-release-notes) Completing the same cart again returns its existing order group, so a checkout retry reuses the orders created by the original completion.

(2026-11-mercurjs-mercur-release-notes) In v2.4.1, a retry reuses any order group left behind by a crash before checkout finished. Failed completion cancels or refunds the payment, including payments captured by webhook.

### Cart and order-group responses

(2026-11-mercurjs-mercur-release-notes) `POST /store/carts/:id/complete` returns the seller orders, and Mercur copies `cart.metadata` into `order_group.metadata`. Store cart routes return `items.offer` and `items.offer.seller`, and `POST /store/carts` ignores an empty `currency_code`.

### Vendor payment list scope

(2026-11-mercurjs-mercur-release-notes) `GET /vendor/payments` lists payments through the order's payment collection. Shared, uncaptured cart-stage payments are excluded.

## Order-set and order-group queries

### Order-set queries

(1.0.0) Order sets can be listed and filtered by a member order's ID. Order-set results include statuses.

### Admin order-group filters and search

(2026-10-mercurjs-mercur-release-notes) `GET /admin/order-groups?payment_status=captured` filters by the status derived from payment collections. Combining `id` and `seller_id` intersects the filters. Filtered results report each group's full `seller_count` and `total`, and groups can be sorted by `display_id`.

Searches such as `264`, `#264`, and `#G258` match a group or child order display ID. The Customer, Store, and Sales channel filter selectors search on the server.

### Store order-group item fields

(2026-11-mercurjs-mercur-release-notes) `GET /store/order-groups` accepts the default field selection and returns `400` for explicit requests for `orders.items.variant.product`. Use `orders.items.product_handle` and `orders.items.product_title`.

## Shipping and returns

### Operator-owned shipping profiles

(2026-09-mercurjs-mercur-release-notes) Starting in v2.3.4, the marketplace operator manages shipping profiles, and vendors can read and select them. Mercur removes vendor `POST` and `DELETE` operations on `/vendor/shipping-profiles`, the `seller_id` filter on `GET /admin/shipping-profiles`, and the `shipping-profile-seller-link`.

### Removing cart shipping methods

(1.0.0) A shipping method can be removed after it has been added to a cart.

### Shipping-option rules

(1.0.0) Shipping options support rules that govern when the option applies.

### Return requests, lists, and shipping

(0.9.0) Customers can submit order return requests. Vendors manage returns through their own return workflow.

(1.0.0) Customers can list their returns.

(1.0.0) Mercur blocks duplicate order return requests.

(1.0.0) Return workflows support seller-specific shipping options.

## Commissions and tax

### Commissions and seller payouts

(0.9.0) Mercur applies marketplace commissions to order payouts and supports a commission rate of `0%`. Seller payouts integrate with Stripe Connect.

### Commission administration

(1.0.0) Marketplace commissions can be managed through an API and the Admin dashboard.

### Marketplace administration and payments

(2.0.0) The Admin API exposes `order-groups` list and detail operations, plus `commission-rates` and `payouts` resources. Commission workflows support batch rules and refreshing an order's commission lines. Vendors can capture or refund order payments and track payouts in Finance.

### Commission providers

(2026-09-mercurjs-mercur-release-notes) Implement `ICommissionProvider` to supply custom commission calculations and use the `setCommissionContext` hook to pass extra context. The default `system` provider uses the existing commission calculation.

### Stripe Tax

(0.9.0) Mercur provides a Stripe Tax provider for tax calculation.

## Payout providers, lifecycle, and settlements

### Stripe payout provider and connector replacement

(2.0.0) Mercur 2.0 includes `@mercurjs/payout-stripe-connect` and allows projects to supply a different payout provider. The bundled provider creates and onboards seller payout accounts, manages KYC/KYB data, processes payouts from orders automatically, and handles payout lifecycle webhooks.

(2026-11-mercurjs-mercur-release-notes) Replace `@mercurjs/payout-stripe-connect` with `@mercurjs/stripe-connector-plugin` and configure the payout module to use `@mercurjs/stripe-connector-plugin/providers/payout-stripe-connect`. If you also use the plugin's payment provider, add `pp_stripe-connector_<id>` to your regions.

### Payout workflow and provider API

(2026-11-mercurjs-mercur-release-notes) Use `createOrderPayoutsWorkflow` in place of `createPayoutWorkflow`. In custom `IPayoutProvider` implementations, rename `createPayoutAccount` to `createAccount` and implement `retrieveAccount` and `reversePayout`, both now required.

### Core payout lifecycle

(2026-11-mercurjs-mercur-release-notes) Core uses one provider per marketplace, one payout per seller order, and one reversal per subsequent refund. A connector or project integration schedules payout runs, which reevaluate `on_hold` orders. The migration updates existing `PayoutStatus.CANCELED` rows to `PayoutStatus.ABORTED`.

### Pending payouts and provider idempotency

(2026-10-mercurjs-mercur-release-notes) In v2.3.7, `createPayouts` writes a `pending` row before calling the provider and defaults `idempotency_key` to the payout ID. `payout.created` fires while the row is pending, so consumers should check `status` before treating the payout as sent. Run the migration that adds `processing` to the allowed database values for `payout.status`.

### Payout account data

(2026-10-mercurjs-mercur-release-notes) Run the v2.3.6 migrations to add a database default for `PayoutAccount.data`. Payout account creation without `data` returns HTTP `400`.

### Payout reversals

(1.0.0) Mercur supports creating payout reversals.

### Credits on split orders and payouts

(2026-11-mercurjs-mercur-release-notes) Mercur allocates cart credit lines across seller orders and holds payouts for fully credit-covered orders. In v2.4.1 it caps payouts at the captured net amount and adds back credit lines other than store credit.

### Stripe settlements

(2026-11-mercurjs-mercur-release-notes) The Stripe connector plugin supplies scheduled jobs and nets payouts, reversals, and operator adjustments in settlements per seller and currency. Operators can manage the integration from Integrations → Stripe and Settings → Stripe, and vendors can filter their settlements by status, bank payout, and period end.

## Commerce integrations and workflow hooks

### Magento 2 connector

(2026-11-mercurjs-mercur-release-notes) Install `@mercurjs/magento2-connector-plugin` in Mercur and `mercurjs/magento2-connector` via Composer in Magento. The connector uses HMAC-signed webhooks with retry and redelivery, authorizes at checkout, captures on Magento invoicing, and mirrors storefront refunds to Mercur. The Admin settings page is `/settings/magento`.

### Payment, return, commission, payout, and delivery hooks

(2026-10-mercurjs-mercur-release-notes) Subscribe to `paymentCaptured` and `paymentRefunded` on the respective workflows, or use `returnReceived` and `commissionLinesUpserted` for return receipt and commission updates. Use `payoutCreated` on `createPayoutWorkflow` and `fulfillmentDelivered` on `markOrderFulfillmentAsDeliveredWorkflow`.
