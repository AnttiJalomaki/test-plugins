---
name: paddle-knowledge-patch
description: Paddle
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Paddle Integration Guidance

Use this skill when working on Paddle API integrations, checkout, subscriptions,
catalog data, payments, reporting, or webhook operations. Load the relevant topic
reference for the full guidance; use the sections below for common decisions.

## Reference index

| Reference | Topics |
| --- | --- |
| [API and security](references/api-and-security.md) | API versions, OAuth, MCP authentication, API keys, client-side tokens, CLI, account settings |
| [Catalog, transactions, and tax](references/catalog-transactions-and-tax.md) | Snapshots, non-catalog items, discounts, signed totals, taxes, refunds, transaction PDFs |
| [Checkout and storefront](references/checkout-and-storefront.md) | Payment availability, domains, wallets, consent, localization, appearance, recovery, React components |
| [Reporting, payments, and payouts](references/reporting-payments-and-payouts.md) | Regional payments, currencies, payment details, reconciliation, metrics, reports |
| [Subscriptions and portal](references/subscriptions-and-portal.md) | Trials, billing changes, payment failures, history, portal sessions, Cancellation Flows, migration |
| [Webhooks and operations](references/webhooks-and-operations.md) | Retention, log filters, simulations, pagination, preview limits, sandbox behavior |

## Compatibility checks

### Account, request, and webhook versions

New accounts default to the latest API version at signup, currently `1`.
Existing accounts keep their default when a breaking change introduces a new
version and can opt in to an upgrade in the dashboard.

Requests without `Paddle-Version` use the account default. That default is the
earliest version the account can request. Use the header to pin that version
or test a later available version before upgrading.

Set an API version when creating a notification destination. Webhook payloads
follow that destination's version independently of the account default.

### Snapshots, signed totals, and list traversal

A subscription item's product and complete price objects reflect the state
when the item was added. Fetch catalog entities separately for current data.
Prorated subscription changes are recorded on transactions; transaction item
quantities, item amounts, and totals can be negative.

Estimated totals in paginated list responses can be capped on large datasets.
Use pagination controls to traverse the list. The list notification settings
operation is paginated, and events and notifications are returned for at most
90 days.

### Subscription updates and failed payments

Updates such as item changes, one-time charges, and billing date changes can
be applied to automatically collected subscriptions even when payment fails.
Failed subscription payments on saved methods are retried by default,
including on accounts without Retain enabled.

Manually collected subscriptions become past due when a renewal invoice's
payment terms elapse. A subscription can be updated while its pause or
cancellation is still scheduled.

## Subscription trials and billing

A price can carry a lower trial-period charge and the full recurring charge.
The subscription renews at the full price after the trial. Cardless trials
are in developer preview and let customers start a subscription trial without
supplying a payment method.

Pausing cancels past-due renewal transactions for unfinished billing periods.
Trialing subscriptions can pause at trial end and leave trial when resumed.
When resuming a paused subscription, choose whether to start a new billing
period or continue the existing one.

A billing frequency change, such as monthly to annual, can be applied without
proration or billing. Each subscription is limited to 20 chargeable updates
per hour and 100 per day when those updates generate an immediate charge.

Supply price or product attributes for non-catalog items on transactions and
one-time subscription charges. Recurring non-catalog items can also be added
when updating a subscription.

Subscription history records changes chronologically, including when and why
they happened and who made them. Classic subscription migration to Billing
through dashboard catalog mapping is in early access.

## Checkout payments and presentation

Price and transaction previews show payment methods valid for the items and
location. Restrict methods when opening checkout and handle checkout payment
errors when no valid methods are available.

Use the checkout domains API to inspect domain approval and trigger Apple Pay
verification. Verify the domain so customers can launch the Apple Pay modal
directly from checkout. When creating a transaction, a URL on an approved
domain can be specified as its checkout payment link.

Express checkout prioritizes Apple Pay on mobile and can capture information
from Apple Wallet. It also prioritizes Google Pay on Android and Chrome and
can display up to four one-click payment methods.

Listen for the JavaScript SDK checkout payment dismissal event when a customer
closes the Apple Pay modal before paying. Track these as abandoned payments
separately from declines.

Read `consent_requirements` on subscriptions for South Korean renewal consent.
At subscription checkout, customers must explicitly consent to saving their
payment method; California customers also confirm subsequent recurring charges.

