# SDK v6 Components and Types

## Resolve the v6 package entry point

Source batch: `10.0.2`.

The `./sdk-v6` package subpath now has a `default` export condition. This lets
bundlers and dependency tracers resolve the v6 entry point in builds that
previously fell back to v5.

## Select the SDK environment

Source batch: `10.1.0`.

`processOptions` now reads `environment` only when it is an own property of the
options object, matching `sdkBaseUrl`. Set `environment` directly on the options
object to select the SDK environment.

## Render the Apple Pay button

Source batch: `10.1.0`; prop removal: 10.1.2.

`ApplePayOneTimePaymentButton` removes its `disabled` prop in 10.1.2. The native
`<apple-pay-button>` controls its enabled state via `canMakePayments()`, and the
integration can control visibility by deciding when to render the React
component.

## Type and check the native Apple Pay global

Source batch: `10.4.0`.

The v6 types remove their ambient `ApplePaySession` declaration. If your
TypeScript code uses the native browser global directly, install the community
typings and check that the global exists before calling it.

```sh
npm install --save-dev @types/applepayjs
```

```ts
const canMakePayments =
  typeof ApplePaySession !== "undefined" && ApplePaySession.canMakePayments()
```

## Handle Google Pay authentication automatically in React

Source batch: `10.4.0`.

When `confirmOrder` returns `PAYER_ACTION_REQUIRED`,
`useGooglePayOneTimePaymentSession` and `GooglePayOneTimePaymentButton`
automatically open the 3D Secure modal after the Google Pay sheet closes.

For this flow, `onApprove` runs after successful authentication and includes
`liabilityShift` in the new `GooglePayOnApproveData` type. Buyer cancellation
or authentication failure goes to `onError`.

## Initiate Google Pay payer action directly

Source batch: `11.0.0`.

For direct v6 integrations,
`GooglePayOneTimePaymentSession.initiatePayerAction` takes `{ orderId: string }`
and returns a `Promise<InitiatePayerActionResponse>` containing `liabilityShift`.
The promise rejects if the buyer cancels or authentication fails.

```ts
const { liabilityShift } = await session.initiatePayerAction({ orderId })
```

The SDK exports `InitiatePayerActionOptions`, `InitiatePayerActionResponse`, and
`LiabilityShiftType` (`"UNKNOWN" | "NO" | "YES" | "POSSIBLE"`).

## Request typed local payment method factories

Source batch: `11.0.0`.

Pass local payment method names such as `"ideal-payments"` or
`"bancontact-payments"` in the `components` option of `createInstance`.
The returned `SdkInstance` exposes the session factories for the requested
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

## Supply required local payment method billing fields

Source batch: `11.0.0`.

Include both `addressLine2` and `adminArea2` when constructing an
`LPMSessionFieldBillingAddress`. Both fields are now required.

## Type Venmo payment method saving

Source batch: `paypal-js-release-feed`; product release: `@paypal/paypal-js` 10.0.3.

`@paypal/paypal-js` 10.0.3 adds v6 TypeScript support for Venmo's `SavePayment`
flow, which saves a payment method without a purchase.

## Refresh client tokens in typed integrations

Source batch: `2026-10-paypal-release-notes`.

The v6 SDK instance now exposes `updateClientToken` in its TypeScript types,
so typed integrations can call it to refresh the client token.

## Account for core script loading and detection

Source batch: `2026-10-paypal-release-notes`.

`loadCoreSdkScript` now waits up to 60 seconds per script load attempt, up from
30 seconds.

`loadCoreSdkScript` only recognizes a v6 SDK on the window namespace as an
already-loaded v6 core script. When `window.paypal` holds v5 and the v6 script
load fails or times out, the loader follows its failure path.
