---
name: adyen-knowledge-patch
description: Adyen
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Adyen compatibility guidance

Load this skill when upgrading or troubleshooting Adyen Web Drop-in,
Components, Sessions or Advanced flows, and Checkout API integrations.
Use the topic references for complete details and change-specific versions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Cards and Authentication](references/cards-and-authentication.md) | Secured Fields, card callbacks, BIN lookup, brands, 3DS2, installments, split funding |
| [Checkout API v72](references/checkout-api-v72.md) | Request validation, HTTP responses, SDK data precedence, redirects, Pix, partial payments |
| [Wallets and Mobile Payments](references/wallets-and-mobile-payments.md) | Google Pay, Apple Pay, PayPal, Fastlane, Click to Pay, UPI, bank payments, direct debit |
| [Web Components and Sessions](references/web-components-and-sessions.md) | Drop-in state, Sessions callbacks, gift cards, analytics, selectors, localization, addresses, invoice and voucher Components |

## Breaking changes and upgrade-sensitive behavior

### UPI Collect and Autopay mandates

Web 6.30.0 removes UPI Collect. UPI defaults to a QR code on desktop and
UPI Intent on mobile. The existing UPI Component supports Autopay from
6.22.0; from 6.34.1 its mandate type requires `endsAt`.
Include `endsAt` when constructing a typed mandate object.

### Sessions installments and payment amounts

From Web 6.41.0, Sessions integrations warn and hide installment options
defined at the Component level because the backend ignores them.
Configure installment options on the Sessions side.
From 6.32.0, the Installments component requires an available payment amount
before it is displayed. From 6.47.0, the Card Component handles installment
plans that omit installment values.

### Checkout API request validation

In Checkout API v72, requests such as `/payments` and `/sessions` fail when
values violate the new validation rules. Review the affected fields in
[request validation](references/checkout-api-v72.md).
Sending a card number in a cardholder-name field such as `holderName`
returns `Invalid card holder name` for card payments.

A `/payments` line item that omits both `taxAmount` and `amountExcludingTax`
causes an error. If the integration relied on the API copying
`amountIncludingTax` into `amountExcludingTax` in this case, supply valid
tax and pre-tax amounts.

Some failures that previously returned HTTP `500` now return `422` for
validation errors or `429` for rate-limit errors. Route them through
validation and throttling handling, respectively.

### Card-level additional details callbacks

Web 6.24.0–6.25.0 skip `onAdditionalDetails` when it is supplied only to the
Card Component. Set it in the Checkout configuration or upgrade to 6.25.1,
which restores the Card-level callback.
From 6.24.0, the `actions` argument in `onAdditionalDetails` works when the
flow starts with `createFromAction`.

### Renamed and removed form options

From Web 6.26.0, replace Pay by Bank US's misspelled
`showOtherInsteafOfNumber` key with `showOtherInsteadOfNumber`.
The shared OpenInvoice form used for Oney, Riverty, and RatePay drops the
deprecated `gender` field in 6.26.0.
From 6.29.0, Brazilian meal vouchers no longer offer installments or Click to Pay.
From 6.14.0, Riverty switches to a redirect flow; handle the redirect in checkout.

### Google Pay environment and merchant ID

From Web 6.32.0, an unrecognized Google Pay environment string resolves to
`PRODUCTION`. Set a recognized test environment explicitly for sandbox checkout.
From 6.10.0, Google Pay throws an error when the merchant ID is missing.

### Secured Fields setup and Live compatibility

Mount Components that use Secured Fields into a container already attached
to the document. Web 6.30.0 detects detached containers, where the iframe
cannot receive its configuration message.
Web 6.23.0 adopts Secured Fields 6.0.0, which updates the JWE version,
drops the separate ACH bundle, and disallows the `compat` variant in Live.

Use Web 6.38.0 or later for card entry in a web view with an `ionic://` origin.
From 6.48.1, Secured Fields URL validation accepts `checkoutshopper-beta`
environment URLs. From 6.48.0, invalid Secured Fields hosting is reported
as an analytics error event.

### Address character validation

Web 6.45.0 restricts some special characters in address validation.
Recheck prefilled addresses containing punctuation or symbols when upgrading.

## Payment submission and completion

