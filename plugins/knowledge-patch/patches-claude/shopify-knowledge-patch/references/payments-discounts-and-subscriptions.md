# Payments, Discounts, and Subscriptions

## Discount queries and purchase types

### Automatic discount query removal

*Source: `2026-09-shopify-release-notes`.*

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

*Source: `api-contract-2025-current`.*

In `2025-01`, `DiscountAutomaticBasic.minimumRequirement` and `DiscountAutomaticFreeShipping.minimumRequirement` can return `null` because merchants can create these discounts without a minimum purchase.

### App discount purchase types

*Source: `api-contract-2025-current`.*

In `2025-01`, `DiscountCodeAppInput` accepts `appliesOnOneTimePurchase`, `appliesOnSubscription`, and `recurringCycleLimit`. Set at least one purchase-type flag to true to avoid `APPLIES_ON_ONE_TIME_PURCHASE_AND_SUBSCRIPTION_BOTH_FALSE`.

### App discount purchase-type enforcement

*Source: `developer-api-changelog`.*

Purchase-type filtering is enforced for app discounts. `appliesOnSubscription` now defaults to `true` for app discount inputs, so explicitly supply `false` when a discount should exclude subscriptions. [Enforcement](https://shopify.dev/changelog/purchase-type-filtering-now-enforced-for-app-discounts) · [Default](https://shopify.dev/changelog/default-value-of-appliesonsubscription-changed-to-true-for-app-discount-inputs)

### Discount lookup by code

*Source: `api-contract-2025-current`.*

In `2025-01`, use the `code` search filter on `discountNodes` to find discounts by their associated codes. The filter excludes bulk discounts.

### Market-targeted discounts

*Source: `developer-api-changelog`.*

Admin GraphQL can target discounts to specific markets. [Release note](https://shopify.dev/changelog/target-discounts-to-specific-markets)

### Multiple product discounts on one cart line

*Source: `developer-api-changelog`.*

A single cart line can receive several product discounts. Preserve all applicable discounts when displaying or reconciling line-level discounts. [Release note](https://shopify.dev/changelog/multiple-product-discounts-can-apply-on-a-single-cart-line)

## Rollout reach and application results

### Discounts in Rollouts

*Source: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, read the discount's `rollouts` connection and combine schedule, effective traffic allocation, treatment splits, and activation or expiration changes with `startsAt` and `endsAt`. Activation at 100% effective traffic applies across eligible sales channels, while partial-traffic activation applies only to the Online Store. Earlier API versions hide active discounts that may reach only some buyers, as well as discounts whose status differs from what their native dates imply. [Release note](https://shopify.dev/changelog/discounts-can-now-be-included-in-rollouts)

### Rollout queries and webhooks

*Source: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, request `read_rollouts` for root `rollouts` and `rollout(id:)` queries, plus the relevant scopes for underlying resources. Use `effectiveTrafficAllocation` and treatment splits to determine current reach, and refetch after lifecycle, allocation, or resource-change webhooks. [Release note](https://shopify.dev/changelog/read_rollouts)

### Per-change rollout application results

*Source: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, select `applyResult { status completedAt errorCode }` on `RolloutChange` to see whether the latest attempt to make the treatment's change permanent is `IN_PROGRESS`, `SUCCESS`, or `FAILURE`. Treat `null` as no attempt yet or, for online tokens, as possible lack of staff read access to the changed resource. [Release note](https://shopify.dev/changelog/rolloutchange-now-includes-applyresult)

## Payment methods, vaulting, and tax payloads

### Remote customer payment methods

*Source: `api-contract-2025-current`.*

Admin GraphQL `2025-01` hid `customerPaymentMethodRemoteCreditCardCreate` from the public schema and made `stripePaymentMethodId` required on the old mutation. The migration deadline was January 2026. Use `customerPaymentMethodRemoteCreate`.

### Vaulting verification and 3DS

*Source: `api-contract-2025-current`.*

In Payments Apps API `2025-01`, vaulting extensions use `verificationSessionRedirect` when verification requires 3DS, replacing the deprecated `REQUIRED_3DS_CHALLENGE` reason, and pass `authentication` to `verificationSessionResolve` or `verificationSessionReject` afterward. The resolve mutation also accepts card details such as `billingAddress` and `cardHolderName` in `paymentDetails.card`.

### Trusted vault signal for credit card requests

*Source: `2026-10-shopify-release-notes-2`.*

With Payments Apps API `2027-01` and app-level enablement, read `payment_method.data.trusted_vault_origin` on credit card payment and verification requests, alongside the encrypted card details or `payment_instrument`. Treat a missing CVV as valid for the CVV check when the field is true, and apply the existing CVV rules when it is false or absent. Keep fraud checks, 3-D Secure, and validation of any supplied CVV. [Release note](https://shopify.dev/changelog/new-trusted-vault-origin-signal-in-payments-apps-api)

### Card deposit authentication

*Source: `developer-api-changelog`.*

Requests to the card deposit endpoint now require an mTLS client certificate. [Release note](https://shopify.dev/changelog/card-deposit-endpoint-now-requires-mtls-certificate)

### Optional surnames in B2B payment sessions

*Source: `2026-09-shopify-release-notes`.*

Accept B2B Payments Apps API session requests that omit `family_name` in `shipping_address` or `billing_address`. [Release note](https://shopify.dev/changelog/family_name-is-optional-for-b2b-orders-in-payments-apps-api-requests)

### Payment balance transaction currency conversions

*Source: `2026-09-shopify-release-notes`.*

Handle `CURRENCY_CONVERSION` in `ShopifyPaymentsTransactionType` on Admin GraphQL `2026-10`. [Release note](https://shopify.dev/changelog/shopify-payments-balance-transaction-graphql-type-supports-currency-conversion-type)

### Global IDs in third-party tax payloads

*Source: `2026-10-shopify-release-notes-1`.*

Starting in `2027-01`, parse customer, company, company location, product, and variant IDs in calculation requests and entity IDs inside tax webhook `summary` as GID strings. For example, `summary.agreements[].sales[].line_item_id` can be `"gid://shopify/LineItem/76"`. Webhook top-level `admin_graphql_api_id`, `shop_admin_graphql_api_id`, and `order_admin_graphql_api_id` provide GIDs alongside numeric `id`, `shop_id`, and `order_id`. [Release note](https://shopify.dev/changelog/tax-webhook-summary-and-calculation-requests-now-use-global-ids)

## Subscription contracts and renewal payments

### Subscription contract calculations

*Source: `developer-api-changelog`, `2026-10-shopify-release-notes-1`.*

`SubscriptionContractCalculation` is available through Admin GraphQL early access. [Release note](https://shopify.dev/changelog/subscription-contract-calculation-api-now-available-in-early-access)

In Admin GraphQL `2026-10`, move subscription edits that need checkout Functions from `SubscriptionDraft` to `SubscriptionContractCalculation`. Calculations run cart transforms and delivery customizations and preview totals, delivery options, and warnings before saving. [Release note](https://shopify.dev/changelog/new-subscriptioncontractcalculation-api-for-subscription-management)

### Subscription mutation actors

*Source: `developer-api-changelog`.*

Subscription contract and billing attempt mutations expose an `actor` field. [Release note](https://shopify.dev/changelog/add-actor-field-to-subscription-contract-and-billing-attempt-mutations)

### Subscription payment method retries

*Source: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, `CustomerPaymentMethod.revokedReason` returns `RETRY_DECLINED` when the processor blocks further attempts and the customer needs a different payment method. Earlier versions return `TOO_MANY_CONSECUTIVE_FAILURES` for these revocations, so query the field on `2027-01` after a `customer_payment_methods/revoke` webhook to tell the two reasons apart. [Release note](https://shopify.dev/changelog/retry_declined-added-to-customerpaymentmethodrevocationreason)

### Store credit for subscription renewals

*Source: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, set `paymentConfiguration: {allowStoreCredit: true}` on the recurring selling plan billing policy or through subscription draft or contract calculation inputs to use store credit first on renewals after buyer opt-in at checkout, then charge the remainder to the saved payment method. The setting defaults to `false` and is read-only at `SubscriptionContract.paymentConfiguration.allowStoreCredit` in Customer Account API `2027-01`. A contract must have at least one line, and each line must have either no selling plan or a recurring plan that allows credit, so handle `INVALID` in calculations and on draft commit and verify the calculated value before committing. [Release note](https://shopify.dev/changelog/subscriptions-now-support-store-credit-with-allowstorecredit)

## Gift cards and store credit transactions

### Gift cards in local currencies

*Source: `developer-api-changelog`.*

Admin GraphQL supports local-currency gift cards. Preserve the gift card's currency when displaying or reconciling monetary amounts. [Release note](https://shopify.dev/changelog/gift-card-local-currency-support)

### Gift card cash-out transactions

*Source: `developer-api-changelog`.*

Admin GraphQL can resolve `GiftCardCashOutTransaction` from `GiftCardTransaction`. Handle that concrete type when processing gift card transaction history. [Release note](https://shopify.dev/changelog/giftcardcashouttransaction-now-resolvable-from-giftcardtransaction)

### Read-only gift card line item links

*Source: `2026-10-shopify-release-notes-2`.*

In REST Admin API `2027-01`, remove `line_item_id` from Gift Card create and update payloads. Writes silently ignore the field, and responses continue to expose the stored line item association. [Release note](https://shopify.dev/changelog/rest-gift-card-line_item_id-will-become-read-only-in-api-version-2027-01)

### Merchant notes on store credit

*Source: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, pass an optional merchant-only `note` to `storeCreditAccountCredit` or `storeCreditAccountDebit` at creation. Read `StoreCreditAccountTransaction.note` on credits, debits, and debit reversals (expirations return `null`), and handle `NOTE_TOO_LONG` for notes over 5,000 characters, which prevents the transaction from being created. [Release note](https://shopify.dev/changelog/merchant-notes-on-store-credit-transactions)
