# Subscriptions and Checkout

## Subscription changes and billing

### Changes to subscriptions scheduled to pause or cancel

Update a subscription while its pause or cancellation is still scheduled.

### Pause and resume billing

Pausing cancels past-due renewal transactions for unfinished billing periods, and trialing subscriptions can pause at trial end and leave trial when resumed. When resuming a paused subscription, choose whether to start a new billing period or continue the existing one.

### Subscription updates after payment failure

Updates such as item changes, one-time charges, and billing date changes can be applied to automatically collected subscriptions even when payment fails. Failed subscription payments on saved methods are retried by default, including on accounts without Retain enabled.

### Billing frequency changes without a charge

A billing frequency change, such as monthly to annual, can be applied without proration or billing.

### Past-due invoiced subscriptions

Manually collected subscriptions become past due when a renewal invoice's payment terms elapse.

### Subscription proration and signed totals

Prorated subscription changes are recorded on transactions. Transaction item quantities, item amounts, and totals can be negative.

### Subscription history

Use subscription history to retrieve a chronological record of changes, including when and why they happened and who made them.

## Trials and consent

### Paid subscription trials

Set a lower trial-period charge and the full recurring charge on the same price. The subscription renews at the full price after the trial.

### Cardless trials

Cardless trials are available in developer preview and let customers start a subscription trial without supplying a payment method.

### Renewal and checkout consent

Read `consent_requirements` on subscriptions for South Korean renewal consent. At subscription checkout, customers must explicitly consent to saving their payment method, and California customers also confirm subsequent recurring charges.

## Checkout methods, domains, and payment links

### Checkout payment availability

Price and transaction previews show which payment methods are valid for the items and location. Restrict the methods when opening a checkout and handle checkout payment errors when no valid methods are available.

### Checkout domains and Apple Pay verification

Use the checkout domains API to inspect domain approval and trigger Apple Pay verification. Verify the domain to let customers launch the Apple Pay modal directly from checkout.

### Hosted checkout domains

Hosted checkout URLs support custom subdomains in early access.

### Checkout payment link overrides

When creating a transaction, specify a URL on an approved domain to use as its checkout payment link.

## Checkout recovery and additional purchases

### Checkout recovery emails

Enable automated emails for abandoned checkouts, with an optional recovery discount.

### Upsell checkout

The early-access upsell checkout supports one-click purchases of additional items after the initial purchase.

## Classic migration

### Classic subscription migration

In early access, use the dashboard to map catalog entries and migrate Classic subscriptions to Billing.
