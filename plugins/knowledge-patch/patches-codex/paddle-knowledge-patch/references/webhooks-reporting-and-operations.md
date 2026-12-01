# Webhooks, Reporting, and Operational Limits

## Event delivery, simulation, and investigation

### Notification pagination and retention

The list notification settings operation is paginated. The API returns events and notifications for at most 90 days.

### Adjustment webhook tax breakdown

Read `tax_rates_used` on adjustment webhooks for subtotals, taxes, and totals grouped by tax rate.

### Webhook simulation data

Single-event simulations accept entity IDs to populate payloads and can also use partial payloads. Scenario simulations accept custom data and options for configuring the flow.

### Event and notification log filters

Search event and notification logs by an ID that appears in an event, an email address, or a partial value. Event logs also support filtering by date.

(2026-09-paddle-release-notes)

## Metrics and interactive charts

### Account metrics and Explore

Seven metrics API operations return time series for account data. Use Explore in the dashboard or the API to filter and break down metrics.

### Interactive metrics charts in MCP

In an AI client that supports MCP Apps, ask the connected MCP server to chart revenue, refunds, chargebacks, or checkout conversion. The interactive chart appears in the conversation.

(2026-10-paddle-release-notes)

## Reports and report filters

### Subscription and checkout reports

Generate a subscriptions report for the state and details of each subscription. Generate a checkouts report for conversion data by checkout session.

### Scheduled-change filters for subscriptions reports

Filter subscriptions reports to subscriptions scheduled to cancel, pause, or resume, or to subscriptions with no scheduled change.

(2026-09-paddle-release-notes)

### Payout reconciliation report

Reconcile payout movements against transactions and adjustments, with filters for payout period and movement category. The report includes subtotal, discount metadata, customer email, movement date and reason, and rows for rebates and SWIFT fees.

### Cancellation flow sessions report

Generate a cancellation flow sessions report to review why customers cancel, what feedback they gave, and whether the flow saved their subscription.

(2026-11-paddle-release-notes)

## Operational limits and pagination

### Report creation limit

Create up to 100 reports per day via the API and dashboard.

### Price and transaction preview limits

Price and transaction preview operations support up to 1,000 requests per minute per IP address.

### Immediate subscription charge limits

Each subscription is limited to 20 chargeable updates per hour and 100 per day when those updates generate an immediate charge.

### Capped totals for large lists

On large datasets, the estimated total in paginated list responses can be capped. Use the pagination controls to traverse the list.

## Sandbox email delivery

### Sandbox email delivery

Sandbox emails addressed outside the registered domain are forwarded to the account's main email address.
