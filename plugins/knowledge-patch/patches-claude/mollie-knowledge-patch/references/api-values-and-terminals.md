# API values and terminal behavior

## Alma payment billing address

When creating an `alma` payment, include `givenName`, `familyName`,
`addressLine1`, `postalCode`, `locality`, `countryCode`, and `email` in
`billingAddress`. (Source: `developer-changelog`.)

## Peppol recipient identifiers

For `eInvoice` delivery, `organizationNumber` or `vatNumber` must match the
recipient's registered Peppol identifier. Use `vatNumber` for recipients in
Germany. (Source: `developer-changelog`.)

## Refund metadata

`metadata` is optional when creating a refund. The refund response schema
requires `metadata`. (Source: `developer-changelog`.)

## Payment response enums

Accept `Cartes Bancaires` as a payment `cardLabel`.
The payment `feeRegion` can also be:

- `visa-debit-consumer-intra-eea`
- `mastercard-debit-consumer-inter`
- `visa-debit-consumer-inter`
- `cartes-bancaires-consumer`
- `cartes-bancaires-business`

Source: `developer-changelog`.

## Private beta Reports API

### Report type, status reasons, and errors

Use `transaction-margin` for `reportType`. Accept `generation-failed`,
`empty-report`, and `validation-failed` in `statusReason.code`.
Update status reason handling from `report-validation-failed` to
`validation-failed`.

Get report can return `400` and `403` errors.

### Create report completion details

When Create report resolves to an already-completed report, its response
omits `completedAt`, `downloadExpiresAt`, and `_links.download`.

Source for Reports API guidance: `2026-12-mollie-documentation`.

## Accounts API and request signing

### Access and authentication

Mollie documents OAuth for authorized partners (`developer-changelog`).

The Accounts API is available to businesses without a partner agreement.
Live-mode Accounts API requests must be signed. Advanced Access Tokens
support Ed25519 request signing.

Source for business access and signing: `2026-12-mollie-documentation`.

### Business Account creation for partners

Authorized partners can create a Business Account through the Accounts API.
Subscribe to the `business-account.created` webhook event to receive
creation notifications.

Source: `2026-12-mollie-documentation`.

### Direct Business Account integrations

Business Account holders can use the Accounts API to read balances and
transaction history.

Source: `2026-12-mollie-documentation`.

## Web App and partner tools

### Client List and client Overview

The Client List shows each client's payment volume and net revenue for the
last 30 days with changes from the preceding 30 days. The client's Overview
shows its balance, performance, and onboarding actions.

### Partner Insights

Partner Insights provides portfolio and per-client metrics with
multi-client, date range, and currency filters and year-over-year comparisons.

### Inbox notification filters

Notifications now live in Inbox in the main menu, where you can filter by
topic. The URL preserves the selected topic, and **Mark all as read** applies
only to that topic.

### Pay by Bank consumer IBAN

The Web App shows consumer IBAN details for Pay by Bank payments in the
Netherlands and the UK.

Source for these interface behaviors: `2026-12-mollie-documentation`.
