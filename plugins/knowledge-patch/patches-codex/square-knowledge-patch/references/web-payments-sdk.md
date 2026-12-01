# Web Payments SDK

## Integration requirements and type changes

### Secure contexts required (web-payments-sdk-2025)

Starting October 1, 2025, the Web Payments SDK requires a secure context for every integration. Serve checkout pages over HTTPS. [Secure context requirement](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#secure-context-requirement)

### Token status and string union types (web-payments-sdk-2025)

Tokenization statuses are returned as strings. `PaymentRequestEvent` and `MethodType` are string union types. Use the supported string literals in place of enum members. [Token status change](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-06#miscellaneous-changes) · [String union types](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#miscellaneous)

## ACH initialization, tokenization, and errors

### ACH initialization and charge tokenization (web-payments-sdk-2025)

`payments.ach()` no longer requires `redirectURI`, and `transactionId` is optional. For `ach.tokenize()`, replace the deprecated `AchChargeTokenOptions.total` with top-level `amount` and `currency` fields and read `result.intent` to identify the authorization flow that ran. [ACH initialization](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-06#miscellaneous-changes) · [ACH charge options](https://developer.squareup.com/reference/sdks/web/payments/objects/AchChargeTokenOptions)

```js
const { total, ...chargeOptions } = previousChargeOptions;
const result = await ach.tokenize({ ...chargeOptions, amount, currency });
```

### ACH missing-name errors (web-payments-sdk-2025)

Handle `InvalidOptionError` for a missing name in the ACH flow. `PlaidMissingNameError` remains in the SDK for compatibility, but the SDK no longer emits it. [ACH error handling update](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-10-01#ach)

## Card tokenization and checkout wallets

### Web card tokenization flow (connect-api-2025)

The Web Payments SDK introduced a beta `Card.tokenize()` flow for taking payments with buyer verification, storing a card on file, and charging and storing a card in one checkout. [Charge and store a card](https://developer.squareup.com/docs/web-payments/sca-charge-and-store-card-on-file)

### Apple Pay billing contacts (web-payments-sdk-2025)

`ApplePay.tokenize()` can include the buyer's email and phone at `result.details?.billing?.email` and `result.details?.billing?.phone`. [Billing contact](https://developer.squareup.com/reference/sdks/web/payments/objects/ApplePay#ApplePay.tokenize.Promise%3CTokenResult%3E.TokenResult.details.TokenDetails.billing.BillingContact)

### Web wallets in Japan (web-payments-sdk-2025)

Japan-based sellers can accept Apple Pay and Google Pay through the Web Payments SDK as of August 20, 2025. [Digital wallet support](https://developer.squareup.com/docs/changelog/webpaymentsdk/2025-08-20#digital-wallet-payments)

### Afterpay checkout widget styling (web-payments-sdk-2025)

In `AfterpayCheckoutWidgetOptions`, use `border` and `heading` to show or hide the widget border and instructional heading, and `theme` to customize its appearance. The release introduces these options for the US checkout experience, with other locales planned. [Widget options](https://developer.squareup.com/reference/sdks/web/payments/objects/AfterpayCheckoutWidgetOptions)
