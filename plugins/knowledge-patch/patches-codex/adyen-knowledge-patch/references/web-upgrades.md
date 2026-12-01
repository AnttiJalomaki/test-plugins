# Adyen Web upgrades

## Component lifecycle and payload compatibility

### Null Component data (6.44.0)

Passing `null` as Component data no longer crashes the Component.

### Multiple checkout instances (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

Creating multiple `AdyenCheckout` instances on the same page logs a console warning. The warning can be suppressed when multiple instances are intentional.

### Amount changes without reinitialization (6.31.0)

You can update the payment amount on existing Drop-in and Component instances without reinitializing them.

### Initial `sdkData` API support (5.72.0, 6.29.0)

Support for the `sdkData` API field starts in Web 5.72.0 on the 5.x line and 6.29.0 on the 6.x line.

### Larger submit payloads (6.35.0)

The `onSubmit` payload now includes a larger `sdkData` field. Check request-body limits where the callback payload is forwarded.

## Secured Fields mounting, hosting, and compatibility

### Attached mount container for Secured Fields (6.30.0)

Mount Components that use Secured Fields into a container already attached to the document. Version 6.30.0 detects detached containers, where the iframe cannot receive its configuration message.

### Secured Fields compatibility in Live (6.23.0)

Web 6.23.0 adopts Secured Fields 6.0.0, which updates the JWE version, drops the separate ACH bundle, and disallows the `compat` variant in Live.

### Ionic origins for Secured Fields (6.38.0)

Secured Fields now recognize `ionic://` origins. Use 6.38.0 or later when embedding card entry in a web view with that origin scheme.

### Secured Fields beta environment support (6.48.1)

Release notes: `2026-11-adyen-web-release-notes`.

Secured Fields URL validation now accepts URLs for `checkoutshopper-beta` environments.

### Secured Fields cryptographic errors (6.31.1)

The SDK now catches and propagates Secured Fields encryption and key generation errors.

### Secured Fields hosting errors (6.48.0)

Release notes: `2026-10-adyen-web-release-notes`.

The SDK reports invalid Secured Fields hosting as an analytics error event.

## Drop-in display, state, and analytics

### Drop-in payment list analytics (6.42.0)

Drop-in emits `paymentListDisplayed` with `availablePaymentMethods` in display order, each with a `displayMode`. It also reports entries from `/paymentMethods` that it did not render in `unavailablePaymentMethods`.

### Filtering saved methods in Drop-in (6.14.0)

Set Drop-in’s `filterStoredPaymentMethods` callback to choose which saved methods it displays.

### Drop-in state when switching payment methods (6.45.0)

Release notes: `2026-09-adyen-web-release-notes`.

Drop-in preserves each payment method’s state when the shopper selects a different method in the list.

### Pay button disclaimer (6.46.0)

Release notes: `2026-09-adyen-web-release-notes`.

Configure a disclaimer message to display above the Pay button.

## Locale, address, and error presentation

### Locale matching and fallback (6.34.0, 6.40.2)

From 6.34.0, English translations ship in the bundle as a fallback, and the SDK only requests CDN translations for supported locales. From 6.40.2, locale resolution prefers an exact locale match over a two-letter language match.

### Locale for amounts and dates (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

The SDK formats amounts and dates using the merchant-requested locale even when it ships no translations for that locale.

### Translated errors outside Secured Fields (6.39.0)

Errors outside Secured Fields now include a translated message in the error object for custom error UI.

### Address character validation (6.45.0)

Release notes: `2026-09-adyen-web-release-notes`.

Address validation restricts some special characters. Recheck any prefilled addresses that contain punctuation or symbols when upgrading.

### Japanese address fields (6.46.0)

Release notes: `2026-09-adyen-web-release-notes`.

The Address Component uses a localized field set for Japan, including a prefecture selector for `stateOrProvince`.

### Address lookup query on blur (6.48.0)

Release notes: `2026-10-adyen-web-release-notes`.

The address lookup field keeps the entered query when it loses focus.

### Relative font sizing (6.8.0)

Checkout typography uses `rem`, and Secured Fields 5.5.0 supports font sizes specified in `rem`.

## Keyboard, screen readers, and browser behavior

### Screen reader loading announcements (6.44.0)

Card, QR, and redirect payment flows announce loading to screen readers and retain the announcement long enough to be read.

### Select option tags and secondary text (6.43.0)

Select options can carry `tags` that appear in both the open list and the collapsed button. `secondaryText` now appears only in the open list, below the option name.

### Select keyboard focus (6.28.0)

Keyboard focus leaves a closed Select collapsed. Select also exposes `aria-disabled` and `aria-expanded`.

### Enter in payment selectors (6.41.1)

Pressing Enter while a Select or dual-brand selector is active no longer submits the payment.

### Clipboard compatibility on mobile Safari 18.4 (5.71.3, 6.13.1)

These releases restore checkout copy and paste on mobile Safari 18.4.

### BrowserInfo and Java detection (6.12.0)

BrowserInfo collection drops its call to `navigator.javaEnabled()`.
