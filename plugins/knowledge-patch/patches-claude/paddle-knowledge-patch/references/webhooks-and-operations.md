# Webhooks and Operations

## Notification pagination and retention

The list notification settings operation is paginated. The API returns events and notifications for at most 90 days.

## Event and notification log filters (2026-09-paddle-release-notes)

Search event and notification logs by an ID that appears in an event, an email address, or a partial value. Event logs also support filtering by date.

## Webhook simulation data

Single-event simulations accept entity IDs to populate payloads and can also use partial payloads. Scenario simulations accept custom data and options for configuring the flow.

## Capped totals for large lists

On large datasets, the estimated total in paginated list responses can be capped. Use the pagination controls to traverse the list.

## Price and transaction preview limits

Price and transaction preview operations support up to 1,000 requests per minute per IP address.

## Sandbox refund approvals

Sandbox refunds are automatically approved every ten minutes. Tests that depend on approval need to allow for that delay.

## Sandbox email delivery

Sandbox emails addressed outside the registered domain are forwarded to the account's main email address.
