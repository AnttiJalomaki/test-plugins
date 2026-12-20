# Payments, pricing, and promotions

## Payment providers, methods, and account holders

### Saved payment-method listing
Version boundary: Added in 2.3.0

The Payment Module and Stripe provider support listing saved payment methods.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Payment method creation
Version boundary: Added in 2.4.0

The Payment Module supports creating payment methods.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Typed payment provider inputs and errors
Version boundary: Changed in 2.5.0

Each `IPaymentProvider` operation now takes one operation-specific input object, such as `AuthorizePaymentInput` for `authorizePayment` and `RefundPaymentInput` for `refundPayment`. The optional payment-method operations use `ListPaymentMethodsInput` and `SavePaymentMethodInput`, and providers must throw errors to propagate them to the Payment Module.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Payment provider account holders
Version boundary: Added in 2.5.0

Payment providers can implement the optional `createAccountHolder(CreateAccountHolderInput)` and `deleteAccountHolder(DeleteAccountHolderInput)` methods. The Stripe provider uses this support to create a Stripe customer for every signed-up user.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Customer payment account holders
Version boundary: Changed in 2.7.0

A customer can have account holders for multiple payment providers. Custom integrations that read `customer.account_holder` must switch to `customer.account_holders` and select the entry matching the desired `provider_id`.

```ts
const accountHolder = customer.account_holders.find(
  (holder) => holder.provider_id === providerId,
)
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Shared Stripe payment tokens
Version boundary: Added in 2.11.0

The Stripe payment provider accepts a shared payment token.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Stripe OXXO payments
Version boundary: Added in 2.12.0

The Stripe payment provider supports OXXO payments with a configurable expiration.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Payment provider ID prefix
Version boundary: Changed in 2.21.2

Payment provider IDs that already begin with `pp_` keep their existing prefix.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### Adyen off-session payments
Version boundary: Added in 2.22.3

The Adyen payment provider supports off-session charges for recurring, subscription, and deferred payments when the customer is absent from checkout.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

### Stripe provider option casing
Version boundary: unversioned, documented as of 2026-11-26

Use camelCase for Stripe provider option names.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Payment collections, sessions, and webhooks

### Payment Module fields
Version boundary: Removed in 2.3.0

Medusa removed `region_id` from Payment Collection and `cart_id`, `order_id`, and `customer_id` from Payment.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Payment session request context
Version boundary: Removed in 2.5.0

Omit `context` from the body of `POST /store/payment-collections/:id/payment-sessions`. The Payment Module now accepts only known fields in its provider context.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Payment webhook recovery
Version boundary: Changed in 2.7.0

Medusa preserves payment sessions during certain Stripe errors so the webhook can reconcile them. If cart completion fails in the payment webhook, Medusa attempts to cancel the payment.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Payment webhooks for provider auto-capture
Version boundary: Added in 2.8.0

When a capture webhook arrives and no associated Medusa payment exists, the handler attempts to authorize, create, and capture the payment in Medusa. This covers providers that capture the payment automatically.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Cart completion from payment webhooks
Version boundary: Changed in 2.12.0

Payment webhook handling skips cart completion if an order already exists for the cart.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Currency codes on payment collection updates
Version boundary: Changed in 2.14.0

Updating a payment collection preserves its currency code.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Payment session client data
Version boundary: Added in 2.22.1

An existing payment session can accept new client data after creation. This lets a payment flow attach data such as a browser fingerprint or a 3D Secure result to the same session.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Payment currency precision
Version boundary: Changed in 2.22.1

Payments are rounded to the currency's precision regardless of the server locale.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Payment cancellation and refunds

### Payments on order cancellation
Version boundary: Changed in 2.2.0

Canceling an order immediately cancels its uncaptured payments. For captured payments, Medusa attempts to refund the amount captured.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Manual order refunds
Version boundary: Added in 2.11.0

Admin can issue an ad-hoc order refund without returned items, regardless of the order's difference due. Medusa creates a corresponding order credit line, and the refund drawer can use a custom Refund Reason managed in Admin. Run the required schema migration before using the feature.

```sh
npx medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

## Pricing rules, context, and currencies

### Pricing context rule attributes
Version boundary: Changed in 2.2.0

Pricing context calculations consider only rule attributes that are present.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Sale price lists and lower prices
Version boundary: Changed in 2.3.0

A price list of type `Sale` should leave a lower applicable price in place.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Variant price preservation
Version boundary: Changed in 2.5.0

Updating a variant with prices omitted preserves its existing prices.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Workflow pricing context
Version boundary: Added in 2.7.0

Return a `StepResponse` from `hooks.setPricingContext` to override the default context for variant and shipping-option prices with attributes for custom rules. The hook is available on
`addToCartWorkflow`, `createCartsWorkflow`, `listShippingOptionsForCartWorkflow`, `refreshCartItemsWorkflow`,
`updateLineItemInCartWorkflow`, `addLineItemsToOrderWorkflow`, `updateClaimShippingMethodWorkflow`, `createOrderWorkflow`,
`updateExchangeShippingMethodWorkflow`, `createOrderEditShippingMethodWorkflow`, `updateOrderEditShippingMethodWorkflow`,
`createCompleteReturnWorkflow`, and `updateReturnShippingMethodWorkflow`.

