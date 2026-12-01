---
name: adyen-knowledge-patch
description: Adyen
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Adyen integration compatibility

Load this skill when updating or troubleshooting Adyen Web Drop-in, Components,
Sessions, or Checkout API v72 integrations. Use the quick reference for upgrade
requirements and common configuration changes; load the topic files for details.

## Reference index

| Reference | Topics |
| --- | --- |
| [Web upgrades](references/web-upgrades.md) | Component lifecycle, payloads, Secured Fields, Drop-in analytics and state, localization, addresses, accessibility, browser compatibility |
| [Cards and bank payments](references/cards-and-bank-payments.md) | Card entry and types, brand selection, installments, 3DS2, additional details, bank Components, UPI |
| [Sessions and Checkout API v72](references/sessions-and-api-v72.md) | Sessions configuration, review, donations, order updates, API validation, SDK data precedence, redirect results |
| [Wallets and components](references/wallets-and-components.md) | Apple Pay, Google Pay, PayPal, Affirm, Klarna, Riverty, OpenInvoice, gift cards, vouchers |

## Breaking changes and upgrade requirements

### UPI Collect and typed mandates

Web 6.30.0 removes UPI Collect. UPI now defaults to a QR code on desktop and
UPI Intent on mobile. From 6.34.1, the UPI Autopay mandate type requires
`endsAt`; include it when constructing a typed mandate object.

### Renamed and removed configuration fields

In Web 6.26.0, replace Pay by Bank US's misspelled
`showOtherInsteafOfNumber` key with `showOtherInsteadOfNumber`.
The shared OpenInvoice form for Oney, Riverty, and RatePay drops the deprecated
`gender` field in the same release.

### Secured Fields mounting and Live compatibility

Mount Components that use Secured Fields into a container already attached to
the document. Web 6.30.0 detects detached containers, where the iframe cannot
receive its configuration message.
Web 6.23.0 adopts Secured Fields 6.0.0, which updates the JWE version, drops
the separate ACH bundle, and disallows the `compat` variant in Live.

### Google Pay environment and merchant ID

From Web 6.32.0, an unrecognized Google Pay environment string resolves to
`PRODUCTION`. Set a recognized test environment explicitly for sandbox checkout.
From 6.10.0, Google Pay throws an error when the merchant ID is missing.

### Checkout API v72 request validation

Requests such as `/payments` and `/sessions` now fail when values violate new
validation rules. Review the affected fields in the API reference file.
For card payments, sending a card number in a cardholder-name field such as
`holderName` returns `Invalid card holder name`.

A `/payments` line item that omits both `taxAmount` and `amountExcludingTax`
causes an error. If the integration relied on the API copying
`amountIncludingTax` into `amountExcludingTax` in this case, supply valid tax
and pre-tax amounts.

### Checkout API v72 HTTP errors and redirect results

Some failures that previously returned HTTP `500` now return `422` for
validation errors or `429` for rate-limit errors. Route them through validation
and throttling handling, respectively.
When Drop-in uses `/sessions`, read the corrected `redirectResult` query
parameter to complete the payment; v72 fixes a redirect case that supplied
`payload` on the return URL.

### Sessions installments and payment amounts

From Web 6.41.0, the SDK warns and hides Component-level installment options in
Sessions integrations because the backend ignores them. Configure installment
options on the Sessions side.
From 6.32.0, the Installments component requires an available payment amount
before it is displayed.

### SDK data and request-body limits

Web 6.35.0 increases the `sdkData` field in the `onSubmit` payload. Check
request-body limits where the callback payload is forwarded.
In Checkout API v72, `/payments` takes SDK-related values from
`paymentMethod.sdkData` for Drop-in and Components using Advanced flow when the
same fields are supplied separately. For example, `sdkData.checkoutAttemptId`
overrides a conflicting `checkoutAttemptId`.

## Checkout state and callbacks

### Amount updates and method switching

From Web 6.31.0, you can update payment amounts on existing Drop-in and Component
instances without reinitializing them.
From 6.45.0, Drop-in preserves each payment method's state when the shopper
selects a different method in the list.

### Sessions review and order updates