### SDK data size and precedence

Web 6.35.0 increases the `sdkData` field in the `onSubmit` payload.
Check request-body limits where the callback payload is forwarded.
In Checkout API v72 Advanced flow integrations using Drop-in or Components,
`/payments` takes SDK-related values from `paymentMethod.sdkData` when the
same fields are supplied separately. For example, `sdkData.checkoutAttemptId`
overrides a conflicting `checkoutAttemptId`.

### Sessions redirects and partial payments

Checkout API v72 fixes a Drop-in `/sessions` redirect case that supplied
`payload` on the return URL. Read the corrected `redirectResult` query
parameter to complete the payment.
The API response includes order data when a partial payment goes through
3D Secure 2 authentication; use it to continue the partial-payment flow.

### PayPal submission rejection

From Web 6.39.0, PayPal honors `actions.reject()` from `onSubmit`, allowing
merchant-side checks to reject submission. The SDK also declares the PayPal
JavaScript library as a runtime dependency, so production-only installs include it.

### 3DS2 challenges

Web 6.41.0 detects a challenge token whose `threeDSNotificationURL` lacks a
valid domain. A valid domain is required to receive the completion `postMessage`.
From 6.42.0, the challenge iframe enables WebAuthn and Secure Payment
Confirmation (SPC) challenges.
From 6.48.0, the SDK ignores late challenge completion messages after the
Component is removed from the DOM outside Preact's lifecycle, preventing
duplicate `onAdditionalDetails` calls or payment details requests.

## Sessions and Drop-in features

### Review, donations, and order updates

From Web 6.45.0, use `onReview` to add a review page to a Sessions checkout.
From 6.48.0, Sessions `onOrderUpdated` provides the latest `sessionData`
with the order update. From 6.36.0, the SDK automatically mounts and handles
the Donation component when a Sessions payment response requires it.

### Amount updates and method state

From Web 6.31.0, update the payment amount on existing Drop-in and Component
instances without reinitializing them. From 6.45.0, Drop-in preserves each
payment method's state when the shopper selects a different method in the list.
From 6.14.0, Drop-in's `filterStoredPaymentMethods` callback chooses which
saved methods it displays.

### Gift cards and Pay button feedback

From Web 6.47.0, set brand overrides in `brandsConfiguration[brand].placeholders`.
Each omitted key falls back to the top-level `placeholders`.
From 6.46.0, the gift card Pay button shows a loading state during balance checks.
From 6.47.0, failed balance checks show an error to the shopper and clear
the Pay button's loading state in Drop-in.
From 6.46.0, configure a disclaimer message above the Pay button.

### Payment-list analytics

From Web 6.42.0, Drop-in emits `paymentListDisplayed` with
`availablePaymentMethods` in display order, each with a `displayMode`.
It also reports `/paymentMethods` entries it did not render in
`unavailablePaymentMethods`.

## Wallet configuration and checkout presentation

### Google Pay and Apple Pay configuration

From Web 6.45.0, Google Pay configuration accepts a CSP nonce; supply the
nonce authorized by the page's CSP. From 6.32.0, use
`allowedIssuerCountryCodes` and `blockedIssuerCountryCodes` to filter cards
by issuing country.

From Web 6.23.0, set Apple Pay's `domainName` to the domain performing the
merchant validation request, for example when embedding the Component in an iframe.
From 6.13.0, `shippingContactEditingMode` can lock the shipping contact for
flows such as store pickup. Apple Pay supports coupon codes from 6.33.0.

### Locale resolution and formatting

From Web 6.34.0, English translations ship in the bundle as a fallback and
the SDK only requests CDN translations for supported locales.
From 6.40.2, locale resolution prefers an exact locale match over a two-letter
language match. From 6.47.0, amounts and dates use the merchant-requested
locale even when the SDK ships no translations for that locale.

### Accessible selectors and loading feedback

From Web 6.43.0, Select option `tags` appear in both the open list and the
collapsed button; `secondaryText` appears only in the open list, below the name.
From 6.41.1, pressing Enter while a Select or dual-brand selector is active
no longer submits the payment. From 6.44.0, card, QR, and redirect flows
announce loading to screen readers and retain the announcement long enough
to be read.
