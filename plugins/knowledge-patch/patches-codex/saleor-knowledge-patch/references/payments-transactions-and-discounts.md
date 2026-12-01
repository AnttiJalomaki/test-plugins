# Payments, Transactions, and Discounts

## Payment gateway migration

### Removed payment gateway plugins (3.23.0)

Migrate the Adyen and NP Atobarai payment gateway plugins to their corresponding apps. Remove `Payment.partial` from GraphQL selections because the field was removed. [Adyen app](https://docs.saleor.io/developer/app-store/apps/adyen/overview) · [NP Atobarai app](https://docs.saleor.io/developer/app-store/apps/np-atobarai/overview)

### Removed payment gateway plugins

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove these plugin IDs from deployment configuration before upgrading. The removed IDs are `mirumee.payments.authorize_net`, `mirumee.payments.razorpay`, `mirumee.payments.braintree`, `mirumee.payments.dummy`, and `mirumee.payments.dummy_credit_card`.

## Transaction payment methods, amounts, and history

### Structured transaction payment methods (3.22.0)

Payment apps can supply `PaymentMethodDetails` on transactions through mutations or webhooks. Card details include the brand, first and last four digits, and expiration date. Other payment methods can supply a method name. Move integrations that store payment details in `TransactionItem` metadata to the structured object. Transactions created before 3.22 have no structured details, and new transactions have them when the payment app supplies them.

### Money in minor units (3.22.0)

Use `Money.fractionalAmount` and `Money.fractionDigits` when passing amounts to payment providers that use minor units.

### Gift cards in the Transaction API (3.23.0)

Checkouts using the Transaction API can use gift cards as a payment method. [Gift cards in checkout](https://docs.saleor.io/developer/gift-cards#using-gift-cards-in-checkout)

### Transaction sorting and filtering (3.23.0)

On `transactions`, sort by `CREATED_AT` or `MODIFIED_AT`. Filter by the transaction's `createdAt` or `modifiedAt` range or by a transaction event's `type` or `createdAt`.

### Customer-facing order payment history

Use the new `Order.transactionSummaries` field to show customers their order payment history in 3.23.32. [Change details](https://github.com/saleor/saleor/pull/19724)

## Transaction action webhook amounts and idempotency

### Transaction webhook amounts (3.21.0)

`TransactionAction.amount` is a non-null decimal in the `TransactionRefundRequested`, `TransactionChargeRequested`, and `TransactionCancelationRequested` subscription payloads. Omitting response `amount` uses the request's `action.amount` for `TRANSACTION_CHARGE_REQUESTED`, `TRANSACTION_REFUND_REQUESTED`, `TRANSACTION_CANCELATION_REQUESTED`, `TRANSACTION_INITIALIZE_SESSION`, and `TRANSACTION_PROCESS_SESSION`.

### Idempotency keys for transaction action webhooks

3.23.36 adds `idempotencyKey` to transaction action requested webhooks. Use the key when implementing idempotent handling in a payment app.

## Zero-total payments and legacy payment creation

### Zero-total order and checkout payment events (3.22.0)

Zero-total orders stop creating a manual charge `Transaction` or `Payment` and stop emitting `OrderEvents.ORDER_MARKED_AS_PAID`. A checkout with zero gross total is already fully paid when a transaction event is created from a webhook response, so that path stops triggering `CHECKOUT_FULLY_PAID` processing.

### Legacy payment creation on checkouts with transactions (3.22.0)

A checkout that already has a `Transaction` rejects attempts to create a legacy `Payment`.

## Refund transactions and reasons

### Granted refunds require a transaction (3.21.0)

Supply the transaction ID in `OrderGrantRefundCreateInput.transactionId`, which is now required.

### Required refund reasons (3.22.0)

Create a Model Type for refund reasons and a model for each selectable reason, then configure refunds to require staff to select one. Staff can also enter a custom refund message.

## Discounts and vouchers

### Discount schema changes (3.21.0)

Read line-level discounts from `OrderLine.discounts` (`OrderLineDiscount`) and the order discount total from `OrderDiscount.total`. `OrderDiscount.amount` and `DraftOrderInput.discount` are deprecated. `TaxableObjectDiscount` now exposes `type`.

### Voucher propagation and manual line discounts (3.21.0)

`useLegacyLineVoucherPropagation` controls legacy propagation for applicable voucher types. Manual line discounts take precedence over line-level vouchers.

### Draft-order voucher input (3.23.0)

Use `voucherCode` in `DraftOrderInput` and `DraftOrderCreateInput` in place of the deprecated `voucher` field.

### Voucher rejection details

From 3.23.39, read `CheckoutError.voucherDetails` to explain why a checkout rejected a voucher. [Change details](https://github.com/saleor/saleor/pull/19872)

## Exports and gift-card tags

### Export mutations (3.23.0)

`exportProducts`, `exportGiftCards`, and `exportVoucherCodes` are deprecated. Fetch the data through GraphQL and format the export in an app or external tool.

### Gift-card and voucher export removal

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

The `exportGiftCards` and `exportVoucherCodes` mutations and their input and payload types are removed. Get the export data from the `giftCards` and `voucher` queries.

The migration deletes subscriptions to `GIFT_CARD_EXPORT_COMPLETED` and `VOUCHER_CODE_EXPORT_COMPLETED`, so webhooks subscribed only to those events stop firing. The GraphQL subscription types `GiftCardExportCompleted` and `VoucherCodeExportCompleted` are also removed.

### Gift-card bulk creation preserves existing tags

`giftCardBulkCreate` preserves tags on previously created gift cards in 3.23.35 and 3.22.70.

## Tax configuration

### Tax rate fetching removed

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove calls to `shopFetchTaxRates` and references to its `ShopFetchTaxRates` type. Configure taxes through mutations such as `taxConfigurationUpdate`.

Source batches: `3.21.0`, `3.22.0`, `3.23.0`, `upcoming-3.24`, `2026-09-saleor-saleor-release-notes`, `2026-10-saleor-saleor-release-notes`.
