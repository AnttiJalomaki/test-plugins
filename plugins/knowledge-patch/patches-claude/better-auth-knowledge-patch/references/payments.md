# Payments and Entitlements

## Autumn

### Autumn customer scope and identity

Register `autumn()` from `autumn-js/better-auth` with `AUTUMN_SECRET_KEY` for user billing. With the organization plugin, set `customerScope: "organization"` or `"user_and_organization"`, or supply `identify({ session, organization })` returning `{ customerId, customerData: { name, email } }` for a custom billing identity.

### Autumn checkout and confirmation

Wrap the React app in `AutumnProvider` from `autumn-js/react` and pass the auth client's base URL as `betterAuthUrl`. The `useCustomer()` hook's `attach` sends the customer to Checkout or opens a confirmation dialog when a payment method is already on file.

```tsx
function UpgradeButton() {
  const { attach } = useCustomer();
  return (
    <button onClick={() => attach({ productId: "pro", dialog: AttachDialog })}>
      Upgrade
    </button>
  );
}
```

### Autumn server entitlements and metering

Call `auth.api.check` with the request headers to enforce the feature limit on the server, then meter successful use with `auth.api.track`. For the client display, `useCustomer()` exposes `allowed({ featureId })`, `customer.features[featureId].balance`, and `refetch()`.

```ts
const { allowed } = await auth.api.check({
  headers: request.headers,
  body: { featureId: "messages" },
});
if (!allowed) return new Response("Usage limit reached", { status: 403 });
// After the billable operation succeeds:
await auth.api.track({
  headers: request.headers,
  body: { featureId: "messages", value: 1 },
});
```

### Autumn invoice and billing details

Opt into extra customer data with `useCustomer({ expand: ["invoices"] })`. Other supported expansions are `trials_used`, `payment_method`, and `rewards`.

## Stripe setup and billing identity

### Stripe SDK and subscription activation

The Stripe integration documents `stripe@^20.0.0` with API version `"2025-11-17.clover"` for SDK 20.0.0. Enable client subscription methods with `stripeClient({ subscription: true })` from `@better-auth/stripe/client` alongside server-side `subscription.enabled`.

### Stripe SDK v23 compatibility

_Source: `2026-10-better-auth-release-notes`._

