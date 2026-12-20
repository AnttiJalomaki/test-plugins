# Checkout and Payments

## Checkout Sessions and Payment Links

### Checkout line item descriptions
Version boundary: Changed in 2024-09-30.acacia

Checkout's `LineItem.description` is optional.

Source: <https://docs.stripe.com/changelog/acacia>

### Checkout shipping option updates
Version boundary: Added in 2025-03-31.basil

A Checkout Session update can change the session's shipping options.

Source: <https://docs.stripe.com/changelog/basil>

### Payment Link custom-field defaults
Version boundary: Added in 2025-03-31.basil

Custom fields on Payment Links can specify a default value.

Source: <https://docs.stripe.com/changelog/basil>

### Adaptive Pricing details on Checkout Sessions
Version boundary: Removed in 2025-09-30.clover

The Checkout Session response removes `currency_conversion`. Read Adaptive Pricing details from `presentment_details`.

Source: <https://docs.stripe.com/changelog/clover>

### Checkout capture by payment method
Version boundary: Added in 2025-09-30.clover

The Checkout Sessions API can set the capture method for individual payment methods.

Source: <https://docs.stripe.com/changelog/clover>

### Custom Checkout line item updates
Version boundary: Added in 2025-12-15.clover

You can update line items on an existing Checkout Session that uses a custom UI.

Source: <https://docs.stripe.com/changelog/clover>

### Updating Payment Link settings
Version boundary: Added in 2026-07-29.dahlia

The Payment Links update endpoint can change shipping options, consent collection, and future usage support on an existing link.

Source: <https://docs.stripe.com/changelog/dahlia>

### Managed Payments in Checkout and Payment Links
Version boundary: Added in 2026-04-22.dahlia

Digital sellers can enable Managed Payments on Checkout Sessions and Payment Links to use Stripe as the merchant of record.

Source: <https://docs.stripe.com/changelog/dahlia>

### Automatic surcharges in Checkout
Version boundary: Added in 2026-04-22.preview

In public preview, Checkout Sessions can calculate and collect surcharges automatically.

Source: <https://docs.stripe.com/changelog/dahlia>

### Checkout Session UI mode values
Version boundary: Changed in 2026-03-25.dahlia

The Checkout Session API changes its `ui_mode` enum values.

Source: <https://docs.stripe.com/changelog/dahlia>

### Dynamic tax rates on Checkout line items
Version boundary: Removed in Node v22.4.0 and Python v15.4.0

Checkout Session creation parameters drop `line_items[].dynamic_tax_rates`. The field was limited-use and is being deprecated.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Card funding types in Checkout
Version boundary: Added in 2026-08-26.dahlia

Checkout Sessions can filter cards by funding type, for example to block prepaid cards or accept only credit cards for subscription payments.

Source: <https://docs.stripe.com/changelog/dahlia>

### Connect settings on existing Payment Links
Version boundary: Added in 2026-08-26.dahlia

Connect platforms can update application fees, destination charges, and on-behalf-of settings on an existing Payment Link.

Source: <https://docs.stripe.com/changelog/dahlia>

## Stripe.js and Elements

### Saved payment methods in Elements
Version boundary: Changed in 2025-09-30.clover

Enabling saved payment methods on the Checkout Session now also enables them in Elements. The Elements initialization call no longer requires a separate opt-in.

Source: <https://docs.stripe.com/changelog/clover>

### Client secret reuse in Elements
Version boundary: Changed in 2025-09-30.clover

When initializing Elements, reuse of an Intent's client secret is blocked in certain Intent states.

Source: <https://docs.stripe.com/changelog/clover>

### Postal code collection for card payments
Version boundary: Changed in 2025-09-30.clover

Checkout and the Payment Element no longer automatically collect postal codes for card payments in Canada, the United Kingdom, and Puerto Rico.

Source: <https://docs.stripe.com/changelog/clover>

