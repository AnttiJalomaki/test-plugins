# B2B and pricing

## Company address queries

### Storefront GraphQL company address search

*Source batch: `2026-11-bigcommerce-release-notes`.*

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

### Storefront GraphQL company name on addresses

*Source batch: `2026-11-bigcommerce-release-notes`.*

`CompanyAddress.companyName` is the nullable name saved on the address record, available through `customer.activeCompany.addresses` and `customer.activeCompany.address`. A missing name can be null or empty, and addresses created or edited through `addAddress` or `updateAddress` return an empty name because those mutations lack a company-name input. [Company address schema](https://docs.bigcommerce.com/developer/api-reference/graphql/storefront/queries/customer#fields.body.activeCompany.addresses.edges.node.companyName)

## Quote creation and draft lifecycle

### Catalog pricing in B2B GraphQL quote creation

*Source batch: `2026-11-bigcommerce-release-notes`.*

To have `quoteCreate` calculate and save prices, omit `subtotal`, `discount`, and `grandTotal` on `quoteData`, and `basePrice`, `discount`, and `offeredPrice` on every `productList` item. This mode requires a nonempty list of valid catalog products or variants and returns the saved prices for the shopper’s customer group, channel, and currency, including bulk pricing and tax. Supplied prices are subject to store-configured validation. [Quote creation arguments](https://docs.bigcommerce.com/developer/api-reference/graphql/b2b/b2b-graphql/mutations/quote-create#arguments.body.quoteData)

### B2B GraphQL quote line notes

*Source batch: `2026-11-bigcommerce-release-notes`.*

`quoteCreate` accepts an optional `notes` string on each `productList` item (`ProductInputType`). The saved note is returned with the quote product and defaults to an empty string. [Quote creation mutation](https://docs.bigcommerce.com/developer/api-reference/graphql/b2b/b2b-graphql/mutations/quote-create)

### B2B quote drafts on company changes

*Source batch: `2026-11-bigcommerce-release-notes`.*

For super admins and parent-company buyers, switching companies or starting or ending a masquerade clears the draft quote, including the buyer and company details. The cart-refresh confirmation appears when the draft quote contains items and covers both the cart and the quote.

## Shopping list validation and channel assignment

### B2B GraphQL shopping list errors

*Source batch: `2026-11-bigcommerce-release-notes`.*

Shopping list queries and mutations, including their customer equivalents and nested fields such as `products` and `customerInfo`, are rolling out `errors[].extensions.code` and repeat the message in `extensions.message` and `extensions.data.errMsg`. Codes are `400` for invalid input, `403` for missing permission or company association, `404` for missing records, `429` for throttling, and `500` for unexpected failures. Validation messages name the field, as in `items.0.quantity: Invalid product quantity`. A missing list on a single-list query returns `null`, and the message for unexpected errors is `An unexpected error occurred.`

On `shoppingLists`, `customerShoppingLists`, and their `products` fields, keep `first` and `last` within 0–50 and `offset` nonnegative, omit `offset` with `before`, and use a nonnegative `after` cursor. When paired with `offset`, the cursor must also be decodable. Item quantities outside 0–1,000,000 now produce a GraphQL error with a `path` in an HTTP 200 response.

### B2B shopping list channel assignment

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the change rolls out, `customerShoppingListsCreate` assigns a list to the default channel if `channelId` is omitted, null, or 0. Single-channel stores always use the default channel, while multi-storefront stores use the specified enabled channel or create an unassigned list if the supplied ID is unknown or disabled.

## Buyer Portal email and staff access

### B2B transactional email translations

*Source batch: `2026-11-bigcommerce-release-notes`.*

Translated transactional email templates require the new Buyer Portal. Stores on the earlier portal send all transactional email from the single-language template.

### B2B Edition staff support access

*Source batch: `2026-11-bigcommerce-release-notes`.*

As the change rolls out, platform support staff who open B2B Edition receive a dedicated support role independent of **Default Role for New System Users** and are excluded from the System Users and Roles lists and the system user limit. Previously created staff system users retain their existing records.

## Promotions and price lists

### Promotions API validation

*Source batch: `2026-11-bigcommerce-release-notes`.*

Create and update return HTTP 422 for `start_date` at or after `2038-01-19T03:14:07+00:00`. Later `end_date` values are saved at that cutoff. A rule `condition` with a `customer` key also returns 422 with `Not a supported condition: customer`. Supported rule conditions are `cart`, `and`, `or`, and `not`. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)

### Excluding sale items from combo promotions

*Source batch: `2026-11-bigcommerce-release-notes`.*

Set `exclude_items_on_sale` to `true` on the Promotions API `combo` condition, or clear **Including products already on sale** in the control panel. The default is `false`, a branch with too few eligible items prevents the deal from applying, and featured promotions require sale items to be included. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)

### Variant targeting in combo promotions

*Source batch: `2026-11-bigcommerce-release-notes`.*

As variant targeting rolls out, a branch of a `combo` condition can target a `variants` array of variant IDs as its single target, alongside the existing choice of `products`, `categories`, or `brands`. The promotion response includes the selected variants, and the control panel exposes **Individual variants** for each combo item. [Create a promotion](https://docs.bigcommerce.com/developer/api-reference/rest/admin/management/promotions/promotions-single/create-promotion)

### Price list deletion and assignments

*Source batch: `2026-11-bigcommerce-release-notes`.*

A successful price list deletion has already removed its assignments and published the delete notification by the time the request returns.
