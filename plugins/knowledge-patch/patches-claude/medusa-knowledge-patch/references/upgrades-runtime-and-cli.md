# Upgrades, runtime, configuration, and CLI

## Dependencies and release upgrades

### Required MikroORM 6 upgrade
Version boundary: Changed in 2.4.0

Update the MikroORM entries in `package.json` alongside the Medusa packages. Run your package manager's install command to update the lockfile.

```json
{
  "dependencies": {
    "@mikro-orm/core": "6.4.3",
    "@mikro-orm/knex": "6.4.3",
    "@mikro-orm/migrations": "6.4.3",
    "@mikro-orm/postgresql": "6.4.3"
  },
  "devDependencies": {
    "@mikro-orm/cli": "6.4.3"
  }
}
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.4.0>

### Bundled core dependencies
Version boundary: Changed in 2.11.0

Medusa now installs its core dependencies internally via `@medusajs/deps`. To upgrade, remove `@mikro-orm/core`, `@mikro-orm/knex`, `@mikro-orm/migrations`, `@mikro-orm/postgresql`, `awilix`, and `pg` from your dependencies and `@mikro-orm/cli` from your dev dependencies. Reinstall dependencies, save the release's codemod as `replace-imports.js` at the application root, run `node replace-imports.js`, and start the application.

Explicit imports and `require` calls move from `@mikro-orm/<subpath>` to `@medusajs/framework/mikro-orm/<subpath>`, from `awilix` to `@medusajs/framework/awilix`, and from `pg` to `@medusajs/framework/pg`. The codemod also maps the OpenTelemetry packages `instrumentation-pg`, `resources`, `sdk-node`, and `sdk-trace-node` to the corresponding `@medusajs/framework/opentelemetry/<subpath>` imports.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.11.0>

### Corrected 2.22.5 package release
Version boundary: Changed in 2.22.6

2.22.6 supersedes 2.22.5, which shipped with missing package files. The corrected release includes build output when the Draft Order and Loyalty plugins are packed with Yarn.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.6>

### Core package licensing
Version boundary: Changed in 2.23.1

Medusa’s core packages are licensed solely under MIT.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.23.1>

## Scaffolding and CLI

### Project names with dots
Version boundary: Changed in 2.9.0

`create-medusa-app` rejects project names containing a dot.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.9.0>

### Package manager selection for new projects
Version boundary: Changed in 2.13.0

`create-medusa-app` installs with the package manager used to launch it. Override the selection with `--use-npm`, `--use-yarn`, or `--use-pnpm`.

```bash
npx create-medusa-app@latest --use-pnpm
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Build with a missing configuration file
Version boundary: Changed in 2.13.0

`medusa build` tolerates a missing Medusa configuration file.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

### Monorepo scaffolding
Version boundary: Changed in 2.14.0

Both `create-medusa-app` and `medusa new` now scaffold the `dtc-starter` monorepo with separate backend and storefront packages. The `medusa-starter-default` and Next.js Starter Storefront repositories are deprecated in favor of the unified starter.

```bash
yarn dlx create-medusa-app@latest my-medusa-store
```

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.14.0>

## Runtime and configuration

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

### Framework resource files
Version boundary: Changed in 2.6.0

The framework resource loader only loads JavaScript and TypeScript files.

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

### Next.js storefront runtime
Version boundary: unversioned, documented as of 2026-01-22

The Next.js storefront is incompatible with Node.js 25.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.13.0>

## Migrations and Medusa Cloud

### Cross-module data migration scripts
Version boundary: Added in 2.3.0

`medusa db:migrate` automatically runs files in `src/migration-scripts` from the project, plugins, and Medusa core. Each file should export a default function with access to the dependency container, and a script runs only once if it succeeds.

Source: <https://api.github.com/repos/medusajs/medusa/releases/tags/v2.3.0>

### Skipping migrations
Version boundary: Changed in 2.21.1

The `--skip-migrations` flag now skips migrations as requested.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.21.1>

### Modules without a migrations folder
Version boundary: Changed in 2.22.1

The migration runner skips modules that have no migrations folder.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

### Cloud redeploy after database restore or import
Version boundary: unversioned, documented as of 2026-10-23

The Cloud documentation calls for a redeploy after restoring or importing a database.

Source: <https://github.com/medusajs/medusa/releases/tag/v2.22.1>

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
