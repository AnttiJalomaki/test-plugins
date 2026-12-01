# Payments and refunds

## Transactions, payment details, and money

### Structured transaction payment methods

*Source batch: `3.22.0`.*

Payment apps can supply `PaymentMethodDetails` on transactions through mutations or webhooks. Card details include the brand, first and last four digits, and expiration date. Other payment methods can supply a method name. Move integrations that store payment details in `TransactionItem` metadata to the structured object. Transactions created before 3.22 have no structured details, and new transactions have them when the payment app supplies them.

### Money in minor units

*Source batch: `3.22.0`.*

Use `Money.fractionalAmount` and `Money.fractionDigits` when passing amounts to payment providers that use minor units.

### Transaction sorting and filtering

*Source batch: `3.23.0`.*

On `transactions`, sort by `CREATED_AT` or `MODIFIED_AT`. Filter by the transaction's `createdAt` or `modifiedAt` range or by a transaction event's `type` or `createdAt`.

### Customer-facing order payment history

*Source batch: `2026-09-saleor-saleor-release-notes`.*

Use the new `Order.transactionSummaries` field to show customers their order payment history in 3.23.32. [Change details](https://github.com/saleor/saleor/pull/19724)

### Legacy payment creation on checkouts with transactions

*Source batch: `3.22.0`.*

A checkout that already has a `Transaction` rejects attempts to create a legacy `Payment`.

### Zero-total order and checkout payment events

*Source batch: `3.22.0`.*

Zero-total orders stop creating a manual charge `Transaction` or `Payment` and stop emitting `OrderEvents.ORDER_MARKED_AS_PAID`. A checkout with zero gross total is already fully paid when a transaction event is created from a webhook response, so that path stops triggering `CHECKOUT_FULLY_PAID` processing.

## Payment webhook responses and idempotency

### Transaction webhook amounts

*Source batch: `3.21.0`.*

`TransactionAction.amount` is a non-null decimal in the `TransactionRefundRequested`, `TransactionChargeRequested`, and `TransactionCancelationRequested` subscription payloads. Omitting response `amount` uses the request's `action.amount` for `TRANSACTION_CHARGE_REQUESTED`, `TRANSACTION_REFUND_REQUESTED`, `TRANSACTION_CANCELATION_REQUESTED`, `TRANSACTION_INITIALIZE_SESSION`, and `TRANSACTION_PROCESS_SESSION`.

### Idempotency keys for transaction action webhooks

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.36 adds `idempotencyKey` to transaction action requested webhooks. Use the key when implementing idempotent handling in a payment app.

## Refund requirements

### Granted refunds require a transaction

*Source batch: `3.21.0`.*

Supply the transaction ID in `OrderGrantRefundCreateInput.transactionId`, which is now required.

### Required refund reasons

*Source batch: `3.22.0`.*

Create a Model Type for refund reasons and a model for each selectable reason, then configure refunds to require staff to select one. Staff can also enter a custom refund message.

## Gift cards

### Gift cards in the Transaction API

*Source batch: `3.23.0`.*

Checkouts using the Transaction API can use gift cards as a payment method. [Gift cards in checkout](https://docs.saleor.io/developer/gift-cards#using-gift-cards-in-checkout)

### Gift-card bulk creation preserves existing tags

*Source batch: `2026-09-saleor-saleor-release-notes`.*

`giftCardBulkCreate` preserves tags on previously created gift cards in 3.23.35 and 3.22.70.
