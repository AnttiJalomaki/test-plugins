# Authentication, runtime, and query

## OAuth and CORS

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

### Regular expression flags for CORS origins
Version boundary: Changed in 2.21.2

Medusa strips the `g` and `y` flags when building regular expressions for CORS origins.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### OAuth callback validation hook
Version boundary: Added in 2.23.1

After successful OAuth validation, the callback workflow passes the authenticated identity and the provider’s raw authentication data to `authCallbackValidated`. The workflow’s `storeTokens` option lets the hook subscriber persist the provider’s tokens.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Password resets and authentication tokens

### Password reset token header
Version boundary: Changed in 2.6.0

Clients must move the provider identity update token from the query string to the Bearer authorization header when resetting a password.

```http
POST /auth/user/emailpass/update
Authorization: Bearer <reset-token>
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Password reset event actor type
Version boundary: Removed in 2.6.0

The password reset event drops the deprecated `actorType` property. Use `actor_type` in event subscribers.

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

### Password update timestamp
Version boundary: Changed in 2.23.1

Medusa records when a password was updated for use in token refresh and MFA validation.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

### Actor recorded for password resets
Version boundary: Changed in 2.23.1

When a password update uses a reset token, Medusa records the actor for the update.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Accounts and access control

### JavaScript SDK user creation
Version boundary: Removed in 2.5.0

The JavaScript SDK no longer exposes a user-creation method.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Admin user deletion
Version boundary: Added in 2.12.0

Admin users can delete other users as an interim capability ahead of a fuller permissions system.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.12.0>

### Emailpass re-registration for identities without an actor
Version boundary: Changed in 2.21.1

A previously registered emailpass identity without an associated actor must use the same password when re-registering.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Authentication methods for the user route
Version boundary: Changed in 2.21.1

Medusa applies the defaults for `http.authMethodsPerActor` and gates `/auth/:auth_provider/user` according to the authentication configuration.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Customer account email and authenticated identity
Version boundary: Changed in 2.22.1

When creating a customer account with an authenticated identity, the account email must match the identity's email.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Role-based access control for Admin
Version boundary: Added in 2.22.3

With an Enterprise License, merchants can define custom roles with granular permissions and assign them to Admin users in the dashboard. RBAC includes a dedicated module and spans the dashboard, API routes, core flows, and the JavaScript SDK.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

### Customer account validation
Version boundary: Changed in 2.22.3

Customer account creation skips the email match check when the authenticated identity has no email. `createCustomerAccountWorkflow` exposes a `validate` hook for custom validation.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## HTTP routes and middleware

### Route and middleware registration order
Version boundary: Changed in 2.6.0

With `defineMiddlewares`, omit the HTTP method for global middleware and specify one or more methods for route middleware. The loader registers global middleware, then route middleware, then API routes. Within each middleware group, core comes first, then plugins in their registration order, then the app. Matcher segments are sorted from wildcard to regex, then static, then dynamic.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Application route overrides and middleware stacking
Version boundary: Changed in 2.6.0

When an app overrides a core or plugin route, the loader registers the app route in its place. Support for overriding core routes remains in 2.6.0 and will be removed in a future release. Middleware is additive, so custom validation on an existing route runs alongside its original validation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

## Runtime configuration

### Health endpoint in all running modes
Version boundary: Added in 2.2.0

The health endpoint is available in every Medusa running mode.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Redis retry default
Version boundary: Changed in 2.3.0

Medusa supplies a default retry strategy for Redis.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Production default for `medusa start`
Version boundary: Changed in 2.5.0

When `NODE_ENV` is unset, `medusa start` defaults it to `production`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Base environment file loading
Version boundary: Changed in 2.5.0

Medusa always loads `.env` alongside the environment-specific file.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.5.0>

### Database connection pool options
Version boundary: Added in 2.6.0

Set additional pool options under `projectConfig.databaseDriverOptions.pool` in `medusa-config.ts`. The release recommends these values based on tests with Neon and PgBouncer.

```ts
projectConfig: {
  databaseDriverOptions: {
    pool: {
      max: 8,
      idleTimeoutMillis: 30000,
      connectionTimeoutMillis: 10000,
      createRetryIntervalMillis: 100,
    },
  },
},
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.6.0>

### Redis locking in Cloud
Version boundary: Changed in 2.7.0

Redis locking is enabled by default on Medusa Cloud.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.7.0>

### Custom logger configuration
Version boundary: Added in 2.10.0

In your `medusa-config.ts`, pass a class as the top-level `logger` property in `defineConfig`. The class should implement `Logger`.

