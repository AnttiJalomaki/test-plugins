# React and Braintree Reference

## Apple Pay button rendering

### Removed disabled prop

`ApplePayOneTimePaymentButton` removes its `disabled` prop in 10.1.2
(reported in the 10.1.0 batch). The native `<apple-pay-button>` controls its
enabled state via `canMakePayments()`. The integration can control visibility
by deciding when to render the React component.

## Eligibility on the server and client

### Eligibility API renames (10.2.0)

Replace `useFetchEligibleMethods` with `fetchEligibleMethods` and await it
in server code.

```ts
import { fetchEligibleMethods } from "@paypal/react-paypal-js/sdk-v6/server"
```

The client hook `useEligibleMethods` now uses `UseEligibleMethodsOptions`
and `UseEligibleMethodsResult` in place of `UseFetchEligibleMethodsOptions`
and `UseFetchEligibleMethodsResult`. All three old names remain available
as deprecated aliases until the next major release.

### Server-hydrated eligibility (10.2.0)

Pass the server-fetched eligibility response to the v6 provider to hydrate
the SDK. When eligibility has already been hydrated from the server, the
client skips the eligibility request.

### Merchant origin for server eligibility (10.3.0)

The server-side `fetchEligibleMethods` accepts an explicit merchant origin
for Eligibility API requests. Set it to prevent an overwritten request origin
from affecting Google Pay eligibility.

## Google Pay authentication

### Automatic 3D Secure (10.4.0)

When `confirmOrder` returns `PAYER_ACTION_REQUIRED`,
`useGooglePayOneTimePaymentSession` and `GooglePayOneTimePaymentButton`
automatically open the 3D Secure modal after the Google Pay sheet closes.

For this flow, `onApprove` runs after successful authentication and includes
`liabilityShift` in the new `GooglePayOnApproveData` type. Buyer cancellation
or authentication failure goes to `onError`.

## Braintree promotional messaging

### Messaging hook (10.2.0)

Use `useBraintreePayPalMessages` for `<paypal-message>` and check
`isLoading`, `isReady`, and `error` while the hook creates the messaging
instance asynchronously. Once ready, await `handleFetchContent(options)`
and call `content.update({ amount })` on the returned content to change the
displayed amount without fetching it again.

Provider errors carry the `Braintree PayPal context error: ` prefix so they
can be distinguished from instance creation and content fetch errors.

The public messaging types are `BraintreeMessagesOptions`,
`BraintreeMessagesInstance`, `BraintreeMessageContent`, and
`BraintreeFetchMessageContentOptions`.

### Direct messaging creation

The React v6 SDK exposes `createMessages` on the shared
`BraintreePayPalCheckoutInstance` from `useBraintreePayPal`. Await the
method to create a messaging instance directly.

### Message logo type

React SDK 10.1.2 expands the `logoType` enum for `<paypal-message>` by one
value. Check any hard-coded allowlist against the upgraded type.
