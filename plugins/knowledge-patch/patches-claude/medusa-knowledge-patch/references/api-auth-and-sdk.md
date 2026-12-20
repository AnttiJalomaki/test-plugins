# API, authentication, HTTP types, and SDK

## Authentication and customer accounts

### Per-request OAuth callback URL
Version boundary: Added in 2.2.0

Send `callback_url` in the Google or GitHub authentication POST body to use a different callback page for each actor type.

```json
{"callback_url": "https://shop.example.com/customer/github/callback"}
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### OAuth callback validation
Version boundary: Changed in 2.2.0

Callback validation requires forwarding all query parameters received from the provider, including `state` or `error` when present. If you override `@medusajs/medusa/auth` in `medusa-config.ts`, include `Modules.CACHE` in its `dependencies` so Medusa can store OAuth state temporarily.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Storefront origin in Auth CORS defaults
Version boundary: Changed in 2.2.0

Projects scaffolded by `create-medusa-app` include the default storefront URL in the Auth CORS configuration.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### JavaScript SDK user creation
Version boundary: Removed in 2.5.0

The JavaScript SDK no longer exposes a user-creation method.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Password reset token header
Version boundary: Changed in 2.6.0

Clients must move the provider identity update token from the query string to the Bearer authorization header when resetting a password.

```http
POST /auth/user/emailpass/update
Authorization: Bearer <reset-token>
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Authentication token access in the JavaScript SDK
Version boundary: Added in 2.9.0

Applications can retrieve the authentication token from the SDK client.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### SDK authentication refresh headers
Version boundary: Changed in 2.11.0

The JavaScript SDK forwards headers to `auth.refresh()`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### User metadata in authentication tokens
Version boundary: Added in 2.11.0

JWTs issued by the authentication routes now include `user_metadata`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Emailpass re-registration for identities without an actor
Version boundary: Changed in 2.21.1

A previously registered emailpass identity without an associated actor must use the same password when re-registering.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Authentication methods for the user route
Version boundary: Changed in 2.21.1

Medusa applies the defaults for `http.authMethodsPerActor` and gates `/auth/:auth_provider/user` according to the authentication configuration.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Regular expression flags for CORS origins
Version boundary: Changed in 2.21.2

Medusa strips the `g` and `y` flags when building regular expressions for CORS origins.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### Customer account email and authenticated identity
Version boundary: Changed in 2.22.1

When creating a customer account with an authenticated identity, the account email must match the identity's email.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Customer account validation
Version boundary: Changed in 2.22.3

Customer account creation skips the email match check when the authenticated identity has no email. `createCustomerAccountWorkflow` exposes a `validate` hook for custom validation.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

### OAuth callback validation hook
Version boundary: Added in 2.23.1

After successful OAuth validation, the callback workflow passes the authenticated identity and the provider’s raw authentication data to `authCallbackValidated`. The workflow’s `storeTokens` option lets the hook subscriber persist the provider’s tokens.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Password update timestamp
Version boundary: Changed in 2.23.1

Medusa records when a password was updated for use in token refresh and MFA validation.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Actor recorded for password resets
Version boundary: Changed in 2.23.1

When a password update uses a reset token, Medusa records the actor for the update.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Routes, middleware, and permissions

### Route and middleware registration order
Version boundary: Changed in 2.6.0

With `defineMiddlewares`, omit the HTTP method for global middleware and specify one or more methods for route middleware. The loader registers global middleware, then route middleware, then API routes. Within each middleware group, core comes first, then plugins in their registration order, then the app. Matcher segments are sorted from wildcard to regex, then static, then dynamic.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Application route overrides and middleware stacking
Version boundary: Changed in 2.6.0

When an app overrides a core or plugin route, the loader registers the app route in its place. Support for overriding core routes remains in 2.6.0 and will be removed in a future release. Middleware is additive, so custom validation on an existing route runs alongside its original validation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Field filtering without RBAC
Version boundary: Changed in 2.20.1

Route query config's `allowed` and the application's `http.restrictedFields` now strip disallowed fields regardless of whether the RBAC flag is enabled. The release notes strongly recommend upgrading for this security fix.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

### Role-based access control for Admin
Version boundary: Added in 2.22.3

With an Enterprise License, merchants can define custom roles with granular permissions and assign them to Admin users in the dashboard. RBAC includes a dedicated module and spans the dashboard, API routes, core flows, and the JavaScript SDK.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## HTTP types, validators, and SDK compatibility

