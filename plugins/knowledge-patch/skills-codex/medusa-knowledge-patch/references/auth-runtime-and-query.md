# Authentication, runtime, and query

## OAuth, passwords, and identity validation

### Actor-specific OAuth callback URLs

*(2.2.0)*

Send `callback_url` in the JSON body of the initial Google or GitHub authentication request to choose a callback page for the actor signing in.

```json
{"callback_url": "https://shop.example.com/customer/github/callback"}
```

### OAuth state and callback validation

*(2.2.0)*

Forward every query parameter received from the provider to the callback validation route, including `code`, `state`, and `error` when present. If you override `@medusajs/medusa/auth` in `medusa-config.ts`, include `Modules.CACHE` in its dependencies so the auth module can temporarily store OAuth state.

```ts
dependencies: [Modules.CACHE, ContainerRegistrationKeys.LOGGER]
```

### OAuth callback validation hook

*(2026-11-medusajs-medusa-release-notes)*

The `authCallbackValidated` hook runs after successful OAuth callback validation and receives the authenticated identity and the provider's raw authentication data. Use the callback workflow's `storeTokens` option to persist the provider's tokens from the hook subscriber. [Callback hook and token storage](https://github.com/medusajs/medusa/pull/17980)

### Password-reset token transport

*(2.6.0)*

Send the token in the `Authorization` header when updating an email/password provider identity. Remove the `token` query parameter from reset-password clients.

```http
POST /auth/user/emailpass/update
Authorization: Bearer <reset-token>
```

### Password-reset event payload

*(2.6.0)*

Read `actor_type` in reset-password event subscribers. The event dropped the deprecated `actorType` field.

### Password changes and session validation

*(2026-11-medusajs-medusa-release-notes)*