`@better-auth/stripe` supports Stripe SDK v23 as of 1.7.13. [SDK support](https://github.com/better-auth/better-auth/pull/11954)

### Stripe customer IDs on users

_Source: `2026-11-better-auth-release-notes`._

Starting in 1.7.16, sign-up and update-user requests cannot set `stripeCustomerId`. If trusted server code previously set it through `auth.api.updateUser`, write it through the database adapter. [Customer ID write restrictions](https://github.com/better-auth/better-auth/pull/12198)

### Stripe subscription upgrade identity

When switching an active subscription with `subscription.upgrade`, pass the current Stripe `sub_…` ID as `subscriptionId` to avoid a second subscription. The plugin supports one active or trialing subscription per `referenceId`, so keep the database field non-unique to allow resubscription after cancellation.

### Incomplete Stripe subscriptions

_Source: `1.3.0`._

The Stripe plugin allows upgrading incomplete subscriptions.

### Stripe checkout completion and verification

The plugin wraps the `successUrl` supplied to `subscription.upgrade` in an intermediate redirect to reconcile checkout completion with webhook processing. Set `subscription.requireEmailVerification: true` to require a verified address before upgrades.

### Stripe free-trial eligibility

_Source: `1.5.0`._

The Stripe plugin checks all of a user's subscriptions when deciding whether to grant a free trial.

## Stripe plans, organizations, and subscription lifecycle

### Stripe price resolution and proration

`subscription.plans` accepts an async loader as well as an array, and plan names are stored in lowercase. Use `lookupKey` in place of `priceId`, pair an annual lookup with `annualDiscountLookupKey`, and set per-plan `prorationBehavior` to `"always_invoice"` or `"none"` to override the default `"create_prorations"`.

```ts
stripe({
  stripeClient,
  stripeWebhookSecret,
  subscription: {
    enabled: true,
    plans: [{
      name: "pro",
      lookupKey: "pro_monthly",
      annualDiscountLookupKey: "pro_yearly",
      prorationBehavior: "always_invoice",
    }],
  },
});
```

### Stripe organization seat billing

_Source: `1.5-guide`._

Enable `organization.enabled` in the Stripe plugin and set `seatPriceId` on the subscription plan. With the organization plugin registered, membership changes sync Stripe seat quantity. Plans can include `lineItems` for usage-based billing. Use `scheduleAtPeriodEnd` to defer a plan change and `billingInterval` to track the subscription interval.

```ts
stripe({
  stripeClient,
  stripeWebhookSecret,
  organization: { enabled: true },
  subscription: {
    enabled: true,
    plans: [{ name: "team", priceId: "price_base", seatPriceId: "price_seat" }],
  },
});
```

### Stripe organization subscription authorization

Use `customerType: "organization"` with the organization ID as `referenceId` to bill the organization. Implement `subscription.authorizeReference({ user, session, referenceId, action }, ctx)` to check the caller's membership and billing permissions for the requested action, including listing with `action === "list-subscription"`.

### Stripe organization customer lifecycle

The first organization subscription creates its Stripe customer, organization renames sync to that customer, and an active subscription blocks organization deletion. Set a dedicated billing address with `stripeClient.customers.update(organization.stripeCustomerId, { email })` when you need to change the billing email.

### Stripe cancellation states

`subscription.cancel` opens the Billing Portal, and `status` changes to `"canceled"` only when the subscription ends. Use `cancelAtPeriodEnd` and `cancelAt` for pending cancellation, `canceledAt` for the request time, and `endedAt` for the actual end.

### Stripe restoration and pending plan changes

The plugin stores `stripeScheduleId` when it schedules a change server-side and releases the previous schedule on a new upgrade request. For a still-active subscription, `subscription.restore` clears a pending cancellation or releases the pending plan schedule and clears `stripeScheduleId`.

### Stripe checkout customization

Return `{ params, options }` from `subscription.getCheckoutSessionParams` to pass Checkout fields and Stripe request options such as an idempotency key. Checkout line items must share a billing interval, and automatic tax requires tax registration in Stripe.

```ts
const getCheckoutSessionParams = async () => ({
  params: {
    tax_id_collection: { enabled: true },
    automatic_tax: { enabled: true },
  },
});
```

### Stripe subscription event hooks

Set up `/api/auth/stripe/webhook` with `stripeWebhookSecret` and enable `checkout.session.completed` plus `customer.subscription.created`, `customer.subscription.updated`, and `customer.subscription.deleted`. Use `subscription.onSubscriptionComplete` for creation through Checkout, `subscription.onSubscriptionCreated` for creation outside Checkout, and top-level `onEvent` for all Stripe webhook events.

### Stripe trial callback arguments

The callbacks live on a plan's `freeTrial` alongside `days`. `onTrialStart(subscription)` and `onTrialExpired(subscription, ctx)` take the subscription directly, while `onTrialEnd({ subscription }, ctx)` takes an object.

## Polar

### Polar feature registration and customer identity

Pass an SDK instance from `@polar-sh/sdk` to `polar({ client, use: [checkout(...), portal(), usage(), webhooks(...)] })` from `@polar-sh/better-auth`, and register only `polarClient()` on the auth client. With `createCustomerOnSignUp: true`, Polar stores the Better Auth user ID as the customer's `externalId`.

### Polar checkout slugs and references

Configure `checkout({ products: [{ productId, slug }], successUrl: "/success?checkout_id={CHECKOUT_ID}", authenticatedUsersOnly: true })` to allow a slug and require login. Call `authClient.checkout({ slug: "pro", referenceId: organizationId })` or pass `products: [productId]` to create a checkout that locks the signed-in user’s email and carries the reference in checkout, order, and subscription metadata.

### Polar customer state and organization entitlements

`portal()` exposes `authClient.customer.state()` for the signed-in customer's subscriptions, benefits, and meter balances. To check a purchase made under an organization reference, query subscriptions with that reference.

```ts
const { data } = await authClient.customer.subscriptions.list({
  query: { referenceId: organizationId, active: true, page: 1, limit: 10 },
});
```

### Polar usage events and meter balances

With `usage()` enabled, `authClient.usage.ingest({ event: "file-uploads", metadata: { uploadedFiles: 12 } })` attributes the event to the authenticated user. Read consumed units, credits, and balances with `authClient.usage.meters.list({ query: { page: 1, limit: 10 } })`.

### Polar webhook registration

Include `webhooks({ secret, onPayload, onOrderPaid })` in the `use` array passed to `polar` and point the Polar endpoint to `/polar/webhooks` under the auth base path. `onPayload` receives every event, and named callbacks receive individual event types.

## Creem

### Creem persistence modes

Install `@creem_io/better-auth`, configure `creem({ apiKey, webhookSecret })` on the server, and register `creemClient()` on the auth client. The default `persistSubscriptions: true` requires a migration for `creem_subscription` and `user.creemCustomerId` and enables local access checks and one trial per user across plans, while `persistSubscriptions: false` uses the API alone.

### Creem checkout identity and redirects

`authClient.creem.createCheckout` fills in the signed-in customer's details and sets `metadata.referenceId` to the user ID. Pass `requestId` for idempotency and navigate to the returned `data.url`, while `authClient.creem.createPortal()` opens the portal in the same tab automatically.

### Creem subscription lookup and access

In database mode, `authClient.creem.cancelSubscription()` and `retrieveSubscription()` resolve the caller's subscription, and `hasAccessGranted()` checks access through the paid period and returns `hasAccess` and `expiresAt`. In API mode, pass `cancelSubscription({ id: "sub_123456" })` and implement access checks separately.

### Creem access webhooks

Supply `webhookSecret` to enable `/api/auth/creem/webhook` at the default base path. With database persistence, `onGrantAccess` and `onRevokeAccess` receive `{ reason, product, customer, metadata }`, including `metadata.referenceId` for the user and reasons such as `subscription_trialing` or `subscription_period_end`.

### Creem granular and custom webhooks

Granular callbacks such as `onCheckoutCompleted` receive flattened event fields, including `webhookEventType`. For a custom endpoint, verify the raw request body against the `creem-signature` header using `validateWebhookSignature` from `@creem_io/better-auth/server` before parsing JSON.

### Creem direct server functions

The `@creem_io/better-auth/server` entry point exposes helpers for direct use in server routes and actions. Resolve the user's session yourself and pass the billing identity explicitly.

```ts
const status = await checkSubscriptionAccess(
  { apiKey, testMode: true },
  { database: auth.options.database, userId: session.user.id },
);
```

## Dodo Payments

### Dodo Payments plugin configuration

Register `dodopayments({ client, use: [checkout(...), portal(), webhooks(...)] })` from `@dodopayments/better-auth` and `dodopaymentsClient()` in the auth client. The SDK takes `{ bearerToken, environment: "test_mode" }` or `"live_mode"`, and checkout accepts a static or async product-to-slug mapping with `authenticatedUsersOnly` defaulting to `false`.

### Dodo Payments checkout and portal redirects

Replace deprecated `authClient.dodopayments.checkout()` with `checkoutSession()` and navigate to the URL returned in `data`. For `authClient.dodopayments.customer.portal()`, navigate to `data.url` when `data.redirect` is set.

```ts
const { data } = await authClient.dodopayments.checkoutSession({
  slug: "premium-plan",
});
if (data) window.location.href = data.url;
```

### Dodo Payments webhook signing

Add `webhooks({ webhookKey, onPayload })` and configure `/api/auth/dodopayments/webhooks` as the endpoint at the default auth base path. The signing secret goes in `webhookKey` and the callback reads the event type at `payload.event_type`.

## Openfort

### Openfort server and Shield setup

Register `bearer()` before `openfort()` in Better Auth, and configure the public backend URL under the Better Auth authentication provider in the Openfort dashboard. Pass a client from `@openfort/openfort-node` and enable `encryptionSession()` with the Shield credentials to add `POST /encryption-session` under the auth base path.

```ts
import { bearer } from "better-auth/plugins";
import { encryptionSession, openfort } from "@openfort/better-auth";

const auth = betterAuth({
  plugins: [
    bearer(),
    openfort({
      client: openfortSDK,
      use: [encryptionSession({
        config: { apiKey: shieldPublishableKey, secretKey, encryptionPart },
      })],
    }),
  ],
});
```

### Openfort session token and encryption exchange

On `OpenfortProvider` from `@openfort/react`, set `thirdPartyAuth.provider` to `ThirdPartyOAuthProvider.BETTER_AUTH` and return `data.session.token` from `authClient.getSession()` in `thirdPartyAuth.getAccessToken`, with `null` for no session. Set `walletConfig.createEncryptedSessionEndpoint` to the endpoint URL or supply `getEncryptionSession({ accessToken, otpCode, userId })` and send `accessToken` as a bearer token in the POST, returning the response's `sessionId`.

### Openfort chain configuration and wallet recovery

Set `walletConfig.connectOnLogin: false` to create or recover wallets manually after sign-in. Use `walletConfig.ethereum` with `useEthereumEmbeddedWallet()` for EVM, or `walletConfig.solana` with `useSolanaEmbeddedWallet()` and the `@solana/kit` peer dependency for Solana.

```tsx
function CreateWalletButton() {
  const { create } = useEthereumEmbeddedWallet();
  return (
    <button onClick={() => create({ recoveryMethod: RecoveryMethod.PASSKEY })}>
      Create wallet
    </button>
  );
}
// Other options are AUTOMATIC for Shield recovery and PASSWORD with a password.
```

### Openfort Wagmi bridge

For EVM Wagmi hooks, import `OpenfortWagmiBridge` and `getDefaultConfig` from `@openfort/react/wagmi`. Nest the providers as `WagmiProvider` → `QueryClientProvider` → `OpenfortWagmiBridge` → `OpenfortProvider`.
