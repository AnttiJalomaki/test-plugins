# Payments, Transactions, and Payouts

## Regional payment methods

### Recurring Pix and UPI

Enable Pix to accept Brazilian subscription payments through a Pix Automático mandate set up at checkout. Enable UPI to accept one-time and recurring INR payments in India on desktop and mobile.

### Regional wallets and cards

Korean local cards and wallets are available for KRW purchases by customers in Korea, with KakaoPay and Naver Pay also supporting subscriptions. WeChat Pay supports one-time purchases in China, Alipay supports subscriptions, and Bancontact supports one-time EUR purchases in Belgium.

## Currencies, payment details, and payout totals

### Charge and balance currencies

CLP, PEN, and Vietnamese dong are supported for prices, discounts, transactions, and subscriptions. Sellers in eligible countries can hold their account balance in AUD or CAD.

### Payment attempt details

PayPal attempts expose the account email and billing agreement reference. Payment attempts also expose a payment method ID, and cardholder names are available in transaction responses and notifications.

### Payout totals

Transaction payout totals expose the exchange rate and fee rate. Transaction and adjustment payout totals expose retained fees for chargebacks and refunds.

## Refunds and credits

### Tax-exclusive partial refunds

Set `tax_mode` on a partial refund adjustment to specify that the amounts exclude tax. The service calculates tax on those amounts.

### Full-transaction adjustments

Create a refund or credit for the transaction grand total without enumerating its items.

### Sandbox refund approvals

Sandbox refunds are automatically approved every ten minutes. Tests that depend on approval need to allow for that delay.

## Invoice reconciliation and transaction documents

### Virtual accounts for invoiced bank transfers

Sending an invoice generates a customer-specific bank transfer account number for reconciliation.

### Completed-transaction documents

Revise customer or business names, supplement address details, or add a tax or VAT number on PDFs for completed transactions. The PDF URL operation can request either inline browser display or an attachment download.