```ts
import { MyCustomLogger } from "./custom-logger"

export default defineConfig({
  logger: MyCustomLogger,
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Cluster mode for servers and workers
Version boundary: Added in 2.11.0

The Medusa CLI can run servers and workers in cluster mode.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

## Caching

### Early-preview caching
Version boundary: Added in 2.11.0

The early-preview Caching Module comes preinstalled with Medusa. To use it, enable `featureFlags.caching` and register the Redis provider in `medusa-config.ts`.

```ts
module.exports = defineConfig({
  featureFlags: { caching: true },
  modules: [{
    resolve: "@medusajs/medusa/caching",
    options: {
      providers: [{
        id: "caching-redis",
        resolve: "@medusajs/caching-redis",
        options: { redisUrl: process.env.REDIS_URL },
      }],
    },
  }],
})
```

Set `cache: { enable: true }` in the `query.graph` options to cache a query. Medusa computes cache keys and tags automatically, and module service mutations invalidate matching entries. Once enabled, the built-in cart flows cache regions, promotion codes, variant price sets, variants, shipping options, sales channels, and customers.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Legacy cache modules
Version boundary: Deprecated in 2.11.0

`@medusajs/cache`, `@medusajs/cache-redis`, and `@medusajs/cache-inmemory` are deprecated and will be removed in a future release. The release recommends migrating existing usage to the new Caching Module.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Numeric entity IDs in cache tags
Version boundary: Changed in 2.22.1

Cache tag computation accepts numeric entity IDs.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Zero cache TTL
Version boundary: unversioned, documented as of 2026-10-23

The cache TTL can be set to `0`.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

## Query, Index, and field filtering

### Link and query API deprecations
Version boundary: Deprecated in 2.2.0

Use `link` in place of `remoteLink` and `queryConfig` in place of `remoteQueryConfig`. The old names still work in 2.2.0 and will be removed in a later release.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Query entry-point declaration filename
Version boundary: Changed in 2.2.0

The `remote-query-entry-points.d.ts` declaration file is now named `query-entry-points.d.ts`.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.2.0>

### Experimental cross-module filters
Version boundary: Added in 2.8.0

The experimental `@medusajs/index` module enables `query.index` to filter across ingested modules using the same query semantics as `query.graph`. The initial version ingests products, variants, prices, and sales channels at startup. The result count is a PostgreSQL planner estimate that can be very inaccurate on small data sets.

Install with `yarn add @medusajs/index`, add the module to `medusa-config.ts`, set `MEDUSA_FF_INDEX_ENGINE=true` in `.env`, and run `npx medusa db:migrate` before starting the server.

```ts
modules: [{ resolve: "@medusajs/index", options: {} }]
```

To ingest and filter on a custom model, add `filterable` to its side of the link. For example, with a registered Brand module, expose `id` and `name` on the brand side.

```ts
import { defineLink } from "@medusajs/framework/utils"
import ProductModule from "@medusajs/medusa/product"
import BrandModule from "../modules/brand"

export default defineLink(
  { linkable: ProductModule.linkable.product, isList: true },
  { linkable: BrandModule.linkable.brand, filterable: ["id", "name"] },
)
```

```ts
const { data: products } = await query.index({
  entity: "product",
  fields: ["id", "title", "brand.*"],
  filters: { brand: { name: "Hermes" } },
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.8.0>

### Logical operators in Index filters
Version boundary: Added in 2.9.0

Use `$and` and `$or` in `query.index` filters. The operators can be nested and combined with field filters.

```ts
const { data: products } = await query.index({
  entity: "product",
  filters: {
    $and: [
      { status: "published" },
      {
        $or: [
          { brand: { name: { $ilike: "%adidas%" } } },
          { brand: { name: { $ilike: "%puma%" } } },
        ],
      },
    ],
  },
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Negation operators in Index filters
Version boundary: Added in 2.10.0

Index filters support `$nin` for non-membership and `$not` for negation.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.10.0>

### Object arguments for entity refetching
Version boundary: Changed in 2.11.0

`refetchEntity` and `refetchEntities` now take one object with `entity`, `idOrFilter`, `scope`, `fields`, and `options`. Use the `entity` key for the old `entryPoint` argument. The plural helper also takes `pagination` and `withDeleted` in the object.

```ts
await refetchEntity({
  entity: "product",
  idOrFilter: productId,
  scope,
  fields: ["id"],
  options,
})
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Field filtering without RBAC
Version boundary: Changed in 2.20.1

Route query config's `allowed` and the application's `http.restrictedFields` now strip disallowed fields regardless of whether the RBAC flag is enabled. The release notes strongly recommend upgrading for this security fix.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

### Order totals with paginated cross-module filters
Version boundary: Changed in 2.22.1

Paginated order queries that filter across modules count the orders matching those filters.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Admin Index routes when Index is disabled
Version boundary: Changed in 2.22.1

The `/admin/index` routes return HTTP 404 when Index is disabled.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Index data sync after type generation failure
Version boundary: Changed in 2.22.1

Index data synchronization still runs if type generation fails.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Filtering and sorting by linked data models
Version boundary: unversioned, documented as of 2026-11-26

Medusa Query supports filtering and sorting by linked data models.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.3>

## Search indexes and storefront search

### Search correlation flag
Version boundary: Removed in 2.20.1

The search `correlated` flag is removed until correlation is supported.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.20.1>

### Search Module and storefront search
Version boundary: Added in 2.21.1

Define a search index for any Medusa data model with `defineSearchIndex`, declare its searchable, filterable, or facetable fields with `search.define`, and wire up seeding and event-driven updates with `graphSeed` and `graphConsume`. Once storefront searching is enabled for the index, query it through `/store/search`.

```ts
import {
  defineSearchIndex,
  graphConsume,
  graphSeed,
  search,
} from "@medusajs/framework/utils"

const source = { fields: ["id", "title"] }

export const productIndex = defineSearchIndex({
  name: "product",
  entity: "product",
  fields: search.define({
    id: search.keyword().filterable(),
    title: search.text().searchable({ weight: 3 }),
  }),
  events: ["product.created", "product.updated", "product.deleted"],
  consume: graphConsume(source),
  seed: graphSeed(source),
})
```

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Built-in search providers
Version boundary: Added in 2.21.1

Medusa provides a PostgreSQL Search Module provider and Medusa Search for Medusa Cloud users. The PostgreSQL provider filters out vector fields.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Search graph helper inputs
Version boundary: Changed in 2.21.1

The search graph helpers accept a `load` property and can receive context.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Fields returned by storefront search
Version boundary: Changed in 2.21.2

`/store/search` only returns fields defined on the index being searched. It no longer expands non-indexed fields through `query.graph`.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.2>

### PostgreSQL keyword search facet counts
Version boundary: Changed in 2.22.1

The PostgreSQL search provider applies `min_score` to facet counts for keyword searches.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>