### Fulfillment and payment status filters
Version boundary: Removed in 2.6.0

The fulfillment status and payment status filters were removed from request validation and the HTTP types.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Unused order IDs in HTTP request types
Version boundary: Removed in 2.9.0

APIs whose handlers ignore `order_id` now omit it from their HTTP request types.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Admin order version query validation
Version boundary: Changed in 2.12.0

The `AdminGetOrdersOrderParams` validator converts the `version` query parameter to a number before validation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Framework-owned Zod imports
Version boundary: Changed in 2.13.0

The framework now supplies Zod through `@medusajs/framework/zod`, including for pnpm projects with strict dependency isolation. Most existing `zod` imports can still resolve through a direct or transitive dependency.

```ts
import { z } from "@medusajs/framework/zod"
```

After upgrading, you can migrate imports with the codemod.

```bash
npx medusa codemod replace-zod-imports
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Zod 4 for custom validators
Version boundary: Changed in 2.14.0

Medusa upgrades from Zod 3 to Zod 4. Custom schemas and code that uses Zod types may need migration, including an explicit update to `zod@4.2.0` if the backend installs Zod directly.

- Use the unified `error` option in place of `required_error`, `invalid_type_error`, and `errorMap`. For dynamic refinement messages, pass `{ error: (issue) => … }` as the second argument to `.refine()`. Refinement predicates no longer narrow types, and `ctx.path` is unavailable.
- The migration guide in the release uses `z.treeifyError(err)` in place of `.format()` and `.flatten()`. `ZodType` now has two type parameters, `Output` and `Input`.
- Use `z.record(z.string(), valueSchema)` for a string-keyed record. An array with `.nonempty()` still rejects empty input, but its inferred type is an array.
- Use `z.uuid()` for strict RFC 9562 validation or `z.guid()` for lenient matching. Replace `z.string().ip()` with `z.ipv4()` or `z.ipv6()`, and `z.string().cidr()` with `z.cidrv4()` or `z.cidrv6()`. Base64url validation rejects padding.
- Replace `.deepPartial()` with an explicit schema where needed, and use `.extend(other.shape)` or spread shapes in place of `.merge(other)`.

Run `medusa build` after migrating custom code to check TypeScript compatibility.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### HTTP TypeScript declarations aligned with validators
Version boundary: Changed in 2.14.0

The HTTP types exported by `@medusajs/framework/types` now match the existing API route validators. Update custom code that relies on these declarations.

- Rename `InventoryLevel` to `AdminInventoryLevel` and `AdminPricePreferenceParams` to `AdminGetPricePreferenceParams`.
- `AdminCreatePricePreference.attribute` and `.value` are required strings. `AdminCreateProductVariantInventoryKit.required_quantity` is required.
- The declarations remove `AdminProductCategoryListParams.name`, `BaseClaimListParams.q` (also affecting `AdminClaimListParams`), and `StoreCustomerAddressFilters.company` and `.province`.
- `AdminCreateProductVariantPrice.rules` is a record and rejects `null`. `AdminUpdateProductVariant.prices` uses `AdminUpdateProductVariantPrice[]`.
- `AdminInventoryItemsParams.location_levels` has the type `{ location_id?: string | string[] }`.
- `metadata` accepts `null` in `AdminCreateCollection`, `AdminUpdateCollection`, `AdminCreateOrderFulfillment`, `AdminCreateOrderShipment`, `AdminCreateProductCategory`, and `AdminUpdateProductCategory`.
- `AdminCreateFulfillmentItem.line_item_id` and `.inventory_item_id` change from `string | undefined` to `string | null`. The same change applies to the address fields `first_name`, `last_name`, `phone`, `company`, `address_1`, `address_2`, `city`, `country_code`, `province`, `postal_code`, and `address_name` in `StoreAddAddress`, `OrderAddress`, `AdminFulfillmentDeliveryAddress`, `BaseCreateCustomerAddress`, and `BaseUpdateCustomerAddress`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### JavaScript SDK support for native ESM
Version boundary: Changed in 2.14.0

The JavaScript SDK now uses explicit `.js` extensions for relative imports, making its output compatible with Node.js ESM resolution.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

### Versioned OpenAPI output
Version boundary: Added in 2.14.0

The OpenAPI CLI supports versioning its generated specifications.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Medusa MCP

### Medusa MCP write access
Version boundary: unversioned, documented as of 2026-11-26

Medusa MCP supports write access and has **MCP and Connectors** settings.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>
