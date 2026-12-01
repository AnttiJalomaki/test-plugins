# Payments, pricing, and promotions

## Payment provider interfaces and account holders

### Typed payment provider inputs and errors

*(2.5.0)*

Update `IPaymentProvider` methods to take a single typed input object. This applies to `initiatePayment`, `updatePayment`, `deletePayment`, `authorizePayment`, `capturePayment`, `refundPayment`, `retrievePayment`, `cancelPayment`, and `getPaymentStatus`, as well as the optional `listPaymentMethods` and `savePaymentMethod` methods. Throw errors from provider methods so the Payment Module can handle them. [Provider input and return types](https://github.com/medusajs/medusa/blob/4065a41e1bf5f65ce24f4cc838a854dbcdd9995e/packages/core/types/src/payment/provider.ts)

```ts
function refund(provider: IPaymentProvider, input: RefundPaymentInput) {
  return provider.refundPayment(input)
}
```

### Optional payment account holders

*(2.5.0)*

Payment providers can implement `createAccountHolder(input: CreateAccountHolderInput)` and `deleteAccountHolder(input: DeleteAccountHolderInput)` to manage customer accounts with a payment processor.

### Multiple payment account holders

*(2.7.0)*

Custom payment integrations must replace `customer.account_holder` with `customer.account_holders`. Select the entry whose `provider_id` matches the payment provider in use.

```ts
const accountHolder = customer.account_holders.find(
  (holder) => holder.provider_id === providerId
)
```

### Removed Payment Module fields

*(2.3.0)*

Remove direct references to `region_id` on Payment Collection and to `cart_id`, `order_id`, and `customer_id` on Payment. The Payment Module no longer exposes these fields.

### Prefixed payment provider IDs

*(2026-09-medusajs-medusa-release-notes)*

2.21.2 preserves payment provider IDs that already start with `pp_` during prefix normalization. [Payment provider prefix](https://github.com/medusajs/medusa/pull/16899)

## Payment methods, sessions, and provider capabilities

### Saved payment-method listing

*(2.3.0)*

The Payment Module can list a customer's saved payment methods through the Stripe payment provider.

### Payment method creation

*(2.4.0)*

The Payment Module now supports creating payment methods.

### Payment session requests

*(2.5.0)*

Remove `context` from the body of `POST /store/payment-collections/:id/payment-sessions`. The Payment Module restricts provider context to known fields.

### Payment session client data

*(2026-10-medusajs-medusa-release-notes)*

In 2.22.1, you can attach client data such as a browser fingerprint or 3D Secure result to an existing payment session after creation. This lets checkout keep the same session while the client completes additional payment steps. [Payment session update](https://github.com/medusajs/medusa/pull/17432)

### Shared payment tokens

*(2.11.0)*

The `payment-stripe` provider accepts shared payment tokens. [Shared payment tokens](https://github.com/medusajs/medusa/pull/13632)

### OXXO payments

*(2.12.0)*

The `payment-stripe` provider supports OXXO with a configurable payment expiration. [OXXO provider support](https://github.com/medusajs/medusa/pull/13805)

### Adyen off-session payments

*(2026-11-medusajs-medusa-release-notes)*

The Adyen provider can initiate charges without the customer present at checkout, enabling recurring and deferred payments. [Off-session payment support](https://github.com/medusajs/medusa/pull/17587)

### Medusa Payments version requirement

*(2026-11-medusajs-medusa-release-notes)*

Use Medusa 2.23.0 or later for Medusa Payments setup. [Updated Payments version requirement](https://github.com/medusajs/medusa/pull/18017)

## Refunds, cancellation, and payment amounts

### Payment handling on order cancellation

*(2.2.0)*

Canceling an order immediately cancels uncaptured payments and attempts to refund captured payments for the captured amount.

### Manual order refunds

*(2.11.0)*

Use the refund drawer on the Admin order page to issue an ad-hoc refund regardless of the order's difference due and select a configurable refund reason. The refund creates a corresponding order credit line. Run the schema migrations when upgrading.

```sh
npx medusa db:migrate
```

### Payment rounding

*(2026-10-medusajs-medusa-release-notes)*

Payments round to the currency's precision independently of the server locale. [Locale-independent rounding](https://github.com/medusajs/medusa/pull/17452)

## Price calculations, rules, and context hooks

### Pricing context and promotion rules

*(2.2.0)*

Price calculations consider only attributes defined in price rules. Promotion evaluation skips the rule-condition check when there are no conditions to evaluate.

### Sale price precedence

*(2.3.0)*

A price list of type `sale` preserves a lower price that is already available to the price calculation.

### Variant price preservation

*(2.5.0)*

Updating a variant through Core Flows preserves existing prices when the update omits prices.

### Dynamic pricing context hooks

*(2.7.0)*

Register `hooks.setPricingContext` to supply custom rule attributes when a workflow calculates variant or shipping-option prices. For example, return a `location_id` that matches a location-based price rule.

```ts
import { addToCartWorkflow } from "@medusajs/medusa/core-flows"
import { StepResponse } from "@medusajs/workflows-sdk"

addToCartWorkflow.hooks.setPricingContext(() => {
  return new StepResponse({ location_id: "loca_1234" })
})
```

The hook is also available on `createCartsWorkflow`, `listShippingOptionsForCartWorkflow`, `refreshCartItemsWorkflow`, `updateLineItemInCartWorkflow`, `addLineItemsToOrderWorkflow`, `createOrderWorkflow`, `createOrderEditShippingMethodWorkflow`, `updateOrderEditShippingMethodWorkflow`, `updateClaimShippingMethodWorkflow`, `updateExchangeShippingMethodWorkflow`, `createCompleteReturnWorkflow`, and `updateReturnShippingMethodWorkflow`.

### Pricing-hook context precedence

*(2.12.0)*

Core Flows preserve the customer and region already in the pricing context when merging a `setPricingContext` hook result. Use the hook to add pricing attributes. [Pricing context change](https://github.com/medusajs/medusa/pull/14022)

### Multiple pricing rule values

*(2.9.0)*

Price calculation now handles multiple rule values when resolving a price. [Pricing rule values](https://github.com/medusajs/medusa/pull/13079)

### Explicit IDs in price list updates

*(2026-10-medusajs-medusa-release-notes)*

Price list updates now apply when the payload carries explicit IDs. [Price list updates](https://github.com/medusajs/medusa/pull/17439)

### Price rule filters

*(2026-10-medusajs-medusa-release-notes)*

TypeScript price rule filters now accept `attribute`, `value`, and `operator`. [Filter types](https://github.com/medusajs/medusa/pull/17428)

## Promotion lifecycle, validation, and budgets

### Promotion status defaults

*(2.3.0)*

Promotions now support `active`, `inactive`, and `draft` statuses. The upgrade sets existing promotions to `active`, and new promotions default to `draft` unless you supply a different `status`.

### Promotion uniqueness after soft deletion

*(2.6.0)*

The promotion uniqueness index excludes soft-deleted records, allowing their codes to be reused.

### Invalid promotion codes return HTTP 400

*(2.9.0)*

Applying an invalid promotion code now fails with HTTP `400` and a message such as `The promotion code HELLOWORLD is invalid`. Handle this response when submitting a promotion code from the storefront. [Promotion code validation](https://github.com/medusajs/medusa/pull/13140)

### Promotion-level usage limits

*(2.12.0)*

Set a usage limit directly on an individual promotion to cap its total redemptions. This cap is available independently of campaign-level and per-customer campaign budgets. [Promotion usage limits](https://github.com/medusajs/medusa/pull/13760)

### Per-attribute promotion budgets

*(2.11.0)*

Set a campaign budget to `USE_BY_ATTRIBUTE` and choose an `attribute` such as `customer_id` or `email`. The budget's `limit` applies separately to each attribute value. Cart completion records usage in `CampaignBudgetUsage`, available through the budget's `usages` relation. [Per-customer promotion limits](https://github.com/medusajs/medusa/pull/13451)

### Per-attribute campaign spend budgets

*(2026-10-medusajs-medusa-release-notes)*

The Promotion Module now tracks and enforces `spend_by_attribute` campaign budgets. [Budget tracking and enforcement](https://github.com/medusajs/medusa/pull/17446)

### Promotion metadata

*(2.12.0)*

Promotions now have a `metadata` column for application-specific data. [Promotion metadata](https://github.com/medusajs/medusa/pull/13999)

### Promotion codes in the JavaScript SDK

*(2.14.0)*

The SDK adds methods to manage promotion codes. [SDK promotion-code methods](https://github.com/medusajs/medusa/pull/14850)

## Promotion allocation and discount calculations

### Tax-inclusive promotion adjustments

*(2.9.0)*

For tax-inclusive prices, promotion calculations now use the line item's tax-inclusive amount to determine the maximum discount it can receive. [Promotion tax calculations](https://github.com/medusajs/medusa/pull/12960)

### Currency checks for promotions

*(2.9.0)*

Promotion action calculation now checks the currency when evaluating currency-specific promotions. [Promotion currency check](https://github.com/medusajs/medusa/pull/13084)

### Percentage promotions

*(2.7.0)*

Buy/get promotions now account for the configured percentage. Promotion calculation also handles the case where multiple eligible percentage promotions apply. [Buy/get percentages](https://github.com/medusajs/medusa/pull/11799) · [Multiple percentage promotions](https://github.com/medusajs/medusa/pull/11992)

### Fixed buy-get discounts

*(2.14.0)*

Buy-get promotions now apply the configured amount for fixed discounts. [Fixed buy-get calculation](https://github.com/medusajs/medusa/pull/14939)

### Buy-get promotion ranking

*(2026-10-medusajs-medusa-release-notes)*

Buy-get promotions rank eligible items by unit price when allocating the discount. [Unit-price ranking](https://github.com/medusajs/medusa/pull/17444)

### Tax-inclusive buy-get promotions

*(2026-10-medusajs-medusa-release-notes)*

Buy-get promotions honor `is_tax_inclusive` when calculating discounts. [Tax-inclusive discounts](https://github.com/medusajs/medusa/pull/17447)

### Cart-wide promotion allocation

*(2.11.0)*

Set the allocation to `once` and supply `max_quantity`. The promotion covers up to that many eligible units across the whole cart and starts with the lowest-priced eligible units. [Once allocation](https://github.com/medusajs/medusa/pull/13700)

### Free shipping promotions

*(2.10.0)*

Create a free shipping promotion in Admin and target specific shipping option types, such as Standard shipping. [Free shipping promotions](https://github.com/medusajs/medusa/pull/13263)

### Promotions on exchanges

*(2.12.0)*

Enable **Carry over promotions** when creating an exchange in Admin to apply the original order's promotions to the outbound items. [Exchange promotion toggle](https://github.com/medusajs/medusa/pull/14128)

### Automatic promotion rules for missing attributes

*(2026-11-medusajs-medusa-release-notes)*

An automatic promotion's `ne` (not equal) rule can match when the attribute is missing. [Promotion rule evaluation](https://github.com/medusajs/medusa/pull/17965)

## Loyalty gift cards and store credit

### Loyalty plugin installation

*(2.14.0)*

Install `@medusajs/loyalty-plugin` to add gift cards and account credits to a self-hosted application. Register the plugin in `medusa-config.ts`, then run `npx medusa db:migrate` to create its tables. [Loyalty plugin](https://github.com/medusajs/medusa/pull/14711)

```ts
import { defineConfig } from "@medusajs/framework/utils"

export default defineConfig({
  plugins: [{ resolve: "@medusajs/loyalty-plugin", options: {} }],
})
```

### Loyalty store credit

*(2026-09-medusajs-medusa-release-notes)*

In 2.21.1, Admin can debit a store-credit account and create one from the customer's details page. The store-credit payment option is disabled for guests and when the outstanding amount is zero. [Store credit changes](https://github.com/medusajs/medusa/releases/tag/v2.21.1) · [Payment eligibility](https://github.com/medusajs/medusa/pull/16852)

### Gift card decimal amounts

*(2026-11-medusajs-medusa-release-notes)*

Loyalty gift card creation accepts amounts with a comma as the decimal separator. [Gift card amount input](https://github.com/medusajs/medusa/pull/17978)

## Supported currencies

### CFP franc support

*(2.9.0)*

The supported currency list now includes the CFP franc (`XPF`). [Pacific franc support](https://github.com/medusajs/medusa/pull/13086)

### Haitian gourde support

*(2026-10-medusajs-medusa-release-notes)*

Admin and the Loyalty plugin now support the Haitian gourde (`HTG`). [Currency support](https://github.com/medusajs/medusa/pull/17459)

### Aruban florin support

*(2026-11-medusajs-medusa-release-notes)*

The currency utilities, Admin dashboard, and Loyalty plugin support the Aruban florin (`AWG`). [Currency support](https://github.com/medusajs/medusa/pull/17613)
