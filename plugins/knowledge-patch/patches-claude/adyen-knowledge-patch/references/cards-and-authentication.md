# Cards and Authentication

## Secured Fields setup, compatibility, and errors

### Secured Fields compatibility in Live (6.23.0)

Web 6.23.0 adopts Secured Fields 6.0.0, which updates the JWE version, drops the separate ACH bundle, and disallows the `compat` variant in Live.

### Attached mount container for Secured Fields (6.30.0)

Mount Components that use Secured Fields into a container already attached to the document. Version 6.30.0 detects detached containers, where the iframe cannot receive its configuration message.

### Ionic origins for Secured Fields (6.38.0)

Secured Fields now recognize `ionic://` origins. Use 6.38.0 or later when embedding card entry in a web view with that origin scheme.

### Secured Fields beta environment support (6.48.1)

Secured Fields URL validation now accepts URLs for `checkoutshopper-beta` environments.

### Secured Fields cryptographic errors (6.31.1)

The SDK now catches and propagates Secured Fields encryption and key generation errors.

### Secured Fields hosting errors (6.48.0)

The SDK reports invalid Secured Fields hosting as an analytics error event.

## Card brands and BIN lookup

### Dual-branded card selection (6.16.0–6.21.0)

Version 6.16.0 introduces a new brand switcher. Version 6.18.1 limits that UI to eligible brands returned by `/binLookup`. Starting in 6.21.0, the Card Component leaves the brand unselected outside Europe to preserve low-cost routing.

### Card number entry after BIN lookup (6.11.0)

Shoppers can continue typing after `/binLookup` returns `panLength`. Secured Fields 5.5.1 stops applying that value as the card number field’s `maxlength`.

### Healthcare information in BIN lookup (6.41.0)

The `onBinLookup` callback now receives the `healthcare` field when present in the BIN lookup response.

## Card callbacks and data types

### Card-level additional details callback (6.24.0–6.25.0)

These versions skip `onAdditionalDetails` when you supply it only to the Card Component. Set it in the Checkout configuration or upgrade to 6.25.1, which restores the Card-level callback.

### Additional details from `createFromAction` (6.24.0)

The `actions` argument in `onAdditionalDetails` works when the flow starts with `createFromAction` starting in 6.24.0.

### Payment data and card callback types (6.20.0)

`PaymentData` includes billing address and shopper details, and `CardConfiguration` includes the `onAddressSelected` callback type.

### Custom Card autocomplete type (6.9.0)

`CustomCardConfiguration` now declares the `onAutoComplete` callback.

## 3DS2 challenges and browser information

### 3DS2 challenge notification domain (6.41.0)

The SDK detects a challenge token whose `threeDSNotificationURL` lacks a valid domain. A valid domain is required to receive the completion `postMessage`.

### WebAuthn and Secure Payment Confirmation in 3DS2 (6.42.0)

The 3DS2 challenge iframe now enables WebAuthn and Secure Payment Confirmation (SPC) challenges.

### Duplicate 3DS2 challenge completion (6.48.0)

The SDK ignores late 3DS2 challenge completion messages after the Component is removed from the DOM outside Preact's lifecycle, preventing duplicate `onAdditionalDetails` calls or payment details requests.

### BrowserInfo and Java detection (6.12.0)

BrowserInfo collection drops its call to `navigator.javaEnabled()`.

## Installments, vouchers, and split funding

### Installments in Sessions (6.41.0)

In Sessions integrations, the SDK now warns and hides installment options defined at the Component level because the backend ignores them. Configure installment options on the Sessions side.

### Installment amount requirement (6.32.0)

The Installments component now requires an available payment amount before it is displayed.

### Japanese bonus installments (6.31.0)

The Card Component supports bonus installments for Japan starting in 6.31.0.

### Installment plans without values (6.47.0)

The Card Component now handles installment plans that omit installment values.

### Brazilian meal vouchers (6.29.0)

Brazilian meal vouchers no longer offer installments or Click to Pay.

### Split-funding cards in Sessions (6.32.0)

Sessions integrations now support Card Components configured for split funding sources.
