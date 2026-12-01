# Terminal, Issuing, Tax, and Risk

## Terminal card saving, capture, and reader failures

### Terminal saved-card consent (2024-09-30.acacia)

When saving a card with Terminal, migrate from the customer-consent flag to the required `allow_redisplay` setting. [Terminal consent change](https://docs.stripe.com/changelog/acacia/2024-09-30/terminal-remove-customer-consent-require-allow-redisplay)

### Card-present response details (2024-09-30.acacia)

`card_present` PaymentMethods expose offline collection details for payments collected through Terminal mobile SDKs. Wallet details are available on both `card_present` Charges and PaymentMethods.

### Interac capture (2025-03-31.basil)

Use automatic capture for Interac card-present payments. Basil removes manual capture for these payments. [Interac capture change](https://docs.stripe.com/changelog/basil/2025-03-31/deprecate-interac-present-manual-capture-method)

### Terminal reader action failures (2026-07-29.dahlia)

Server-driven reader actions expose API error details that distinguish API-originated failures from reader-originated failures. [Reader action errors](https://docs.stripe.com/changelog/dahlia/2026-05-27/terminal-reader-action-failures-error-details)

## Terminal reader and location configuration

### Terminal reader reboot window (2024-09-30.acacia)

Terminal reader configuration supports a reboot window so you can schedule automatic reboots outside operating hours.

### Terminal reader Wi-Fi (2025-03-31.basil)

Terminal supports configuring Wi-Fi for readers. [Reader Wi-Fi configuration](https://docs.stripe.com/changelog/basil/2025-03-31/terminal-wifi-configuration)

### Terminal Location fields in Japan (2025-09-30.clover)

Terminal Locations support Japan-specific fields. Include them when provisioning readers at Japanese locations that need the additional location data. [Japanese Location fields](https://docs.stripe.com/changelog/clover/2025-09-30/add-japan-fields-to-terminal-locations)

### WisePad 3 splash screens (2025-09-30.clover)

Terminal supports setting a custom splash screen on WisePad 3 readers. [WisePad 3 splash screens](https://docs.stripe.com/changelog/clover/2025-09-30/custom-bbpos-wisepad3-splash-screens)

### Terminal hardware configuration (Node SDK; 2026-10-stripe-release-notes)

Terminal Configurations accept `reader_security` and `stripe_t600`. Reader responses and list filters distinguish `stripe_t600` from `simulated_stripe_t600`, and Account Sessions can expose `terminal_hardware_orders` and `terminal_hardware_shop`. [Terminal configuration and embedded components](https://github.com/stripe/stripe-node/pull/2893)

### Terminal developer kit reader types (Node SDK; 2026-11-stripe-release-notes)

Reader responses and list filters accept these `device_type` values for developer kits: `stripe_s700_devkit`, `stripe_s710_devkit`, `stripe_t600_devkit`, `verifone_ux700_devkit`, and `verifone_v660p_devkit`. [Terminal reader types](https://github.com/stripe/stripe-node/pull/2919)

## Issuing authorization handling and controls

### Issuing authorization fallback (2025-03-31.basil)

Authorization reason handling must accept the new reason for authorizations created during processor unavailability. [Network fallback reason](https://docs.stripe.com/changelog/basil/2025-03-31/new-network-fallback-issuing-authorization-reason-code)

### Issuing authorization webhook content negotiation (2025-03-31.basil)

Issuing authorization webhook requests specify `Accept: application/json`. [Authorization webhook header](https://docs.stripe.com/changelog/basil/2025-03-31/issuing-json-webhook)

### Expired Issuing authorizations (2025-03-31.basil)

Handle `expired` as an Issuing Authorization status. [Authorization expiration](https://docs.stripe.com/changelog/basil/2025-03-31/issuing-authorizations-expired)

### Issuing authorization risk levels (2025-09-30.clover)

Issuing Authorizations switch to standard risk level values. Update mappings that use the previous Issuing-specific values. [Authorization risk levels](https://docs.stripe.com/changelog/clover/2025-09-30/risk-levels-issuing-authorizations)

### Issuing authorization history reason

Handle `stripe_internal_error` in `Issuing.Authorization.request_history[].reason`. [Node authorization type](https://github.com/stripe/stripe-node/pull/2795) · [Python authorization type](https://github.com/stripe/stripe-python/pull/1857)

### Issuing card presence controls (2026-07-29.dahlia)

Issuing spending controls can allow or block authorizations based on whether the card was physically present. [Card presence spending control](https://docs.stripe.com/changelog/dahlia/2026-04-22/issuing-card-presence-spending-control)

## Issuing card lifecycle, personalization, and shipping

### Issuing shipping address validation (2024-09-30.acacia)

Physical card creation supports shipping address validation, and the default validation behavior changes in this version. Set the validation option explicitly if the card creation flow depends on a specific mode. [Default change](https://docs.stripe.com/changelog/acacia/2024-09-30/card-shipping-status-submitted-address-validation)

### Issuing physical card personalization (2025-09-30.clover)

Issuing physical cards support a second printed line. [Second printed line](https://docs.stripe.com/changelog/clover/2025-09-30/issuing_card_second_line)

### Visa Issuing Token card references (2026-07-29.dahlia)

Treat the card reference ID as optional on Visa Issuing Tokens. [Optional card reference](https://docs.stripe.com/changelog/dahlia/2026-03-25/visa-card-reference-id-optional)

### Virtual Issuing card payment limits (2026-07-29.dahlia)

Set a payment count limit to automatically cancel a virtual Issuing card after the configured number of payments. [Card lifecycle controls](https://docs.stripe.com/changelog/dahlia/2026-03-25/issuing-card-lifecycle-controls)

### Issuing card shipping (2026-07-29.dahlia)

Issuing shipping addresses accept a business name. Handle Correos as a card shipping carrier in the EU. [Shipping address business name](https://docs.stripe.com/changelog/dahlia/2026-07-29/issuing-cards-shipping-address-business-name) · [Correos shipping](https://docs.stripe.com/changelog/dahlia/2026-07-29/adds-correos-as-an-issuing-card-shipping-carrier-in-the-eu)

### Issuing card shipment timestamps (Node SDK; 2026-11-stripe-release-notes)

The Node SDK now types `Issuing.Card.shipping.shipped_at` and `Issuing.Card.shipping.delivered_at` as required response properties. [Issuing shipping fields](https://github.com/stripe/stripe-node/pull/2919)

### Issuing dispute fund deductions (2024-09-30.acacia)

Subscribe to the new Issuing dispute webhook event to detect when funds are deducted as part of a dispute. [Fund deduction event](https://docs.stripe.com/changelog/acacia/2024-09-30/issuing-webhook-fund-deduction)

## Disputes, appeals, and standalone 3D Secure

### Klarna chargeback loss reason (2025-09-30.clover)

Dispute reason handling can distinguish Klarna chargeback losses using the documented reason in the Disputes API. [Klarna dispute reason](https://docs.stripe.com/changelog/clover/2025-09-30/chargeback-loss-reason)

### Dispute network data (2026-07-29.dahlia)

The Disputes API supports Mastercard compliance disputes. Dispute payment method details also expose the card network. [Mastercard compliance disputes](https://docs.stripe.com/changelog/dahlia/2026-06-24/mastercard-compliance-disputes) · [Dispute card network](https://docs.stripe.com/changelog/dahlia/2026-07-29/dispute-payment-method-details-card-network)

### Dispute appeals (Node SDK; 2026-10-stripe-release-notes)

Dispute updates accept `evidence.appeal` and `intended_submission_method`. Read the actual method from `evidence_details.submission_method` and handle `appeal_needs_response` and `appeal_under_review` in the dispute state machine. [Dispute fields and states](https://github.com/stripe/stripe-node/pull/2893)

### Dispute appeal response type (Node SDK; 2026-11-stripe-release-notes)

The Node SDK now types `Dispute.evidence.appeal` as a required response property. [Dispute response type](https://github.com/stripe/stripe-node/pull/2919)

### Standalone 3D Secure authentication (Node SDK; 2026-10-stripe-release-notes)

`ThreeDSecure.Authentication` supports create, submit, cancel, retrieve, and list. October Endive adds the webhook snapshot event family `three_d_secure.authentication.*` with suffixes `requires_submission`, `requires_challenge`, `challenge_started`, `succeeded`, `failed`, `errored`, and `canceled`. [Authentication operations](https://github.com/stripe/stripe-node/pull/2832) · [Webhook events](https://github.com/stripe/stripe-node/pull/2893)

## Radar reviews, referrers, and evaluation results

### Radar manual review values (2025-09-30.clover)

Radar manual review responses can contain additional enum values. Update parsers that validate them against a fixed set. [Manual review enum additions](https://docs.stripe.com/changelog/clover/2025-09-30/radar-manual-review-enum)

### Radar referrer (2026-07-29.dahlia)

PaymentIntents accept a referrer in their Radar options. [Radar referrer parameter](https://docs.stripe.com/changelog/dahlia/2026-07-29/radar-options-referrer)

### Radar evaluation results (Node SDK; 2026-10-stripe-release-notes)

Handle `rerouted` as a Payment Evaluation outcome and a nullable `signals.fraudulent_payment.score`. Evaluations also expose `signals.early_fraud_warning` and `signals.fraudulent_dispute`. [Radar response changes](https://github.com/stripe/stripe-node/pull/2832)

## Tax IDs, collection, and calculation settings

### Customer tax ID types (2024-09-30.acacia)

Customer tax IDs support the Swiss UID and the Croatian Personal Identification Number (`hr_oib`).

### Required tax ID collection (2024-09-30.acacia)

Checkout Sessions and Payment Links can require a customer tax ID. [Tax ID requirement](https://docs.stripe.com/changelog/acacia/2024-09-30/requiring-customer-tax-id-checkout-session-paymentlink)

### Canary Islands tax IDs (2026-07-29.dahlia)

Tax ID collection and validation can use the Canary Islands tax ID type. [Canary Islands tax ID](https://docs.stripe.com/changelog/dahlia/2026-07-29/canary-islands-tax-id-type)

### Tax calculation provider (2025-09-30.clover)

Tax settings expose the tax calculation provider. [Tax calculation provider](https://docs.stripe.com/changelog/clover/2025-09-30/tax-calculation-provider)

## Tax transactions, registrations, and locations

### Tax transaction posting time (2024-09-30.acacia)

Supply a posting time when creating a Tax Transaction to control when it is posted. [Posting time](https://docs.stripe.com/changelog/acacia/2024-09-30/tax-posting-time-on-creation)

### US state sales tax elections (2024-09-30.acacia)

When creating a Tax Registration for a US state, you can specify its sales tax election. [Sales tax elections](https://docs.stripe.com/changelog/acacia/2024-09-30/support-us-state-sales-tax-elections-api)

### Parking tax registrations (2026-07-29.dahlia)

Tax supports parking tax registration types in the United States. [US parking tax registrations](https://docs.stripe.com/changelog/dahlia/2026-07-29/us-parking-tax-registration-types)

### Parking tax rates and breakdowns

Use `mass_transit_parking_tax` and `parking_tax` as `tax_type` values on Tax Rates and inline invoice line tax rate data under `tax_amounts[].tax_rate_data`. Handle those values in Tax Calculation summary and line item breakdowns and in shipping tax breakdowns on Calculations and Transactions. [Node tax types](https://github.com/stripe/stripe-node/pull/2795) · [Python tax types](https://github.com/stripe/stripe-python/pull/1857)

### Public preview of ticket tax (2026-07-29.dahlia)

Calculate tax for ticket sales using the event location. Tax also exposes US registration types and tax breakdown values for these transactions. [Ticket tax](https://docs.stripe.com/changelog/dahlia/2026-03-25/stripe-tax-ticket-sales-event-location)

### Tax locations, product details, and registrations (Node SDK; 2026-10-stripe-release-notes)

Create, list, or retrieve `Tax.Location`, set `line_items[].performance_location` on a calculation, and handle `performance` as a sourcing result. Products and inline product data accept `tax_details`, `TaxCode` exposes `requirements`, and registration country options drop `igic` for the affected EU countries and add `bw`, `ci`, `gh`, and `mu` in October Endive. [Tax inputs and responses](https://github.com/stripe/stripe-node/pull/2832) · [New registration countries](https://github.com/stripe/stripe-node/pull/2893)

### Spanish IGIC tax registration (Node SDK; 2026-11-stripe-release-notes)

Use `type: 'igic'` under `country_options.es` when creating a Spanish IGIC tax registration. Create requests and returned registrations also expose `country_options.es.igic`. [Spanish tax registration options](https://github.com/stripe/stripe-node/pull/2919)
