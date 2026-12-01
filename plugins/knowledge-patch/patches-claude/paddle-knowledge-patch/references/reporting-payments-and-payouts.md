# Reporting, Payments, and Payouts

## Recurring Pix and UPI

Enable Pix to accept Brazilian subscription payments through a Pix Automático mandate set up at checkout. Enable UPI to accept one-time and recurring INR payments in India on desktop and mobile.

## Regional wallets and cards

Korean local cards and wallets are available for KRW purchases by customers in Korea, with KakaoPay and Naver Pay also supporting subscriptions. WeChat Pay supports one-time purchases in China, Alipay supports subscriptions, and Bancontact supports one-time EUR purchases in Belgium.

## Charge and balance currencies

CLP, PEN, and Vietnamese dong are supported for prices, discounts, transactions, and subscriptions. Sellers in eligible countries can hold their account balance in AUD or CAD.

## Payment attempt details

PayPal attempts expose the account email and billing agreement reference. Payment attempts also expose a payment method ID, and cardholder names are available in transaction responses and notifications.

## Virtual accounts for invoiced bank transfers

Sending an invoice generates a customer-specific bank transfer account number for reconciliation.

## Payout totals

Transaction payout totals expose the exchange rate and fee rate. Transaction and adjustment payout totals expose retained fees for chargebacks and refunds.

## Payout reconciliation report

Reconcile payout movements against transactions and adjustments, with filters for payout period and movement category. The report includes subtotal, discount metadata, customer email, movement date and reason, and rows for rebates and SWIFT fees.

## Account metrics and Explore

Seven metrics API operations return time series for account data. Use Explore in the dashboard or the API to filter and break down metrics.

## Interactive metrics charts in MCP (2026-10-paddle-release-notes)

In an AI client that supports MCP Apps, ask the connected MCP server to chart revenue, refunds, chargebacks, or checkout conversion. The interactive chart appears in the conversation.

## Subscription and checkout reports

Generate a subscriptions report for the state and details of each subscription. Generate a checkouts report for conversion data by checkout session.

## Scheduled-change filters for subscriptions reports (2026-09-paddle-release-notes)

Filter subscriptions reports to subscriptions scheduled to cancel, pause, or resume, or to subscriptions with no scheduled change.

## Cancellation flow sessions report (2026-11-paddle-release-notes)

Generate a cancellation flow sessions report to review why customers cancel, what feedback they gave, and whether the flow saved their subscription.

## Report creation limit

Create up to 100 reports per day via the API and dashboard.
