# Payments, checkout, and risk

## Customer payment instruments

### Customer bank accounts (connect-api-2026)

Use `CreateBankAccount` to store a customer's bank account and `DisableBankAccount` to disable it. [CreateBankAccount](https://developer.squareup.com/reference/square/bank-accounts-api/create-bank-account) · [DisableBankAccount](https://developer.squareup.com/reference/square/bank-accounts-api/disable-bank-account)

### Card decline metadata (connect-api-2025)

The read-only beta `Card` fields `hsa_fsa`, `issuer_alert`, and `issuer_alert_at` expose health or flexible spending account linkage, an issuer status alert, and the timestamp when that alert was last received and processed. For select Mastercard cards, `ISSUER_ALERT_CARD_CLOSED` signals that the issuer reported a closed account. [Manage card-on-file declines](https://developer.squareup.com/docs/cards-api/manage-card-on-file-declines)

### ZIP+4 billing addresses (connect-api-2025)

`CreateCard` accepts a ZIP+4 billing `postal_code`, such as `"12345-6789"`.

## Payment diagnostics, fees, and methods

### Gift card balance errors (connect-api-2025)

When a gift card payment fails for insufficient funds, `CreatePayment` now returns `GIFT_CARD_AVAILABLE_AMOUNT` with the remaining balance alongside `INSUFFICIENT_FUNDS`, including for requests without partial authorization. This behavior applies to every API version. [Payment errors](https://developer.squareup.com/docs/payments-api/error-codes)

### Payment diagnostics (connect-api-2026)

Inspect `BuyNowPayLaterDetails.errors` and `DigitalWalletDetails.errors` for payment-method errors. The `Card` in `CardPaymentDetails.card` exposes `created_at` and `disabled_at`. [January API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-01-22#api-updates)

### Payment API error codes (connect-api-2026)

Payment error handling can recognize `PARTIAL_PAYMENT_DELAY_CAPTURE_NOT_SUPPORTED`, `PAYMENT_SOURCE_NOT_ENABLED_FOR_TARGET`, and `AMOUNT_TOO_LOW`. [ErrorCode](https://developer.squareup.com/reference/square/enums/ErrorCode)

### Application fee allocations and refunds (connect-api-2026)

`Payment.app_fee_allocations` distributes a single transaction's application fee to up to three parties. When refunding a payment that used allocations, specify `app_fee_allocations` to control each party's contribution to the refund. [Distribute fees](https://developer.squareup.com/docs/payments-api/take-payments-and-collect-fees#distribute-fees-to-multiple-parties) · [Refund allocated fees](https://developer.squareup.com/docs/payments-api/collect-fees/payment-with-app-fee-refund#refund-payments-with-fee-allocations)

### Apple Pay wallet type (connect-api-2026)

Read `CardPaymentDetails.wallet_type` for Apple Pay payments. [CardPaymentDetails](https://developer.squareup.com/reference/square/objects/CardPaymentDetails)

### Electronic money in Japan (connect-api-2026)

`ElectronicMoneyDetails` represents Japanese e-money payments and exposes `felica_details` for FeliCa payments. [ElectronicMoneyDetails](https://developer.squareup.com/reference/square/objects/ElectronicMoneyDetails)

## Refunds and disputes

### Refund queries by update time (connect-api-2025)

`ListPaymentRefunds` takes `updated_at_begin_time` and `updated_at_end_time` to filter by the refund's `updated_at` timestamp, and `sort_field` lets you sort on update time. [ListPaymentRefunds](https://developer.squareup.com/reference/square/refunds-api/list-payment-refunds)

### API-managed disputes (connect-api-2025)

Track API-managed dispute status and evidence through the Disputes API. The Dashboard omits API-submitted evidence and leaves the displayed dispute status unchanged after API actions.

## Payment links and checkout

### ACH bank transfers on payment links (2026-11-square-release-notes)

Set `AcceptedPaymentMethods.bank_account` to enable or disable ACH on an individual link, and use `RetrieveMerchantSettings` or `UpdateMerchantSettings` to read or change the seller default in `CheckoutMerchantSettingsPaymentMethods.bank_account`. When the link field is omitted, ACH defaults on for eligible US sellers’ one-time USD payments, subject to saved seller opt-outs and existing payment-link settings. [Configure payment methods](https://developer.squareup.com/docs/checkout-api/optional-checkout-configurations#configure-payment-methods)

```json
{
  "checkout_options": {
    "accepted_payment_methods": {
      "bank_account": false
    }
  }
}
```

### Checkout phone number collection (2026-11-square-release-notes)

Set `CheckoutOptions.phone_collection` to `REQUIRED` (the default), `OPTIONAL`, or `HIDDEN` to control how the checkout page collects the buyer’s phone number. These values come from `CheckoutOptionsPhoneCollection`. [API updates](https://developer.squareup.com/docs/changelog/connect-logs/2026-11-18#api-updates)

### Subscription checkout identifier (connect-api-2025)

In `CreatePaymentLink`, set `subscription_plan_id` to the subscription **plan variation** ID. [Subscription plan checkout](https://developer.squareup.com/docs/checkout-api/subscription-plan-checkout)

## Terminal payments

### Terminal capture default (connect-api-2025)

`PaymentOptions.autocomplete` defaults to `true` when omitted.

### Terminal checkout capabilities (connect-api-2025)

`CreateTerminalCheckout` supports linked orders in Canada, the UK, and Australia, and localized order receipts with itemization and ID are generally available in Japan and the EU. App fees, delayed capture, statement descriptors, team member IDs, and tips are supported in Australia, Canada, Japan, and the UK. [Terminal checkout features](https://developer.squareup.com/docs/terminal-api/additional-payment-checkout-features)

### Card surcharges (connect-api-2026)

The Terminal API supports adding surcharges to US credit card payments, and the Payments API reports seller-added card surcharges. The Orders API defines `OrderCardSurchargeTreatmentType`. [Card surcharges](https://developer.squareup.com/docs/payments-api/take-payments/card-payments/card-surcharges) · [Surcharge treatment enum](https://developer.squareup.com/reference/square/enums/OrderCardSurchargeTreatmentType)

## Invoices and subscription completion

### Invoice creator and attachment limits (connect-api-2025)

`Invoice.creator_team_member_id` is read-only and is present for invoices created by a signed-in team member in the Dashboard or Invoices app. Across API versions, invoice attachments have a combined 1 KB limit in Sandbox and a combined 25 MB limit in production. [CreateInvoiceAttachment](https://developer.squareup.com/reference/square/invoices-api/create-invoice-attachment)

### Expiring invoice payment links (connect-api-2025)

`Invoice.public_url` becomes available after publication and after the scheduled date, if set. Links expire across API versions, so retrieve the invoice immediately before sharing an older link, or let the customer request a fresh link from the expired page using the invoice's email address or phone number. Expiry and link regeneration occur without an `invoice.updated` event.

### Fixed-phase subscription completion (connect-api-2025)

`Subscription.completed_date` holds the expected completion date in `YYYY-MM-DD` format for variations with only fixed-length phases. Once all billing cycles finish, `status` becomes `COMPLETED`, billing stops, and the subscription is locked against edits or resumption. A `SubscriptionAction` of type `COMPLETE` marks this event. [Completed subscriptions](https://developer.squareup.com/docs/subscriptions-api/subscription-billing#completed-subscriptions)
