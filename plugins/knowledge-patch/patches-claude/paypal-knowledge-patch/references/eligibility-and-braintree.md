# Eligibility and Braintree

## Eligibility API names

Source batch: `10.2.0`.

Replace `useFetchEligibleMethods` with `fetchEligibleMethods` and await it in
server code:

```ts
import { fetchEligibleMethods } from "@paypal/react-paypal-js/sdk-v6/server"
```

The client hook `useEligibleMethods` now uses `UseEligibleMethodsOptions` and
`UseEligibleMethodsResult` in place of `UseFetchEligibleMethodsOptions` and
`UseFetchEligibleMethodsResult`.

All three old names remain available as deprecated aliases until the next major
release.

## Hydrate eligibility from the server

Source batch: `10.2.0`.

Pass the server-fetched eligibility response to the v6 provider to hydrate the
SDK. When eligibility has already been hydrated from the server, the client
skips the eligibility request.

## Set the merchant origin for server eligibility

Source batch: `10.3.0`.

Server-side `fetchEligibleMethods` accepts an explicit merchant origin for
Eligibility API requests. Set it to prevent an overwritten request origin from
affecting Google Pay eligibility.

## Create and update promotional messages with the hook

Source batch: `10.2.0`.

Use `useBraintreePayPalMessages` for `<paypal-message>`. Check `isLoading`,
`isReady`, and `error` while the hook creates the messaging instance
asynchronously. Once ready, await `handleFetchContent(options)`.

Call `content.update({ amount })` on the returned content to change the
displayed amount without fetching it again.

Provider errors carry the `Braintree PayPal context error: ` prefix so they can
be distinguished from instance creation and content fetch errors.

The public messaging types are:

- `BraintreeMessagesOptions`
- `BraintreeMessagesInstance`
- `BraintreeMessageContent`
- `BraintreeFetchMessageContentOptions`

## Create a messaging instance directly

Source batch: `paypal-js-release-feed`.

The React v6 SDK exposes `createMessages` on the shared
`BraintreePayPalCheckoutInstance` from `useBraintreePayPal`.
Await the method to create a messaging instance directly.

## Handle non-null message content

Source batch: `10.1.0`.

`PayPalMessagesSession.fetchContent()` now returns `Promise<MessageContent>`,
so callers can remove obsolete `null` checks. On an API error it resolves with a
`MessageContent` object whose `messageItems` array is empty, which causes
`<paypal-message>` to collapse.

## Check message logo allowlists

Source batch: `paypal-js-release-feed`; product release: React SDK 10.1.2.

React SDK 10.1.2 expands the `logoType` enum for `<paypal-message>` by one
value. Check any hard-coded allowlist against the upgraded type.
