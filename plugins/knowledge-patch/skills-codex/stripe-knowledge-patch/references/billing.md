# Billing, Invoicing, and Subscriptions

## Metered usage, migration, and alerts

### Legacy usage-based billing removal (2025-03-31.basil)

Migrate legacy usage-based subscriptions to Billing Meters and report usage through meter events before upgrading. [Legacy usage-based billing](https://docs.stripe.com/changelog/basil/2025-03-31/deprecate-legacy-usage-based-billing)

### Meter event ingestion (2024-09-30.acacia)

The v2 namespace adds dedicated Meter Event endpoints for reporting usage in streams.

### Last-value meter aggregation (2025-03-31.basil)

Set the meter aggregation formula to `last` to use the final event's value in the billing time range as the total usage. [Meter aggregation](https://docs.stripe.com/changelog/basil/2025-03-31/meters-last-agg-formula)

### Usage-based billing alerts (2024-09-30.acacia)

Use the Alerts API to set thresholds for metered usage. Billing alerts support contextual filters and can apply to subscriptions and subscription items. Subscribe to the billing alert trigger event to react when a threshold is reached.

### Meter and billing credit webhooks (2025-03-31.basil)

Subscribe to the new Billing Meter and billing credit events to receive webhook notifications for these resources. [Meter events](https://docs.stripe.com/changelog/basil/2025-03-31/billing-meter-webhooks) · [Billing credit events](https://docs.stripe.com/changelog/basil/2025-03-31/billing-credit-webhooks)

## Credit grant eligibility, allocation, and lifecycle

### Credit grant eligibility and scope

Billing credit grants apply to subscription items with metered prices that report through Billing Meters. Use `applicability_config.scope` to restrict a grant to selected metered prices. At finalization the currency must match, the grant must have an available balance, and the invoice's `period_end` must be at or after `effective_at` and strictly before `expires_at` when an expiration is set. One-off invoices, one-time subscription add-ons, licensed prices, and legacy Usage Records are ineligible. [Credit eligibility](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#credit-grant-eligibility) · [Price-level applicability](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#price-level-applicability)

### Credit allocation at invoice finalization

Grants apply after discounts and before taxes and the customer's `invoice_credit_balance`. Finalization consumes credits, so simultaneous draft or preview invoices can each show the same credits and the invoice that finalizes first gets them. Within an invoice, credits follow line order. Eligible grants sort by lower `priority` number, earlier `expires_at`, `promotional` category first, earlier `effective_at`, then earlier `created`. [Credit allocation](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#apply-credit-grants)

### Credit grant expiration and restoration

A grant takes effect immediately if `effective_at` is omitted and lasts until depleted or explicitly expired if `expires_at` is omitted. Void applies only to grants that have never been applied to an invoice. Use the expire operation for the remainder of a partially spent grant. Voiding an invoice reinstates the applied credit on the original grant, where it expires immediately if the grant is past expiration. Restoring credits after issuing a credit note requires a new grant. [Grant lifecycle](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#credit-grants) · [Voids and credit notes](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#void-invoices-and-issue-credit-notes)

### Credit balance and grant limits

Use Credit Balance Summary for ledger versus spendable balances and Credit Balance Transactions to reconcile each grant's debits and credits. Creation fails once a customer has 100 unused grants. An unvoided, unexpired grant counts if it is pending or has a positive ledger balance, even if a draft invoice makes its available balance appear to be zero. [Balance resources](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#credit-balance-summaries-and-transactions) · [Unused grant limit](https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits#unused-credit-grants-limit)

## Discounts and proration reporting

### Coupon duration (2025-03-31.basil)

Discount coupons must have a specified end time. Review integrations that create open-ended discounts. [Coupon duration](https://docs.stripe.com/changelog/basil/2025-03-31/restrict-coupon-duration)

### Stackable discounts (2025-03-31.basil)

Migrate affected requests from the singular `coupon` and `promotion_code` parameters to the stackable discounts input. [Discount parameters](https://docs.stripe.com/changelog/basil/2025-03-31/deprecate-singular-coupon-promotion-code)

### Promotion Code coupon references (2025-09-30.clover)

Promotion Codes reference coupons through a polymorphic promotion field. Update coupon lookups to read the nested promotion. [Promotion Code coupon reference](https://docs.stripe.com/changelog/clover/2025-09-30/polymorphic-coupon)

### Discount source (2025-09-30.clover)

Discount objects replace `coupon` with `source`. Read the coupon from the source when interpreting a coupon-backed discount. [Discount source](https://docs.stripe.com/changelog/clover/2025-09-30/add-discount-source-property)

### Itemized proration discounts

Proration discounts can be itemized (2025-09-30.clover). When enabled, invoice reconciliation should account for the separately reported discount amounts. [Proration discount itemization](https://docs.stripe.com/changelog/clover/2025-09-30/itemize-proration-discount-amounts)

On subscription create or migrate, set `billing_mode[type]=flexible` and `billing_mode[flexible][proration_discounts]=itemized` with `2025-06-30.basil` or later to report gross proration amounts and separate discounts. The `included` setting gives net proration amounts and zero monetary discount amounts. [Proration discount settings](https://stripe.com/docs/billing/subscriptions/billing-mode#itemize-proration-discounts)

### Add-on invoice item discounts (2026-07-29.dahlia)

Set discount eligibility per add-on invoice item in Subscriptions and Invoice Preview requests. [Invoice item discount eligibility](https://docs.stripe.com/changelog/dahlia/2026-05-27/invoice-items-discount-eligibility)

## Flexible billing and subscription schedules

### Flexible billing default (2025-09-30.clover)

New subscriptions created on this API version default to flexible billing mode. Choose classic mode explicitly on creation if your integration depends on classic lifecycle behavior. [Flexible billing default](https://docs.stripe.com/changelog/clover/2025-09-30/billing-mode-default-flexible)

### Flexible billing migration

Use `billing_mode[type]=flexible` on subscription creation or `POST /v1/subscriptions/{id}/migrate` with API version `2025-06-30.basil` or later. Migration is one-way and applies only to new activity, so pending proration Invoice Items retain their amounts. Credit prorations use the original debited amount, metered usage is billed at the price in effect when reported, and the billing cycle anchor changes only when explicitly set. [Migration behavior](https://stripe.com/docs/billing/subscriptions/billing-mode#what-changes-after-migration) · [Migrate API](https://stripe.com/api/subscriptions/migrate)

### Dashboard billing mode and subscription schedules

Dashboard creation and migration can set flexible mode regardless of the integration's API version. The Dashboard's **Default billing mode** controls new Dashboard subscriptions, including those from Dashboard-generated Payment Links and Pricing Tables. [Dashboard billing mode](https://stripe.com/docs/billing/subscriptions/billing-mode#create-a-new-subscription-with-flexible-billing-mode)

Use the migrate API for subscriptions with an active schedule, which it updates along with the subscription. Cancel and recreate a future schedule that has no active subscription. When creating a schedule with `from_subscription`, omit `billing_mode` to inherit it and avoid a request error. [Subscription schedules](https://stripe.com/docs/billing/subscriptions/billing-mode#billing-mode-and-subscription-schedules)

### Subscription Schedule phase iterations (2025-09-30.clover)

Subscription Schedules remove the `iterations` parameter. Update requests that use it to set phase length. [Iterations removal](https://docs.stripe.com/changelog/clover/2025-09-30/remove-iterations)

### Schedule phase end dates (2025-09-30.clover)

Subscription Schedule phase end-date calculations now account for changes to the billing cycle anchor. Recheck expected phase boundaries when a schedule changes the anchor. [Phase end-date calculation](https://docs.stripe.com/changelog/clover/2025-09-30/billing-cycle-anchor-resets-during-phase-computation)

### Subscription Schedule phase trials (2026-07-29.dahlia)

Subscription Schedule phases expose a `trial` property. [Schedule phase trial property](https://docs.stripe.com/changelog/dahlia/2026-07-29/subscription-schedule-phases-trial-property)

## Subscription billing, updates, and previews

### Subscription prebilling (2026-07-29.dahlia)

Specify billing schedules when creating, updating, or previewing a subscription to collect payment before a future billing period begins. In the public preview, explicitly include the subscription item's `billed_until` property when you need the prebilling boundary. [Billing schedules](https://docs.stripe.com/changelog/dahlia/2026-05-27/subscriptions-billing-schedules) · [Preview include behavior](https://docs.stripe.com/changelog/dahlia/2026-05-27/subscription-item-billed-until-includable)

### Pending subscription updates (2026-07-29.dahlia)

Pending subscription updates expose metadata and discount fields. July Dahlia preserves item-level discounts through a pending update. [Pending metadata](https://docs.stripe.com/changelog/dahlia/2026-05-27/pending-subscription-update-metadata) · [Discount fields](https://docs.stripe.com/changelog/dahlia/2026-05-27/pending-subscription-updates-discount-and-discounts-properties) · [Item-level discount preservation](https://docs.stripe.com/changelog/dahlia/2026-07-29/item-level-discounts-for-pending-updates)

### Invoice and subscription state fields (Node SDK; 2026-10-stripe-release-notes)

`Invoice` and `Subscription` expose `status_details`, and `Subscription.pending_update` exposes `cancel_at_period_end`. Invoice Item updates accept `invoicing_rules`. [Billing fields](https://github.com/stripe/stripe-node/pull/2832)

### Subscription metadata in invoice previews (2026-07-29.dahlia)

Pass subscription metadata in an Invoice Preview request. [Invoice preview metadata](https://docs.stripe.com/changelog/dahlia/2026-07-29/adds-subscription-metadata-support-to-invoice-preview)

## Subscription pauses and trials

### Public preview of subscription pause (2026-07-29.dahlia)

Pause an active subscription to suspend service and invoice generation until resumption, or preview the pause to see its effects on billing and subscription state. [Pause subscription](https://docs.stripe.com/changelog/dahlia/2026-05-27/pause-subscriptions) · [Pause preview](https://docs.stripe.com/changelog/dahlia/2026-06-24/preview-invoices-before-pausing-subscription)

### Stable subscription pause and schedule previews (Node SDK; 2026-10-stripe-release-notes)

September Endive exposes `Subscription.pause`, `subscription_details.pause` on invoice previews, `payment_behavior` on resume, and `pause_schedules` on subscription schedules. October Endive also accepts `schedule_details.pause_schedules` in invoice previews and makes `pause_schedules` required on the returned `SubscriptionSchedule` type. [September Endive](https://github.com/stripe/stripe-node/pull/2832) · [October Endive](https://github.com/stripe/stripe-node/pull/2893)

### Public preview of Trial Offers (2026-07-29.dahlia)

Use Trial Offers to manage trials at the subscription item level. Retrieve an offer by ID or list offers with filters for price and creation date. [Subscription item Trial Offers](https://docs.stripe.com/changelog/dahlia/2026-03-25/trial-offers-on-subscription-items) · [Trial Offer queries](https://docs.stripe.com/changelog/dahlia/2026-07-29/adds-list-and-retrieve-api-methods-for-trial-offers)

### Trial offers and billing anchors (Node SDK; 2026-10-stripe-release-notes)

Endive adds create and update to `ProductCatalog.TrialOffer` and adds `current_trial` to subscription item inputs, responses, and invoice preview inputs. Use the generated `billing_cycle_anchor` types for subscription update, resume, and invoice preview, and set `trial_settings.end_behavior.billing_cycle_anchor` on subscription create or update with `missing_payment_method` optional. [Trial and anchor contracts](https://github.com/stripe/stripe-node/pull/2832)

## Customer portal controls

### Billing Portal subscription updates (2024-09-30.acacia)

Billing Portal subscription updates can omit product and price changes. [Optional product and price updates](https://docs.stripe.com/changelog/acacia/2024-09-30/billing-portal-updates-optional)

### Customer Portal trial behavior (2025-09-30.clover)

Customer Portal configurations can control how a subscription trial is handled when the customer updates the subscription. [Portal trial behavior](https://docs.stripe.com/changelog/clover/2025-09-30/customer-portal-trial-behavior)

### Billing Portal pause and session expiry (Node SDK; 2026-10-stripe-release-notes)

Enable `features.subscription_pause` on the portal configuration and set `flow_data.type` to `subscription_pause` when creating a session for that flow. Portal session creation also accepts `after_expiration`. [Portal session and configuration inputs](https://github.com/stripe/stripe-node/pull/2893)

## Invoice resource contracts and line items

### Invoice pricing fields (2025-03-31.basil)

Invoice Items and Invoice Line Items replace their top-level price fields with a pricing model. Update price lookups on both resources. [Invoice pricing](https://docs.stripe.com/changelog/basil/2025-03-31/invoice-pricing-configurations)

### Invoice and credit note tax fields (2025-03-31.basil)

Invoices, Invoice Line Items, and Credit Note Line Items replace their top-level tax fields with a new tax model. Update tax reporting that reads those fields. [Invoice tax model](https://docs.stripe.com/changelog/basil/2025-03-31/invoice-tax-configurations)

### Manual invoice tax amounts (2025-03-31.basil)

Manual invoice tax amounts can specify the jurisdiction level and taxability reason. [Manual tax fields](https://docs.stripe.com/changelog/basil/2025-03-31/invoice-manual-tax-amount-fields)

### Invoice provenance (2025-03-31.basil)

Read `parent` on invoicing resources to determine how they were generated. [Invoicing parent field](https://docs.stripe.com/changelog/basil/2025-03-31/adds-new-parent-field-to-invoicing-objects)

### Decimal invoice quantities (2026-07-29.dahlia)

Invoice Items and Invoice Line Items accept fractional quantities with up to 12 decimal places on create and update. Preserve decimal precision when passing or storing these values. [Decimal quantities](https://docs.stripe.com/changelog/dahlia/2026-03-25/invoice-items-decimal-quantity)

### Credit Note line item metadata (2026-07-29.dahlia)

Credit Note Line Items support their own `metadata`, so reconciliation identifiers can be stored at the line level. [Credit Note line item metadata](https://docs.stripe.com/changelog/dahlia/2026-03-25/adds-metadata-field-to-credit-note-line-items)

### Bulk invoice line item operations (2024-09-30.acacia)

Use the bulk line item operations to apply changes to multiple lines of one invoice in a single API call. [Bulk operations](https://docs.stripe.com/changelog/acacia/2024-09-30/invoicing-bulk-line-item-operations)

## Invoice payments and reconciliation

### Multiple invoice payments (2025-03-31.basil)

An invoice can receive multiple payments, including partial payments. Reconcile all payments associated with the invoice and account for any remaining balance. [Partial invoice payments](https://docs.stripe.com/changelog/basil/2025-03-31/add-support-for-multiple-partial-payments-on-invoices)

### Externally paid invoice amounts (2026-07-29.dahlia)

Read `amount_paid_off_stripe` on an Invoice to reconcile payments made outside the platform. [Externally paid amounts](https://docs.stripe.com/changelog/dahlia/2026-05-27/invoice-object-amount-paid-off-stripe-property)

### Hosted Invoice Page payment methods (2025-03-31.basil)

The Hosted Invoice Page accepts Klarna. For one-time invoice payments, you can configure whether to save the payment method for reuse. [Klarna support](https://docs.stripe.com/changelog/basil/2025-03-31/klarna-send-invoice) · [Saving payment methods](https://docs.stripe.com/changelog/basil/2025-03-31/hosted-payment-method-save)

### Invoice payment method availability (2026-07-29.dahlia)

MB WAY works on the Hosted Invoice Page. Alipay works on invoices and subscriptions that use the `send_invoice` collection method. [MB WAY on hosted invoices](https://docs.stripe.com/changelog/dahlia/2026-07-29/hosted-invoice-page-mb-way-support) · [Alipay invoice collection](https://docs.stripe.com/changelog/dahlia/2026-07-29/alipay-support-for-invoices-and-subscriptions-with-sendinvoice-collection)

## Invoice presentation, notifications, and test clocks

### Invoice Rendering Templates (2024-09-30.acacia)

Assign Invoice Rendering Templates to invoices and customers. The template resource supports versioning, retrieval, and archiving. [Template assignment](https://docs.stripe.com/changelog/acacia/2024-09-30/invoice-rendering-template-parameter)

### Invoice settings for subscriptions, schedules, and quotes (2026-07-29.dahlia)

Set the description, footer, and custom fields once through the Subscriptions API to apply them to every generated invoice. The Subscription Schedules and Quotes APIs also accept these invoice settings. [Subscription invoice settings](https://docs.stripe.com/changelog/dahlia/2026-06-24/invoice-description-footer-and-custom-fields) · [Schedule and Quote invoice settings](https://docs.stripe.com/changelog/dahlia/2026-07-29/invoice-description-footer-and-custom-fields)

### Invoice due and overdue events (2024-09-30.acacia)

Billing exposes webhook events for invoice due and overdue timing. [Due-date webhooks](https://docs.stripe.com/changelog/acacia/2024-09-30/billing-due-date-webhooks)

### Test Clock advancement status (2024-09-30.acacia)

Test Clock responses require status details. The advancing state exposes `target_frozen_time`, the destination time of the advance.

## Product marketing and tax invoice reporting

### Product marketing feature loss message (Node SDK; 2026-11-stripe-release-notes)

Set `marketing_features[].loss_message` on Product creation or update and read it from the returned Product. [Product marketing features](https://github.com/stripe/stripe-node/pull/2919)

### Report run tax invoice month (Node SDK; 2026-11-stripe-release-notes)

Set `parameters.tax_invoice_month` when creating a Reporting Report Run. The returned `Reporting.ReportRun` exposes it under the same path. [Report run parameters](https://github.com/stripe/stripe-node/pull/2919)
