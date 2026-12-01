# API, authentication, HTTP types, and SDK

## OAuth callbacks and authentication configuration

### Actor-specific OAuth callback URLs (2.2.0)

Send `callback_url` in the JSON body of the initial Google or GitHub authentication request to choose a callback page for the actor signing in.

```json
{"callback_url": "https://shop.example.com/customer/github/callback"}
```

### OAuth state and callback validation (2.2.0)

Forward every query parameter received from the provider to the callback validation route, including `code`, `state`, and `error` when present. If you override `@medusajs/medusa/auth` in `medusa-config.ts`, include `Modules.CACHE` in its dependencies so the auth module can temporarily store OAuth state.

```ts
dependencies: [Modules.CACHE, ContainerRegistrationKeys.LOGGER]
```

### OAuth callback validation hook

(2026-11-medusajs-medusa-release-notes)

The `authCallbackValidated` hook runs after successful OAuth callback validation and receives the authenticated identity and the provider's raw authentication data. Use the callback workflow's `storeTokens` option to persist the provider's tokens from the hook subscriber. [Callback hook and token storage](https://github.com/medusajs/medusa/pull/17980)

### Authentication methods per actor

(2026-09-medusajs-medusa-release-notes)

In 2.21.1, defaults for `http.authMethodsPerActor` take effect and the `/auth/:auth_provider/user` route respects the configured methods. [Authentication configuration](https://github.com/medusajs/medusa/pull/16816)

### Authentication CORS in generated projects (2.2.0)

Projects scaffolded by `create-medusa-app` now include the default storefront URL in their authentication CORS configuration.

### CORS origin regular expressions

(2026-09-medusajs-medusa-release-notes)

2.21.2 strips the global (`g`) and sticky (`y`) flags from CORS origin regular expressions, so repeated matches do not depend on regex state. [CORS regex handling](https://github.com/medusajs/medusa/pull/16568)

## Passwords, identities, and tokens

### Password-reset token transport (2.6.0)

Send the token in the `Authorization` header when updating an email/password provider identity. Remove the `token` query parameter from reset-password clients.

```http
POST /auth/user/emailpass/update
Authorization: Bearer <reset-token>
```

### Password-reset event payload (2.6.0)

Read `actor_type` in reset-password event subscribers. The event dropped the deprecated `actorType` field.

### Password changes and session validation

(2026-11-medusajs-medusa-release-notes)

Token refresh and MFA validation use the recorded password-update timestamp. Password changes made with a reset token record the actor associated with the reset. [Password update timestamps](https://github.com/medusajs/medusa/pull/17779) · [Reset-token actor tracking](https://github.com/medusajs/medusa/pull/18022)

### Email and password re-registration

(2026-09-medusajs-medusa-release-notes)

The `emailpass` provider in 2.21.1 requires the original password to re-register a previously registered identity with no actor attached. [Registration change](https://github.com/medusajs/medusa/pull/16890)

### Customer account email validation and custom validation

(2026-10-medusajs-medusa-release-notes)

The customer account email must match the email associated with the authenticated identity. [Email validation](https://github.com/medusajs/medusa/pull/17415)

(2026-11-medusajs-medusa-release-notes)

Account creation skips the email comparison when the authenticated identity has no email. Register custom account validation through `createCustomerAccountWorkflow.hooks.validate`. [Account creation validation](https://github.com/medusajs/medusa/pull/17608)

### User metadata in authentication tokens (2.11.0)

JWTs issued by authentication routes now include `user_metadata`. [JWT payload](https://github.com/medusajs/medusa/pull/13597)

### SDK authentication token access (2.9.0)

The JS SDK client exposes its authentication token for use in requests made outside the SDK. [SDK token access](https://github.com/medusajs/medusa/pull/13164)

### Authentication refresh headers (2.11.0)

The JS SDK forwards supplied headers with `auth.refresh()`. [Header forwarding](https://github.com/medusajs/medusa/pull/13690)

## Route registration and request contracts

### API route and middleware registration (2.6.0)

In `defineMiddlewares`, omit HTTP methods to register global middleware and set methods such as `methods: ["GET", "POST"]` to register route middleware. The loader sorts global middleware, route middleware, then API routes. Within each middleware class, it registers core middleware first, then plugins in registration order, then the app. Matcher segments sort from wildcard to regex to static to dynamic.

Middleware stacks, so custom validation on an existing route runs alongside its built-in validation. Application routes can still override matching core or plugin routes. Core-route overrides are slated for removal. Application error handlers can now handle errors from core routes.

### Field filters apply with RBAC disabled

(2026-09-medusajs-medusa-release-notes)

As of 2.20.1, route query `allowed` settings and `http.restrictedFields` strip disallowed fields even when the RBAC feature flag is disabled. [Field-filter fix](https://github.com/medusajs/medusa/pull/16704)

### HTTP TypeScript declarations (2.14.0)

The HTTP declarations in `@medusajs/framework/types` now match the existing route validators. Update custom code that uses the affected types. [HTTP type changes](https://github.com/medusajs/medusa/pull/15017)

- Rename `InventoryLevel` to `AdminInventoryLevel` and `AdminPricePreferenceParams` to `AdminGetPricePreferenceParams`.
- Supply string `attribute` and `value` in `AdminCreatePricePreference` and `required_quantity` in `AdminCreateProductVariantInventoryKit`.
- Remove `name` from `AdminProductCategoryListParams`, `q` from `BaseClaimListParams` and `AdminClaimListParams`, and `company` and `province` from `StoreCustomerAddressFilters`.
- Use a `Record` for `AdminCreateProductVariantPrice.rules` and `AdminUpdateProductVariantPrice[]` for `AdminUpdateProductVariant.prices`. `AdminInventoryItemsParams.location_levels` is `{ location_id?: string | string[] }`.
- Handle `Record | null` metadata in `AdminCreateCollection`, `AdminUpdateCollection`, `AdminCreateOrderFulfillment`, `AdminCreateOrderShipment`, `AdminCreateProductCategory`, and `AdminUpdateProductCategory`.
- Handle `string | null` for `AdminCreateFulfillmentItem.line_item_id` and `.inventory_item_id`. Address strings such as `first_name`, `phone`, and `postal_code` also use `string | null` in `StoreAddAddress`, `OrderAddress`, `AdminFulfillmentDeliveryAddress`, `BaseCreateCustomerAddress`, and `BaseUpdateCustomerAddress`.

### Removed `order_id` request properties (2.9.0)

Some API request types drop the unused `order_id` property. Remove it where the updated request types reject it. [API request types](https://github.com/medusajs/medusa/pull/13185)

### Object arguments for entity refetching (2.11.0)

Replace positional calls to `refetchEntity` and `refetchEntities` with an object containing `entity`, `idOrFilter`, `scope`, and `fields`. Both accept `options`. The plural helper also accepts `pagination` and `withDeleted`.

```ts
const product = await refetchEntity({
  entity: "product",
  idOrFilter: req.params.id,
  scope: req.scope,
  fields: req.queryConfig.fields,
})
```

## JavaScript SDK integration

### JS SDK user creation removed (2.5.0)

The JS SDK removed its user-creation method.

### JavaScript SDK in native ESM (2.14.0)

The SDK's relative imports now include `.js` extensions, so it can resolve in native Node.js ESM environments. [SDK ESM support](https://github.com/medusajs/medusa/pull/15037)

### Line item deletion query parameters (2.11.0)

The JS SDK's `deleteLineItem` accepts a query argument. [SDK query support](https://github.com/medusajs/medusa/pull/13581)

### Promotion codes in the JavaScript SDK (2.14.0)

The SDK adds methods to manage promotion codes. [SDK promotion-code methods](https://github.com/medusajs/medusa/pull/14850)

## MCP access

### MCP write access

(2026-11-medusajs-medusa-release-notes)

Medusa MCP supports write access through the **MCP and Connectors** settings. [MCP access settings](https://github.com/medusajs/medusa/pull/18010)

### Docs MCP authentication

(2026-11-medusajs-medusa-release-notes)

The Docs MCP server can be accessed without authentication. [Docs MCP access](https://github.com/medusajs/medusa/pull/17981)
