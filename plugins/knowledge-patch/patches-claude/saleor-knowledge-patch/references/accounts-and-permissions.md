# Accounts and permissions

## Account identity and authentication

### Account mutation privacy

*Source batch: `3.21.0`.*

`accountRegister` drops the returned user ID. `accountRegister`, `confirmAccount`, `requestPasswordReset`, and `setPassword` conceal whether the email address is registered. For non-staff users, `requestPasswordReset` accepts requests with `channel` omitted.

### Password login modes

*Source batch: `3.23.0`.*

With `PasswordLoginMode` set to `DISABLED`, `tokenCreate`, `setPassword`, `passwordChange`, `requestPasswordReset`, and `tokenRefresh` return errors. With `CUSTOMERS_ONLY`, staff who sign in with a password receive customer permissions only.

### Staff deletion and OIDC account claiming

*Source batch: `3.23.0`.*

`staffDelete` deletes the user even when they have order history. The first time an OIDC provider claims an existing user, the user's password is invalidated.

### External authentication mutations

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.32 authenticates the incoming GraphQL request in external authentication mutations.

### Account confirmation rejects repeat calls

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Handle an error from `confirmAccount` if the account was already confirmed.

### Account confirmation webhooks on password set

*Source batch: `2026-09-saleor-saleor-release-notes`.*

Starting in 3.23.37, `setPassword` emits webhooks when it confirms an account.

### OIDC login timestamps and user webhooks

*Source batch: `2026-10-saleor-saleor-release-notes`.*

In 3.22.76 and 3.23.45, processing OIDC access tokens avoids redundant `is_staff` writes and duplicate user webhooks. The `last_login` refresh check accounts for elapsed days and avoids duplicate writes. [3.22.76](https://github.com/saleor/saleor/releases/tag/3.22.76) · [3.23.45](https://github.com/saleor/saleor/releases/tag/3.23.45)

### Password reset links with an active session

*Source batch: `2026-11-saleor-saleor-release-notes`.*

In 3.23.50, password reset links follow their normal expiration when the user has an active session. [Change details](https://github.com/saleor/saleor/pull/20031)

### JWKS signing algorithm

*Source batch: `3.21.0`.*

The JWKS at `/.well-known/jwks.json` now includes the `alg` field for the signing key.

## Customer addresses and search

### Customer address-book persistence

*Source batch: `3.21.0`.*

Pass `saveBillingAddress` or `saveShippingAddress` with the corresponding valid address in `checkoutCreate`, `checkoutBillingAddressUpdate`, `checkoutShippingAddressUpdate`, `draftOrderCreate`, or `draftOrderUpdate`, where applicable. These flags control address-book writes on completion for signed-in customers. The default is to save at checkout completion and skip saving at draft-order completion. Click & Collect skips saving the shipping address regardless of the flag.

### Optional customer address validation

*Source batch: `2026-09-saleor-saleor-release-notes`.*

3.23.31 adds an option to skip address validation in `customerCreate` and `customerUpdate`. [Change details](https://github.com/saleor/saleor/pull/19730)

### Customer filters and search

*Source batch: `3.22.0`.*

Use `where` to filter customers by email, name, active status, address details, phone number, or order count. Use `search` for full-text matches across customer and address-book data. The new customer filters are API-only in 3.22.0.

## Metadata, attribute, and app permissions

### Metadata updates and permissions

*Source batch: `3.21.0`.*

`transactionUpdate` merges `metadata` and `privateMetadata` into the stored values. Updating metadata on an `Order` or `OrderLine` requires `MANAGE_ORDERS`. Invalid metadata now identifies `metadata` or `privateMetadata` in `error.field`, and `checkoutLinesAdd` validates line metadata supplied in the input.

### Attribute mutation permissions follow attribute type

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Grant `MANAGE_PRODUCT_TYPES_AND_ATTRIBUTES` for `PRODUCT_TYPE`, `MANAGE_PAGE_TYPES_AND_ATTRIBUTES` for `PAGE_TYPE`, and `MANAGE_CUSTOMER_TYPES_AND_ATTRIBUTES` for `CUSTOMER_TYPE` to staff and apps that operate on those attributes.

- `attributeValueCreate`, `attributeValueUpdate`, `attributeValueDelete`, and `attributeReorderValues` require the matching permission. For `attributeValueCreate`, this replaces its previous `MANAGE_PRODUCTS` requirement.
- `attributeBulkDelete` and `attributeValueBulkDelete` require every matching permission when the call spans multiple attribute types.
- `attributeBulkCreate` and `attributeBulkUpdate` reject attribute types that lack a permission mapping.

### App installation rejects `MANAGE_APPS`

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Remove `MANAGE_APPS` from any installed app that has it before upgrading. App installations that request this permission are rejected in 3.24.

### Omitted and empty app permissions

> **Prerelease (`upcoming-3.24`):** This guidance may change before stable release.

Null or omitted `permissions` creates an app with no permissions in `appCreate` and preserves the existing permissions in `appUpdate`. Pass `permissions: []` to `appUpdate` to clear them.