### Synchronous Checkout initialization
Version boundary: Changed in 2025-09-30.clover

`initCheckout` is now synchronous, so you can mount Elements earlier.

Source: <https://docs.stripe.com/changelog/clover>

### Contact Details Element
Version boundary: Changed in 2026-05-27.dahlia

The Link Authentication Element is now the Contact Details Element. It can collect email in Checkout Sessions.

Source: <https://docs.stripe.com/changelog/dahlia>

### Stripe.js Checkout initialization names
Version boundary: Changed in 2026-03-25.dahlia

Use `stripe.initCheckoutElements(...)` in place of `stripe.initCheckout(...)` and `stripe.createEmbeddedCheckoutPage(...)` in place of `stripe.initEmbeddedCheckout(...)`.

Source: <https://docs.stripe.com/changelog/dahlia>

### Removed Stripe.js methods
Version boundary: Removed in 2026-03-25.dahlia

Stripe.js removes deprecated Payment Intent, Setup Intent, and Sources methods.

Source: <https://docs.stripe.com/changelog/dahlia>

### Awaiting Elements updates
Version boundary: Changed in 2026-03-25.dahlia

`elements.update()` returns a Promise. Code that depends on the update completing can use `await elements.update(options)`.

Source: <https://docs.stripe.com/changelog/dahlia>

### Payment Element radios configuration
Version boundary: Removed in 2026-03-25.dahlia

`options.layout.radios` no longer accepts boolean values.

Source: <https://docs.stripe.com/changelog/dahlia>

### Address Element state formatting
Version boundary: Changed in 2026-03-25.dahlia

The Address Element defaults to Latin-formatted characters for the state field returned by `getValue()` and in change events.

Source: <https://docs.stripe.com/changelog/dahlia>

## Payment method selection, setup, and reuse

### Confirmation Token fields
Version boundary: Added in 2024-09-30.acacia

Confirmation Tokens can expose a CVC token. Their payment method preview can include the customer ID.

Source: <https://docs.stripe.com/changelog/acacia>

### Local payment methods
Version boundary: Added in 2024-09-30.acacia

Payment Links can offer Multibanco, Twint, and Zip, and Billing supports Multibanco. Twint is available in the PaymentMethodConfiguration API, and Girocard can appear as a PaymentMethod brand or network.

Source: <https://docs.stripe.com/changelog/acacia>

### Transaction and mandate error codes
Version boundary: Added in 2024-09-30.acacia

An error code identifies transactions that exceed a limit. A separate code identifies invalid mandate reference prefixes for Bacs Direct Debit and SEPA Direct Debit payments.

Source: <https://docs.stripe.com/changelog/acacia>

### Naver Pay PaymentMethod updates
Version boundary: Changed in 2025-03-31.basil

The PaymentMethods API no longer allows changes to Naver Pay fields after the object is created.

Source: <https://docs.stripe.com/changelog/basil>

### Naver Pay reuse
Version boundary: Added in 2025-03-31.basil

Naver Pay payment methods can be saved and reused.

Source: <https://docs.stripe.com/changelog/basil>

### WeChat Pay confirmation
Version boundary: Changed in 2025-03-31.basil

The WeChat Pay `client` parameter is optional before confirmation. Supply it when confirming the payment.

Source: <https://docs.stripe.com/changelog/basil>

### New Zealand BECS Direct Debit
Version boundary: Added in 2025-03-31.basil

New Zealand BECS Direct Debit is available as a local payment method, including in Billing.

Source: <https://docs.stripe.com/changelog/basil>

### Payment method exclusions
Version boundary: Added in 2025-09-30.clover

Checkout Sessions and PaymentIntents can explicitly exclude payment methods.

Source: <https://docs.stripe.com/changelog/clover>

### Decline codes for local payment methods
Version boundary: Changed in 2025-09-30.clover

