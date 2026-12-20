# Terminal, Issuing, Tax, and Risk

## Terminal readers and card-present payments

### Terminal card-saving consent
Version boundary: Changed in 2024-09-30.acacia

Terminal replaces its previous card-saving consent input with required `allow_redisplay`.

Source: <https://docs.stripe.com/changelog/acacia>

### Terminal card-present data
Version boundary: Added in 2024-09-30.acacia

`card_present` PaymentMethods can report offline collection through Terminal's mobile SDKs. Wallet details are available on both `card_present` Charges and PaymentMethods.

Source: <https://docs.stripe.com/changelog/acacia>

### Terminal reader Wi-Fi configuration
Version boundary: Added in 2025-03-31.basil

Terminal supports configuring Wi-Fi for readers.

Source: <https://docs.stripe.com/changelog/basil>

### Card-present capture on PaymentIntents
Version boundary: Added in 2025-11-17.clover

PaymentIntents can specify a capture method specifically for card-present payments.

Source: <https://docs.stripe.com/changelog/clover>

### Terminal Wi-Fi credentials
Version boundary: Added in 2026-02-25.clover

You can upload Wi-Fi certificates and private keys for Terminal readers.

Source: <https://docs.stripe.com/changelog/clover>

### Terminal reader action error details
Version boundary: Added in 2026-05-27.dahlia

A server-driven reader action failure can identify whether the error originated in the Stripe API or on the reader.

Source: <https://docs.stripe.com/changelog/dahlia>

## Issuing cards, spending controls, and authorizations

### Physical Issuing card address validation
Version boundary: Changed in 2024-09-30.acacia

Issuing adds address validation for physical cards and changes the shipping address validation default.

Source: <https://docs.stripe.com/changelog/acacia>

### Issuing authorization fallback
Version boundary: Added in 2025-03-31.basil

Issuing has a reason code for authorizations created while Stripe is unavailable.

Source: <https://docs.stripe.com/changelog/basil>

### Issuing authorization webhook headers
Version boundary: Changed in 2025-03-31.basil

The HTTP `Accept` header on Issuing authorization webhooks now specifies JSON.

Source: <https://docs.stripe.com/changelog/basil>

### Expired Issuing authorizations
Version boundary: Added in 2025-03-31.basil

Issuing Authorization objects can have the status `expired`.

Source: <https://docs.stripe.com/changelog/basil>

### Issuing fraud signals
Version boundary: Added in 2025-11-17.clover

Issuing Card objects can indicate that they were reported as compromised. Issuing Authorizations include fraud risk assessments.

Source: <https://docs.stripe.com/changelog/clover>

### Optional Visa Issuing card reference
Version boundary: Changed in 2026-03-25.dahlia

The Visa card reference ID on an Issuing Token is optional.

Source: <https://docs.stripe.com/changelog/dahlia>

### Virtual card payment limits
Version boundary: Added in 2026-03-25.dahlia

A virtual Issuing card can automatically cancel after a specified number of payments.

Source: <https://docs.stripe.com/changelog/dahlia>

### Card-presence spending controls
Version boundary: Added in 2026-04-22.dahlia

Issuing can allow or block authorizations based on whether the card was physically present.

Source: <https://docs.stripe.com/changelog/dahlia>

### Issuing authorization history reason
Version boundary: Added in Node v22.4.0 and Python v15.4.0

`Issuing.Authorization.request_history[].reason` can contain `stripe_internal_error`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Issuing card shipping
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Issuing Card creation and update requests accept `shipping.business_name`, which is also available on the returned Card. The returned `shipping.carrier` can be `correos`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

## Disputes, authentication, and Radar

### Dispute details and notifications
Version boundary: Added in 2024-09-30.acacia

Disputes can expose a case type for card disputes or a dispute type for Amazon Pay. Issuing sends a webhook event when funds are deducted as part of a dispute.

Source: <https://docs.stripe.com/changelog/acacia>

### Smart Disputes evidence groups
Version boundary: Changed in 2025-09-30.preview

In public preview, Smart Disputes groups related fields within `recommended_evidence` so you can identify the evidence fields you have to provide together.

Source: <https://docs.stripe.com/changelog/clover>

### Data share only for 3D Secure
Version boundary: Added in 2026-07-29.dahlia

A 3D Secure authentication result can now report “data share only.”

Source: <https://docs.stripe.com/changelog/dahlia>

### Smart Disputes in account sessions
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Account Session creation parameters and responses support `smart_disputes_management` under `components.<component>.features` for `disputes_list`, `payment_details`, `payment_disputes`, and `payments`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Card network on disputes
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Disputes expose the card network at `payment_method_details.card.network`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Radar referrer on PaymentIntents
Version boundary: Added in Node v22.4.0 and Python v15.4.0

PaymentIntent creation and confirmation requests accept `radar_options.referrer`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Account Signals APIs
Version boundary: Added in 2026-08-26.dahlia

The Account Activity, Account Evaluation, and Account Signal APIs are in public preview. You can submit login and registration activity for account-sharing and multi-accounting risk evaluation, report decision outcomes, and retrieve the resulting risk signals.

Source: <https://docs.stripe.com/changelog/dahlia>

## Tax IDs, transactions, and registrations

### Customer tax IDs
Version boundary: Added in 2024-09-30.acacia

Customer tax IDs can represent a Swiss UID or a Croatian Personal Identification Number (`hr_oib`). Checkout Sessions and Payment Links can require a customer tax ID.

Source: <https://docs.stripe.com/changelog/acacia>

### Tax transactions and registrations
Version boundary: Added in 2024-09-30.acacia

Tax Transaction creation accepts a posting time, and Tax Registration creation can specify US state sales tax elections. Connect embedded components support tax settings and registrations.

Source: <https://docs.stripe.com/changelog/acacia>

### Automatic tax transactions on PaymentIntents
Version boundary: Added in 2025-11-17.clover

Stripe Tax can automatically commit tax transactions when you use PaymentIntents, replacing manual commits through multiple webhooks for that flow.

Source: <https://docs.stripe.com/changelog/clover>

### Customer tax ID type
Version boundary: Added in Node v22.4.0 and Python v15.4.0

`ic_nif` is accepted in tax ID creation, customer creation, invoice preview, and Tax Calculation requests. It can also appear on Tax IDs and in tax ID details on Checkout Sessions, Invoices, Tax Calculations, and Tax Transactions.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Parking tax types
Version boundary: Added in Node v22.4.0 and Python v15.4.0

`mass_transit_parking_tax` and `parking_tax` are supported in tax breakdowns, Tax Rate types, and manual invoice line tax amounts. In Node, both values are also accepted at `country_options.us.type` in Tax Registration creation requests.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>