Omit location in a JavaScript price preview to have the SDK detect the visitor's
location and return localized prices. Set `locale` to `"pt-BR"` for Brazilian
Portuguese in checkout, the customer portal, customer emails, and Retain.

Set separate light and dark mode colors for inline and hosted checkouts through
the dashboard or API. After opening checkout, pass updated custom data to the
checkout SDK to add or change metadata.

Upsell checkout offers one-click additional purchases after the initial purchase
in early access. Custom subdomains for hosted checkout URLs are also in early
access. Automated abandoned-checkout emails can include a recovery discount.

## Regional payments and currencies

Enable Pix for Brazilian subscription payments through a Pix Automático mandate
set up at checkout. Enable UPI for one-time and recurring INR payments in India
on desktop and mobile.

Korean local cards and wallets support KRW purchases by customers in Korea;
KakaoPay and Naver Pay also support subscriptions. WeChat Pay supports one-time
purchases in China, Alipay supports subscriptions, and Bancontact supports
one-time EUR purchases in Belgium.

CLP, PEN, and Vietnamese dong are supported for prices, discounts, transactions,
and subscriptions. Sellers in eligible countries can hold account balances in
AUD or CAD.

## Discounts, tax, and refunds

Pass a discount object when creating or updating a transaction to apply a
discount without a catalog entry. Discount codes are case-insensitive in both
the API and checkout. The API can create discount groups, assign discounts,
fetch groups by ID, rename them, and archive them.

Prices can display tax-inclusive or tax-exclusive amounts based on customer
location. Set automatic tax localization as the account default in the
dashboard to apply it to new prices. The tax-after-credits field in transaction
totals gives the tax charged after applying credits.

Set `tax_mode` on a partial refund adjustment to specify amounts that exclude
tax; the service calculates tax on those amounts. Refunds or credits can cover
the transaction grand total without enumerating items. Adjustment webhooks
expose `tax_rates_used` with subtotals, taxes, and totals grouped by tax rate.

## Customer portal and cancellation

Create a customer portal session for an authenticated customer link.
Subscription management links for payment updates and cancellation point to
the portal. Subscription and portal session responses include a link directly
to the subscription details in the portal.

Cancellation Flows can run without passing a customer to Retain first and are
available for customer portal cancellations. Create multiple flows, prepare
new flows as drafts, set a default for the portal, and pass a flow ID to the
JavaScript SDK to select the flow shown on your site.

Set up, preview, and test Cancellation Flows in sandbox before enabling them
on a live account. A cancellation flow sessions report shows cancellation
reasons, feedback, and whether the flow saved the subscription.

## Account access and tooling

Third-party apps can connect to an account through OAuth. Manage authorized apps
from the dashboard's Apps page. The hosted account MCP server exposes the full API
through three tools. Authorize the live server with browser-based OAuth; authenticate
to the sandbox server with an API key.

API keys support permissions, expiry dates, and usage tracking. Keys exposed
in public repositories can trigger alerts or be disabled automatically. Use
Secrets Manager integration for scheduled rotation without interrupting service,
or use the API to list and check keys and rotate a key's secret from your tooling.

Manage client-side tokens through the API and subscribe to lifecycle webhooks.
The same tokens can authenticate Billing and Retain. Use the CLI from the
terminal, scripts, CI/CD pipelines, or AI agents. Account settings can be read
and updated through the API or an AI agent, including default payment link,
payment methods, and tax settings.

## Metrics, reports, and operational limits

Seven metrics API operations return time series for account data. Use Explore
in the dashboard or the API to filter and break down metrics. In an AI client
supporting MCP Apps, ask the connected MCP server for interactive charts of
revenue, refunds, chargebacks, or checkout conversion in the conversation.

Subscriptions reports describe subscription state and details; filters support
scheduled cancellation, pause, resume, or no scheduled change. Checkouts reports
provide conversion data by checkout session. Payout reconciliation reports
reconcile payout movements against transactions and adjustments, with filters
for payout period and movement category.

Create up to 100 reports per day via the API and dashboard. Price and transaction
preview operations support up to 1,000 requests per minute per IP address.
Sandbox refunds are automatically approved every ten minutes; tests depending
on approval need to allow for that delay. Sandbox emails addressed outside the
registered domain are forwarded to the account's main email address.
