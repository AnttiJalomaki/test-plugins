# Billing, Invoicing, and Subscriptions

## Usage-based billing and meters

### Usage-based billing alerts
Version boundary: Added in 2024-09-30.acacia

The Alerts API supports usage thresholds, contextual filters, subscriptions, and subscription items. Listen for a billing alert's trigger through its webhook event.

Source: <https://docs.stripe.com/changelog/acacia>

### Meter Events v2
Version boundary: Added in 2024-09-30.acacia

The Meter Events v2 endpoints support usage reporting with up to 10,000 events per stream.

Source: <https://docs.stripe.com/changelog/acacia>

### Last-value meter aggregation
Version boundary: Added in 2025-03-31.basil

The `last` meter aggregation formula uses the final meter event in the time range as the total value for the bill.

Source: <https://docs.stripe.com/changelog/basil>

### Billing meter and credit webhooks
Version boundary: Added in 2025-03-31.basil

Webhook consumers can subscribe to new event types for Billing Meters and billing credits.

Source: <https://docs.stripe.com/changelog/basil>

### Legacy usage-based billing
Version boundary: Removed in 2025-03-31.basil

Basil removes the legacy usage-based billing API.

Source: <https://docs.stripe.com/changelog/basil>

## Subscriptions and billing modes

### Test Clock advancement
Version boundary: Changed in 2024-09-30.acacia

Test Clock objects have required `status_details`. An advancing clock exposes `target_frozen_time`.

Source: <https://docs.stripe.com/changelog/acacia>

### Checkout subscription creation
Version boundary: Changed in 2025-03-31.basil

A Checkout Session in subscription mode creates the subscription after the customer completes payment. Customers can still change billing details after their first payment attempt.

Source: <https://docs.stripe.com/changelog/basil>

### Subscription item deletion payment behavior
Version boundary: Added in 2026-02-25.clover

When deleting a subscription item, you can control the payment behavior.

Source: <https://docs.stripe.com/changelog/clover>

### Item discounts on pending subscription updates
Version boundary: Added in 2026-07-29.dahlia

Pending subscription updates preserve item-level discounts.

Source: <https://docs.stripe.com/changelog/dahlia>

### Billing cycle anchors in Checkout
Version boundary: Added in 2026-06-24.dahlia

You can configure the billing cycle anchor when creating a Checkout Session in subscription mode.

Source: <https://docs.stripe.com/changelog/dahlia>

### Previewing a subscription pause
Version boundary: unversioned, documented as of 2026-07-29

In the June Dahlia public preview, you can preview the effects of pausing a subscription on billing and subscription state.

Source: <https://docs.stripe.com/changelog/dahlia>

### Subscription prebilling
Version boundary: Added in 2026-05-27.dahlia

You can specify a billing schedule when creating, updating, or previewing a subscription to collect payment for future billing periods before they begin.

Source: <https://docs.stripe.com/changelog/dahlia>

### Pausing an active subscription
Version boundary: unversioned, documented as of 2026-07-29

In the May Dahlia public preview, the pause endpoint suspends service delivery and invoice generation for an active subscription until you resume it.

Source: <https://docs.stripe.com/changelog/dahlia>

### Subscription item prebilling data
Version boundary: unversioned, documented as of 2026-07-29

In the May Dahlia public preview, `billed_until` on subscription items is includable and omitted by default.

Source: <https://docs.stripe.com/changelog/dahlia>

### Pending invoice item intervals in Checkout
Version boundary: Added in 2026-03-25.dahlia

When creating a subscription through Checkout, you can configure the billing interval for pending invoice items on the Checkout Session.

Source: <https://docs.stripe.com/changelog/dahlia>

### Billing mode defaults
Version boundary: Changed in 2025-09-30.clover

The default for new API-created subscriptions is `flexible` starting with `2025-09-30.clover` and `classic` on earlier API versions. The Dashboard’s **Settings → Billing → Subscriptions and emails → Default billing mode** controls new Dashboard-created subscriptions, including subscriptions from Dashboard-generated Payment Links and Pricing Tables.

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Flexible billing migration
Version boundary: Added in 2025-06-30.basil

With `2025-06-30.basil` or later, use the subscription migrate API for the one-way move to flexible mode, which applies only to new activity and leaves existing resources, including pending proration invoice items, as calculated (the Dashboard can migrate subscriptions regardless of API version). Flexible billing bases credit prorations on the original debited amount, prices usage at the rate in effect when reported, and never resets the billing cycle anchor automatically.

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Billing mode on scheduled subscriptions
Version boundary: unversioned, documented as of 2026-12-20

Use the subscription migrate API for a subscription with an active schedule, since the API updates the schedule’s `billing_mode` automatically and the Dashboard can’t migrate it. An unstarted schedule with no active subscription must be canceled and recreated with `billing_mode` set to `flexible`, and a schedule created with `from_subscription` inherits the subscription’s mode and rejects an explicit `billing_mode`.

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Proration discount display on flexible subscriptions
Version boundary: unversioned, documented as of 2026-12-20

