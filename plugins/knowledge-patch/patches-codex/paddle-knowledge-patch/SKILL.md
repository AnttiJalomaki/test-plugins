---
name: paddle-knowledge-patch
description: Paddle
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Paddle Knowledge Patch

Use this skill when working on Paddle API integrations, checkout, subscriptions,
payments, pricing, reports, or customer portal and Cancellation Flows.
Load the topic reference for the operation you are implementing.

## Topic references

| Reference | Topics |
| --- | --- |
| [API Versions, Security, and Integrations](references/api-versions-security-and-integrations.md) | API and webhook versions, OAuth, API keys, MCP authentication, CLI, account settings |
| [Paddle.js and Client-Side Flows](references/paddle-js-and-client-side-flows.md) | Client-side tokens, React, express checkout, payment dismissal, localization, portal links, Cancellation Flows |
| [Payments, Transactions, and Payouts](references/payments-transactions-and-payouts.md) | Regional methods, currencies, payment details, payout totals, refunds, invoices, PDFs |
| [Pricing, Tax, and Catalog](references/pricing-tax-and-catalog.md) | Tax localization, tax after credits, discounts, non-catalog items, product and price snapshots |
| [Subscriptions and Checkout](references/subscriptions-and-checkout.md) | Subscription changes, payment failures, trials, consent, checkout methods and domains, recovery, Classic migration |
| [Webhooks, Reporting, and Operational Limits](references/webhooks-reporting-and-operations.md) | Retention, simulation, logs, metrics, reports, limits, pagination, sandbox email |

## API defaults and destination versions

New accounts default to the latest API version at signup, currently `1`. Existing
accounts keep their default when a breaking change introduces a new version and can
opt in to an upgrade in the dashboard.

Requests without a `Paddle-Version` header use the account default. The default is the
earliest version the account can request, so the header can pin that version or test a
later available version before upgrading.

Set the API version when creating a notification destination. Webhook payloads follow
that destination's version independently of the account default.

## Subscription changes and failed payments

Update a subscription while its pause or cancellation is still scheduled.

Pausing cancels past-due renewal transactions for unfinished billing periods, and
trialing subscriptions can pause at trial end and leave trial when resumed. When
resuming a paused subscription, choose whether to start a new billing period or
continue the existing one.

Updates such as item changes, one-time charges, and billing date changes can be
applied to automatically collected subscriptions even when payment fails. Failed
subscription payments on saved methods are retried by default, including on accounts
without Retain enabled.

A billing frequency change, such as monthly to annual, can be applied without
proration or billing.

Manually collected subscriptions become past due when a renewal invoice's payment
terms elapse.

## Snapshots and signed transaction amounts

A subscription item's product and complete price objects represent the state at the
time the item was added. Fetch the catalog entities separately if the current data is
needed.

Prorated subscription changes are recorded on transactions. Transaction item
quantities, item amounts, and totals can be negative.

## Notification retention and operational limits

The list notification settings operation is paginated. The API returns events and
notifications for at most 90 days.

On large datasets, the estimated total in paginated list responses can be capped. Use
the pagination controls to traverse the list.

Create up to 100 reports per day via the API and dashboard.

Price and transaction preview operations support up to 1,000 requests per minute per
IP address.

Each subscription is limited to 20 chargeable updates per hour and 100 per day when
those updates generate an immediate charge.

## Customer portal and Cancellation Flows

Create a customer portal session to generate an authenticated link for a customer.
Subscription management links for payment updates and cancellation now point to the
portal.

Subscription and customer portal session responses include a link that opens the
subscription details directly in the portal.

Cancellation Flows can run without passing a customer to Retain first. They are also
available when customers cancel from the customer portal.

Create multiple cancellation flows and prepare new ones as drafts before showing them
to customers. Set a default flow for the customer portal and pass a flow ID to the
JavaScript SDK to select the flow shown on your site.

Set up, preview, and test Cancellation Flows in a sandbox account before enabling them
on a live account.

## API keys, client-side tokens, and MCP

API keys use a standardized format and support permissions, expiry dates, and usage
tracking. Keys exposed in public repositories can trigger alerts or be disabled
automatically.

Use the API to list and check account API keys and rotate a key's secret directly from
your own tooling.

Use the Secrets Manager integration to rotate API keys on a schedule without
interrupting service.

Manage client-side tokens through the API and subscribe to token lifecycle webhooks.
The same client-side tokens can authenticate Billing and Retain.

The account MCP server is hosted and exposes the full API through three tools.
Authorize the live server with browser-based OAuth and authenticate to the sandbox
server with an API key.

## Checkout payment methods and dismissal

Price and transaction previews show which payment methods are valid for the items and
location. Restrict the methods when opening a checkout and handle checkout payment
errors when no valid methods are available.

Express checkout prioritizes Apple Pay on mobile and can capture customer information
from Apple Wallet. It also prioritizes Google Pay on Android and Chrome.

Express checkout can display up to four one-click payment methods.

Listen for the checkout payment dismissal event in the JavaScript SDK to detect when a
customer closes the Apple Pay modal before paying. Track these as abandoned payments
separately from declines.

Use the checkout domains API to inspect domain approval and trigger Apple Pay
verification. Verify the domain to let customers launch the Apple Pay modal directly
from checkout.

## Trials and recurring-payment consent

Set a lower trial-period charge and the full recurring charge on the same price. The
subscription renews at the full price after the trial.

Cardless trials are available in developer preview and let customers start a
subscription trial without supplying a payment method.

Read `consent_requirements` on subscriptions for South Korean renewal consent. At
subscription checkout, customers must explicitly consent to saving their payment
method, and California customers also confirm subsequent recurring charges.

## Localized prices, discounts, and non-catalog items

Prices can display tax-inclusive or tax-exclusive amounts based on the customer's
location. Set automatic tax localization as the account default in the dashboard to
apply it to new prices.

Omit location in a JavaScript price preview to have the SDK detect the visitor's
location and return localized prices.

Pass a discount object when creating or updating a transaction to apply a discount
without creating a catalog entry.

Treat different casings of the same discount code as equivalent in both the API and
checkout.

Supply price or product attributes to charge non-catalog items on transactions and
one-time subscription charges. Recurring non-catalog items can also be added when
updating a subscription.

## Refund amounts and approval timing

Set `tax_mode` on a partial refund adjustment to specify that the amounts exclude tax.
The service calculates tax on those amounts.

Create a refund or credit for the transaction grand total without enumerating its
items.

Sandbox refunds are automatically approved every ten minutes. Tests that depend on
approval need to allow for that delay.

## Checkout recovery and early-access options

Enable automated emails for abandoned checkouts, with an optional recovery discount.

The early-access upsell checkout supports one-click purchases of additional items
after the initial purchase.

Hosted checkout URLs support custom subdomains in early access.

In early access, use the dashboard to map catalog entries and migrate Classic
subscriptions to Billing.

## Metrics and cancellation reporting

Seven metrics API operations return time series for account data. Use Explore in the
dashboard or the API to filter and break down metrics.

In an AI client that supports MCP Apps, ask the connected MCP server to chart revenue,
refunds, chargebacks, or checkout conversion. The interactive chart appears in the
conversation.

Generate a cancellation flow sessions report to review why customers cancel, what
feedback they gave, and whether the flow saved their subscription.
