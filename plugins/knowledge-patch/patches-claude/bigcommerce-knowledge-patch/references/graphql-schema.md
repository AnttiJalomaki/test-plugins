# GraphQL Schema

## Company address search and names

### Storefront GraphQL company address search (batch `2026-11-bigcommerce-release-notes`)

Use `CompanyAddressFiltersInput.searchTerm` for free-text search on `customer.activeCompany.addresses`. If both filters are sent, `searchTerm` wins. The deprecated `searchQuery` has no removal date yet.

```graphql
query {
  customer {
    activeCompany {
      addresses(filters: { searchTerm: "warehouse" }) {
        edges {
          node {
            companyName
          }
        }
      }
    }
  }
}
```

### Storefront GraphQL company name on addresses (batch `2026-11-bigcommerce-release-notes`)

`CompanyAddress.companyName` is the nullable name saved on the address record, available through `customer.activeCompany.addresses` and `customer.activeCompany.address`. A missing name can be null or empty, and addresses created or edited through `addAddress` or `updateAddress` return an empty name because those mutations lack a company-name input. [Company address schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/customer#fields.body.activeCompany.addresses.edges.node.companyName)

## Customer orders, statuses, prices, and promotions

### Storefront GraphQL customer order sorting (batch `developer-release-notes`)

The optional `sortBy` argument on `customer.orders` takes a `CustomerOrdersSortInput` enum. Use `CREATED_AT_NEWEST` or `CREATED_AT_OLDEST` to sort by creation date, or `ID_DESCENDING` to sort by descending order ID. [Storefront GraphQL Orders](https://developer.bigcommerce.com/developer/docs/storefront/guides/graphql-storefront-api/orders)

```graphql
query {
  customer {
    orders(sortBy: CREATED_AT_NEWEST) {
      __typename
    }
  }
}
```

### Localized Storefront GraphQL order statuses (batch `2026-11-bigcommerce-release-notes`)

On stores without a multilingual storefront, `status.label` now returns the storefront-language name for default statuses as the fix rolls out. For custom statuses it returns the saved label. Use the stable `status.value` such as `COMPLETED` for logic. [Customer orders schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/customer#fields.body.orders)

### Storefront GraphQL order line item prices (batch `2026-11-bigcommerce-release-notes`)

Query `unitPrice` on physical or digital line items in shipping, pickup, and download consignments through `site.order` or `customer.orders`. It is the price before product-based discounts and includes or excludes tax according to the order’s tax display setting. [Order line item schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/site#fields.body.order.consignments.shipping.edges.node.lineItems.edges.node.unitPrice)

### Promotions on Storefront GraphQL orders (batch `2026-11-bigcommerce-release-notes`)

Select `BaseOrder.promotions` on `Order` or `OrderWithPayments` to read `entityId`, `displayName`, `priority`, any `couponCode`, and the discounts with their amounts, types (`AUTOMATIC`, `COUPON`, `MANUAL`), targets (`ORDER`, `PRODUCT`, `SHIPPING`), and allocations to line items or shipping consignments. Orders predating discount recording return an empty list. [Order promotions schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/site#fields.body.order.promotions)

## B2B shopping lists, errors, and channels

### B2B GraphQL shopping list errors (batch `2026-11-bigcommerce-release-notes`)

Shopping list queries and mutations, including their customer equivalents and nested fields such as `products` and `customerInfo`, are rolling out `errors[].extensions.code` and repeat the message in `extensions.message` and `extensions.data.errMsg`. Codes are `400` for invalid input, `403` for missing permission or company association, `404` for missing records, `429` for throttling, and `500` for unexpected failures. Validation messages name the field, as in `items.0.quantity: Invalid product quantity`. A missing list on a single-list query returns `null`, and the message for unexpected errors is `An unexpected error occurred.`

On `shoppingLists`, `customerShoppingLists`, and their `products` fields, keep `first` and `last` within 0–50 and `offset` nonnegative, omit `offset` with `before`, and use a nonnegative `after` cursor. When paired with `offset`, the cursor must also be decodable. Item quantities outside 0–1,000,000 now produce a GraphQL error with a `path` in an HTTP 200 response.

### B2B shopping list channel assignment (batch `2026-11-bigcommerce-release-notes`)

As the change rolls out, `customerShoppingListsCreate` assigns a list to the default channel if `channelId` is omitted, null, or 0. Single-channel stores always use the default channel, while multi-storefront stores use the specified enabled channel or create an unassigned list if the supplied ID is unknown or disabled.

## Display currency and product search pagination

### Storefront GraphQL display currency (batch `2026-11-bigcommerce-release-notes`)

On `POST /graphql`, `@shopperPreferences(displayCurrencyCode:)` sets the currency across the request as the fix rolls out. Prices use that currency, and the cart and shopper session receive the same canonical code.

```graphql
query @shopperPreferences(displayCurrencyCode: "EUR") {
  site {
    product(entityId: 77) {
      prices {
        price {
          value
          currencyCode
        }
      }
    }
  }
}
```

### Storefront GraphQL relevance pagination (batch `2026-11-bigcommerce-release-notes`)

As the fix rolls out, a `searchProducts` query sorted by `RELEVANCE` and paged with `after` returns each matching product once across the result pages.
