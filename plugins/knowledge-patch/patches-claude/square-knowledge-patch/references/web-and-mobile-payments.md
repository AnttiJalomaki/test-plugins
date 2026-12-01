# Web and mobile payments

## Secure contexts

Starting October 1, 2025, the Web Payments SDK requires a secure context for every
integration. Serve checkout pages over HTTPS. (web-payments-sdk-2025)

[Secure context requirement](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#secure-context-requirement)

## ACH initialization and charge tokenization

`payments.ach()` no longer requires `redirectURI`, and `transactionId` is optional.
For `ach.tokenize()`, replace deprecated `AchChargeTokenOptions.total` with
top-level `amount` and `currency` fields and read `result.intent` to identify the
authorization flow that ran. (web-payments-sdk-2025)

```js
const { total, ...chargeOptions } = previousChargeOptions;
const result = await ach.tokenize({ ...chargeOptions, amount, currency });
```

[ACH initialization](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-06#miscellaneous-changes)
· [ACH charge options](https://developer.squareup.com/reference/sdks/web/payments/objects/AchChargeTokenOptions)

## ACH missing-name errors

Handle `InvalidOptionError` for a missing name in the ACH flow.
`PlaidMissingNameError` remains in the SDK for compatibility, but the SDK no
longer emits it. (web-payments-sdk-2025)

[ACH error handling update](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#ach)

## Token statuses and string union types

Tokenization statuses are returned as strings. `PaymentRequestEvent` and
`MethodType` are string union types. Use the supported string literals in place
of enum members. (web-payments-sdk-2025)

[Token status change](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-06#miscellaneous-changes)
· [String union types](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#miscellaneous)

## Card tokenization with buyer verification (Beta)

The Web Payments SDK introduced a beta `Card.tokenize()` flow for taking payments
with buyer verification, storing a card on file, and charging and storing a card
in one checkout. (connect-api-2025)

[Charge and store a card](https://developer.squareup.com/docs/web-payments/sca-charge-and-store-card-on-file)

## Afterpay checkout widget styling

In `AfterpayCheckoutWidgetOptions`, use `border` and `heading` to show or hide
the widget border and instructional heading, and `theme` to customize its
appearance. These options were introduced for the US checkout experience, with
other locales planned. (web-payments-sdk-2025)

[Widget options](https://developer.squareup.com/reference/sdks/web/payments/objects/AfterpayCheckoutWidgetOptions)

## Apple Pay billing contacts

`ApplePay.tokenize()` can include the buyer's email and phone at
`result.details?.billing?.email` and `result.details?.billing?.phone`.
(web-payments-sdk-2025)

[Billing contact](https://developer.squareup.com/reference/sdks/web/payments/objects/ApplePay#ApplePay.tokenize.Promise%3CTokenResult%3E.TokenResult.details.TokenDetails.billing.BillingContact)

## Wallet support in Japan

Japan-based sellers can accept Apple Pay and Google Pay through the Web Payments
SDK as of August 20, 2025. (web-payments-sdk-2025)

[Web digital wallet support](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-20#digital-wallet-payments)

The In-App Payments SDK supports Apple Pay and Google Pay for sellers in Japan,
extending both wallet methods to every supported seller region. (connect-api-2025)

[In-app digital wallet support](https://developer.squareup.com/docs/payment-card-support-by-country#digital-wallet-payments)