Use `onReview` to add a review page to a Sessions checkout from Web 6.45.0.
From 6.48.0, `onOrderUpdated` provides the latest `sessionData` with the order
update in the Sessions flow.
Checkout API v72 includes order data after a partial payment goes through
3D Secure 2 authentication; use it to continue the partial-payment flow.

### Additional details callbacks

Web 6.24.0–6.25.0 skip `onAdditionalDetails` when supplied only to the Card
Component. Set it in Checkout configuration or upgrade to 6.25.1, which
restores the Card-level callback.
From 6.24.0, the `actions` argument in `onAdditionalDetails` works when the
flow starts with `createFromAction`.
From 6.48.0, the SDK ignores late 3DS2 challenge completion messages after the
Component is removed from the DOM outside Preact's lifecycle, preventing duplicate
`onAdditionalDetails` calls or payment details requests.

### 3DS2 challenge support and notification domains

From Web 6.42.0, the 3DS2 challenge iframe enables WebAuthn and Secure Payment
Confirmation (SPC) challenges.
Web 6.41.0 detects a challenge token whose `threeDSNotificationURL` lacks a
valid domain. A valid domain is required to receive the completion `postMessage`.

### Drop-in display analytics and saved methods

From Web 6.42.0, `paymentListDisplayed` includes `availablePaymentMethods` in
display order, each with a `displayMode`, and reports entries from
`/paymentMethods` that were not rendered in `unavailablePaymentMethods`.
Use Drop-in's `filterStoredPaymentMethods` callback to choose which saved
methods it displays from 6.14.0.

### PayPal submission checks

From Web 6.39.0, the PayPal Component honors `actions.reject()` from `onSubmit`, so
merchant-side checks can reject the submission. The SDK also declares the
PayPal JavaScript library as a runtime dependency, so production-only installs
include it.

## Wallet and payment method configuration

### Google Pay issuer countries and CSP

From Web 6.32.0, the Google Pay Component accepts `allowedIssuerCountryCodes` and
`blockedIssuerCountryCodes` to filter cards by their issuing country.
From 6.45.0, Google Pay configuration accepts a Content Security Policy nonce;
supply the nonce authorized by the page's CSP.

### Apple Pay merchant validation and shipping contact

From Web 6.23.0, set the Apple Pay Component's `domainName` to the domain performing the
merchant validation request, for example when embedding the Component in an iframe.
From 6.13.0, `shippingContactEditingMode` can lock the shipping contact for
flows such as store pickup. Coupon codes are supported from 6.33.0.

### Gift card placeholders and balance checks

From Web 6.47.0, set brand overrides in
`brandsConfiguration[brand].placeholders`. Each omitted key falls back to
the top-level `placeholders`.
From 6.46.0, the gift card Pay button shows a loading state during a balance
check. From 6.47.0, a failed balance check shows a shopper error and clears
the Pay button's loading state in Drop-in.

### Affirm countries and mobile IRIS

Use the Affirm Component's `allowedCountries` from Web 6.40.0 to restrict available countries;
supported values are `CA`, `US`, and `GB`.
From 6.48.1, the IRIS Component on mobile shows the bank list and omits the
QR code option.

## Localization, addresses, and accessibility

### Translation fallback and formatting locale

From Web 6.34.0, English translations ship in the bundle as a fallback, and
the SDK only requests CDN translations for supported locales.
From 6.40.2, locale resolution prefers an exact locale match over a two-letter
language match. From 6.47.0, amounts and dates use the merchant-requested locale
even when the SDK ships no translations for it.

### Address validation and field behavior

Web 6.45.0 restricts some special characters in addresses; recheck prefilled
addresses containing punctuation or symbols when upgrading.
From 6.46.0, the Address Component uses localized fields for Japan, including
a prefecture selector for `stateOrProvince`.
From 6.48.0, address lookup keeps the entered query when the field loses focus.

### Loading announcements and Select options

From Web 6.44.0, Card, QR, and redirect flows announce loading to screen readers
and retain the announcement long enough to be read.
From 6.43.0, Select option `tags` appear in the open list and collapsed button;
`secondaryText` appears only in the open list, below the option name.
From 6.41.1, Enter while a Select or dual-brand selector is active no longer
submits the payment.
