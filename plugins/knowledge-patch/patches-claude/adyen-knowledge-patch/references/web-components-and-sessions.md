# Web Components and Sessions

## Drop-in and Component state

### Amount changes without reinitialization (6.31.0)

You can update the payment amount on existing Drop-in and Component instances without reinitializing them.

### Filtering saved methods in Drop-in (6.14.0)

Set Drop-in’s `filterStoredPaymentMethods` callback to choose which saved methods it displays.

### Drop-in state when switching payment methods (6.45.0)

Drop-in preserves each payment method’s state when the shopper selects a different method in the list.

### Null Component data (6.44.0)

Passing `null` as Component data no longer crashes the Component.

### Multiple checkout instances (6.47.0)

Creating multiple `AdyenCheckout` instances on the same page logs a console warning. The warning can be suppressed when multiple instances are intentional.

## Submission data and payment-list analytics

### Initial `sdkData` API support (5.72.0, 6.29.0)

Support for the `sdkData` API field starts in Web 5.72.0 on the 5.x line and 6.29.0 on the 6.x line.

### Larger submit payloads (6.35.0)

The `onSubmit` payload now includes a larger `sdkData` field. Check request-body limits where the callback payload is forwarded.

### Drop-in payment list analytics (6.42.0)

Drop-in emits `paymentListDisplayed` with `availablePaymentMethods` in display order, each with a `displayMode`. It also reports entries from `/paymentMethods` that it did not render in `unavailablePaymentMethods`.

## Sessions review, donations, and order updates

### Sessions review page (6.45.0)

Use the `onReview` callback to add a review page to a Sessions checkout.

### Giving in Sessions (6.36.0)

In the Sessions flow, the SDK automatically mounts and handles the Donation component when the payment response requires it.

### Updated session data on order changes (6.48.0)

In the Sessions flow, `onOrderUpdated` now provides the latest `sessionData` with the order update.

### Gift card redemption in Drop-in with Sessions (6.32.1)

After a shopper redeems a gift card in a Sessions integration, Drop-in's pay button now displays the updated amount.

## Gift cards and the Pay button

### Brand-specific gift card placeholders (6.47.0)

Release-note attribution: `2026-10-adyen-web-release-notes`.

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

The gift card Pay button shows a loading state while the balance check is in progress.

### Gift card balance check failures (6.47.0)

A failed gift card balance check now shows an error to the shopper and clears the Pay button's loading state in Drop-in.

### Pay button disclaimer (6.46.0)

Configure a disclaimer message to display above the Pay button.

## Selectors and accessible interactions

### Select option tags and secondary text (6.43.0)

Select options can carry `tags` that appear in both the open list and the collapsed button. `secondaryText` now appears only in the open list, below the option name.

### Select keyboard focus (6.28.0)

Keyboard focus leaves a closed Select collapsed. Select also exposes `aria-disabled` and `aria-expanded`.

### Enter in payment selectors (6.41.1)

Pressing Enter while a Select or dual-brand selector is active no longer submits the payment.

### Screen reader loading announcements (6.44.0)

Card, QR, and redirect payment flows announce loading to screen readers and retain the announcement long enough to be read.

## Localization, errors, typography, and clipboard support

### Locale matching and fallback (6.34.0, 6.40.2)

From 6.34.0, English translations ship in the bundle as a fallback, and the SDK only requests CDN translations for supported locales. From 6.40.2, locale resolution prefers an exact locale match over a two-letter language match.

### Locale for amounts and dates (6.47.0)

The SDK formats amounts and dates using the merchant-requested locale even when it ships no translations for that locale.

### Translated errors outside Secured Fields (6.39.0)

Errors outside Secured Fields now include a translated message in the error object for custom error UI.

### Relative font sizing (6.8.0)

Checkout typography uses `rem`, and Secured Fields 5.5.0 supports font sizes specified in `rem`.

### Clipboard compatibility on mobile Safari 18.4 (5.71.3, 6.13.1)

These releases restore checkout copy and paste on mobile Safari 18.4.

## Address forms and lookup

### Address character validation (6.45.0)

Address validation restricts some special characters. Recheck any prefilled addresses that contain punctuation or symbols when upgrading.

### Japanese address fields (6.46.0)

The Address Component uses a localized field set for Japan, including a prefecture selector for `stateOrProvince`.

### Address lookup query on blur (6.48.0)

The address lookup field keeps the entered query when it loses focus.

## OpenInvoice, Riverty, Affirm, Klarna, and Econtext

### OpenInvoice gender field (6.26.0)

The shared OpenInvoice form used for Oney, Riverty, and RatePay drops the deprecated `gender` field.

### Riverty redirect flow (6.14.0)

The Riverty Component switches to a redirect flow. Handle the redirect in your checkout integration.

### Riverty consent link fallback (6.47.0)

When a localized Riverty consent link is unavailable, the Component links to the English payment conditions.

### Affirm country restrictions (6.40.0)

Set the Affirm Component's `allowedCountries` to restrict the available countries. Supported values are `CA`, `US`, and `GB`.

```js
const affirmConfig = { allowedCountries: ['US', 'CA'] };
```

### Klarna Widget refusal details (6.27.1)

The Klarna Widget returns a corrected `details` object for refused purchases starting in 6.27.1.

### Econtext voucher reference (6.29.0)

Econtext voucher results now support an `alternativeReference` field. Retain it when mapping voucher results into your own checkout data.
