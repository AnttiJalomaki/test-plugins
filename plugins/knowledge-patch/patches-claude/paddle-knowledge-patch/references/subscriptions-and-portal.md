# Subscriptions and Portal

## Paid subscription trials

Set a lower trial-period charge and the full recurring charge on the same price. The subscription renews at the full price after the trial.

## Cardless trials

Cardless trials are available in developer preview and let customers start a subscription trial without supplying a payment method.

## Changes to subscriptions scheduled to pause or cancel

Update a subscription while its pause or cancellation is still scheduled.

## Pause and resume billing

Pausing cancels past-due renewal transactions for unfinished billing periods, and trialing subscriptions can pause at trial end and leave trial when resumed. When resuming a paused subscription, choose whether to start a new billing period or continue the existing one.

## Subscription updates after payment failure

Updates such as item changes, one-time charges, and billing date changes can be applied to automatically collected subscriptions even when payment fails. Failed subscription payments on saved methods are retried by default, including on accounts without Retain enabled.

## Billing frequency changes without a charge

A billing frequency change, such as monthly to annual, can be applied without proration or billing.

## Past-due invoiced subscriptions

Manually collected subscriptions become past due when a renewal invoice's payment terms elapse.

## Immediate subscription charge limits

Each subscription is limited to 20 chargeable updates per hour and 100 per day when those updates generate an immediate charge.

## Subscription history

Use subscription history to retrieve a chronological record of changes, including when and why they happened and who made them.

## Customer portal sessions and management links

Create a customer portal session to generate an authenticated link for a customer. Subscription management links for payment updates and cancellation now point to the portal.

## Direct subscription links in the customer portal (2026-09-paddle-release-notes)

Subscription and customer portal session responses include a link that opens the subscription details directly in the portal.

## Cancellation Flows

Cancellation Flows can run without passing a customer to Retain first. They are also available when customers cancel from the customer portal.

## Multiple cancellation flows (2026-11-paddle-release-notes)

Create multiple cancellation flows and prepare new ones as drafts before showing them to customers. Set a default flow for the customer portal and pass a flow ID to the JavaScript SDK to select the flow shown on your site.

## Cancellation Flows in sandbox (2026-09-paddle-release-notes)

Set up, preview, and test Cancellation Flows in a sandbox account before enabling them on a live account.

## Classic subscription migration

In early access, use the dashboard to map catalog entries and migrate Classic subscriptions to Billing.