The set of decline codes changes for Alma, Amazon Pay, Billie, Satispay, and South Korean payment methods.

Source: <https://docs.stripe.com/changelog/clover>

### SetupIntent payment method exclusions
Version boundary: Added in 2025-10-29.clover

SetupIntents can explicitly exclude payment methods.

Source: <https://docs.stripe.com/changelog/clover>

### Transaction purpose for US bank account payments
Version boundary: Added in 2026-02-25.clover

When creating or updating a PaymentIntent for a US bank account payment, you can specify a transaction purpose.

Source: <https://docs.stripe.com/changelog/clover>

### Allowed payment method types on Intents
Version boundary: Added in 2026-07-29.dahlia

PaymentIntents and SetupIntents accept `allowed_payment_method_types`. Stripe silently drops incompatible methods from the list based on currency, amount, and customer context.

Source: <https://docs.stripe.com/changelog/dahlia>

### Future usage for Samsung Pay and PAYCO
Version boundary: Added in 2026-07-29.dahlia

Samsung Pay and PAYCO support `setup_future_usage=none` to indicate that you don’t intend to reuse the payment method.

Source: <https://docs.stripe.com/changelog/dahlia>

### Recurring Pix payments
Version boundary: Added in 2026-04-22.dahlia

Subscriptions can use Pix for recurring payments from customers in Brazil.

Source: <https://docs.stripe.com/changelog/dahlia>

### CHAPS in bank transfer instructions
Version boundary: Added in Node v22.4.0 and Python v15.4.0

`financial_addresses[].supported_networks` can contain `chaps` in both `FundingInstructions.bank_transfer` and `PaymentIntent.next_action.display_bank_transfer_instructions`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### FPX bank codes
Version boundary: Added in Node v22.4.0 and Python v15.4.0

FPX `bank` fields accept `bnp_paribas`, `citibank`, and `mbsb_bank` in PaymentMethod creation and in payment method data on PaymentIntent and SetupIntent create, update, and confirm requests. The same values can appear in PaymentMethods, Confirmation Token previews, and FPX payment details on Charges, Payment Attempt Records, and Payment Records.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Billie and Satispay payments
Version boundary: Added in 2025-03-31.basil

This release adds Billie and Satispay as supported payment methods.

Source: <https://docs.stripe.com/changelog/basil>

### Standard payment method error codes
Version boundary: Added in 2026-08-26.dahlia

Standardized error codes cover authentication failures, expired payment methods, incorrect postal codes, and restricted payment methods across payment method types, countries, and regions.

Source: <https://docs.stripe.com/changelog/dahlia>

### Explicit payment method types on Intents
Version boundary: Removed in 2026-08-26.dahlia

The API removes support for setting `payment_method_types` on PaymentIntents and SetupIntents. Use dynamic payment methods, `excluded_payment_method_types`, or `allowed_payment_method_types`.

Source: <https://docs.stripe.com/changelog/dahlia>

## Charges, capture, refunds, and payment records

### Charge and payer details
Version boundary: Added in 2024-09-30.acacia

Charges can expose `authorization_code` and can report the payer's country for Klarna payments. BLIK payments can identify the unique payer.

Source: <https://docs.stripe.com/changelog/acacia>

### Vault and Forward timeouts
Version boundary: Changed in 2025-03-31.basil

The Vault and Forward API returns HTTP `402` when an upstream request times out.

Source: <https://docs.stripe.com/changelog/basil>

### Interac manual capture
Version boundary: Removed in 2025-03-31.basil

Interac card payments lose support for manual capture.

Source: <https://docs.stripe.com/changelog/basil>

### Refund records after partial capture or cancellation
Version boundary: Changed in 2025-03-31.basil

Partially capturing or canceling a payment no longer creates a `Refund` object.

Source: <https://docs.stripe.com/changelog/basil>

### Stablecoin payment processing status
Version boundary: Added in 2025-09-30.clover

