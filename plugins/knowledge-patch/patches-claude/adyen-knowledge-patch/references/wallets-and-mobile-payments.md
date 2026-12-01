# Wallets and Mobile Payments

## Google Pay

### Google Pay environment fallback (6.32.0)

An unrecognized environment string now resolves to `PRODUCTION`. Set a recognized test environment explicitly for sandbox checkout.

### Missing Google Pay merchant ID (6.10.0)

Google Pay throws an error when the merchant ID is missing.

### Google Pay CSP nonce (6.45.0)

Release-note attribution: `2026-09-adyen-web-release-notes`.

Google Pay configuration accepts a Content Security Policy nonce. Supply the nonce authorized by the page’s CSP. This release also updates `@types/googlepay` to `0.7.12`.

### Google Pay issuer-country filtering (6.32.0)

The Google Pay Component accepts `allowedIssuerCountryCodes` and `blockedIssuerCountryCodes` to filter cards by their issuing country.

```js
const googlePayConfig = { allowedIssuerCountryCodes: ['US', 'CA'] };
```

### Google Pay brands from Backoffice (6.23.0)

The Google Pay Component reads the brands configured in Backoffice when they are available.

### Google Pay validity (6.13.0)

The Google Pay Component now always reports `isValid` as `true`.

### Google Pay standalone method type (6.12.0)

The standalone Google Pay Component recognizes the `paywithgoogle` payment method type.

### Google Pay challenge window size (6.9.0, 6.10.0)

Version 6.9.0 adds `challengeWindowSize` to the Google Pay configuration type. Version 6.10.0 makes the setting work for Google Pay configured as an instant payment method in Drop-in.

## Apple Pay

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

During payment completion or merchant validation, the SDK handles the promise rejection if the Apple Pay sheet can no longer be completed or aborted.

## PayPal, Fastlane, and Click to Pay

### PayPal submission rejection (6.39.0)

The PayPal Component now honors `actions.reject()` from `onSubmit`, so merchant-side checks can reject the submission.

### PayPal dependency in production installs (6.39.0)

The SDK now declares the PayPal JavaScript library as a runtime dependency, so production-only installs include it.

### Fastlane (6.13.0, 6.18.0)

Fastlane is supported from 6.13.0. The UMD bundle exposes a Fastlane utility starting in 6.18.0.

### Click to Pay card status (5.71.4, 6.20.0)

Click to Pay treats cards in both Active and Pending status as unexpired.

## UPI

### UPI Collect removal (6.30.0)

UPI Collect was removed. UPI now defaults to a QR code on desktop and UPI Intent on mobile.

### UPI Autopay (6.22.0)

The existing UPI Component supports UPI Autopay as of 6.22.0.

### Required UPI Autopay mandate end time (6.34.1)

The UPI Autopay mandate type now requires `endsAt`. Include it when constructing a typed mandate object.

## Bank payments and direct debit

### Pay by Bank US prop rename (6.26.0)

Replace the misspelled `showOtherInsteafOfNumber` configuration key with `showOtherInsteadOfNumber`.

### IRIS Component (6.29.0)

Use 6.29.0 or later to offer IRIS through a dedicated web payment Component.

### IRIS bank selection on mobile (6.48.1)

Release-note attribution: `2026-11-adyen-web-release-notes`.

On mobile, the IRIS Component now shows the bank list and omits the QR code option.

### ACH account fields (6.12.0, 6.21.0)

Version 6.12.0 adds an account-type selector and a second input to verify the account number. Version 6.21.0 adds configuration to prefill the account holder’s name.

### Bank Transfer transaction variants (6.18.0)

The web integration supports `bankTransfer_BE`, `bankTransfer_NL`, `bankTransfer_PL`, `bankTransfer_FR`, `bankTransfer_CH`, `bankTransfer_IE`, `bankTransfer_GB`, and `bankTransfer_DE`.

### Canadian pre-authorized debit (6.17.0)

Use the `PreAuthorizedDebitCanada` Component for Canadian EFT PAD.

### PayTo (6.9.0, 6.23.0)

The PayTo payment method is available from 6.9.0. From 6.23.0, its phone number field accepts leading zeros.
