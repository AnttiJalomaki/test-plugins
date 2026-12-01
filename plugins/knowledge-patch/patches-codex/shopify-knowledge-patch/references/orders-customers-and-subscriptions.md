# Orders, Customers, and Subscriptions

## Draft order schema, pricing, and discounts

### Draft-order line-item weight

*Attribution: `2026-07`.*

Admin GraphQL removes `DraftOrderLineItem.grams` in `2026-07`, and queries that still select it will error once `2026-04` becomes unsupported. Replace `grams` with `weight { value unit }` and use the returned unit to interpret the value.

```graphql
query {
  draftOrder(id: "gid://shopify/DraftOrder/1") {
    lineItems(first: 5) {
      nodes {
        weight {
          value
          unit
        }
      }
    }
  }
}
```

### Draft-order discount warning field removal

*Attribution: `2026-10`.*

Admin GraphQL API `2026-10` removes `DraftOrderDiscountNotAppliedWarning.priceRule` and drops the legacy `PriceRule` object and related types from the public schema (older supported versions expose `priceRule` until end of life). Before upgrading, update warning selections in mutations such as `draftOrderCalculate`, `draftOrderCreate`, and `draftOrderUpdate` to replace `priceRule.title` with `discountTitle` and codes from `priceRule.discountCodes` with `discountCode`.

```graphql
... on DraftOrderDiscountNotAppliedWarning {
  discountTitle
  discountCode
}
```

### Draft-order variant price overrides

*Attribution: `api-contract-2025-current`.*

Set `DraftOrderLineItemInput.priceOverride` in `2025-01` to replace the variant's catalog price for the draft, and account for currency conversion. Bundles and their components exclude overrides, and adding a line to a bundle clears its override.

### Draft order deposits

*Attribution: `developer-api-changelog`.*