```ts
// src/workflows/hooks/pricing-hooks.ts
import { addToCartWorkflow } from "@medusajs/medusa/core-flows"
import { StepResponse } from "@medusajs/workflows-sdk"

addToCartWorkflow.hooks.setPricingContext(() => {
  return new StepResponse({ location_id: "loca_1234" })
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Pricing rules with multiple values
Version boundary: Changed in 2.9.0

The Pricing Module calculates applicable prices for rules with multiple values.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Supported currencies
Version boundary: Added in 2.9.0

The supported currency list now includes the Pacific franc.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Customer and region in pricing hooks
Version boundary: Changed in 2.12.0

The pricing flows preserve customer and region values returned by `setPricingContext`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Currency-code normalization
Version boundary: Changed in 2.14.0

Modules and APIs now normalize currency codes consistently, including when validating and storing them. The release includes a migration that normalizes existing currency codes.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Pricing context for draft-order items
Version boundary: Changed in 2.14.0

Adding items to a draft order now uses the full pricing context.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Price list updates with explicit IDs
Version boundary: Changed in 2.22.1

Price list updates that supply explicit IDs are retained.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Price rule filter types
Version boundary: Changed in 2.22.1

The price rule filter types accept `attribute`, `value`, and `operator`.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Haitian gourde support
Version boundary: Added in 2.22.1

The Haitian gourde (`HTG`) is available in the currency utilities, Admin, and the Loyalty plugin.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Aruban florin support
Version boundary: Added in 2.22.3

The Aruban florin (`AWG`) is available in the currency utilities, Admin, and the Loyalty plugin.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Promotions and campaign budgets

### Promotion rules with empty conditions
Version boundary: Changed in 2.2.0

The promotion evaluator skips the rule condition check when the set of conditions to evaluate is empty.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Promotion statuses and defaults
Version boundary: Added in 2.3.0

Promotions can be `active`, `inactive`, or `draft`. Existing promotions become `active`, and new promotions default to `draft` unless another status is specified.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Promotion uniqueness after deletion
Version boundary: Changed in 2.6.0

Promotion uniqueness applies only to undeleted promotions.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Invalid promotion codes return HTTP 400
Version boundary: Changed in 2.9.0

The API now rejects invalid promotion codes with HTTP 400, a breaking change for storefronts that checked the cart after submitting a code. The response includes a message such as `The promotion code HELLOWORLD is invalid`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Tax-inclusive promotion adjustments
Version boundary: Changed in 2.9.0

In a tax-inclusive calculation, the promotion cap for a line item (`applicableTotal`) uses a tax-inclusive amount, matching the basis of the promotion value. The release also switches an adjustment calculation from `total` to `original_total`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Currency checks for promotion actions
Version boundary: Changed in 2.9.0

The Promotion Module checks currency when computing promotion actions.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Free shipping by shipping option type
Version boundary: Added in 2.10.0

In Admin, you can target a free-shipping promotion to specific shipping option types, such as Standard.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Per-attribute promotion budgets
Version boundary: Added in 2.11.0

Set a campaign budget's type to `USE_BY_ATTRIBUTE` and choose an `attribute` such as `customer_id` or `email`. The budget's `limit` applies separately to each attribute value, and cart completion records usage in `CampaignBudgetUsage` through the budget's `usages` relation. Admin can create and manage these budgets.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Cart-wide promotion allocation
Version boundary: Added in 2.11.0

The `once` allocation method requires `max_quantity` and applies that cap across the entire cart. It starts with the lowest-priced eligible items and proceeds until it reaches the cap. For example, use `once` with `max_quantity: 2` to apply a 20% discount to at most two eligible items.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Usage limits on individual promotions
Version boundary: Added in 2.12.0

Set a usage limit directly on a promotion to cap its total redemptions. This limit is available in addition to the campaign-level limits.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Promotion metadata
Version boundary: Added in 2.12.0

The promotion model includes a `metadata` column.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Promotion carryover on exchanges
Version boundary: Added in 2.12.0

When creating an exchange, opt in with **Carry over promotions** to apply the original order's promotions to the outbound items.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Fixed discounts in buy-get promotions
Version boundary: Changed in 2.14.0

Buy-get promotions now handle the fixed discount type.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Promotion codes in the JavaScript SDK
Version boundary: Added in 2.14.0

The JavaScript SDK provides methods for managing promotion codes.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Buy-get promotion ranking
Version boundary: Changed in 2.22.1

Buy-get promotions rank eligible items by unit price.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Buy-get promotion tax treatment
Version boundary: Changed in 2.22.1

Buy-get promotions honor `is_tax_inclusive` when calculating discounts.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Campaign spend budgets by attribute
Version boundary: Changed in 2.22.1

Medusa enforces `spend_by_attribute` campaign budgets and tracks spend for each attribute value.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Shipping promotions on draft order edits
Version boundary: Changed in 2.23.1

Draft order edits apply eligible shipping promotions.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Missing attributes in automatic promotion rules
Version boundary: Changed in 2.23.1

For automatic promotions, a missing attribute can satisfy an `ne` rule.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Loyalty, store credit, and gift cards

### Open-source Loyalty plugin
Version boundary: Added in 2.14.0

The Loyalty plugin, previously available only on Medusa Cloud, provides gift cards and account credits. To enable it, install it manually, add it to `plugins` in `medusa-config.ts`, and run migrations to create its tables.

```bash
yarn add @medusajs/loyalty-plugin
```

```ts
import { defineConfig } from "@medusajs/framework/utils"

module.exports = defineConfig({
  plugins: [{ resolve: "@medusajs/loyalty-plugin", options: {} }],
})
```

```bash
npx medusa db:migrate
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Store credit account management in Admin
Version boundary: Added in 2.21.1

With the Loyalty plugin, merchants can debit a store credit account in Admin and create an account directly from the customer's details page.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Store credit payment eligibility
Version boundary: Changed in 2.21.1

The store credit payment option is disabled for guests and when there is no outstanding amount.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Comma decimals for gift card values
Version boundary: Changed in 2.23.1

The Loyalty plugin accepts a comma as the decimal separator when creating gift cards.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>
