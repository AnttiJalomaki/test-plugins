# API and SDK migrations

## Transactions API writes

The Transactions API retired `Charge`, `CreateRefund`, `CaptureTransaction`, and
`VoidTransaction`. Reads for historical transaction data remain supported.
Use the Payments API for payment processing and the Refunds API for refunds.
(2026-09-square-release-notes)

[Transactions API migration](https://developer.squareup.com/docs/payments-api/migrate-from-transactions-api)

## Rewritten SDK releases

The rewritten releases start at the following versions. They add auto-pagination
and require integration code migration for future API updates. (connect-api-2025)

| SDK | First rewritten release | Runtime or behavior change |
| --- | --- | --- |
| Node.js | `40.0.0` | Switches from Axios to native `fetch` |
| PHP | `41.0.0.20250220` | |
| Java | `44.0.0.20250319` | |
| .NET | `41.0.0` | |
| Python | `42.0.0.20250416` | Requires Python 3.8 or later; raises `ApiError` subclasses with Pydantic support |
| Ruby | `44.0.0.20250820` | Requires Ruby 3.1 or later |

## Reader SDK and Mobile Authorization

The Reader SDK and its Mobile Authorization API were scheduled for retirement
on December 31, 2025. Migrate to the Mobile Payments SDK and use its own
authorization methods. (connect-api-2025)

[Mobile Payments SDK migration](https://developer.squareup.com/docs/mobile-payments-sdk/migrate)

## Offline payment requests

Remove `offline_payment_details` from `CreatePayment` requests. Its retirement
date was set for November 19, 2025. (connect-api-2025)

## Labor Timecards

Replace deprecated Labor `Shift` types and webhooks with `Timecard` equivalents.
Move GraphQL reads from `shifts` to `timecards`. (connect-api-2025)

| Deprecated endpoint | Replacement |
| --- | --- |
| `CreateShift` | `CreateTimecard` |
| `UpdateShift` | `UpdateTimecard` |
| `DeleteShift` | `DeleteTimecard` |
| `GetShift` | `RetrieveTimecard` |
| `SearchShifts` | `SearchTimecards` |

[Labor migration](https://developer.squareup.com/docs/labor-api/what-it-does#migration-notes)
