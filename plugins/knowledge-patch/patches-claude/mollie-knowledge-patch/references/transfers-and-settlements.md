# Transfers and settlements

## Draft Transfers API availability and validation

The Draft Transfers API is generally available with `pending-review`
replacing `awaiting-initiation`. Account holder names are limited to
70 characters, and both debtor and creditor IBANs must be valid.

Source: `developer-changelog`.

## Direct Business Account integrations

Business Account holders can use the Draft Transfers API to create, list,
or cancel drafts. Verify Payee checks an IBAN and beneficiary name and
reports a match, partial match, or no match.

Source: `2026-12-mollie-documentation`.

## Settlement refund status

Accept `failed` as a settlement refund `status`.

Source: `developer-changelog`.

## Balance transaction types

A balance transaction's `type` can also be:

- `api-payment-rolling-reserve-release`
- `post-payment-split-payment`
- `application-fee`
- `payment-fee`

Source: `developer-changelog`.
