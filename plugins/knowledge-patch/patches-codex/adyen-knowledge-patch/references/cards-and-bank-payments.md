# Cards and bank payments

## Card entry, brand selection, and callback types

### Healthcare information in BIN lookup (6.41.0)

The `onBinLookup` callback now receives the `healthcare` field when present in the BIN lookup response.

### Dual-branded card selection (6.16.0–6.21.0)

Version 6.16.0 introduces a new brand switcher. Version 6.18.1 limits that UI to eligible brands returned by `/binLookup`. Starting in 6.21.0, the Card Component leaves the brand unselected outside Europe to preserve low-cost routing.

### Card number entry after BIN lookup (6.11.0)

Shoppers can continue typing after `/binLookup` returns `panLength`. Secured Fields 5.5.1 stops applying that value as the card number field’s `maxlength`.

### Payment data and card callback types (6.20.0)

`PaymentData` includes billing address and shopper details, and `CardConfiguration` includes the `onAddressSelected` callback type.

### Custom Card autocomplete type (6.9.0)

`CustomCardConfiguration` now declares the `onAutoComplete` callback.

### Click to Pay card status (5.71.4, 6.20.0)

Click to Pay treats cards in both Active and Pending status as unexpired.

### Fastlane (6.13.0, 6.18.0)

Fastlane is supported from 6.13.0. The UMD bundle exposes a Fastlane utility starting in 6.18.0.

## Installments and Brazilian meal vouchers

### Installment amount requirement (6.32.0)

The Installments component now requires an available payment amount before it is displayed.

### Japanese bonus installments (6.31.0)

The Card Component supports bonus installments for Japan starting in 6.31.0.

### Installment plans without values (6.47.0)

Release notes: `2026-10-adyen-web-release-notes`.

The Card Component now handles installment plans that omit installment values.

### Brazilian meal vouchers (6.29.0)

Brazilian meal vouchers no longer offer installments or Click to Pay.

## 3DS2 challenges and additional details

### WebAuthn and Secure Payment Confirmation in 3DS2 (6.42.0)

The 3DS2 challenge iframe now enables WebAuthn and Secure Payment Confirmation (SPC) challenges.

### 3DS2 challenge notification domain (6.41.0)

The SDK detects a challenge token whose `threeDSNotificationURL` lacks a valid domain. A valid domain is required to receive the completion `postMessage`.

### Card-level additional details callback (6.24.0–6.25.0)

These versions skip `onAdditionalDetails` when you supply it only to the Card Component. Set it in the Checkout configuration or upgrade to 6.25.1, which restores the Card-level callback.

### Additional details from `createFromAction` (6.24.0)

The `actions` argument in `onAdditionalDetails` works when the flow starts with `createFromAction` starting in 6.24.0.

### Duplicate 3DS2 challenge completion (6.48.0)

Release notes: `2026-10-adyen-web-release-notes`.

The SDK ignores late 3DS2 challenge completion messages after the Component is removed from the DOM outside Preact's lifecycle, preventing duplicate `onAdditionalDetails` calls or payment details requests.

## Bank payment Components and transaction variants

### Pay by Bank US prop rename (6.26.0)

Replace the misspelled `showOtherInsteafOfNumber` configuration key with `showOtherInsteadOfNumber`.

### ACH account fields (6.12.0, 6.21.0)

Version 6.12.0 adds an account-type selector and a second input to verify the account number. Version 6.21.0 adds configuration to prefill the account holder’s name.

### Bank Transfer transaction variants (6.18.0)

The web integration supports `bankTransfer_BE`, `bankTransfer_NL`, `bankTransfer_PL`, `bankTransfer_FR`, `bankTransfer_CH`, `bankTransfer_IE`, `bankTransfer_GB`, and `bankTransfer_DE`.

### Canadian pre-authorized debit (6.17.0)

Use the `PreAuthorizedDebitCanada` Component for Canadian EFT PAD.

### PayTo (6.9.0, 6.23.0)

The PayTo payment method is available from 6.9.0. From 6.23.0, its phone number field accepts leading zeros.

### IRIS Component (6.29.0)

Use 6.29.0 or later to offer IRIS through a dedicated web payment Component.

### IRIS bank selection on mobile (6.48.1)

Release notes: `2026-11-adyen-web-release-notes`.

On mobile, the IRIS Component now shows the bank list and omits the QR code option.

## UPI payment flows and mandates

### UPI Collect removal (6.30.0)

UPI Collect was removed. UPI now defaults to a QR code on desktop and UPI Intent on mobile.

### UPI Autopay (6.22.0)

The existing UPI Component supports UPI Autopay as of 6.22.0.

### Required UPI Autopay mandate end time (6.34.1)

The UPI Autopay mandate type now requires `endsAt`. Include it when constructing a typed mandate object.
