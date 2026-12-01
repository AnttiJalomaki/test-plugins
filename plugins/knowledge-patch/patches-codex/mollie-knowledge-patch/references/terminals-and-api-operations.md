# Terminals and API operations

## Accounts API access and request signing

Mollie documents OAuth for authorized partners (`developer-changelog`).

The Accounts API is available to businesses without a partner agreement.
Live-mode Accounts API requests must be signed. Advanced Access Tokens
support Ed25519 request signing (`2026-12-mollie-documentation`).

## Business Account creation for partners

From `2026-12-mollie-documentation`:

Authorized partners can create a Business Account through the Accounts API.
Subscribe to the `business-account.created` webhook event to receive
creation notifications.

## Direct Business Account integrations

From `2026-12-mollie-documentation`:

Business Account holders can use the Accounts API to read balances and
transaction history.

See [Transfers and settlements](transfers-and-settlements.md) for direct
Draft Transfers integration and Verify Payee.

## Alma billing address requirements

From `developer-changelog`:

When creating an `alma` payment, include all of the following in
`billingAddress`:

- `givenName`
- `familyName`
- `addressLine1`
- `postalCode`
- `locality`
- `countryCode`
- `email`

## Peppol recipient identifiers

From `developer-changelog`:

For `eInvoice` delivery, `organizationNumber` or `vatNumber` must match
the recipient's registered Peppol identifier. Use `vatNumber` for
recipients in Germany.

## Refund metadata

From `developer-changelog`:

`metadata` is optional when creating a refund. The refund response
schema requires `metadata`.

## Private beta Reports API responses

From `2026-12-mollie-documentation`:

### Create report completion details

When Create report resolves to an already-completed report, its response
omits `completedAt`, `downloadExpiresAt`, and `_links.download`.

### Get report errors

Get report can return `400` and `403` errors.

See [API values](api-values.md) for `reportType`, accepted
`statusReason.code` values, and the status reason replacement.

## Dashboard and partner tools

### Client List and Overview

From `2026-12-mollie-documentation`:

The Client List shows each client's payment volume and net revenue for
the last 30 days with changes from the preceding 30 days.

The client's Overview shows its balance, performance, and onboarding actions.

### Partner Insights

From `2026-12-mollie-documentation`:

Partner Insights provides portfolio and per-client metrics with
multi-client, date range, and currency filters and year-over-year comparisons.

### Inbox notification filters

From `2026-12-mollie-documentation`:

Notifications now live in Inbox in the main menu, where you can filter by topic.
The URL preserves the selected topic, and **Mark all as read** applies only
to that topic.

### Pay by Bank consumer IBAN details

From `2026-12-mollie-documentation`:

The Web App shows consumer IBAN details for Pay by Bank payments in
the Netherlands and the UK.