Admin GraphQL and Customer Account GraphQL expose draft order deposit fields, so both back-office and customer-facing integrations can read deposit information. [Release note](https://shopify.dev/changelog/draft-order-deposit-fields-now-available-in-the-admin-and-customer-account-graphql-apis)

### Customer Account draft order discounts

*Attribution: `developer-api-changelog`.*

The Customer Account API exposes draft order discount applications and deprecates `DraftOrderLineItem.discountedUnitPrice`. Read the applications for discount details and update selections that depend on the deprecated unit price. [Discount applications](https://shopify.dev/changelog/discount-application-information-now-available-for-draft-orders-on-the-customer-account-api) · [Unit price deprecation](https://shopify.dev/changelog/discountedunitprice-on-draftorderlineitem-customer-account-api-deprecation)

### Selling plans on draft orders

*Attribution: `2026-10-shopify-release-notes-2`.*

In Admin GraphQL `2027-01`, pass `sellingPlanId` on variant lines in `draftOrderCalculate`, `draftOrderCreate`, and `draftOrderUpdate`, then select `sellingPlanApplication { sellingPlanId name }` on the calculated or saved lines. Use recurring or prepaid subscription plans on non-B2B drafts without line price overrides, and use `draftOrderInvoiceSend` for checkout because `draftOrderComplete` returns a user error for these drafts. [Release note](https://shopify.dev/changelog/add-selling-plans-to-draft-order-line-items-with-the-admin-graphql-api)

### Staff permission to add draft order discounts

*Attribution: `2026-11-shopify-release-notes`.*

Across supported Admin API versions, `draftOrderCreate` and `draftOrderUpdate` require `apply_discounts_to_draft_orders` when acting as staff to add a code in `discountCodes` or turn on `acceptAutomaticDiscounts`, with staff retaining the ability to keep or remove existing discounts and offline calls exempt from the staff check. A refusal leaves the draft unsaved, returns `draftOrder: null`, and puts the rejected fields in `userErrors` (with an `input` prefix on update). [Release note](https://shopify.dev/changelog/draft-order-discount-permission)

## Order creation, line data, and reconciliation

### Customer upsert during order creation

*Attribution: `api-contract-2025-current`.*

Admin GraphQL `2025-01` accepts `order.customer.toUpsert` on `orderCreate` to create or update a customer and associate it with the order in one mutation.

### Multiple tracking numbers at order creation

*Attribution: `developer-api-changelog`.*

`orderCreate` accepts multiple tracking numbers per fulfillment, so an imported fulfillment can retain tracking for several packages. [Release note](https://shopify.dev/changelog/order-create-fulfillment-tracking-numbers)

### Variant custom IDs in order creation

*Attribution: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, `orderCreate` line items can use `variantIdentifier` with exactly one of a variant GID in `id` or a `customId` backed by a readable variant metafield of type `id` (`namespace` defaults to the app-reserved namespace). Combining `variantIdentifier` with `variantId` or `productId` yields `INVALID`, and an unmatched identifier yields `VARIANT_IDENTIFIER_NOT_FOUND` and prevents order creation. [Release note](https://shopify.dev/changelog/ordercreate-line-items-support-custom-ids)

```graphql
mutation {
  orderCreate(order: {
    lineItems: [{
      variantIdentifier: {
        customId: {namespace: "custom", key: "listing_id", value: "LST-10045"}
      }
      quantity: 1
    }]
  }) {
    order { id }
    userErrors { field message code }
  }
}
```

### Bundle grouping

*Attribution: `api-contract-2025-current`.*

In `2025-01`, use `AbandonedCheckoutLineItem.components` for abandoned-checkout bundles and `LineItem.group` for order line items. The `orders/create` webhook exposes `line_items[].sales_line_item_group_id` on bundle members.

### Cart and checkout tokens on orders

*Attribution: `developer-api-changelog`.*

Select `Order.cartToken` and `Order.checkoutToken` in Admin GraphQL to correlate an order with its cart and checkout. [Cart token](https://shopify.dev/changelog/new-field-carttoken-added-to-the-order-graphql-admin-api) · [Checkout token](https://shopify.dev/changelog/new-checkouttoken-field-added-to-the-order-object)

### Sales channel order attribution

*Attribution: `developer-api-changelog`.*

Attribution definitions configured by sales channel apps are available in order channel filters. [Release note](https://shopify.dev/changelog/order-attribution-definitions-are-available-in-order-channel-filters)

### Order line price after discounts and before taxes

*Attribution: `developer-api-changelog`.*

Read `LineItem.priceAfterAllDiscountsBeforeTaxesSet` for the order line's pre-tax price after all discounts. [Release note](https://shopify.dev/changelog/lineitem-priceafteralldiscountsbeforetaxesset-field-now-available)

### Unsettled totals with pending captures

*Attribution: `developer-api-changelog`.*

The Admin GraphQL calculation of `totalUnsettledSet` changed for pending captures. Update reconciliation logic that expects the previous balance while a capture is pending. [Release note](https://shopify.dev/changelog/totalunsettledset-calculation-fixed-for-pending-captures)

### Tax recalculation on address changes

*Attribution: `developer-api-changelog`.*

Starting in Admin GraphQL `2026-10`, updating an order's shipping address recalculates taxes. Refresh the order's financial data after the update. [Release note](https://shopify.dev/changelog/updating-an-orders-shipping-address-returns-accurate-financial-data)

## Order cancellation, exchanges, and buyer edit requests

### Asynchronous order cancellation results

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, select `orderCancel.jobResult` (`OrderCancelJobResult`) to handle the asynchronous cancellation's status, errors, and affected order. [Release note](https://shopify.dev/changelog/the-ordercancel-mutation-now-returns-a-structured-jobresult)

### Exchange line metadata

*Attribution: `developer-api-changelog`.*

In Admin GraphQL `2026-10`, select `productId`, `title`, `variantSku`, and `variantTitle` directly on `ExchangeLineItem` for exchange displays and exports. [Schema](https://shopify.dev/docs/api/admin-graphql/2026-10/objects/ExchangeLineItem#fields)

### Buyer-requested order edits

*Attribution: `2026-10-shopify-release-notes-1`.*

In `2026-10`, model requests to remove unfulfilled items as `RequestedOrderEdit` records. Admin GraphQL has `requestedOrderEditCalculate`, `requestedOrderEditCreate`, `requestedOrderEditResolve`, and `requestedOrderEditDecline`, with `read_orders` for queries and `write_orders` for mutations. Find pending requests with the `requested_order_edit_status` order filter and display them using `Order.requestedOrderEdits` and `Order.displayRequestedEditStatus`.

The Customer Account API exposes `requestedOrderEditCalculate` and `orderRequestEdit` with optional `@idempotent` support on the mutation. Subscribe to `requested_order_edit/created`, `requested_order_edit/resolved`, and `requested_order_edit/declined` to receive status, `order_id`, and line item changes with resolved quantities. [Release note](https://shopify.dev/changelog/new-apis-for-buyer-requested-order-edits)

## Customer addresses, consent, identity, and data erasure

### Customer Account address country codes

*Attribution: `2026-09-shopify-release-notes`.*

In Customer Account API `2026-10`, use the `CountryCode` enum on `CustomerAddressInput.countryCode` and `CustomerAddress.countryCode` for two-letter codes such as `US`. When both input fields are supplied, `countryCode` takes precedence over the deprecated `territoryCode`. [Release note](https://shopify.dev/changelog/customer-address-apis-now-support-countrycode)

### WhatsApp marketing consent

*Attribution: `developer-api-changelog`.*

Admin and Customer Account APIs support WhatsApp marketing consent. Account for it when synchronizing channel-specific consent. [Release note](https://shopify.dev/changelog/whatsapp-marketing-consent-now-available)

### Structured SMS consent

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, migrate deprecated flat SMS consent selections on `CustomerPhoneNumber` to `smsMarketingConsent`, which uses the same structured consent model as WhatsApp. [Release note](https://shopify.dev/changelog/sms-marketing-consent-now-available-on-the-customerphonenumber-object)

### Customer segment function syntax

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, use `MATCHES` and `NOT MATCHES` for segment functions, with comparison operators inside the argument list. Replace deprecated named dates `12_months_ago`, `90_days_ago`, `30_days_ago`, and `7_days_ago` with `-12m`, `-90d`, `-30d`, and `-7d`. [Release note](https://shopify.dev/changelog/updated-function-syntax-on-the-segment-query-language)

```text
shopify_email.opened NOT MATCHES ()
products_purchased MATCHES (quantity > 5)
```

### Unlink customer identity provider subjects

*Attribution: `2026-10-shopify-release-notes-2`.*

In Admin GraphQL `2027-01` with `write_customers`, call `identityProviderSubjectDelete` with the customer’s ID as `customerId` and the subject ID from `Customer.identityProviderSubjects` as `id`. This signs the customer out of all existing sessions and the next sign-in through the provider links the subject again. [Release note](https://shopify.dev/changelog/unlink-a-customers-identity-provider-subject-with-the-admin-graphql-api)

### First customer account sign-in

*Attribution: `2026-10-shopify-release-notes-2`.*

The first sign-in through any supported method sets `Customer.state` to `ENABLED`, emits `customers/enable` and `customers/update`, and makes Liquid `customer.has_account` true. The one-time backfill for customers who signed in between May 27, 2024 and the rollout emitted no webhooks and may have left `updated_at` unchanged, so reconcile it by querying `Customer.state` directly. [Release note](https://shopify.dev/changelog/first-sign-ins-to-new-customer-accounts-now-set-customer-state-and-send-customers-enable)

### Customer data erasure timing

*Attribution: `2026-11-shopify-release-notes`.*

Since November 10, customer erasure requests are processed five days after submission regardless of the most recent order date. Requests for recipients of scheduled gift cards stay pending until the gift card is delivered. [Release note](https://shopify.dev/changelog/updated-handling-of-customer-data-erasure-requests)

### Rich Authorization Requests in Shop lead capture

*Attribution: `2026-10-shopify-release-notes-2`.*

Pass a serialized JSON array as `attributes.authorizationDetails` to collect missing profile fields and mark them required or optional. In `onComplete`, exchange `shopConsentToken` on your server with `fetchTokensForUser` when present, and handle a missing token on declined authorization and `null` values for skipped fields. Check `customerUpdateErrors` for store-record update failures and handle `invalid_authorization_details` in `onError` for malformed JSON. [Release note](https://shopify.dev/changelog/shop-sdk-lead-capture-now-supports-rich-authorization-requests)

```js
const attributes = {
  authorizationDetails: JSON.stringify([
    {
      type: "urn:shopify:shop_app:data-sharing:v1",
      datatypes: [
        {name: "phone_number", required: true},
        {name: "birthdate", required: false},
      ],
    },
  ]),
};
```

## Business entities and B2B access

### Business entities and legal entity identifiers

*Attribution: `api-contract-2025-current`.*

In `2025-01`, use Admin GraphQL `businessEntities` to list the shop's enabled legal entities. REST order records and order webhook payloads include business entity identifiers.

*Attribution: `developer-api-changelog`.*

Select `BusinessEntity.legalEntityId` to read the legal entity identifier directly from an Admin GraphQL business entity. [Release note](https://shopify.dev/changelog/businessentity-now-exposes-legalentityid-in-the-admin-api)

### Company-location tax settings

*Attribution: `api-contract-2025-current`.*

In `2025-01`, read exemptions and the registration ID from `CompanyLocationTaxSettings` in place of the deprecated fields on `CompanyLocation`. Use `companyLocationTaxSettingsUpdate` to set tax-exempt status, exemptions, and registration ID in place of the deprecated assign, create, and revoke mutations.

### B2B company access in the Customer Account API

*Attribution: `2026-11-shopify-release-notes`.*

Across API versions, `CompanyContact.locations` is empty for other contacts, and a customer can list or look up locations through their own contact, `Company.locations`, or `companyLocation(id:)` only where they hold a role. Handle `null` or empty values for `taxIdentifier`, `contacts`, and `roleAssignments` on other locations. After removal from a company, `order(id:)` and `draftOrder(id:)` refuse its records and `customer.orders` and `customer.draftOrders` omit them. [Release note](https://shopify.dev/changelog/updated-b2b-location-access-in-the-customer-account-api)

## Subscription calculations, actors, and renewals

### Subscription calculation early access and checkout integration

*Attribution: `developer-api-changelog`.*

`SubscriptionContractCalculation` is available through Admin GraphQL early access. [Release note](https://shopify.dev/changelog/subscription-contract-calculation-api-now-available-in-early-access)

*Attribution: `2026-10-shopify-release-notes-1`.*

In Admin GraphQL `2026-10`, move subscription edits that need checkout Functions from `SubscriptionDraft` to `SubscriptionContractCalculation`. Calculations run cart transforms and delivery customizations and preview totals, delivery options, and warnings before saving. [Release note](https://shopify.dev/changelog/new-subscriptioncontractcalculation-api-for-subscription-management)

### Subscription mutation actors

*Attribution: `developer-api-changelog`.*

Subscription contract and billing attempt mutations expose an `actor` field. [Release note](https://shopify.dev/changelog/add-actor-field-to-subscription-contract-and-billing-attempt-mutations)

### Selling plan IDs on order webhooks

*Attribution: `2026-10-shopify-release-notes-1`.*

In webhook version `2026-10` and later, read `line_items[].selling_plan_id` in order payloads. It contains a numeric selling plan ID for subscription items and is null for other items. [Release note](https://shopify.dev/changelog/orders-webhooks-now-include-selling_plan_id-on-line-items)

### Store credit for subscription renewals

*Attribution: `2026-11-shopify-release-notes`.*

In Admin GraphQL `2027-01`, set `paymentConfiguration: {allowStoreCredit: true}` on the recurring selling plan billing policy or through subscription draft or contract calculation inputs to use store credit first on renewals after buyer opt-in at checkout, then charge the remainder to the saved payment method. The setting defaults to `false` and is read-only at `SubscriptionContract.paymentConfiguration.allowStoreCredit` in Customer Account API `2027-01`. A contract must have at least one line, and each line must have either no selling plan or a recurring plan that allows credit, so handle `INVALID` in calculations and on draft commit and verify the calculated value before committing. [Release note](https://shopify.dev/changelog/subscriptions-now-support-store-credit-with-allowstorecredit)
