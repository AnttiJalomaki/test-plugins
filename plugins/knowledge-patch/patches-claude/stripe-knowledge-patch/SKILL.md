---
name: stripe-knowledge-patch
description: Use for Stripe API and SDK upgrades or integration work on Billing, Checkout, payments, Connect, webhooks, Terminal, Issuing, Tax, and Radar.
---

# Stripe knowledge patch

## Reference index

- [Billing, Invoicing, and Subscriptions](references/billing.md)
- [Checkout and Payments](references/checkout-and-payments.md)
- [Connect, Accounts, and Financial Data](references/connect-and-accounts.md)
- [Events, Destinations, and API Releases](references/events-and-releases.md)
- [Stripe Node SDK](references/node-sdk.md)
- [Stripe Python SDK](references/python-sdk.md)
- [Terminal, Issuing, Tax, and Risk](references/terminal-issuing-tax-and-risk.md)

## Breaking changes and deprecations

- **Billing** — [Legacy usage-based billing](references/billing.md#legacy-usage-based-billing), [coupon duration](references/billing.md#coupon-duration), and [subscription schedule iterations](references/billing.md#subscription-schedule-iterations).
- **Checkout and Stripe.js** — [Adaptive Pricing details](references/checkout-and-payments.md#adaptive-pricing-details-on-checkout-sessions), [initialization names](references/checkout-and-payments.md#stripejs-checkout-initialization-names), [removed methods](references/checkout-and-payments.md#removed-stripejs-methods), and [dynamic tax rates](references/checkout-and-payments.md#dynamic-tax-rates-on-checkout-line-items).
- **Connect and Terminal** — [Proof of registration](references/connect-and-accounts.md#proof-of-registration-in-account-creation), [external account collection](references/connect-and-accounts.md#external-account-collection-in-account-sessions), and [card-saving consent](references/terminal-issuing-tax-and-risk.md#terminal-card-saving-consent).
- **API lists and destinations** — [List total counts](references/events-and-releases.md#list-total-counts) and [event destination pagination](references/events-and-releases.md#event-destination-pagination).
- **Node SDK** — [Runtime requirements and API pins](references/node-sdk.md#runtime-requirements-and-api-pins), [deprecated TypeScript aliases](references/node-sdk.md#deprecated-typescript-aliases), and [error type export](references/node-sdk.md#error-type-export).
- **Python SDK** — [Runtime requirements and API pins](references/python-sdk.md#runtime-requirements-and-api-pins), [v1 service accessors](references/python-sdk.md#v1-service-accessors), [compatibility imports](references/python-sdk.md#compatibility-imports), and [StripeObject dictionary access](references/python-sdk.md#stripeobject-dictionary-access).

## Common workflows

- **Upgrade the API or an SDK** — See [API releases and versioning](references/events-and-releases.md#api-releases-and-versioning), [Node SDK API pins](references/node-sdk.md#runtime-requirements-and-api-pins), and [Python SDK API pins](references/python-sdk.md#runtime-requirements-and-api-pins).
- **Manage subscriptions and credits** — See [billing mode defaults and flexible billing migration](references/billing.md#billing-modes-and-prorations) and [credit grant eligibility and price scope](references/billing.md#credit-grant-eligibility-and-price-scope).
- **Integrate Checkout or capture a payment** — See [Stripe.js and Elements](references/checkout-and-payments.md#stripejs-and-elements), [Checkout Sessions and Payment Links](references/checkout-and-payments.md#checkout-sessions-and-payment-links), and [payment line items](references/checkout-and-payments.md#payment-line-items).
- **Configure connected accounts** — See [Accounts v2 capabilities and response inclusion](references/connect-and-accounts.md#accounts-v2-capabilities-and-response-inclusion), [features that require Accounts v1](references/connect-and-accounts.md#features-that-require-accounts-v1), and [Financial Connections](references/connect-and-accounts.md#financial-connections).
- **Set up destinations and process notifications** — See [event destinations](references/events-and-releases.md#event-destinations), [thin and snapshot events](references/events-and-releases.md#thin-and-snapshot-events), and the [Node](references/node-sdk.md#webhook-verification-and-event-notifications) and [Python](references/python-sdk.md#event-notifications-and-context) SDK guidance.