On creation or migration, set `billing_mode[flexible][proration_discounts]=itemized` to show gross proration amounts with separate discount amounts, or use `included` for net prorations with zero monetary discount amounts. Itemized display requires API version `2025-06-30.basil` or later.

```bash
curl https://api.stripe.com/v1/subscriptions -u "$STRIPE_SECRET_KEY:" \
  -H 'Stripe-Version: 2025-06-30.basil' \
  -d "customer=$CUSTOMER_ID" -d "items[0][price]=$PRICE_ID" \
  -d 'billing_mode[type]=flexible' \
  -d 'billing_mode[flexible][proration_discounts]=itemized'
```

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Flexible billing item limit
Version boundary: Changed in 2026-08-26.dahlia

The item limit for subscriptions and subscription schedules in flexible billing mode increases from 20 to 100.

Source: <https://docs.stripe.com/changelog/dahlia>

## Subscription schedules and trial offers

### Subscription schedule iterations
Version boundary: Removed in 2025-09-30.clover

Subscription schedules no longer accept the `iterations` parameter.

Source: <https://docs.stripe.com/changelog/clover>

### Subscription schedule phase end dates
Version boundary: Changed in 2025-09-30.clover

The calculation of a subscription schedule phase's end date now takes changes to the billing cycle anchor into account.

Source: <https://docs.stripe.com/changelog/clover>

### Trials on subscription schedule phases
Version boundary: Added in 2026-07-29.dahlia

Subscription Schedule phases expose a `trial` property.

Source: <https://docs.stripe.com/changelog/dahlia>

### Trial Offer lookup and listing
Version boundary: unversioned, documented as of 2026-07-29

In the July Dahlia public preview, you can retrieve a Trial Offer by ID or list Trial Offers with filters for price and creation date.

Source: <https://docs.stripe.com/changelog/dahlia>

### Trial offers for subscription items
Version boundary: unversioned, documented as of 2026-07-29

In the March Dahlia public preview, the Trial Offers API can create and manage trial offers for individual subscription items.

Source: <https://docs.stripe.com/changelog/dahlia>

## Coupons, discounts, and billing credits

### Coupon duration
Version boundary: Removed in 2025-03-31.basil

Basil removes support for discount coupons without a specified end time.

Source: <https://docs.stripe.com/changelog/basil>

### Promotion Code coupon references
Version boundary: Changed in 2025-09-30.clover

Promotion Codes now reference Coupons through a polymorphic promotion field.

Source: <https://docs.stripe.com/changelog/clover>

### Discount source
Version boundary: Changed in 2025-09-30.clover

The Discount object replaces its `coupon` property with `source`.

Source: <https://docs.stripe.com/changelog/clover>

### Proration discount itemization
Version boundary: Added in 2025-09-30.clover

Proration discount amounts can be itemized.

Source: <https://docs.stripe.com/changelog/clover>

### Credit Grant category
Version boundary: Changed in 2025-10-29.clover

The Credit Grant `category` field is now optional.

Source: <https://docs.stripe.com/changelog/clover>

### Forever duration for amount-off coupons
Version boundary: Added in 2026-01-28.clover

Amount-off coupons can again use `duration=forever`.

Source: <https://docs.stripe.com/changelog/clover>

### Discount eligibility for add-on invoice items
Version boundary: Added in 2026-05-27.dahlia

The Subscriptions and Preview Invoice APIs let you set discount eligibility on individual add-on invoice items.

Source: <https://docs.stripe.com/changelog/dahlia>

### Credit grant eligibility and price scope
Version boundary: unversioned, documented as of 2026-12-20

Grants can apply only to subscription items with metered Prices that report usage through Meters, and `applicability_config.scope` can restrict a new grant to specific metered Prices. The invoice currency must match, the invoice’s `period_end` must be on or after `effective_at` and strictly before `expires_at` if set, and the grant must have an available balance at finalization.

Source: <https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits>

### Credit grant allocation at invoice finalization
Version boundary: unversioned, documented as of 2026-12-20

At finalization, credits apply after discounts and before taxes and `invoice_credit_balance`, in line order within an invoice and in finalization order across invoices, so draft or preview amounts can change and billing thresholds might trigger later. Eligible grants apply by lower numeric `priority`, earlier `expires_at`, `promotional` category first, earlier `effective_at`, then earlier `created`.

Source: <https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits>

### Credit grant expiration, voiding, and restoration
Version boundary: unversioned, documented as of 2026-12-20

A supplied `effective_at` must be in the future (the default is immediate), you can set `expires_at` or expire any remaining credit on demand, and only grants with no prior applications can be voided. Voiding an invoice reinstates the credits and they expire immediately if the grant is past expiration, while restoring credits after a credit note requires a new grant.

Source: <https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits>

### Unused credit grant limit
Version boundary: unversioned, documented as of 2026-12-20

Creating a grant fails if the customer already has 100 unused grants. An unvoided, unexpired grant counts if it’s pending or has a positive ledger balance, even if its available balance is zero because credits appear on an invoice that’s still a draft.

