# Apple Pay JS SDK

## Button styling under strict CSP

In SDK 1.3.7, Apple Pay buttons render correctly under a Content Security Policy
that blocks inline styles.

## Sandbox capability checks

In SDK 1.3.5, in sandbox mode, `applePayCapabilities` returns
`paymentCredentialStatusUnknown` for supported browsers. The payment UI shows a
“Sandbox Mode” banner, and the console reports the sandbox state.

## Cancellation before a scan

In SDK 1.3.1, `ApplePaySession.oncancel` fires when a customer closes the payment
modal before scanning.

## Payment window domain

In SDK 1.3.4, when Apple Pay launches in a separate window, the visible URL uses
`pay.apple.com`.

## Pinned SDK script

To pin the SDK to 1.3.8 with Subresource Integrity, use the matching versioned URL
and SHA-384 hash.

```html
<script src="https://applepay.cdn-apple.com/jsapi/v1.3.8/apple-pay-sdk.js" integrity="sha384-u/9mOkmShCO0v+dqCAZFhiutJuORfzvuyM5i+676iy7mLSWS6rlllHrIt15f/mqH" crossorigin="anonymous"></script>
```

## Merchandising web component

In SDK 1.3.8, use the Apple Pay Merchandising web component to display messaging
for Apple Pay and installment payment providers on your site.
