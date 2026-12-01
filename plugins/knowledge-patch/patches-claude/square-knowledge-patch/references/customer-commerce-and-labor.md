# Customers, invoices, subscriptions, and labor

## Customer card listing

API version 2025-01-23 retired `Customer.cards`. List a customer's cards with
`ListCards` and their gift cards with `ListGiftCards`, passing
`customer_id=CUSTOMER_ID` in either request. (connect-api-2025)

[Customer card migration](https://developer.squareup.com/docs/customers-api/what-it-does#deprecated-createcustomercard-endpoint)

## Customer bank accounts

Use `CreateBankAccount` to store a customer's bank account and
`DisableBankAccount` to disable it. (connect-api-2026)

[CreateBankAccount](https://developer.squareup.com/reference/square/bank-accounts-api/create-bank-account)
· [DisableBankAccount](https://developer.squareup.com/reference/square/bank-accounts-api/disable-bank-account)

## Invoice creator and attachments

`Invoice.creator_team_member_id` is read-only and present for invoices created by
a signed-in team member in the Dashboard or Invoices app. Across API versions,
invoice attachments have a combined 1 KB limit in Sandbox and a combined 25 MB
limit in production. (connect-api-2025)

[CreateInvoiceAttachment](https://developer.squareup.com/reference/square/invoices-api/create-invoice-attachment)

## Expiring invoice payment links

`Invoice.public_url` becomes available after publication and after the scheduled
date, if set. Links expire across API versions, so retrieve the invoice
immediately before sharing an older link, or let the customer request a fresh
link from the expired page using the invoice's email address or phone number.
Expiry and link regeneration occur without an `invoice.updated` event.
(connect-api-2025)

## Subscription checkout identifier

In `CreatePaymentLink`, set `subscription_plan_id` to the subscription **plan
variation** ID. (connect-api-2025)

[Subscription plan checkout](https://developer.squareup.com/docs/checkout-api/subscription-plan-checkout)

## ACH bank transfers on payment links

Set `AcceptedPaymentMethods.bank_account` to enable or disable ACH on an
individual link. Use `RetrieveMerchantSettings` or `UpdateMerchantSettings` to
read or change the seller default in
`CheckoutMerchantSettingsPaymentMethods.bank_account`.
When the link field is omitted, ACH defaults on for eligible US sellers' one-time
USD payments, subject to saved seller opt-outs and existing payment-link settings.
(2026-11-square-release-notes)

```json
{
  "checkout_options": {
    "accepted_payment_methods": {
      "bank_account": false
    }
  }
}
```

[Configure payment methods](https://developer.squareup.com/docs/checkout-api/optional-checkout-configurations#configure-payment-methods)

## Checkout phone number collection

Set `CheckoutOptions.phone_collection` to `REQUIRED` (the default), `OPTIONAL`, or
`HIDDEN` to control how the checkout page collects the buyer's phone number.
These values come from `CheckoutOptionsPhoneCollection`.
(2026-11-square-release-notes)

[Checkout phone collection API update](https://developer.squareup.com/docs/changelog/connect-logs/2026-11-18#api-updates)

## Fixed-phase subscription completion

`Subscription.completed_date` holds the expected completion date in `YYYY-MM-DD`
format for variations with only fixed-length phases. Once all billing cycles
finish, `status` becomes `COMPLETED`, billing stops, and the subscription is locked
against edits or resumption. A `SubscriptionAction` of type `COMPLETE` marks this
event. (connect-api-2025)

[Completed subscriptions](https://developer.squareup.com/docs/subscriptions-api/subscription-billing#completed-subscriptions)

## Loyalty reward details

After retirement of `LoyaltyProgramRewardTier.definition`, use
`pricing_rule_reference` to look up a tier's discount details. (connect-api-2025)

[Reward tier discounts](https://developer.squareup.com/docs/loyalty-api/loyalty-rewards#get-discount-details)

## Labor scheduling (Beta)

The beta `ScheduledShift` endpoints and webhook events manage draft and
published team schedules. Use `CreateScheduledShift`, `UpdateScheduledShift`,
`RetrieveScheduledShift`, and `SearchScheduledShifts` to manage shifts;
`PublishScheduledShift` or `BulkPublishScheduledShifts` to publish them; and
GraphQL `scheduledShifts` to query drafts and scheduled shifts. (connect-api-2025)

[Labor scheduling](https://developer.squareup.com/docs/labor-api/scheduling)

For deprecated Labor types, webhooks, endpoints, and GraphQL reads, see
[Labor Timecards](api-and-sdk-migrations.md#labor-timecards).