Source: <https://stripe.com/docs/billing/subscriptions/usage-based/billing-credits>

## Invoicing and payment collection

### Invoice Rendering Templates
Version boundary: Added in 2024-09-30.acacia

Invoice Rendering Templates are versioned and support retrieval and archiving. Invoices and Customers can reference a template.

Source: <https://docs.stripe.com/changelog/acacia>

### Invoice line items and lifecycle
Version boundary: Added in 2024-09-30.acacia

An invoice API call can operate on line items in bulk. Integrations can schedule automatic finalization and listen for webhook events when invoices are due or overdue.

Source: <https://docs.stripe.com/changelog/acacia>

### Manual invoice tax amounts
Version boundary: Added in 2025-03-31.basil

Manual tax amounts on invoices have fields for jurisdiction level and taxability reason.

Source: <https://docs.stripe.com/changelog/basil>

### Klarna on the Hosted Invoice Page
Version boundary: Added in 2025-03-31.basil

Customers can use Klarna to pay through the Hosted Invoice Page.

Source: <https://docs.stripe.com/changelog/basil>

### Saved payment methods on the Hosted Invoice Page
Version boundary: Added in 2025-03-31.basil

The Hosted Invoice Page supports configuring saved payment methods for one-time payments.

Source: <https://docs.stripe.com/changelog/basil>

### Webhook events for invoice payments outside Stripe
Version boundary: Added in 2025-10-29.clover

A new webhook event identifies invoices that require a non-Stripe payment.

Source: <https://docs.stripe.com/changelog/clover>

### Creation date filters for invoice and balance activity
Version boundary: Added in 2025-11-17.clover

Use `created` to filter both Invoice Payment lists and Customer Balance Transaction lists by creation date.

Source: <https://docs.stripe.com/changelog/clover>

### Expandable invoice pricing details
Version boundary: Added in 2025-12-15.clover

You can expand invoice pricing details in the same API request.

Source: <https://docs.stripe.com/changelog/clover>

### Reopening an invoice by detaching a payment
Version boundary: Added in 2026-01-28.preview

In public preview, detaching a PaymentIntent from a paid invoice lets you reopen the invoice.

Source: <https://docs.stripe.com/changelog/clover>

### Subscription metadata in invoice previews
Version boundary: Added in 2026-07-29.dahlia

Invoice preview requests can pass subscription metadata.

Source: <https://docs.stripe.com/changelog/dahlia>

### Invoice settings on schedules and quotes
Version boundary: Added in 2026-07-29.dahlia

The Subscription Schedules and Quotes APIs can set invoice descriptions, footers, and custom fields.

Source: <https://docs.stripe.com/changelog/dahlia>

### Alipay for invoices sent for collection
Version boundary: Added in 2026-07-29.dahlia

Alipay is supported for invoices and subscriptions that send invoices for collection.

Source: <https://docs.stripe.com/changelog/dahlia>

### Subscription invoice descriptions, footers, and custom fields
Version boundary: Added in 2026-06-24.dahlia

The Subscriptions API can set the description, footer, and custom fields for every invoice generated by that subscription.

Source: <https://docs.stripe.com/changelog/dahlia>

### Decimal invoice item quantities
Version boundary: Added in 2026-03-25.dahlia

Creating or updating Invoice Items and Invoice Line Items supports decimal quantities with up to 12 decimal places of precision.

Source: <https://docs.stripe.com/changelog/dahlia>

### MB WAY in invoice and subscription payment settings
Version boundary: Added in Node v22.4.0 and Python v15.4.0

`payment_settings.payment_method_types` on invoices and subscriptions supports `mb_way` in create and update parameters and on returned objects.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### MB WAY on the Hosted Invoice Page
Version boundary: Added in 2026-07-29.dahlia

Customers can select MB WAY when paying an invoice on the Hosted Invoice Page.

Source: <https://docs.stripe.com/changelog/dahlia>

### Billie for invoices sent for collection
Version boundary: Added in 2026-08-26.dahlia

Invoices and subscriptions using `send_invoice` can accept Billie payments, including on the Hosted Invoice Page.

Source: <https://docs.stripe.com/changelog/dahlia>

## Billing Portal and customer access

### Billing Portal subscription updates
Version boundary: Changed in 2024-09-30.acacia

Product and price changes are optional in Billing Portal subscription updates.

Source: <https://docs.stripe.com/changelog/acacia>

### Customer Portal billing cycle anchor
Version boundary: Added in 2025-12-15.clover

You can configure the billing cycle anchor that applies when a customer updates their subscription from the Customer Portal.

Source: <https://docs.stripe.com/changelog/clover>

### Customer entitlements and Billing Portal access
Version boundary: Added in 2026-08-26.dahlia

Customer Sessions can provide access to the customer's active entitlements and the hosted Billing Portal. Billing Portal Sessions can also deep-link customers directly to the flow for updating their billing information.

Source: <https://docs.stripe.com/changelog/dahlia>
