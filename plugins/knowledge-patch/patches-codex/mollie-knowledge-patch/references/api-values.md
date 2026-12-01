# API values

## Payment responses

From `developer-changelog`:

Accept `Cartes Bancaires` as a payment `cardLabel`.

The payment `feeRegion` can also be:

| Value |
| --- |
| `visa-debit-consumer-intra-eea` |
| `mastercard-debit-consumer-inter` |
| `visa-debit-consumer-inter` |
| `cartes-bancaires-consumer` |
| `cartes-bancaires-business` |

## Balance transaction types

From `developer-changelog`:

A balance transaction's `type` can also be:

| Value |
| --- |
| `api-payment-rolling-reserve-release` |
| `post-payment-split-payment` |
| `application-fee` |
| `payment-fee` |

## Private beta Reports API

From `2026-12-mollie-documentation`:

Use `transaction-margin` for `reportType`.

Accept these `statusReason.code` values:

| Value |
| --- |
| `generation-failed` |
| `empty-report` |
| `validation-failed` |

Update status reason handling from `report-validation-failed` to
`validation-failed`.

See [API operations](terminals-and-api-operations.md) for report completion
response details and Get report errors.
