# Wallets and components

## Apple Pay configuration and lifecycle

### Apple Pay merchant validation domain (6.23.0)

Set the Apple Pay Component’s `domainName` to the domain performing the merchant validation request, for example when embedding the Component in an iframe.

```js
const applePayConfig = { domainName: 'checkout.example.com' };
```

### Apple Pay shipping address editing (6.13.0)

The Apple Pay Component accepts `shippingContactEditingMode` to lock the shipping contact for flows such as store pickup.

### Apple Pay coupon codes (6.33.0)

The Apple Pay Component supports coupon codes starting in 6.33.0.

### Apple Pay browser and server rendering support (6.10.0, 6.11.0)

Version 6.10.0 adds support for third-party browsers. Version 6.11.0 fixes the crash caused by Apple Pay iframe detection in server-rendered apps.

### Apple Pay sheet promise handling (6.48.0)

Release notes: `2026-10-adyen-web-release-notes`.

During payment completion or merchant validation, the SDK handles the promise rejection if the Apple Pay sheet can no longer be completed or aborted.

## Google Pay configuration and behavior

### Google Pay environment fallback (6.32.0)

An unrecognized environment string now resolves to `PRODUCTION`. Set a recognized test environment explicitly for sandbox checkout.

### Missing Google Pay merchant ID (6.10.0)

Google Pay throws an error when the merchant ID is missing.

### Google Pay issuer-country filtering (6.32.0)

The Google Pay Component accepts `allowedIssuerCountryCodes` and `blockedIssuerCountryCodes` to filter cards by their issuing country.

```js
const googlePayConfig = { allowedIssuerCountryCodes: ['US', 'CA'] };
```

### Google Pay brands from Backoffice (6.23.0)

The Google Pay Component reads the brands configured in Backoffice when they are available.

### Google Pay standalone method type (6.12.0)

The standalone Google Pay Component recognizes the `paywithgoogle` payment method type.

### Google Pay validity (6.13.0)

The Google Pay Component now always reports `isValid` as `true`.

### Google Pay challenge window size (6.9.0, 6.10.0)

Version 6.9.0 adds `challengeWindowSize` to the Google Pay configuration type. Version 6.10.0 makes the setting work for Google Pay configured as an instant payment method in Drop-in.

### Google Pay CSP nonce (6.45.0)

Release notes: `2026-09-adyen-web-release-notes`.

Google Pay configuration accepts a Content Security Policy nonce. Supply the nonce authorized by the page’s CSP. This release also updates `@types/googlepay` to `0.7.12`.

## PayPal submission and runtime dependency

### PayPal submission rejection (6.39.0)

The PayPal Component now honors `actions.reject()` from `onSubmit`, so merchant-side checks can reject the submission.

### PayPal dependency in production installs (6.39.0)

The SDK now declares the PayPal JavaScript library as a runtime dependency, so production-only installs include it.

## Affirm, Klarna, Riverty, and OpenInvoice

### Affirm country restrictions (6.40.0)

Set the Affirm Component's `allowedCountries` to restrict the available countries. Supported values are `CA`, `US`, and `GB`.

```js
const affirmConfig = { allowedCountries: ['US', 'CA'] };
```

### Klarna Widget refusal details (6.27.1)

The Klarna Widget returns a corrected `details` object for refused purchases starting in 6.27.1.

### OpenInvoice gender field (6.26.0)

The shared OpenInvoice form used for Oney, Riverty, and RatePay drops the deprecated `gender` field.

### Riverty redirect flow (6.14.0)

The Riverty Component switches to a redirect flow. Handle the redirect in your checkout integration.

### Riverty consent link fallback (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

When a localized Riverty consent link is unavailable, the Component links to the English payment conditions.

## Gift cards and voucher results

### Brand-specific gift card placeholders (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

Set a brand's overrides in `brandsConfiguration[brand].placeholders`. Each key omitted from the brand's overrides falls back to the top-level `placeholders`.

```js
function giftCardConfig(brand, defaultPlaceholders, brandPlaceholders) {
  return {
    placeholders: defaultPlaceholders,
    brandsConfiguration: {
      [brand]: { placeholders: brandPlaceholders },
    },
  };
}
```

### Gift card balance check (6.46.0)

Release notes: `2026-09-adyen-web-release-notes`.

The gift card Pay button shows a loading state while the balance check is in progress.

### Gift card balance check failures (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

A failed gift card balance check now shows an error to the shopper and clears the Pay button's loading state in Drop-in.

### Econtext voucher reference (6.29.0)

Econtext voucher results now support an `alternativeReference` field. Retain it when mapping voucher results into your own checkout data.
