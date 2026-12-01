# Checkout and Payments

## Migrate Checkout and browser Elements

### Checkout subscription creation

(2025-03-31.basil)

Subscription-mode Checkout Sessions create the subscription only after the customer completes payment. Defer work that depends on the subscription until payment completes. [Checkout subscription lifecycle](https://docs.stripe.com/changelog/basil/2025-03-31/checkout-legacy-subscription-upgrade)

### Checkout shipping details

(2025-03-31.basil)

Checkout Sessions remove the top-level `shipping_details` field. Update integrations that read shipping details from that field. [Shipping details removal](https://docs.stripe.com/changelog/basil/2025-03-31/checkout-session-remove-shipping-details)

### Adaptive Pricing presentment and field migration

(2025-09-30.clover)

Checkout Sessions remove `currency_conversion`. Migrate Adaptive Pricing response reads to `presentment_details`. [Currency conversion removal](https://docs.stripe.com/changelog/clover/2025-09-30/remove-checkout-session-currency-conversion-field)

(2025-03-31.basil)

Read `presentment_details` for the amount and currency presented to the customer in an Adaptive Pricing Checkout Session. [Presentment details](https://docs.stripe.com/changelog/basil/2025-03-31/add_presentment_details)

### Checkout redirect method removal

(2025-09-30.clover)

`redirectToCheckout` is removed. For hosted Checkout, navigate the browser to the Session URL. [Redirect method removal](https://docs.stripe.com/changelog/clover/2025-09-30/remove-redirect-to-checkout)

### Checkout initialization and method migration

(2025-09-30.clover)

`initCheckout` returns the Checkout instance synchronously. Replace promise chaining on initialization with direct access so Elements can mount earlier. [Synchronous initialization](https://docs.stripe.com/changelog/clover/2025-09-30/update-init-checkout-synchronous)

```js
const checkout = client.initCheckout(checkoutOptions)
```

(2026-07-29.dahlia)

Starting with March Dahlia, migrate `initCheckout` to `initCheckoutElements` and `initEmbeddedCheckout` to `createEmbeddedCheckoutPage`. [Elements initializer](https://docs.stripe.com/changelog/dahlia/2026-03-25/rename-init-checkout-to-init-checkout-elements) · [Embedded Checkout initializer](https://docs.stripe.com/changelog/dahlia/2026-03-25/rename-init-embedded-checkout-to-create-embedded-checkout-page)

```js
const checkout = stripe.initCheckoutElements({ clientSecret })
```

### Awaitable Elements updates

(2026-07-29.dahlia)

`elements.update()` returns a Promise. Await it before running code that depends on the new configuration. [Elements updates](https://docs.stripe.com/changelog/dahlia/2026-03-25/elements-update-returns-promise)

```js
await elements.update(updateOptions)
```

### Elements client secret reuse

(2025-09-30.clover)

Elements rejects Intent client secret reuse in certain Intent states. Handle initialization failure when reopening a payment form backed by a previously used Intent. [Client secret reuse](https://docs.stripe.com/changelog/clover/2025-09-30/client-secret-reuse)

### Removed messaging and bank Elements

(2025-09-30.clover)

Legacy messaging and bank Elements have been removed. Migrate existing mounts to the supported replacements before upgrading. [Removed Elements](https://docs.stripe.com/changelog/clover/2025-09-30/stripejs-deprecated-elements-removal)

### Legacy browser payment methods

(2026-07-29.dahlia)

Dahlia removes deprecated browser SDK methods for PaymentIntents, SetupIntents, and Sources. Migrate calls to the current methods for the corresponding resource. [Removed browser SDK methods](https://docs.stripe.com/changelog/dahlia/2026-03-25/remove-legacy-stripejs-methods)

### Payment Element radio layout

(2026-07-29.dahlia)

Migrate boolean `options.layout.radios` settings to the Dahlia radio layout values before upgrading. [Radio layout change](https://docs.stripe.com/changelog/dahlia/2026-03-25/disallow-booleans-for-radios)

### Checkout Session UI modes

(2026-07-29.dahlia)

Dahlia changes the Checkout Session `ui_mode` enum. Update creation parameters and any response handling that matches on the UI mode. [Checkout Session UI modes](https://docs.stripe.com/changelog/dahlia/2026-03-25/updates-available-checkout-session-ui-modes)

### Address Element state formatting

(2026-07-29.dahlia)

By default, the Address Element returns the state in Latin characters in both `getValue()` and `change` events. Account for that format when matching returned states to stored addresses. [Address state formatting](https://docs.stripe.com/changelog/dahlia/2026-03-25/address-element-getvalue-and-change-event-formatting)

### Card postal code collection

(2025-09-30.clover)

Checkout and the Payment Element stop collecting card postal codes automatically in Canada, the United Kingdom, and Puerto Rico. Collect postal codes explicitly if your workflow requires them. [Postal code defaults](https://docs.stripe.com/changelog/clover/2025-09-30/postal_code_in_card_form_for_non_us_countries)

### Contact Details Element

(2026-07-29.dahlia)

The Link Authentication Element is renamed to Contact Details Element. Use it to collect email in Checkout Sessions. [Element rename](https://docs.stripe.com/changelog/dahlia/2026-05-27/link-authentication-element-rename) · [Checkout email collection](https://docs.stripe.com/changelog/dahlia/2026-05-27/add-contact-details-element-to-checkout)

### Optional Checkout line item descriptions

(2024-09-30.acacia)

`LineItem.description` is optional on Checkout Session line items. Handle missing descriptions when displaying or storing them.

## Configure Checkout Sessions and Payment Links

### Saved payment methods in custom Checkout

(2025-09-30.clover)

Enable saved payment methods on the Checkout Session. Elements inherits the Session setting during initialization. [Saved payment method defaults](https://docs.stripe.com/changelog/clover/2025-09-30/custom-checkout-saved-payment-method-defaults)

### Checkout name collection

(2025-09-30.clover)

Checkout Sessions can request business names and individual names. [Checkout name collection](https://docs.stripe.com/changelog/clover/2025-09-30/checkout-name-collection)

### Required tax ID collection

(2024-09-30.acacia)

Checkout Sessions and Payment Links can require a customer tax ID. [Tax ID requirement](https://docs.stripe.com/changelog/acacia/2024-09-30/requiring-customer-tax-id-checkout-session-paymentlink)

### Checkout tax address precision

(2026-11-stripe-release-notes)

Set `automatic_tax.address_collection_precision` when creating a Checkout Session and read it from the Session's `automatic_tax` response. [Checkout automatic tax](https://github.com/stripe/stripe-node/pull/2919)

### Checkout shipping option updates

(2025-03-31.basil)

You can update `shipping_options` on an existing Checkout Session. [Shipping option updates](https://docs.stripe.com/changelog/basil/2025-03-31/checkout-session-shipping-options-update-param)

### Checkout Session branding

(2025-09-30.clover)

Set branding on a Checkout Session when a payment flow needs its own appearance. [Session branding settings](https://docs.stripe.com/changelog/clover/2025-09-30/checkout-sessions-branding-settings)

### Checkout capture by payment method

(2025-09-30.clover)

A Checkout Session can set capture behavior for specific payment methods. Use the method-specific setting when payment methods in the same Session need different capture behavior. [Per-method capture](https://docs.stripe.com/changelog/clover/2025-09-30/checkout-capture-method-per-payment-method)

### Checkout pending invoice items

(2026-07-29.dahlia)

Set a pending invoice item interval at Checkout Session creation to control how often pending items are billed for the resulting subscription. [Pending invoice item interval](https://docs.stripe.com/changelog/dahlia/2026-03-25/adds-pending-invoice-item-interval-parameter-to-checkout-sessions)

### Checkout and Payment Link invoice settings

(2026-10-stripe-release-notes)

Use `subscription_data.invoice_settings` to set `account_tax_ids`, `custom_fields`, `description`, or `footer` when creating Checkout Sessions or creating or updating Payment Links. Checkout Session updates also accept `payment_intent_data`. [Checkout and Payment Link inputs](https://github.com/stripe/stripe-node/pull/2893)

### Crypto future usage in Checkout

(2026-07-29.dahlia)

Checkout Sessions can configure future usage at the crypto payment method level. [Crypto payment method options](https://docs.stripe.com/changelog/dahlia/2026-03-25/expands-crypto-payment-method-options-for-checkout-sessions)

### Managed Payments in Checkout

(2026-07-29.dahlia)

Managed Payments is available for Checkout Sessions and Payment Links, enabling the merchant-of-record flow for those integrations. [Managed Payments](https://docs.stripe.com/changelog/dahlia/2026-04-22/managed-payments)

### Payment Link custom field defaults

(2025-03-31.basil)

Set a default value on a Payment Link custom field to prefill it for the customer. [Custom field defaults](https://docs.stripe.com/changelog/basil/2025-03-31/default-value-payment-links-custom-fields)

### Payment Link update controls

(2026-07-29.dahlia)

Update shipping options, consent collection, and future usage settings on existing Payment Links. Payment Links also support blocking specified card brands. [Link update parameters](https://docs.stripe.com/changelog/dahlia/2026-07-29/payment-links-update-endpoint-new-parameters) · [Card brand restrictions](https://docs.stripe.com/changelog/dahlia/2026-05-27/adds-card-brand-restrictions-to-payment-links)

### Payment Link capture method

(2026-11-stripe-release-notes)

Payment Link creation now accepts an empty value such as `''` for `payment_intent_data.capture_method`, alongside `automatic`, `automatic_async`, and `manual`. Payment Link updates now accept `payment_intent_data.capture_method` as well. [Payment Link parameters](https://github.com/stripe/stripe-node/pull/2919)

### Checkout line item tax field removal

(sdk-stable-through-2026-08-10)

Node 22.4.0 and Python 15.4.0 remove `line_items[].dynamic_tax_rates` from the generated Checkout Session creation parameters. [Node types](https://github.com/stripe/stripe-node/pull/2795) · [Python types](https://github.com/stripe/stripe-python/pull/1857)

## Select payment methods and capture behavior

### Context-aware payment method allowlists

(2026-07-29.dahlia)

Pass `allowed_payment_method_types` on a PaymentIntent or SetupIntent to supply an allowlist. The API silently filters the list for compatibility with the amount, currency, and customer context. [Payment method allowlists](https://docs.stripe.com/changelog/dahlia/2026-07-29/allowed-payment-method-types-parameter)

```json
{
  "allowed_payment_method_types": ["card", "sepa_debit"]
}
```

### Payment method allowlist migration

(2026-10-stripe-release-notes)

Endive removes `payment_method_types` from Checkout Session creation, PaymentIntent creation, update, and confirmation, and SetupIntent creation and update. Pass `allowed_payment_method_types: ['card']` for a card-only allowlist, and handle `card_present` and `interac_present` in the Intent allowlist types. [Payment method request changes](https://github.com/stripe/stripe-node/pull/2832)

### Payment method exclusion

(2025-09-30.clover)

Checkout Sessions and PaymentIntents can exclude selected payment methods from the available set. [Payment method exclusion](https://docs.stripe.com/changelog/clover/2025-09-30/exclude-payment-methods-checkout-sessions)

### Payment method availability

(2024-09-30.acacia)

Payment Links support Multibanco, Twint, and Zip. Billing supports Multibanco, and the PaymentMethodConfiguration API supports configuring Twint.

### Additional recurring payment methods

(2026-07-29.dahlia)

UPI supports one-time and recurring payments in India. Brazilian Pix supports recurring subscriptions, and TWINT and Satispay also support recurring payments, including subscriptions and invoices for Satispay. [UPI](https://docs.stripe.com/changelog/dahlia/2026-03-25/adds-support-for-the-upi-payment-method) · [Pix](https://docs.stripe.com/changelog/dahlia/2026-04-22/pix-recurring-payments-support) · [TWINT](https://docs.stripe.com/changelog/dahlia/2026-05-27/recurring-payments-twint) · [Satispay](https://docs.stripe.com/changelog/dahlia/2026-06-24/satispay-recurring-payments)

### Recurring payment options and local methods

(2026-10-stripe-release-notes)

Checkout's Bancontact option and PaymentIntent's BLIK option now accept `setup_future_usage: 'off_session'`, and PaymentIntents accept `payment_method_options.blik.mandate_options`. Invoices and subscriptions can select `blik` and, with October Endive, `sequra`; PayPay and seQura are also supported on PaymentIntents and Payment Links, and PaymentMethod updates drop `payto`. [September Endive](https://github.com/stripe/stripe-node/pull/2832) · [October Endive](https://github.com/stripe/stripe-node/pull/2893)

### Naver Pay reuse and updates

(2025-03-31.basil)

Naver Pay payment methods can be saved and reused. Set Naver Pay-specific fields when creating the PaymentMethod, because later updates cannot change them. [Recurring use](https://docs.stripe.com/changelog/basil/2025-03-31/naver-pay-recurring) · [Field updates](https://docs.stripe.com/changelog/basil/2025-03-31/naver-pay-payment-method)

### WeChat Pay confirmation

(2025-03-31.basil)

Supply the WeChat Pay `client` parameter by confirmation. It can be omitted from earlier requests. [WeChat Pay client timing](https://docs.stripe.com/changelog/basil/2025-03-31/lient-param-optional-wechatpay-before-confirmation)

### Samsung Pay and PAYCO future usage

(2026-07-29.dahlia)

Samsung Pay and PAYCO accept `none` as the only explicit `setup_future_usage` value, declaring one-time use. [Future usage support](https://docs.stripe.com/changelog/dahlia/2026-07-29/samsung-pay-and-payco-setup-future-usage-none-only)

### Sunbit capture

(2026-07-29.dahlia)

Sunbit supports manual capture beginning with June Dahlia. Checkout Sessions also expose Sunbit-specific payment method options. [Manual capture](https://docs.stripe.com/changelog/dahlia/2026-06-24/enables-manual-capture-for-sunbit-payments) · [Checkout options](https://docs.stripe.com/changelog/dahlia/2026-06-24/sunbit-checkout-pmo)

### Stablecoin payment processing

(2025-09-30.clover)

Submitted stablecoin payments can enter `processing`. Wait for payment success before fulfilling the order. [Stablecoin processing status](https://docs.stripe.com/changelog/clover/2025-09-30/stablecoin-payments-processing-status)

### Local payment method decline codes

(2025-09-30.clover)

Update decline-code mappings for Alma, Amazon Pay, Billie, Satispay, and South Korean payment methods. Clover changes the set of codes these methods return. [Decline code changes](https://docs.stripe.com/changelog/clover/2025-09-30/lpm-descriptive-decline-codes)

### FPX banks

(2026-07-29.dahlia)

FPX supports BNP Paribas, Citibank, and MBSB Bank. Include them when maintaining the supported bank list. [FPX banks](https://docs.stripe.com/changelog/dahlia/2026-07-29/fpx-payments-new-banks)

### CHAPS funding instructions

(2026-07-29.dahlia)

Funding instructions can specify CHAPS as the bank transfer network. [CHAPS funding instructions](https://docs.stripe.com/changelog/dahlia/2026-07-29/chaps-as-supported-networks)

### Vault and Forward upstream timeouts

(2025-03-31.basil)

Handle HTTP `402` for Vault and Forward requests that time out upstream. [Forwarding timeout status](https://docs.stripe.com/changelog/basil/2025-03-31/vault-forward-api-returns-402)

### Refund records after partial capture or cancellation

(2025-03-31.basil)

Handle partial capture and payment cancellation without expecting a Refund object from either operation. [Refund creation change](https://docs.stripe.com/changelog/basil/2025-03-31/remove-refund-from-partial-capture-and-payment-cancellation-flow)

## PaymentIntent line items and enhanced card data

### PaymentIntent line-item request and response

(billing-and-payments-v2)

Send up to 200 lines in `amount_details.line_items`. Each requires `product_name`, nonnegative integer `unit_cost` in minor currency units, and positive integer `quantity`. Set `expand[]=amount_details.line_items` to read the response list under `amount_details.line_items.data`. [General fields](https://stripe.com/docs/payments/payment-line-items#general-supported-fields) · [Expanding line items](https://stripe.com/docs/payments/payment-line-items#payment-method-specific-line-items)

```bash
curl https://api.stripe.com/v1/payment_intents \
  -u "${API_SECRET_KEY}:" \
  -d amount=2500 -d currency=usd \
  -d 'amount_details[line_items][0][product_name]=Cable' \
  -d 'amount_details[line_items][0][unit_cost]=1000' \
  -d 'amount_details[line_items][0][quantity]=2' \
  -d 'amount_details[tax][total_tax_amount]=500' \
  -d 'expand[]=amount_details.line_items'
```

### Line items at confirmation and capture

(billing-and-payments-v2)

Line items can be set at confirmation with automatic or manual capture and persist to a separate capture. With manual capture, `amount_details` can also be supplied or updated on capture. For `paypal`, supply the lines by confirmation. For card and `paypal` payments, omit line items when sending industry-specific data such as lodging, car rental, or airline metadata. [PaymentIntent operations](https://stripe.com/docs/payments/payment-line-items#paymentintent-operations) · [Feature restrictions](https://stripe.com/docs/payments/payment-line-items#feature-restrictions)

### Payment-method-specific line-item fields

(billing-and-payments-v2)

Put method-specific data under each line's `payment_method_options`. The same request can provide fields for methods other than the one ultimately selected. [Method-specific fields](https://stripe.com/docs/payments/payment-line-items#payment-method-specific-line-items)

- `card.commodity_code` takes up to 12 alphanumeric characters. Card networks receive `product_name` truncated to 26 alphanumeric characters and `payment_details.order_reference` and `payment_details.customer_reference` truncated to 25 alphanumeric characters, excluding spaces. [Card fields](https://stripe.com/docs/payments/payment-line-items#additional-cards-supported-fields) · [General fields](https://stripe.com/docs/payments/payment-line-items#general-supported-fields)
- `klarna` accepts `product_url`, `image_url`, customer-visible `reference`, and `subscription_reference` for select recurring integrations. The line's total is derived from `unit_cost * quantity - discount_amount + tax.total_tax_amount`. The order reference is customer-visible and truncated to 255 characters. [Klarna fields](https://stripe.com/docs/payments/payment-line-items#additional-klarna-supported-fields) · [General fields](https://stripe.com/docs/payments/payment-line-items#general-supported-fields)
- `paypal` accepts `description`, `category` (`digital_goods`, `physical_goods`, or `donation`), and `sold_by` for the connected seller's account ID. The product name and description sent to the method are limited to 127 characters. [PayPal fields](https://stripe.com/docs/payments/payment-line-items#additional-paypal-supported-fields) · [General fields](https://stripe.com/docs/payments/payment-line-items#general-supported-fields)

### Card enhanced-data qualification

(billing-and-payments-v2)

For Level 2, send `payment_details.order_reference` and `amount_details.tax.total_tax_amount`. For Level 3 or Product 3, send the order reference and include `product_code`, `unit_of_measure`, and the required name, unit cost, and quantity per line, plus tax at either level. Report accurate tax, including zero when no tax was collected. Visa ended Level 2 in April 2026 and uses Product 3 through CEDP for U.S. enhanced-data savings. [Card program requirements](https://stripe.com/docs/payments/payment-line-items#cards-l2-and-l3-rates-eligibility)

Eligibility varies by card type, geography, merchant category, and tax. Visa Product 3 accepts purchasing, corporate, and business cards, while Mastercard Level 3 accepts purchasing and corporate cards only. Mastercard Level 2 generally requires 0.1%–30% sales tax, with exceptions by merchant category. An accepted API request can still fail network qualification. American Express receives only the first four lines and requires a direct agreement for savings. [Card program eligibility](https://stripe.com/docs/payments/payment-line-items#cards-l2-and-l3-rates-eligibility) · [Feature restrictions](https://stripe.com/docs/payments/payment-line-items#feature-restrictions)

### Line-item arithmetic validation

(billing-and-payments-v2)

For each of tax and discount, choose the payment-level field or the per-line field. The line subtotals plus tax and shipping minus discounts must reconcile to the payment amount or the request returns HTTP 400. Set `amount_details.enforce_arithmetic_validation=false` per request to proceed with a mismatch and read `amount_details.error.code` such as `amount_details_amount_mismatch`. Card line items with arithmetic errors are withheld from the network and lose enhanced-data qualification. [Field constraints](https://stripe.com/docs/payments/payment-line-items#general-supported-fields) · [Arithmetic validation](https://stripe.com/docs/payments/payment-line-items#loosen-arithmetic-validation)

### Car rental and lodging payment details

(2026-11-stripe-release-notes)

Send `payment_details.car_rental_data` or `payment_details.lodging_data` when creating, updating, confirming, or capturing a PaymentIntent. The PaymentIntent response exposes them under the same paths. [PaymentIntent details](https://github.com/stripe/stripe-node/pull/2919)

## Reconcile payments, records, and refunds

### Payment Record card data

(2026-07-29.dahlia)

Review required card fields when reporting Payment Records. The card contract changes and now supports 3D Secure authentication details. [Payment Record card fields](https://docs.stripe.com/changelog/dahlia/2026-03-25/payment-records-card-property-requirements-and-3d-secure-properties)

### Querying Payment Records

(2026-07-29.dahlia)

The Payment Record list endpoint paginates both internally and externally processed payments. It can filter by creation date and processor type. [Payment Record listing](https://docs.stripe.com/changelog/dahlia/2026-07-29/list-payment-records)

### Payment Record reconciliation

(2026-10-stripe-release-notes)

Read `PaymentIntent.payment_record` to associate an Intent with a Payment Record. Payment Record and Payment Attempt reporting accept `outcome: 'canceled'` and a `canceled` payload. [Payment Record contracts](https://github.com/stripe/stripe-node/pull/2832)

### Stored credential usage on payment records

(2026-11-stripe-release-notes)

The Node SDK now types `payment_method_details.card.stored_credential_usage` as a required property on both `PaymentAttemptRecord` and `PaymentRecord`. [Payment record types](https://github.com/stripe/stripe-node/pull/2919)

### Refund attribution

(2026-07-29.dahlia)

Refund objects expose `customer`, `customer_account`, and `payment_method` for reconciliation. [Refund attribution fields](https://docs.stripe.com/changelog/dahlia/2026-07-29/adds-customer-and-payment-method-details-to-the-refunds-api)

### Refund references, applications, and destinations

(2026-10-stripe-release-notes)

Read `reference` and `reference_status` under `Refund.destination_details.afterpay_clearpay`, `klarna`, or `paypal` when reconciling October Endive refunds. [Refund reference fields](https://github.com/stripe/stripe-node/pull/2893)

(2026-11-stripe-release-notes)

Refund responses expose `application` and can return `destination_details.bizum` or `destination_details.upi`. [Refund response fields](https://github.com/stripe/stripe-node/pull/2919)

### Confirmation Token details

(2024-09-30.acacia)

A Confirmation Token can expose the CVC token, and its payment method preview can include the customer ID.

### BLIK payer identification

(2024-09-30.acacia)

BLIK payment details support identifying a unique payer across payments.

### Charge reconciliation fields

(2024-09-30.acacia)

Charges expose `authorization_code`. Charges paid with Klarna can also include the payer country.

### Girocard brand and network

(2024-09-30.acacia)

Handle Girocard as both a payment method brand and a card network when parsing PaymentMethod responses.

### Card and Pix transaction linkage

(2026-07-29.dahlia)

Mastercard and Maestro card payment details expose a transaction link ID for related transactions. Pix payment details expose a fingerprint for matching payments that used the same underlying Pix account. [Card transaction link ID](https://docs.stripe.com/changelog/dahlia/2026-06-24/card-payment-method-details-transaction-link-id) · [Pix fingerprint](https://docs.stripe.com/changelog/dahlia/2026-06-24/pix-fingerprint-payment-method-details)

### Link funding sources

(2026-11-stripe-release-notes)

Read `funding_sources` from `Charge.payment_method_details.link` or `Charge.payment_method_details.card.wallet.link`, depending on how Link appears on the Charge. [Link payment details](https://github.com/stripe/stripe-node/pull/2919)

### Crypto network and PayPay fingerprints

(2026-11-stripe-release-notes)

On `Charge`, `PaymentAttemptRecord`, and `PaymentRecord`, handle `tron` in `payment_method_details.crypto.network` and read the PayPay fingerprint from `payment_method_details.paypay.fingerprint`. [Payment method details](https://github.com/stripe/stripe-node/pull/2919)

### Stored card credentials and mandates

(2026-10-stripe-release-notes)

Handle `Charge.payment_method_details.card.mandate` as an expandable `Mandate` and read `electronic_commerce_indicator` from the same card details. October Endive adds `payment_method_options.card.setup_credential_usage` to PaymentIntents and SetupIntents and `payment_method_options.card.stored_credential_usage` to PaymentIntents. [Card mandate](https://github.com/stripe/stripe-node/pull/2832) · [Credential usage](https://github.com/stripe/stripe-node/pull/2893)

### Setup Attempt MOTO indicator

(2026-07-29.dahlia)

Card payment method details on a Setup Attempt expose `moto` for mail-order or telephone-order setup. [Setup Attempt card details](https://docs.stripe.com/changelog/dahlia/2026-04-22/setup-attempt-payment-method-details-for-cards-moto)

### 3D Secure data-share-only result

(2026-07-29.dahlia)

Handle `data_share_only` as a 3D Secure authentication result when parsing card payment details. [3D Secure result](https://docs.stripe.com/changelog/dahlia/2026-07-29/3d-secure-data-share-only)

### Standalone 3D Secure authentication

(2026-10-stripe-release-notes)

`ThreeDSecure.Authentication` supports create, submit, cancel, retrieve, and list. October Endive adds the webhook snapshot event family `three_d_secure.authentication.*` with suffixes `requires_submission`, `requires_challenge`, `challenge_started`, `succeeded`, `failed`, `errored`, and `canceled`. [Authentication operations](https://github.com/stripe/stripe-node/pull/2832) · [Webhook events](https://github.com/stripe/stripe-node/pull/2893)

### Crypto token currency

(2025-09-30.clover)

Accept `cash` as a crypto token currency enum value. [Crypto token currency value](https://docs.stripe.com/changelog/clover/2025-09-30/crypto-cash-value)