A submitted stablecoin payment can report `processing`.

Source: <https://docs.stripe.com/changelog/clover>

### Payment Records for externally processed payments
Version boundary: Added in 2025-10-29.clover

Use Payment Records and Payment Attempt Records to report externally processed payments in the same ledger as payments processed by Stripe. Invoices and Credit Notes can use Payment Records.

Source: <https://docs.stripe.com/changelog/clover>

### Stablecoin refund references
Version boundary: Added in 2025-10-29.clover

Stablecoin Refund objects include the blockchain transaction hash for the transfer back to the customer.

Source: <https://docs.stripe.com/changelog/clover>

### Expected debit date on Charges
Version boundary: Added in 2025-12-15.clover

Charges for bank debit payments can include the expected debit date so you can show customers when their funds are expected to be debited.

Source: <https://docs.stripe.com/changelog/clover>

### Boleto tax IDs on Payment Records
Version boundary: Changed in 2026-02-25.clover

The Boleto tax ID in Payment Record payment method details can be `null`.

Source: <https://docs.stripe.com/changelog/clover>

### Refund customer and payment method references
Version boundary: Added in 2026-07-29.dahlia

The Refund object exposes `customer`, `customer_account`, and `payment_method` directly.

Source: <https://docs.stripe.com/changelog/dahlia>

### Payment Record listing
Version boundary: Added in 2026-07-29.dahlia

The list endpoint returns both on-Stripe and off-Stripe payments. It supports pagination and filters for creation date and processor type.

Source: <https://docs.stripe.com/changelog/dahlia>

### Related card transaction identifiers
Version boundary: Added in 2026-06-24.dahlia

Card payment method details can expose a transaction link ID assigned by Mastercard or Maestro to link related transactions.

Source: <https://docs.stripe.com/changelog/dahlia>

### Card properties on Payment Records
Version boundary: Changed in 2026-03-25.dahlia

Payment Records change their card property requirements and add 3D Secure authentication properties.

Source: <https://docs.stripe.com/changelog/dahlia>

## Payment line items

### Klarna line item and subscription references
Version boundary: Added in 2025-10-29.clover

PaymentIntents can include line item references and a subscription reference for Klarna payments.

Source: <https://docs.stripe.com/changelog/clover>

### Payment line item arithmetic validation
Version boundary: Added in 2026-01-28.clover

You can opt out of strict arithmetic validation for payment line items.

Source: <https://docs.stripe.com/changelog/clover>

### PaymentIntent line-item request fields
Version boundary: unversioned, documented as of 2026-12-20

PaymentIntents accept up to 200 line items for cards, Klarna, and PayPal, each requiring `product_name`, nonnegative integer `unit_cost` in the smallest currency unit, and positive integer `quantity`. Choose either order-level or per-item tax, and independently choose either order-level or per-item discounts.

```bash
curl https://api.stripe.com/v1/payment_intents -u "$STRIPE_SECRET_KEY:" \
  -d amount=1050 -d currency=usd \
  -d 'amount_details[line_items][0][product_name]=Widget' \
  -d 'amount_details[line_items][0][unit_cost]=1000' \
  -d 'amount_details[line_items][0][quantity]=1' \
  -d 'amount_details[line_items][0][discount_amount]=50' \
  -d 'amount_details[tax][total_tax_amount]=100' \
  -d 'expand[0]=amount_details.line_items'
```

Source: <https://stripe.com/docs/payments/payment-line-items>

### Line items at confirmation and capture
Version boundary: unversioned, documented as of 2026-12-20

Any capture method accepts line items at confirmation, and a separate capture can reuse those saved details or supply or update `amount_details` at capture for methods other than PayPal. To retrieve line items, expand `amount_details.line_items` or use the returned list endpoint, `/v1/payment_intents/{id}/amount_details_line_items`.

Source: <https://stripe.com/docs/payments/payment-line-items>

