---
name: stripe-knowledge-patch
description: "Stripe"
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

## Breaking changes

- [Explicit payment method types on Intents](references/checkout-and-payments.md#explicit-payment-method-types-on-intents) · [Payment method allowlists on Checkout and Intents](references/node-sdk.md#payment-method-allowlists-on-checkout-and-intents)
- [Stripe.js Checkout initialization names](references/checkout-and-payments.md#stripejs-checkout-initialization-names) · [Removed Stripe.js methods](references/checkout-and-payments.md#removed-stripejs-methods) · [Checkout Session UI mode values](references/checkout-and-payments.md#checkout-session-ui-mode-values)
- [Legacy usage-based billing](references/billing.md#legacy-usage-based-billing) · [Subscription schedule iterations](references/billing.md#subscription-schedule-iterations)
- [List total counts](references/events-and-releases.md#list-total-counts) · [Event destination pagination](references/events-and-releases.md#event-destination-pagination)
- [Terminal card-saving consent](references/terminal-issuing-tax-and-risk.md#terminal-card-saving-consent)
- [Node.js runtime minimum](references/node-sdk.md#nodejs-runtime-minimum) · [Decimal request and response values](references/node-sdk.md#decimal-request-and-response-values)
- [Python and pip requirements](references/python-sdk.md#python-and-pip-requirements) · [Decimal request and response fields](references/python-sdk.md#decimal-request-and-response-fields) · [StripeObject dictionary access](references/python-sdk.md#stripeobject-dictionary-access)

## Deprecations

- [Proof of registration in Account creation](references/connect-and-accounts.md#proof-of-registration-in-account-creation) · [Dynamic tax rates on Checkout line items](references/checkout-and-payments.md#dynamic-tax-rates-on-checkout-line-items)
- [Node.js runtime support](references/node-sdk.md#nodejs-runtime-support) · [Deprecated TypeScript aliases](references/node-sdk.md#deprecated-typescript-aliases)
- [V1 service accessors](references/python-sdk.md#v1-service-accessors)

## Common workflows

- [SDK releases for each API version](references/events-and-releases.md#sdk-releases-for-each-api-version) · [Default API versions at major upgrades](references/node-sdk.md#default-api-versions-at-major-upgrades) · [API pins at Python SDK major upgrades](references/python-sdk.md#api-pins-at-python-sdk-major-upgrades)
- [PaymentIntent line-item request fields](references/checkout-and-payments.md#paymentintent-line-item-request-fields) · [Line items at confirmation and capture](references/checkout-and-payments.md#line-items-at-confirmation-and-capture) · [PaymentIntent shipping and order discounts](references/checkout-and-payments.md#paymentintent-shipping-and-order-discounts)
- [Billing mode defaults](references/billing.md#billing-mode-defaults) · [Flexible billing migration](references/billing.md#flexible-billing-migration) · [Credit grant allocation at invoice finalization](references/billing.md#credit-grant-allocation-at-invoice-finalization)
- [Accounts v2 capabilities and response inclusion](references/connect-and-accounts.md#accounts-v2-capabilities-and-response-inclusion) · [Account IDs in customer and Accounts v1 requests](references/connect-and-accounts.md#account-ids-in-customer-and-accounts-v1-requests) · [Contact email for Accounts v2 recipients](references/connect-and-accounts.md#contact-email-for-accounts-v2-recipients)
- [Global Payouts payout method controls](references/connect-and-accounts.md#global-payouts-payout-method-controls) · [Payment credential reuse for Global Payouts](references/connect-and-accounts.md#payment-credential-reuse-for-global-payouts) · [Cross-border payout routing](references/connect-and-accounts.md#cross-border-payout-routing)
- [Fetching thin event details](references/events-and-releases.md#fetching-thin-event-details) · [Snapshot destination versions for typed SDKs](references/events-and-releases.md#snapshot-destination-versions-for-typed-sdks) · [Recovering omitted event types](references/events-and-releases.md#recovering-omitted-event-types)
- [Customer entitlements and Billing Portal access](references/billing.md#customer-entitlements-and-billing-portal-access) · [Subscription pauses in the Billing Portal](references/node-sdk.md#subscription-pauses-in-the-billing-portal)