Token refresh and MFA validation use the recorded password-update timestamp. Password changes made with a reset token record the actor associated with the reset. [Password update timestamps](https://github.com/medusajs/medusa/pull/17779) · [Reset-token actor tracking](https://github.com/medusajs/medusa/pull/18022)

### Authentication methods per actor

*(2026-09-medusajs-medusa-release-notes)*

In 2.21.1, defaults for `http.authMethodsPerActor` take effect and the `/auth/:auth_provider/user` route respects the configured methods. [Authentication configuration](https://github.com/medusajs/medusa/pull/16816)

### Email and password re-registration

*(2026-09-medusajs-medusa-release-notes)*

The `emailpass` provider in 2.21.1 requires the original password to re-register a previously registered identity with no actor attached. [Registration change](https://github.com/medusajs/medusa/pull/16890)

### Customer account email and custom validation

*(2026-10-medusajs-medusa-release-notes)*

The customer account email must match the email associated with the authenticated identity. [Email validation](https://github.com/medusajs/medusa/pull/17415)

*(2026-11-medusajs-medusa-release-notes)*

Account creation skips the email comparison when the authenticated identity has no email. Register custom account validation through `createCustomerAccountWorkflow.hooks.validate`. [Account creation validation](https://github.com/medusajs/medusa/pull/17608)

### SDK authentication token access

*(2.9.0)*

The JS SDK client exposes its authentication token for use in requests made outside the SDK. [SDK token access](https://github.com/medusajs/medusa/pull/13164)

### Authentication refresh headers

*(2.11.0)*

The JS SDK forwards supplied headers with `auth.refresh()`. [Header forwarding](https://github.com/medusajs/medusa/pull/13690)

### User metadata in authentication tokens

*(2.11.0)*

JWTs issued by authentication routes now include `user_metadata`. [JWT payload](https://github.com/medusajs/medusa/pull/13597)

### Authentication CORS in generated projects

*(2.2.0)*

Projects scaffolded by `create-medusa-app` now include the default storefront URL in their authentication CORS configuration.

### CORS origin regular expressions

*(2026-09-medusajs-medusa-release-notes)*

2.21.2 strips the global (`g`) and sticky (`y`) flags from CORS origin regular expressions, so repeated matches do not depend on regex state. [CORS regex handling](https://github.com/medusajs/medusa/pull/16568)

## Routes, middleware, and field access

### API route and middleware registration

*(2.6.0)*

In `defineMiddlewares`, omit HTTP methods to register global middleware and set methods such as `methods: ["GET", "POST"]` to register route middleware. The loader sorts global middleware, route middleware, then API routes. Within each middleware class, it registers core middleware first, then plugins in registration order, then the app. Matcher segments sort from wildcard to regex to static to dynamic.

Middleware stacks, so custom validation on an existing route runs alongside its built-in validation. Application routes can still override matching core or plugin routes. Core-route overrides are slated for removal. Application error handlers can now handle errors from core routes.

### Field filters apply with RBAC disabled

*(2026-09-medusajs-medusa-release-notes)*

As of 2.20.1, route query `allowed` settings and `http.restrictedFields` strip disallowed fields even when the RBAC feature flag is disabled. [Field-filter fix](https://github.com/medusajs/medusa/pull/16704)

### Admin role-based access control

*(2026-11-medusajs-medusa-release-notes)*

Starting in 2.22.3, create roles with granular permissions in the Admin dashboard and assign them to Admin users. The dedicated RBAC module supports enforcement across Admin and its API routes and requires an Enterprise license. [RBAC implementation](https://github.com/medusajs/medusa/pull/15620)

## Server configuration and observability

### Production default for `medusa start`

*(2.5.0)*

`medusa start` uses `NODE_ENV=production` when `NODE_ENV` is unset.

### Base environment file loading

*(2.5.0)*

The environment loader always loads `.env` alongside the environment-specific file.

### Database connection pool options

*(2.6.0)*

In `medusa-config.ts`, pass the pool size and connection timing options through `projectConfig.databaseDriverOptions.pool`.

```ts
export default defineConfig({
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
})
```

### Default Redis retries

*(2.3.0)*

Redis connections now have a default retry strategy.

### Redis locking in Cloud

*(2.7.0)*

Cloud deployments now enable Redis locking by default. [Redis locking default](https://github.com/medusajs/medusa/pull/12017)

### Cluster mode for servers and workers

*(2.11.0)*

The CLI supports running both servers and workers in cluster mode. [Cluster support](https://github.com/medusajs/medusa/pull/13601)

### Custom logger

*(2.10.0)*

Set the top-level `logger` option in `medusa-config.ts` to a class that implements the `Logger` interface. [Logger interface](https://github.com/medusajs/medusa/blob/a1949a3c4d079e04233d80edd09f56248d711f41/packages/core/types/src/logger/index.ts#L1-L18)

```ts
import { defineConfig } from "@medusajs/framework/utils"
import { MyCustomLogger } from "./custom-logger"

export default defineConfig({ logger: MyCustomLogger })
```

### Health endpoint availability and logging

*(2.2.0)*

The health endpoint is available in every running mode, including worker mode.

*(2.6.0)*

Health-check requests are omitted from the application's request logs.

### Framework resource discovery

*(2.6.0)*

The framework resource loader now discovers JavaScript and TypeScript files only.

## Index queries and cross-module filters

### Experimental cross-module queries

*(2.8.0)*

Install `@medusajs/index` and add `{ resolve: "@medusajs/index", options: {} }` to `modules` in `medusa-config.ts`. Set `MEDUSA_FF_INDEX_ENGINE=true`, run `npx medusa db:migrate`, then start the server to ingest products, variants, prices, and sales channels.

Use `query.index` with the same query shape as `query.graph` to filter across indexed entities. The result count is a PostgreSQL estimate and can be inaccurate for small result sets.

### Indexing custom module links

*(2.8.0)*

Set `filterable` on the linked model to ingest those custom fields and make them available to cross-module filters. For a Product–Brand link, mark `id` and `name` filterable, then query products by `brand.name`.

```ts
import { defineLink } from "@medusajs/framework/utils"
import ProductModule from "@medusajs/medusa/product"
import BrandModule from "../modules/brand"

export default defineLink(
  { linkable: ProductModule.linkable.product, isList: true },
  { linkable: BrandModule.linkable.brand, filterable: ["id", "name"] }
)
```

```ts
const { data: products, metadata } = await query.index({
  entity: "product",
  fields: ["id", "title", "brand.*"],
  filters: { brand: { name: "Hermes" } },
})
```

### Logical filters in Index queries

*(2.9.0)*

`query.index` accepts `$and` and `$or` in `filters`, including nested conditions on indexed links. This release also restores indexing for custom module entities.

```ts
const { data: products } = await query.index({
  entity: "product",
  filters: {
    $and: [
      { status: "published" },
      {
        $or: [
          { brand: { name: { $ilike: "%outdoor%" } } },
          { brand: { name: { $ilike: "%trail%" } } },
        ],
      },
    ],
  },
})
```

### Negated Index filters

*(2.10.0)*

`query.index` now supports `$nin` and `$not` in filters. Use `$nin` to exclude a list of values. [Index operators](https://github.com/medusajs/medusa/pull/13289)

```ts
const { data } = await query.index({
  entity: "product",
  fields: ["id", "title"],
  filters: { id: { $nin: ["prod_1234", "prod_5678"] } },
})
```

### Admin Index routes when disabled

*(2026-10-medusajs-medusa-release-notes)*

The `/admin/index` routes return HTTP 404 when the Index engine is disabled. [Disabled Index response](https://github.com/medusajs/medusa/pull/17442)

## Search indexes and storefront results

### Search flags and schema restrictions

*(2026-09-medusajs-medusa-release-notes)*

2.20.1 removes the `correlated` search flag pending support and disallows JSON in schema index specifications. [Search flag](https://github.com/medusajs/medusa/pull/16703) · [Schema restriction](https://github.com/medusajs/medusa/pull/16692)

### Search Module indexes

*(2026-09-medusajs-medusa-release-notes)*

From 2.21.1, use `defineSearchIndex` to index products or any other data model, and enable storefront access to query the index through `/store/search`. The built-in PostgreSQL provider filters out vector fields, and Medusa Cloud offers a managed search provider. [Search setup](https://docs.medusajs.com/resources/infrastructure-modules/search) · [PostgreSQL provider](https://docs.medusajs.com/resources/infrastructure-modules/search/providers/postgres) · [Vector fields](https://github.com/medusajs/medusa/pull/16891) · [Managed search](https://docs.medusajs.com/cloud/search)

```ts
import { defineSearchIndex, graphConsume, graphSeed, search } from "@medusajs/framework/utils"

const source = { fields: ["id", "title", "categories.name"] }

export const productIndex = defineSearchIndex({
  name: "product",
  entity: "product",
  fields: search.define({
    id: search.keyword().filterable(),
    title: search.text().searchable({ weight: 3 }),
    categories: search.object({
      name: search.keyword().searchable().facetable(),
    }).array(),
  }),
  events: ["product.created", "product.updated", "product.deleted"],
  consume: graphConsume(source),
  seed: graphSeed(source),
})
```

### Search graph helper options

*(2026-09-medusajs-medusa-release-notes)*

In 2.21.1, the Search Module's graph helpers accept a `load` property and can pass search context through to the graph query. [Load option](https://github.com/medusajs/medusa/pull/16905) · [Search context](https://github.com/medusajs/medusa/pull/16903)

### Store search returns only indexed fields

*(2026-09-medusajs-medusa-release-notes)*

From 2.21.2, `/store/search` returns only fields declared on the selected index. Add fields needed in search results to the index definition or fetch them separately because the route no longer hydrates extra fields through `query.graph`. [Store search field restriction](https://github.com/medusajs/medusa/pull/17044)

### PostgreSQL keyword search facet counts

*(2026-10-medusajs-medusa-release-notes)*

The PostgreSQL Search provider applies `min_score` to keyword search facet counts. The counts reflect the same score threshold as the results. [Facet count threshold](https://github.com/medusajs/medusa/pull/17437)

## Preview caching and invalidation

### Preview caching with automatic invalidation

*(2.11.0)*

Enable `featureFlags.caching` and register the Redis provider in `medusa-config.ts`. The caching packages ship with `@medusajs/medusa`. This preview deprecates `@medusajs/cache`, `@medusajs/cache-redis`, and `@medusajs/cache-inmemory`.

```ts
import { defineConfig } from "@medusajs/framework/utils"

export default defineConfig({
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

Set `options.cache.enable` on a graph query to generate cache keys and invalidation tags automatically. Module service mutations invalidate matching entries. With caching enabled, cart operations also cache regions, promotion codes, variant price sets, variants, shipping options, sales channels, and customers. [Automatic invalidation](https://docs.medusajs.com/resources/infrastructure-modules/caching/concepts#automatic-cache-invalidation)

```ts
const { data } = await query.graph({
  entity: "product",
  fields: ["id", "title"],
  filters: { id: "prod_1234" },
  options: { cache: { enable: true } },
})
```

### Cache tags for numeric IDs

*(2026-10-medusajs-medusa-release-notes)*

Cache tag generation supports numeric entity IDs. [Numeric IDs in cache tags](https://github.com/medusajs/medusa/pull/17457)
