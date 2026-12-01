# Payments, cards, and disputes

## Gift card balance errors

When a gift card payment fails for insufficient funds, `CreatePayment` returns
`GIFT_CARD_AVAILABLE_AMOUNT` with the remaining balance alongside
`INSUFFICIENT_FUNDS`, including requests without partial authorization.
This behavior applies to every API version. (connect-api-2025)

[Payment errors](https://developer.squareup.com/docs/payments-api/error-codes)

## Payment diagnostics and error codes

Inspect `BuyNowPayLaterDetails.errors` and `DigitalWalletDetails.errors` for
payment-method errors. The `Card` in `CardPaymentDetails.card` exposes `created_at`
and `disabled_at`. (connect-api-2026)

[Payment diagnostics API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-01-22#api-updates)

Payment error handling can recognize `PARTIAL_PAYMENT_DELAY_CAPTURE_NOT_SUPPORTED`,
`PAYMENT_SOURCE_NOT_ENABLED_FOR_TARGET`, and `AMOUNT_TOO_LOW`. (connect-api-2026)

[ErrorCode](https://developer.squareup.com/reference/square/enums/ErrorCode)

## Card decline metadata (Beta)

The read-only beta `Card` fields expose the following information.
(connect-api-2025)

| Field | Information |
| --- | --- |
| `hsa_fsa` | Health or flexible spending account linkage |
| `issuer_alert` | An issuer status alert |
| `issuer_alert_at` | Timestamp when the alert was last received and processed |

For select Mastercard cards, `ISSUER_ALERT_CARD_CLOSED` signals that the issuer
reported a closed account.

[Manage card-on-file declines](https://developer.squareup.com/docs/cards-api/manage-card-on-file-declines)

## ZIP+4 card billing addresses

`CreateCard` accepts a ZIP+4 billing `postal_code`, such as `"12345-6789"`.
(connect-api-2025)

## Card surcharges

The Terminal API supports adding surcharges to US credit card payments, and the
Payments API reports seller-added card surcharges. The Orders API defines
`OrderCardSurchargeTreatmentType`. (connect-api-2026)

[Card surcharges](https://developer.squareup.com/docs/payments-api/take-payments/card-payments/card-surcharges)
· [Surcharge treatment enum](https://developer.squareup.com/reference/square/enums/OrderCardSurchargeTreatmentType)

## Application fee allocations and refunds

`Payment.app_fee_allocations` distributes a single transaction's application fee
to up to three parties. When refunding a payment that used allocations, specify
`app_fee_allocations` to control each party's contribution to the refund.
(connect-api-2026)

[Distribute fees](https://developer.squareup.com/docs/payments-api/take-payments-and-collect-fees#distribute-fees-to-multiple-parties)
· [Refund allocated fees](https://developer.squareup.com/docs/payments-api/collect-fees/payment-with-app-fee-refund#refund-payments-with-fee-allocations)

## Refund queries by update time

`ListPaymentRefunds` accepts `updated_at_begin_time` and `updated_at_end_time` to
filter by the refund's `updated_at` timestamp. `sort_field` lets you sort on
update time. (connect-api-2025)

[ListPaymentRefunds](https://developer.squareup.com/reference/square/refunds-api/list-payment-refunds)

## API-managed disputes

Track API-managed dispute status and evidence through the Disputes API.
The Dashboard omits API-submitted evidence and leaves the displayed dispute
status unchanged after API actions. (connect-api-2025)

## Apple Pay wallet type

Read `CardPaymentDetails.wallet_type` for Apple Pay payments. (connect-api-2026)

[CardPaymentDetails](https://developer.squareup.com/reference/square/objects/CardPaymentDetails)

## Electronic money in Japan

`ElectronicMoneyDetails` represents Japanese e-money payments and exposes
`felica_details` for FeliCa payments. (connect-api-2026)

[ElectronicMoneyDetails](https://developer.squareup.com/reference/square/objects/ElectronicMoneyDetails)
