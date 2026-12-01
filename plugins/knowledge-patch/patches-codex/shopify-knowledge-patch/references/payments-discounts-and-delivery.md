# Payments, Discounts, and Delivery

## Discount queries and purchase types

### Automatic discount query removal

*Attribution: `2026-09-shopify-release-notes`.*

Admin GraphQL `2027-01` removes `automaticDiscounts`, `DiscountAutomaticConnection`, and `DiscountAutomaticEdge`. Use `discountNodes` with `method:automatic` and move discount fragments into `nodes.discount`. `automaticDiscountNodes` is also deprecated. [Release note](https://shopify.dev/changelog/automaticdiscounts-query-is-removed-in-api-version-2027-01)

```graphql
query {
  discountNodes(first: 10, query: "method:automatic") {
    nodes {
      discount {
        ... on DiscountAutomaticBxgy { title status }
      }
    }
  }
}
```

### Nullable automatic discount requirements

*Attribution: `api-contract-2025-current`.*

In `2025-01`, `DiscountAutomaticBasic.minimumRequirement` and `DiscountAutomaticFreeShipping.minimumRequirement` can return `null` because merchants can create these discounts without a minimum purchase.

### App discount purchase types, defaults, and enforcement

*Attribution: `api-contract-2025-current`.*

In `2025-01`, `DiscountCodeAppInput` accepts `appliesOnOneTimePurchase`, `appliesOnSubscription`, and `recurringCycleLimit`. Set at least one purchase-type flag to true to avoid `APPLIES_ON_ONE_TIME_PURCHASE_AND_SUBSCRIPTION_BOTH_FALSE`.

*Attribution: `developer-api-changelog`.*

Purchase-type filtering is enforced for app discounts. `appliesOnSubscription` now defaults to `true` for app discount inputs, so explicitly supply `false` when a discount should exclude subscriptions. [Enforcement](https://shopify.dev/changelog/purchase-type-filtering-now-enforced-for-app-discounts) · [Default](https://shopify.dev/changelog/default-value-of-appliesonsubscription-changed-to-true-for-app-discount-inputs)

### Discount lookup by code

*Attribution: `api-contract-2025-current`.*

In `2025-01`, use the `code` search filter on `discountNodes` to find discounts by their associated codes. The filter excludes bulk discounts.

### Market-targeted discounts

*Attribution: `developer-api-changelog`.*

Admin GraphQL can target discounts to specific markets. [Release note](https://shopify.dev/changelog/target-discounts-to-specific-markets)

### Multiple product discounts on one cart line

*Attribution: `developer-api-changelog`.*

A single cart line can receive several product discounts. Preserve all applicable discounts when displaying or reconciling line-level discounts. [Release note](https://shopify.dev/changelog/multiple-product-discounts-can-apply-on-a-single-cart-line)

## POS discount amounts and bundle allocations

### POS fixed-amount discounts: rounding and API inputs

*Attribution: `11.5`.*

POS 11.5 applies custom fixed-amount line-item discounts per unit, so rounding can change the total discount. For example, a $5.00 discount across three units becomes $1.67 per unit, totaling $5.01.

POS UI extensions on API version `2026-04` or earlier should pass the total line discount to Cart API methods `setLineItemDiscount` and `bulkSetLineItemDiscounts` when using `FixedAmount`. POS converts the amount automatically.

*Attribution: `developer-api-changelog`.*

Starting with POS UI Extensions API `2026-07`, pass the per-unit amount for a `FixedAmount` line-item discount to `setLineItemDiscount` or `bulkSetLineItemDiscounts`. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-07-uses-per-unit-fixed-amount-line-item-discounts)

### POS percentage discount amounts

*Attribution: `2026-10-shopify-release-notes-1`.*

POS 11.15 returns the percentage in `Discount.amount` for `type: 'Percentage'` on every POS extension API version. A 25% discount on $200 returns `25` in 11.15 and `50` through 11.14. Branch on `Discount.type` so percentage-based discount codes exposed as `Code` follow the code path. [Release note](https://shopify.dev/changelog/pos-ui-extensions-now-return-percentage-values-for-percentage-discounts)

### POS bundle component discount allocations

*Attribution: `developer-api-changelog`.*

POS UI Extensions API `2026-07` exposes discount allocations on individual bundle components, allowing extensions to account for discounts at the component level. [Release note](https://shopify.dev/changelog/pos-ui-extensions-2026-07-adds-discount-allocations-to-bundle-components)

## Payment methods, authentication, and transactions

### Remote customer payment methods

*Attribution: `api-contract-2025-current`.*

Admin GraphQL `2025-01` hid `customerPaymentMethodRemoteCreditCardCreate` from the public schema and made `stripePaymentMethodId` required on the old mutation. The migration deadline was January 2026. Use `customerPaymentMethodRemoteCreate`.

### Vaulting verification and 3DS

*Attribution: `api-contract-2025-current`.*

In Payments Apps API `2025-01`, vaulting extensions use `verificationSessionRedirect` when verification requires 3DS, replacing the deprecated `REQUIRED_3DS_CHALLENGE` reason, and pass `authentication` to `verificationSessionResolve` or `verificationSessionReject` afterward. The resolve mutation also accepts card details such as `billingAddress` and `cardHolderName` in `paymentDetails.card`.

### Card deposit authentication

*Attribution: `developer-api-changelog`.*

Requests to the card deposit endpoint now require an mTLS client certificate. [Release note](https://shopify.dev/changelog/card-deposit-endpoint-now-requires-mtls-certificate)

### Optional surnames in B2B payment sessions

*Attribution: `2026-09-shopify-release-notes`.*

Accept B2B Payments Apps API session requests that omit `family_name` in `shipping_address` or `billing_address`. [Release note](https://shopify.dev/changelog/family_name-is-optional-for-b2b-orders-in-payments-apps-api-requests)

### Payment balance transaction currency conversions

*Attribution: `2026-09-shopify-release-notes`.*

Handle `CURRENCY_CONVERSION` in `ShopifyPaymentsTransactionType` on Admin GraphQL `2026-10`. [Release note](https://shopify.dev/changelog/shopify-payments-balance-transaction-graphql-type-supports-currency-conversion-type)

### Trusted vault signal for credit card requests

*Attribution: `2026-10-shopify-release-notes-2`.*

With Payments Apps API `2027-01` and app-level enablement, read `payment_method.data.trusted_vault_origin` on credit card payment and verification requests, alongside the encrypted card details or `payment_instrument`. Treat a missing CVV as valid for the CVV check when the field is true, and apply the existing CVV rules when it is false or absent. Keep fraud checks, 3-D Secure, and validation of any supplied CVV. [Release note](https://shopify.dev/changelog/new-trusted-vault-origin-signal-in-payments-apps-api)

### Subscription payment method retries

*Attribution: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, `CustomerPaymentMethod.revokedReason` returns `RETRY_DECLINED` when the processor blocks further attempts and the customer needs a different payment method. Earlier versions return `TOO_MANY_CONSECUTIVE_FAILURES` for these revocations, so query the field on `2027-01` after a `customer_payment_methods/revoke` webhook to tell the two reasons apart. [Release note](https://shopify.dev/changelog/retry_declined-added-to-customerpaymentmethodrevocationreason)

## Gift cards and store credit transactions

### Gift cards in local currencies

*Attribution: `developer-api-changelog`.*

Admin GraphQL supports local-currency gift cards. Preserve the gift card's currency when displaying or reconciling monetary amounts. [Release note](https://shopify.dev/changelog/gift-card-local-currency-support)

### Gift card cash-out transactions

*Attribution: `developer-api-changelog`.*

Admin GraphQL can resolve `GiftCardCashOutTransaction` from `GiftCardTransaction`. Handle that concrete type when processing gift card transaction history. [Release note](https://shopify.dev/changelog/giftcardcashouttransaction-now-resolvable-from-giftcardtransaction)

### Read-only gift card line item links

*Attribution: `2026-10-shopify-release-notes-2`.*

In REST Admin API `2027-01`, remove `line_item_id` from Gift Card create and update payloads. Writes silently ignore the field, and responses continue to expose the stored line item association. [Release note](https://shopify.dev/changelog/rest-gift-card-line_item_id-will-become-read-only-in-api-version-2027-01)

### Merchant notes on store credit

*Attribution: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, pass an optional merchant-only `note` to `storeCreditAccountCredit` or `storeCreditAccountDebit` at creation. Read `StoreCreditAccountTransaction.note` on credits, debits, and debit reversals (expirations return `null`), and handle `NOTE_TOO_LONG` for notes over 5,000 characters, which prevents the transaction from being created. [Release note](https://shopify.dev/changelog/merchant-notes-on-store-credit-transactions)

## Tax calculation, identifiers, and custom items

### Return shipping fee taxes

*Attribution: `2026-10-shopify-release-notes-1`.*

Admin GraphQL `2026-10` exposes the estimated tax at `CalculatedReturnShippingFee.taxAmountSet` via `returnCalculate` and the charged tax at `ReturnShippingFee.finalizedTaxAmountSet`. Both are `MoneyBag` amounts and are zero when the fee is tax-free. The finalized amount is null until processing. Tax calculation for return shipping fees starts October 23, 2026 for US-bound orders on stores using Shopify Tax or Tax Platform. [Release note](https://shopify.dev/changelog/new-return-shipping-fee-tax-fields)

### Global IDs in third-party tax payloads

*Attribution: `2026-10-shopify-release-notes-1`.*

Starting in `2027-01`, parse customer, company, company location, product, and variant IDs in calculation requests and entity IDs inside tax webhook `summary` as GID strings. For example, `summary.agreements[].sales[].line_item_id` can be `"gid://shopify/LineItem/76"`. Webhook top-level `admin_graphql_api_id`, `shop_admin_graphql_api_id`, and `order_admin_graphql_api_id` provide GIDs alongside numeric `id`, `shop_id`, and `order_id`. [Release note](https://shopify.dev/changelog/tax-webhook-summary-and-calculation-requests-now-use-global-ids)

### Managed tax defaults for US markets

*Attribution: `2026-10-shopify-release-notes-2`.*

Across Admin GraphQL versions, Shopify Tax managed mode validates supplied `currencySettings` and `priceInclusions` on `marketCreate` and `marketUpdate` for merchant-managed, non-retail markets that include the US. Omit settings your app does not manage, or use `baseCurrency: USD`, `localCurrencies: false`, and `ADD_TAXES_AT_CHECKOUT` for US-only markets, and `localCurrencies: true` with `INCLUDES_TAXES_IN_PRICE_BASED_ON_COUNTRY` for multinational markets that include the US. Handle `UNSUPPORTED_CURRENCY` for currency errors and `INCOMPATIBLE_CONFIGURATION` for tax display errors (`GENERIC_ERROR` before `2026-07`). [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

### Tax categories for custom line items

*Attribution: `2026-10-shopify-release-notes-2`.*

In Admin GraphQL `2027-01`, replace the deprecated `taxable` write on `DraftOrderLineItemInput` and `orderEditAddCustomItem` with `productCategoryId` from `taxonomy.categories`. Read it back as `productCategory` on `DraftOrderLineItem`, `CalculatedDraftOrderLineItem`, or `CalculatedLineItem`. In managed mode, every API version ignores `taxable` on custom lines and applies the standard rate to uncategorized lines. Outside managed mode, an explicit `taxable: false` takes precedence. [Release note](https://shopify.dev/changelog/managed-mode-for-shopify-tax-is-released)

## Delivery promises and shipping profiles

### Delivery-promise settings

*Attribution: `api-contract-2025-current`.*

In `2025-01`, query `deliveryPromiseSettings`, update participants with `deliveryPromiseParticipantsUpdate`, and subscribe to `delivery_promise_settings/update` for setting changes.

### Market-driven shipping preview

*Attribution: `developer-api-changelog`.*

The market-driven shipping preview has its own Admin API. Merchant-owned delivery profile APIs are deprecated for market-driven shipping, so use the new API when integrating with the preview. [Admin API](https://shopify.dev/changelog/market-driven-delivery-profiles-admin-api) · [Delivery profile deprecation](https://shopify.dev/changelog/merchant-owned-delivery-profile-apis-are-deprecated-for-market-driven-shipping)

### App-owned delivery profiles

*Attribution: `developer-api-changelog`.*

Admin GraphQL supports app-owned delivery profiles that cover all shippable items. [Release note](https://shopify.dev/changelog/admin-graphql-api-now-supports-app-owned-delivery-profiles-that-cover-all-shippable-items)

### Carrier service profile assignment

*Attribution: `developer-api-changelog`.*

Carrier services are no longer added automatically to the default shipping profile. Update setup flows that rely on automatic assignment. [Release note](https://shopify.dev/changelog/carrier-services-will-no-longer-be-automatically-added-to-the-default-shipping-profile)

## App subscriptions and pricing

### Partner API subscription cancellation

*Attribution: `developer-api-changelog`.*

Use `appSubscriptionCancel` in the Partner API to cancel an app subscription. [Release note](https://shopify.dev/changelog/new-appsubscriptioncancel-mutation-in-the-partner-api)

### Migrating Billing API subscriptions to App Pricing

*Attribution: `2026-09-shopify-release-notes`.*

Use the Partner Dashboard to map and migrate simple subscriptions to App Pricing, or `shopify app subscription-migrations` to list status, schedule bulk moves for usage-based or private plans and price adjustments, and cancel pending moves scheduled through either interface. Subscriptions move at the start of the next billing cycle without new merchant approval. [Release note](https://shopify.dev/changelog/move-existing-subscriptions-to-shopify-app-pricing)

### Public plan feature requirements

*Attribution: `2026-10-shopify-release-notes-2`.*

In the App Pricing public plan editor, use **Store requirements** to require all-page checkout UI extensions and branding customizations, direct company catalogs for B2B, or both. The platform checks eligibility at plan selection and charge approval, and existing subscriptions retain the plan until canceled. [Release note](https://shopify.dev/changelog/plan-feature-targeting)
