# Web Platform and SDK

## Pinned SDK script (1.3.8)

To pin the SDK to 1.3.8 with Subresource Integrity, use the matching
versioned URL and SHA-384 hash.

```html
<script src="https://applepay.cdn-apple.com/jsapi/v1.3.8/apple-pay-sdk.js" integrity="sha384-u/9mOkmShCO0v+dqCAZFhiutJuORfzvuyM5i+676iy7mLSWS6rlllHrIt15f/mqH" crossorigin="anonymous"></script>
```

## Button styling under strict CSP (1.3.7)

Apple Pay buttons render correctly under a Content Security Policy
that blocks inline styles.

## Safari requirements by region

In China, Apple Pay JS requires iOS 11.2 or later and the Payment Request
API requires iOS 11.3 or later. Both APIs are limited to iOS in China.

Outside China, the Payment Request API requires iOS 11.3 or later,
or macOS 10.12.6 or later with Safari 11.1 or later.

## Apple Pay in Safari View Controller

On iOS, a checkout page can offer Apple Pay inside `SFSafariViewController`.
