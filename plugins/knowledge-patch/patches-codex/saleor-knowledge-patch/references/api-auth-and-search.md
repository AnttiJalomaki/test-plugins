# API, Authentication, and Search

## Account privacy, login, and customer updates

### Account mutation privacy (3.21.0)

`accountRegister` drops the returned user ID. `accountRegister`, `confirmAccount`, `requestPasswordReset`, and `setPassword` conceal whether the email address is registered. For non-staff users, `requestPasswordReset` accepts requests with `channel` omitted.

### Password login modes (3.23.0)

With `PasswordLoginMode` set to `DISABLED`, `tokenCreate`, `setPassword`, `passwordChange`, `requestPasswordReset`, and `tokenRefresh` return errors. With `CUSTOMERS_ONLY`, staff who sign in with a password receive customer permissions only.

### Staff deletion and OIDC account claiming (3.23.0)

`staffDelete` deletes the user even when they have order history. The first time an OIDC provider claims an existing user, the user's password is invalidated.

### Account confirmation rejects repeat calls

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Handle an error from `confirmAccount` if the account was already confirmed.

### External authentication mutations

3.23.32 authenticates the incoming GraphQL request in external authentication mutations.

### Account confirmation webhooks on password set

Starting in 3.23.37, `setPassword` emits webhooks when it confirms an account.

### OIDC login timestamps and user webhooks

In 3.22.76 and 3.23.45, processing OIDC access tokens avoids redundant `is_staff` writes and duplicate user webhooks. The `last_login` refresh check accounts for elapsed days and avoids duplicate writes. [3.22.76](https://github.com/saleor/saleor/releases/tag/3.22.76) · [3.23.45](https://github.com/saleor/saleor/releases/tag/3.23.45)

### Password reset links with an active session

In 3.23.50, password reset links follow their normal expiration when the user has an active session. [Change details](https://github.com/saleor/saleor/pull/20031)

### Optional customer address validation

3.23.31 adds an option to skip address validation in `customerCreate` and `customerUpdate`. [Change details](https://github.com/saleor/saleor/pull/19730)

### JWKS signing algorithm (3.21.0)

The JWKS at `/.well-known/jwks.json` now includes the `alg` field for the signing key.

## GraphQL schema and transport

### GraphQL field nullability (3.23.0)

Handle `refundSettings: null` on errors from `refundSettingsUpdate`. `Attribute.name`, `Attribute.slug`, and `Attribute.type` are now non-null in the schema.

### Federation entity representations (3.23.0)

Declare the `_entities` variable as `[_Any!]!`. Both the list and each representation are now required to be non-null.

```graphql
query ResolveEntities($representations: [_Any!]!) {
  _entities(representations: $representations) {
    __typename
  }
}
```

### Non-negative time scalars (3.23.0)

`Minute`, `Hour`, and `Day` use the new `NonNegativeInt` scalar, which accepts zero and positive integers. Negative values in `channelCreate` and `channelUpdate` now produce GraphQL errors in place of mutation errors with code `INVALID`.

### GraphQL subscriptions over HTTP

3.23.31 rejects GraphQL subscription operations sent over HTTP.

### Bulk delete limits

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

All bulk delete mutations default to a maximum of 100 `ids` per call and return `INVALID` when the limit is exceeded. Split requests into batches that fit the deployment's `BULK_DELETE_LIMIT` environment setting.

## Metadata inputs and permissions

### Metadata updates and permissions (3.21.0)

`transactionUpdate` merges `metadata` and `privateMetadata` into the stored values. Updating metadata on an `Order` or `OrderLine` requires `MANAGE_ORDERS`. Invalid metadata now identifies `metadata` or `privateMetadata` in `error.field`, and `checkoutLinesAdd` validates line metadata supplied in the input.

### Metadata in create and update inputs (3.21.0)

Set `metadata` and `privateMetadata` through `CheckoutCreateInput`, `DraftOrderCreateInput` (used by `draftOrderCreate` and `draftOrderUpdate`), `OrderUpdateInput`, `GiftCardCreateInput`, and `GiftCardUpdateInput`. `checkoutLinesUpdate` also accepts `metadata` on each line input.

## Structured filtering and full-text search

### Order and draft order filters and search (3.22.0)

Use `where` for structured filters and `search` for full-text queries as the `filter` argument is deprecated. Order and draft order filters cover voucher codes, invoice presence and creation date, fulfillment status, payment method details, totals, product types, and billing and shipping addresses. Search ranks matches across order numbers, customers, addresses, products, and events. Orders can also be sorted by status. Dashboard supports the new order filters in 3.22.0, with draft order support scheduled for a later patch.

```graphql
query {
  orders(first: 5, search: "1001") {
    edges {
      node { id }
    }
  }
}
```

### Customer filters and search (3.22.0)

Use `where` to filter customers by email, name, active status, address details, phone number, or order count. Use `search` for full-text matches across customer and address-book data. The new customer filters are API-only in 3.22.0.

### Search syntax and ranking (3.23.0)

Product, order, gift card, checkout, page, and user search support prefix matching, accent-insensitive matching, `AND`, `OR`, unary `-`, and quoted phrases such as `"dark roast" OR espresso`. Exact matches rank ahead of prefixes by default. Override the order with `sortBy` or select `RANK` to sort search results by relevance.

### Page and checkout search (3.23.0)

Page search matches slugs, titles, content, attribute values, and page type information. Checkout search reflects indexed edits after a background task processes changed checkouts each minute, oldest first.

Source batches: `3.21.0`, `3.22.0`, `3.23.0`, `upcoming-3.24`, `2026-09-saleor-saleor-release-notes`, `2026-10-saleor-saleor-release-notes`, `2026-11-saleor-saleor-release-notes`.
