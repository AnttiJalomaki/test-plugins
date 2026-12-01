# v6 Elements and Modules Reference

## Package resolution and SDK configuration

### v6 subpath resolution (10.0.2)

The `./sdk-v6` package subpath now has a `default` export condition. This
lets bundlers and dependency tracers resolve the v6 entry point in builds
that previously fell back to v5.

### Own-property environment option (10.1.0)

`processOptions` now reads `environment` only when it is an own property
of the options object, matching `sdkBaseUrl`. Set `environment` directly
on the options object to select the SDK environment.

### Core script load timeout (2026-10-paypal-release-notes)

`loadCoreSdkScript` now waits up to 60 seconds per script load attempt,
up from 30 seconds.

### Core script detection (2026-10-paypal-release-notes)

`loadCoreSdkScript` only recognizes a v6 SDK on the window namespace as
an already-loaded v6 core script. When `window.paypal` holds v5 and the v6
script load fails or times out, the loader follows its failure path.

### Client token update types (2026-10-paypal-release-notes)

The v6 SDK instance now exposes `updateClientToken` in its TypeScript
types, so typed integrations can call it to refresh the client token.

## Messaging element content

### Non-null message content (10.1.0)

`PayPalMessagesSession.fetchContent()` now returns `Promise<MessageContent>`,
so callers can remove obsolete `null` checks. On an API error it resolves
with a `MessageContent` object whose `messageItems` array is empty, which
causes `<paypal-message>` to collapse.

## Native Apple Pay types

### Browser global typings (10.4.0)

The v6 types remove their ambient `ApplePaySession` declaration. If your
TypeScript code uses the native browser global directly, install the
community typings and check that the global exists before calling it.

```sh
npm install --save-dev @types/applepayjs
```

```ts
const canMakePayments =
  typeof ApplePaySession !== "undefined" && ApplePaySession.canMakePayments()
```

## Direct Google Pay sessions

### Payer-action signature (11.0.0)

For direct v6 integrations,
`GooglePayOneTimePaymentSession.initiatePayerAction` takes `{ orderId: string }`
and returns a `Promise<InitiatePayerActionResponse>` containing `liabilityShift`.
The promise rejects if the buyer cancels or authentication fails.

```ts
const { liabilityShift } = await session.initiatePayerAction({ orderId })
```

The SDK exports `InitiatePayerActionOptions`, `InitiatePayerActionResponse`,
and `LiabilityShiftType` (`"UNKNOWN" | "NO" | "YES" | "POSSIBLE"`).

## Local payment method sessions

### Component-specific types (11.0.0)

Pass local payment method names such as `"ideal-payments"` or
`"bancontact-payments"` in `createInstance`'s `components` option. The
returned `SdkInstance` exposes the session factories for the requested
local payment methods as required methods.

```ts
const sdk = await createInstance({
  ...instanceOptions,
  components: ["ideal-payments"],
})
// sdk.createIdealOneTimePaymentSession is available.
```

The `@paypal/paypal-js/sdk-v6` entry point exports `LPMPaymentsInstance`,
`LPMComponents`, and `LPMComponentToSessionMethod`.

### Required billing address fields (11.0.0)

Include both `addressLine2` and `adminArea2` when constructing an
`LPMSessionFieldBillingAddress`. Both fields are now required.

## Venmo payment-method saving

### SavePayment types

`@paypal/paypal-js` 10.0.3 adds v6 TypeScript support for Venmo's
`SavePayment` flow, which saves a payment method without a purchase.