### Payment method-specific line-item fields
Version boundary: unversioned, documented as of 2026-12-20

Each item can carry `payment_method_options` for multiple methods in one request, including `card.commodity_code` (up to 12 alphanumeric characters without spaces), `klarna.product_url` and `klarna.image_url` (HTTP or HTTPS, up to 4096 characters), and PayPal’s `description` (up to 127 characters), `category` (`digital_goods`, `physical_goods`, or `donation`), and `sold_by` (the selling connected account ID, left blank otherwise). Klarna derives the line amount as `unit_cost * quantity - discount_amount + tax.total_tax_amount`, shows `klarna.reference` in its app, and uses the hidden `klarna.subscription_reference` for select recurring integrations (both references are capped at 255 characters).

Source: <https://stripe.com/docs/payments/payment-line-items>

### Line-item network and metadata restrictions
Version boundary: unversioned, documented as of 2026-12-20

The card programs cover domestic U.S. transactions excluding U.S. territories and intra-EU transactions on Visa, Mastercard, and American Express, which receives only the first four items and requires a direct agreement for savings. Cards and PayPal can’t combine line items with industry-specific metadata such as airline, car rental, or lodging data, and Klarna supports that through Extra Merchant Data in private preview.

Source: <https://stripe.com/docs/payments/payment-line-items>

### Card qualification for enhanced data
Version boundary: unversioned, documented as of 2026-12-20

Visa retired U.S. Level 2 in April 2026 and now offers savings only through Product 3 (CEDP), which accepts purchasing, corporate, and business cards, while Mastercard Level 3 is limited to purchasing and corporate cards. Level 2 requires transaction tax and `payment_details[order_reference]`, and Level 3/Product 3 requires the order reference, required line-item fields, `product_code`, `unit_of_measure`, and accurate order-level or per-item tax (zero is acceptable if none is collected), with eligibility still subject to the network’s MCC and tax requirements even when the API accepts the request.

Source: <https://stripe.com/docs/payments/payment-line-items>

### Payment and line-item reference truncation
Version boundary: unversioned, documented as of 2026-12-20

Card networks receive up to 25 alphanumeric characters without spaces from `payment_details[order_reference]` and the card-only `payment_details[customer_reference]`, while Klarna receives up to 255 characters of `order_reference` and displays it in its app. The API accepts `product_name` up to 1024 characters, with truncation to 26 alphanumeric characters for cards and 127 characters for PayPal.

Source: <https://stripe.com/docs/payments/payment-line-items>

### Line-item arithmetic errors
Version boundary: unversioned, documented as of 2026-12-20

An amount mismatch normally returns HTTP 400. With `amount_details[enforce_arithmetic_validation]=false`, the request proceeds and returns `amount_details.error` (code `amount_details_amount_mismatch` for mismatched totals), and line items with arithmetic errors are withheld from card networks and can’t qualify for L2/L3 savings.

Source: <https://stripe.com/docs/payments/payment-line-items>

### PaymentIntent shipping and order discounts
Version boundary: unversioned, documented as of 2026-12-21

On a PaymentIntent with line items, use `amount_details[shipping]` for the origin postal code, destination postal code, and shipping amount, and `amount_details[discount_amount]` for an order-level discount.

```bash
curl https://api.stripe.com/v1/payment_intents -u "$STRIPE_SECRET_KEY:" \
  -d amount=1000 -d currency=usd \
  -d 'amount_details[line_items][0][product_name]=Widget' \
  -d 'amount_details[line_items][0][unit_cost]=1000' \
  -d 'amount_details[line_items][0][quantity]=1' \
  -d 'amount_details[shipping][from_postal_code]=94110' \
  -d 'amount_details[shipping][to_postal_code]=94117' \
  -d 'amount_details[shipping][amount]=100' \
  -d 'amount_details[discount_amount]=100'
```

Source: <https://stripe.com/docs/payments/payment-line-items>
