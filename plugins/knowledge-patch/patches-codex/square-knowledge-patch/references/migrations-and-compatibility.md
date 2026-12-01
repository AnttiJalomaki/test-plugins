# Migrations and compatibility

## Retired payment and customer interfaces

### Transactions API write retirement (2026-09-square-release-notes)

The Transactions API retired `Charge`, `CreateRefund`, `CaptureTransaction`, and `VoidTransaction` and still supports reads for historical transaction data. Use the Payments API for payment processing and the Refunds API for refunds. [Transactions API migration](https://developer.squareup.com/docs/payments-api/migrate-from-transactions-api)

### Offline payment request retirement (connect-api-2025)

Remove `offline_payment_details` from `CreatePayment` requests. Its retirement date was set for November 19, 2025.

### Customer card listing (connect-api-2025)

API version 2025-01-23 retired `Customer.cards`. List a customer's cards with `ListCards` and their gift cards with `ListGiftCards`, passing `customer_id=CUSTOMER_ID` in either request. [Customer card migration](https://developer.squareup.com/docs/customers-api/what-it-does#deprecated-createcustomercard-endpoint)

### Loyalty reward details (connect-api-2025)

After the retirement of `LoyaltyProgramRewardTier.definition`, use `pricing_rule_reference` to look up a tier's discount details. [Reward tier discounts](https://developer.squareup.com/docs/loyalty-api/loyalty-rewards#get-discount-details)

## SDK migration and webhook objects

### Reader SDK and Mobile Authorization retirement (connect-api-2025)

The Reader SDK and its Mobile Authorization API were scheduled for retirement on December 31, 2025. Migrate to the Mobile Payments SDK and use its own authorization methods. [Mobile Payments SDK migration](https://developer.squareup.com/docs/mobile-payments-sdk/migrate)

### SDK rewrites (connect-api-2025)

The rewritten releases start at Node.js `40.0.0`, PHP `41.0.0.20250220`, Java `44.0.0.20250319`, .NET `41.0.0`, Python `42.0.0.20250416`, and Ruby `44.0.0.20250820`. They add auto-pagination and require integration code migration for future API updates. Node.js switches from Axios to native `fetch`, Python requires 3.8 or later and raises `ApiError` subclasses with Pydantic support, and Ruby requires 3.1 or later.

### SDK webhook payload objects (connect-api-2025)

The SDKs released with API version 2025-06-18 provide an associated SDK object for every webhook payload.

## Labor migration

### Timecard migration (connect-api-2025)

Replace deprecated Labor `Shift` types and webhooks with `Timecard` equivalents and move GraphQL reads from `shifts` to `timecards`. Replace `CreateShift`, `UpdateShift`, `DeleteShift`, `GetShift`, and `SearchShifts` with `CreateTimecard`, `UpdateTimecard`, `DeleteTimecard`, `RetrieveTimecard`, and `SearchTimecards`, respectively. [Labor migration](https://developer.squareup.com/docs/labor-api/what-it-does#migration-notes)
