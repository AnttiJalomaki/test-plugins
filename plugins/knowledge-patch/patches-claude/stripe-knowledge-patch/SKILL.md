---
name: stripe-knowledge-patch
description: Use when implementing or upgrading Stripe integrations across Checkout, Payments, Billing, Connect, webhooks, and the Node and Python SDKs.
---

# Stripe knowledge patch

## Reference index

- [Billing, Invoicing, and Subscriptions](references/billing.md) · Usage metering, credits, subscription schedules, prorations, invoices, and the Billing Portal.
- [Checkout and Payments](references/checkout-and-payments.md) · Checkout Sessions, Payment Links, Elements, payment methods, PaymentIntent line items, Charges, and Payment Records.
- [Connect, Accounts, and Financial Data](references/connect-and-accounts.md) · Accounts v1 and v2, connected-account capabilities, Financial Connections, Treasury, and Global Payouts.
- [Events, Destinations, and API Releases](references/events-and-releases.md) · API releases, event types, destination setup, event retrieval, permissions, and recovery.
- [Stripe Node SDK](references/node-sdk.md) · API pins, webhook parsers, SDK types, pagination, and resource changes.
- [Stripe Python SDK](references/python-sdk.md) · API pins, Python requirements, imports, HTTP clients, and webhook parsers.
- [Terminal, Issuing, Tax, and Risk](references/terminal-issuing-tax-and-risk.md) · Readers, card-present payments, Issuing cards and authorizations, disputes, Radar, and tax.

## Breaking changes and deprecations

### Explicit payment method types on Intents
Version boundary: Removed in 2026-08-26.dahlia

The API removes support for setting `payment_method_types` on PaymentIntents and SetupIntents. Use dynamic payment methods, `excluded_payment_method_types`, or `allowed_payment_method_types`.

Source: <https://docs.stripe.com/changelog/dahlia>

### Allowed payment method types on Intents
Version boundary: Added in 2026-07-29.dahlia

PaymentIntents and SetupIntents accept `allowed_payment_method_types`. Stripe silently drops incompatible methods from the list based on currency, amount, and customer context.

Source: <https://docs.stripe.com/changelog/dahlia>

### Adaptive Pricing details on Checkout Sessions
Version boundary: Removed in 2025-09-30.clover

The Checkout Session response removes `currency_conversion`. Read Adaptive Pricing details from `presentment_details`.

Source: <https://docs.stripe.com/changelog/clover>

### Stripe.js Checkout initialization names
Version boundary: Changed in 2026-03-25.dahlia

Use `stripe.initCheckoutElements(...)` in place of `stripe.initCheckout(...)` and `stripe.createEmbeddedCheckoutPage(...)` in place of `stripe.initEmbeddedCheckout(...)`.

Source: <https://docs.stripe.com/changelog/dahlia>

### Removed Stripe.js methods
Version boundary: Removed in 2026-03-25.dahlia

Stripe.js removes deprecated Payment Intent, Setup Intent, and Sources methods.

Source: <https://docs.stripe.com/changelog/dahlia>

### Refund records after partial capture or cancellation
Version boundary: Changed in 2025-03-31.basil

Partially capturing or canceling a payment no longer creates a `Refund` object.

Source: <https://docs.stripe.com/changelog/basil>

### Legacy usage-based billing
Version boundary: Removed in 2025-03-31.basil

Basil removes the legacy usage-based billing API.

Source: <https://docs.stripe.com/changelog/basil>

### Node.js runtime minimum
Version boundary: Changed in 23.0.0

The Node SDK drops Node.js 18 support and requires Node.js 20 or later.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### V1 service accessors
Version boundary: Added in 12.5.0, Deprecated in 13.0.0

Use `client.v1` for v1 services. Direct accessors such as `client.customers` are deprecated in 13.0.0 and will be removed in a future release.

```python
from stripe import StripeClient

client = StripeClient("sk_test_...")
customers = client.v1.customers.list()
```

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1250---2025-08-27>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>

## Common workflows

### Billing mode defaults
Version boundary: Changed in 2025-09-30.clover

The default for new API-created subscriptions is `flexible` starting with `2025-09-30.clover` and `classic` on earlier API versions. The Dashboard’s **Settings → Billing → Subscriptions and emails → Default billing mode** controls new Dashboard-created subscriptions, including subscriptions from Dashboard-generated Payment Links and Pricing Tables.

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Flexible billing migration
Version boundary: Added in 2025-06-30.basil

With `2025-06-30.basil` or later, use the subscription migrate API for the one-way move to flexible mode, which applies only to new activity and leaves existing resources, including pending proration invoice items, as calculated (the Dashboard can migrate subscriptions regardless of API version). Flexible billing bases credit prorations on the original debited amount, prices usage at the rate in effect when reported, and never resets the billing cycle anchor automatically.

Source: <https://stripe.com/docs/billing/subscriptions/billing-mode>

### Accounts v2 for Connect
Version boundary: Added in 2025-12-15.clover

Connect platforms and marketplaces can use a unified Accounts v2 object to represent connected accounts and customers. The v1 APIs add a customer account property for interoperability with Accounts v2.

Source: <https://docs.stripe.com/changelog/clover>

### Features that require Accounts v1
Version boundary: unversioned, documented as of 2026-12-20

You must use Accounts v1 for connected-account OAuth, recipient service agreements, and requesting or managing `treasury`, `card_issuing_*`, deprecated capabilities or payment methods, and certain payment methods in public or private preview. Use Global Payouts for cross-border payouts.

Source: <https://stripe.com/docs/connect/accounts-v2>

### Thin event retrieval
Version boundary: Added in 2024-09-30.acacia

The v2 API can retrieve thin events. These events are unversioned and identify related objects by ID.

Source: <https://docs.stripe.com/changelog/acacia>

### Snapshot events from API v2
Version boundary: unversioned, documented as of 2026-12-20

API v2 endpoints can generate snapshot events, which you access through the Events v1 API. Snapshot payloads are versioned, so manage API versions on both the event destination and the client.

Source: <https://stripe.com/docs/event-destinations>
