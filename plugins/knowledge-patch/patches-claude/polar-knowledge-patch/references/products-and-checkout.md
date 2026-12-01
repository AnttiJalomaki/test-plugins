# Products and checkout

## Product variants and checkout fields

Offer monthly and yearly plans as separate products with their own prices
and benefits. Pass both IDs when creating a Checkout Session so buyers can
choose one:

```json
{"products":["<monthly-product-id>","<yearly-product-id>"]}
```

This replaces the deprecated `product_id` and `product_price_id` fields.
Existing products with mixed intervals still work, but pricing edits show
a warning. Read `recurring_interval` from `Product` because `ProductPrice.type`
and `ProductPrice.recurring_interval` are deprecated.

## Multi-currency prices and discounts

Add prices in several currencies to a single product and checkout selects
the currency according to the buyer's region. Set the organization's default
presentment currency for the dashboard. A single fixed-amount discount can
also carry different amounts per currency.

## Ad-hoc checkout prices

A Checkout Session can override a product's catalog price for an individual
purchase through the API or SDK. The override supports fixed, free, and custom
prices.

[Ad-hoc checkout prices](https://polar.sh/docs/features/checkout/session#ad-hoc-prices)

## Tax-inclusive and zero-amount checkout

Use the organization's default tax behavior to offer prices with tax already
included. Free and other zero-amount orders bypass tax calculation.

## Local payment methods

Checkout automatically offers eligible payment methods based on location and
purchase type. Bancontact, BLIK, EPS, iDEAL/Wero, Przelewy24, and Bizum support
one-time EUR purchases. UPI supports both one-time purchases and subscriptions
in INR.

## Checkout embed hosts

Configure the allowlist in **Settings → Preferences → Embedding**. The first
entry restricts embedding to listed hosts. Organizations created on or after
August 4, 2026 need an allowlist before they can embed.

## Checkout return URLs and attribution

Set `return_url` when creating a Checkout Session or Customer Session to give
buyers a way back to your app. Static checkout links also support a custom
return URL in the dashboard. Add `reference_id` or any of `utm_source`,
`utm_medium`, `utm_campaign`, `utm_content`, and `utm_term` to a checkout link's
query string to store those values in checkout metadata.

## Per-customer discount limits

Set `max_redemptions_per_customer` on discount creation or update, for example
`{"max_redemptions_per_customer":1}`. A matching customer ID, payment card, or
email after stripping plus aliases counts as the same buyer.

## Trial abuse controls

Enable **Prevent trial abuse** in **Settings → Subscription** to match repeat
trials by plus-normalized email or payment-method fingerprint. Buyers blocked
from taking another trial can still subscribe at the regular price. Pass
`{"allow_trial":false}` when creating a Checkout Session to disable the trial
for that session.

## WebMCP tools in hosted checkout

In a WebMCP-capable browser, agents can read the order, fill in customer details,
apply a discount, change the seat count, and submit the checkout. Agents can
also pay on the buyer's behalf with Agentcard. (2026-11-polar-release-notes)
