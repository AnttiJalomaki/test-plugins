# Billing

## Stripe setup, availability, and catalogs

### Stripe account setup and records

Connect an existing Stripe account only if it is free of other platform connections, and use a separate account for production. Payments and customer records appear in Stripe, while the billing catalog and subscriptions live in the billing dashboard. Issue refunds in Stripe and reconcile them separately for income and MRR reporting.

### Payment availability

All charges are in USD, including charges through non-US Stripe accounts. Handle taxes and VAT separately and arrange your own merchant-of-record coverage if needed. Cards that require 3D Secure or other additional confirmation prompt the customer to use another payment method. Billing is unavailable in Brazil, India, Malaysia, Mexico, Singapore, and Thailand.

### User and organization plan catalogs

An application can sell to both users and organizations. In **Subscription plans**, choose **Plans for Users** or **Plans for Organizations**, configure monthly and optional annual pricing, and add features. Turn off **Publicly available** on a plan or feature to hide it from the embedded billing components.

### Default free subscription

Billing assigns the default free plan to new users and organizations and returns subscribers to it when paid access ends after a downgrade, cancellation, or lapse. You can rename the free plan, change its slug, or hide it from the pricing table. It remains the default.

## Authorization and organization permissions

### Plan and feature authorization

Use `has({ plan: 'gold' })` or `has({ feature: 'widgets' })` for server-side entitlement checks. In JSX, use the corresponding `when` object on `<Show>`.

```tsx
<Show when={{ feature: 'widgets' }} fallback={<UpgradeLink />}>
  <Widgets />
</Show>
```

### Organization permissions and plan features

Enabling billing seeds the organization free plan with features drawn from existing custom permissions. For `has({ permission: 'org:teams:manage' })` to succeed, the member needs the permission and the active organization's plan must include the `teams` feature. When the feature is missing, the check returns `false` and the permission is omitted from the session token.

## Prices, discounts, and subscription changes

### Custom prices and subscription changes

Under **Billing → Subscription activity**, open a subscription item's menu and select **Change price** or **Change plan**. Use **Create new price** there for a one-off price, or submit the transition through the Backend API.

```bash
curl -X POST 'https://api.clerk.com/v1/billing/subscription_items/subi_123/price_transition'   -H "Authorization: Bearer ${CLERK_SECRET_KEY}"   -H 'Content-Type: application/json'   --data '{"from_price_id":"cprice_123","to_price_id":"cprice_456"}'
```

For these transitions, free to paid activates and charges immediately when no paid subscription is active. If a canceled paid subscription still has time left, a replacement for the upcoming free plan waits until that paid access ends. Transitions from an active paid plan to another paid plan or to free take effect at the end of the current billing period. In customer-initiated plan changes, upgrades take effect immediately and downgrades wait until the end of the cycle.

### Billing discounts and promo codes

*Attribution: `2026-07-31-2026-08-17`.*

Create reusable percentage or fixed-amount discounts for one billing cycle, a set number of cycles, or indefinitely, with separate amounts for monthly and annual plans. Apply discounts to active subscriptions in the Dashboard and revoke them to restore the original price at the next renewal, or issue checkout promo codes with optional redemption caps and new-subscriber restrictions and track usage per code.

## Free trial eligibility and lifecycle

### Free trial eligibility and payment

Set **Free trial** on a plan with a duration of at least one day. Eligibility requires both a first trial and no prior paid subscription. To offer trials without a card at checkout, disable **Require payment method for free trials** in Billing Settings. Customers without a payment method at trial end must add one and subscribe manually.

### Free trial completion and management

An uncanceled trial charges the default payment method at expiry. A canceled trial keeps paid access until expiry and then returns to free without a charge. The `subscriptionItem.freeTrialEnding` webhook and customer email go out three days before expiry, or at trial start for shorter trials. From the subscriber's **Subscriptions** menu you can cancel an active trial at expiry, end access immediately, or extend it by 1–365 days.

## Pricing tables and drawers

### Pricing table configuration

`<PricingTable />` defaults to user plans. Set `for="organization"` for the organization catalog and use `newSubscriptionRedirectUrl` for the destination after the customer selects **Continue** in checkout. `collapseFeatures` and `ctaPosition` require `layout="default"`. In vanilla JS use `clerk.mountPricingTable(node, props)` and `clerk.unmountPricingTable(node)`. In Expo import the component from `@clerk/expo/web` on a web route.

