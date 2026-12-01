---
name: mollie-knowledge-patch
description: Mollie
version: null
license: MIT
metadata:
  author: Nevaberry
---



# Mollie knowledge patch

Load this skill when working with Mollie payments, refunds, reports,
Business Accounts, draft transfers, Components, or partner and Web App views.
Use the topic references for the associated request requirements,
response values, access rules,
and interface behavior.

## Reference index

| Reference | Topics |
| --- | --- |
| [API values and terminal behavior](references/api-values-and-terminals.md) | Alma billing address, Peppol identifiers, refund metadata, payment enums, private beta Reports API |
| [SDK and Components](references/sdk-and-components.md) | Wero availability in Components and existing integrations |
| [Transfers and settlements](references/transfers-and-settlements.md) | Draft Transfers availability and validation, direct integrations, Verify Payee, settlement refunds, balance transaction types |
| [Accounts and signing](references/api-values-and-terminals.md#accounts-api-and-request-signing) | Accounts API access, OAuth, live request signing, Business Account creation, webhook notifications |
| [Web App and partner tools](references/api-values-and-terminals.md#web-app-and-partner-tools) | Client List, client Overview, Partner Insights, Inbox filters, Pay by Bank consumer IBAN |

## Changed statuses and response handling

### Draft transfer status

The Draft Transfers API is generally available. `pending-review` replaces
`awaiting-initiation`.

### Private beta Reports API status reasons

Update status reason handling from `report-validation-failed` to
`validation-failed`.

Accept these `statusReason.code` values:

- `generation-failed`
- `empty-report`
- `validation-failed`

Use `transaction-margin` for `reportType`.
Get report can return `400` and `403` errors.

### Private beta Reports API completion response

When Create report resolves to an already-completed report, its response
omits these fields:

- `completedAt`
- `downloadExpiresAt`
- `_links.download`

### Refund metadata and settlement status

`metadata` is optional when creating a refund.
The refund response schema requires `metadata`.

Accept `failed` as a settlement refund `status`.

## Accounts API access and Business Accounts

Businesses can access the Accounts API without a partner agreement. Sign
Accounts API requests in live mode. For direct Business Account integrations,
Advanced Access Tokens support Ed25519 signing. Mollie documents OAuth for
partner integrations. Authorized partners can create Business Accounts.

Authorized partners can create a Business Account through the Accounts API.
Subscribe to the `business-account.created` webhook event to receive
creation notifications.

Business Account holders can use the Accounts API to read balances and
transaction history. They can use the Draft Transfers API to create, list,
or cancel drafts.

## Payment and invoice request requirements

### Alma billing address

When creating an `alma` payment, include all of these fields in
`billingAddress`:

- `givenName`
- `familyName`
- `addressLine1`
- `postalCode`
- `locality`
- `countryCode`
- `email`

### Peppol recipient identifiers

For `eInvoice` delivery, `organizationNumber` or `vatNumber` must match the
recipient's registered Peppol identifier.
Use `vatNumber` for recipients in Germany.

## Transfer validation and payee checks

Account holder names for the Draft Transfers API are limited to
70 characters. Both debtor and creditor IBANs must be valid.

Verify Payee checks an IBAN and beneficiary name and reports a match,
partial match, or no match.

## Additional response values

### Payment card and fee region

Accept `Cartes Bancaires` as a payment `cardLabel`.
The payment `feeRegion` can also be:

- `visa-debit-consumer-intra-eea`
- `mastercard-debit-consumer-inter`
- `visa-debit-consumer-inter`
- `cartes-bancaires-consumer`
- `cartes-bancaires-business`

### Balance transaction type

A balance transaction's `type` can also be:

- `api-payment-rolling-reserve-release`
- `post-payment-split-payment`
- `application-fee`
- `payment-fee`

## Wero in Components

Components supports Wero for online payments in the Netherlands, Germany,
Belgium, and Luxembourg. Existing Components integrations can offer it
without additional integration work.

## Partner and Web App views

The Client List shows each client's payment volume and net revenue for the
last 30 days, with changes from the preceding 30 days. The client's Overview
shows its balance, performance, and onboarding actions.

Partner Insights provides portfolio and per-client metrics with
multi-client, date range, and currency filters and year-over-year comparisons.

Notifications now live in Inbox in the main menu, where you can filter by
topic. The URL preserves the selected topic, and **Mark all as read** applies
only to that topic.

The Web App shows consumer IBAN details for Pay by Bank payments in the
Netherlands and the UK.