### Checkout and subscription drawer buttons

Import `CheckoutButton` and `SubscriptionDetailsButton` from the React or Next.js SDK's `/experimental` entry point and render them inside `<Show when="signed-in">`. Both default to the personal account and throw for `for="organization"` without an active organization. Checkout takes a `planId` and optional `planPeriod="month"` or `"annual"`, and exposes `onSubscriptionComplete` and `newSubscriptionRedirectUrl`. The subscription details drawer exposes `onSubscriptionCancel`.

### Plan details drawer

`PlanDetailsButton` from the same experimental entry point accepts a `planId` or a `plan` resource to use while fetching fresh details. Pass `initialPlanPeriod="annual"` to open on annual pricing, or supply `planDetailsProps={{ portalId, portalRoot }}` to mount the drawer in a specific container.

### Billing drawer buttons in Vue

Import `CheckoutButton`, `PlanDetailsButton`, and `SubscriptionDetailsButton` from `@clerk/vue/experimental` in Vue components.

## Data hooks and custom checkout

### Billing data hooks

Import `usePlans`, `usePaymentMethods`, `usePaymentAttempts`, `useStatements`, and `useSubscription` from `@clerk/react/experimental` or `@clerk/nextjs/experimental`. The list hooks accept `for`, `pageSize`, and `infinite: true`, and return `hasNextPage` and `fetchNext()` for loading more results. Use `useSubscription({ for: 'organization', keepPreviousData: true })` for an organization subscription display and call `revalidate()` after changes. Use `has()` or `<Show>` for authorization decisions.

### Custom checkout with a saved payment method

In a signed-in, loaded client component, pass `{ planId, planPeriod, for }` to experimental `useCheckout()`, or pass the same options as `<CheckoutProvider>` props and call `useCheckout()` in its children. The hook returns `{ checkout, errors, fetchStatus }`. Call `checkout.start()` from `needs_initialization` and check its returned `error` before using the checkout data. List saved methods with `usePaymentMethods()` and submit the selected ID. After successful confirmation, finalize to refresh session state and server-component authorization before navigating.

```js
async function finishCheckout(checkout, paymentMethodId, router) {
  const { error } = await checkout.confirm({ paymentMethodId })
  if (error) throw error

  await checkout.finalize({
    navigate: ({ decorateUrl }) => {
      const url = decorateUrl('/account')
      if (url.startsWith('http')) window.location.href = url
      else router.push(url)
    },
  })
}
```

### Collecting a new payment method

After starting checkout, render `<PaymentElement />` within `<PaymentElementProvider checkout={checkout}>`, using the same experimental entry point. From a child, call `usePaymentElement()` and wait for `isFormReady`. Pass the successful `submit()` result's `data` to `checkout.confirm(data)`, then finalize. For a card saved from account settings, submit the payment element to create a token and attach it through the user resource from `useUser()`.

## Frontend and JavaScript Backend billing APIs

### Frontend billing methods

Use `clerk.billing.getPlans({ for: 'organization', initialPage: 1, pageSize: 20 })` for the public organization catalog and `getPlan({ id })` for an individual plan. For payer-specific calls the default scope is the current user. Pass `orgId` to target an organization. `getSubscription({ orgId })` retrieves its main subscription, `getPaymentAttempt({ id, orgId })` and `getStatement({ id, orgId })` retrieve individual records, and the plural methods accept `initialPage` and `pageSize`. Start a checkout with `startCheckout({ planId, planPeriod: 'month', orgId })` and confirm using the returned checkout resource.

### JavaScript Backend billing methods

Use `clerkClient.billing.getPlanList({ payerType: 'org', limit: 20, offset: 0 })` for the backend catalog. It returns `{ data, totalCount }` and accepts `payerType: 'org' | 'user'` with `limit` from 1 to 500 (default 10) and `offset` defaulting to 0. Read payer subscriptions with `getUserBillingSubscription(userId)` or `getOrganizationBillingSubscription(organizationId)`. To cancel an item immediately, call `cancelSubscriptionItem(subscriptionItemId, { endNow: true })`. Omitting `endNow` schedules cancellation for the end of the billing period.
