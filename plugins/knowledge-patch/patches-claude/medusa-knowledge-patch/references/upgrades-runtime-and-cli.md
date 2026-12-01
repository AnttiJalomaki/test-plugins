# Upgrades, runtime, configuration, and CLI

## Dependency ownership and validator upgrades

### Bundled core dependencies (2.11.0)

When upgrading, remove `@mikro-orm/core`, `@mikro-orm/knex`, `@mikro-orm/migrations`, `@mikro-orm/postgresql`, `@mikro-orm/cli`, `awilix`, and `pg` from your project's dependencies and reinstall. The runtime supplies these through `@medusajs/deps`. [Dependency bundling](https://github.com/medusajs/medusa/pull/13439)

Update imports and `require` calls to use `@medusajs/framework/mikro-orm/<subpath>`, `@medusajs/framework/awilix`, and `@medusajs/framework/pg`. For OpenTelemetry's `instrumentation-pg`, `resources`, `sdk-node`, and `sdk-trace-node`, use the corresponding `@medusajs/framework/opentelemetry/<subpath>` exports.

```ts
import { Migration } from "@medusajs/framework/mikro-orm/migrations"
import { asValue } from "@medusajs/framework/awilix"
```

### Required MikroORM 6 dependency upgrade (2.4.0)

When upgrading to 2.4.0, update the MikroORM entries in `package.json` alongside the application packages. Run your package manager's install command to refresh the lockfile.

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

### Framework-owned Zod imports (2.13.0)

Use `@medusajs/framework/zod` in custom code to share the framework's Zod version and resolve it under pnpm's dependency isolation. The CLI can rewrite existing imports after you upgrade. [Framework export](https://github.com/medusajs/medusa/pull/14441) · [Codemod](https://github.com/medusajs/medusa/pull/14520)

```ts
import { z } from "@medusajs/framework/zod"
```

```sh
npx medusa codemod replace-zod-imports
```

### Zod v4 for custom validators (2.14.0)

Medusa upgrades its validators to Zod v4, and backends declaring `zod` directly should install `4.2.0`. Migrate custom schemas to the unified `error` option, pass an explicit key schema to `z.record`, and use `z.treeifyError(err)` for nested validation errors. [Zod v4 migration guide](https://zod.dev/v4/changelog)

```ts
import { z } from "@medusajs/framework/zod"

const schema = z.object({
  email: z.email({ error: "Enter a valid email address" }),
  labels: z.record(z.string(), z.string()),
})
```

## Security, package corrections, and licensing

### Corrected 2.22.6 packages

(2026-11-medusajs-medusa-release-notes)

Upgrade from 2.22.5 to 2.22.6 to get the security hardening with complete package files. The corrected release includes the missing build output for the Yarn-packed Draft Order and Loyalty plugins. [2.22.6 release](https://github.com/medusajs/medusa/releases/tag/v2.22.6) · [Plugin packaging fix](https://github.com/medusajs/medusa/pull/17734)

### DOMPurify security update

(2026-10-medusajs-medusa-release-notes)

2.22.1 updates DOMPurify to 3.4.17 with fixes for GHSA-cg2g-xh64-v4q7, GHSA-mrv2-3pqr-j5jr, and GHSA-c6gr-qvv4-5v3f. [Dependency security update](https://github.com/medusajs/medusa/pull/17467)

### Core package licensing

(2026-11-medusajs-medusa-release-notes)

As of 2.23.1, the core packages are distributed under the MIT license. [Core package license](https://github.com/medusajs/medusa/pull/17990)

## Migrations and data scripts

### Cross-module data migration scripts (2.3.0)

Place a default-exported function in a file under `src/migration-scripts` to migrate data across modules through the dependency container. `medusa db:migrate` discovers these scripts in the project, plugins, and core and records successful runs so each script runs only once successfully.

### Migration skipping

(2026-09-medusajs-medusa-release-notes)

From 2.21.1, passing `--skip-migrations` skips migration execution. [CLI flag fix](https://github.com/medusajs/medusa/pull/16467)

### Modules without migration folders

(2026-10-medusajs-medusa-release-notes)

Migration runs skip modules that have no migrations directory. [Migration discovery](https://github.com/medusajs/medusa/pull/17441)

## Scaffolding and CLI output

### Monorepo scaffolding (2.14.0)

`create-medusa-app` and `medusa new` now scaffold `dtc-starter` with separate backend and storefront packages. The standalone `medusa-starter-default` and `nextjs-starter-medusa` templates are deprecated. [Scaffolding change](https://github.com/medusajs/medusa/pull/14999)

### Package manager selection for new projects (2.13.0)

`create-medusa-app` installs dependencies with the package manager used to launch it. Override the choice with `--use-npm`, `--use-yarn`, or `--use-pnpm`. [Package manager support](https://github.com/medusajs/medusa/pull/14443)

```sh
pnpm dlx create-medusa-app@latest
```

### Project names cannot contain dots (2.9.0)

`create-medusa-app` now rejects project names containing a dot. [Project name validation](https://github.com/medusajs/medusa/pull/13042)

### Versioned OpenAPI output (2.14.0)

The OpenAPI CLI can version generated specifications. [OpenAPI output versioning](https://github.com/medusajs/medusa/pull/15123)

## Runtime, environment, and resource loading

### Production default for `medusa start` (2.5.0)

`medusa start` uses `NODE_ENV=production` when `NODE_ENV` is unset.

### Base environment file loading (2.5.0)

The environment loader always loads `.env` alongside the environment-specific file.

### Framework resource discovery (2.6.0)

The framework resource loader now discovers JavaScript and TypeScript files only.

### Cluster mode for servers and workers (2.11.0)

The CLI supports running both servers and workers in cluster mode. [Cluster support](https://github.com/medusajs/medusa/pull/13601)

### Next.js storefront runtime (2.13.0)

Use a supported Node.js version for Next.js storefronts. Node.js 25 is incompatible. [Storefront compatibility](https://github.com/medusajs/medusa/pull/14538)

## Database and Redis configuration

### Database connection pool options (2.6.0)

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

### Default Redis retries (2.3.0)

Redis connections now have a default retry strategy.

### Redis locking in Cloud (2.7.0)

Cloud deployments now enable Redis locking by default. [Redis locking default](https://github.com/medusajs/medusa/pull/12017)

### Redis workflow engine options type

(2026-09-medusajs-medusa-release-notes)

In 2.21.2, the `workflow-engine-redis` module options type expects `RedisWorkflowsOptions` under the `redis` property. [Redis workflow engine typing](https://github.com/medusajs/medusa/pull/16730)

### Cloud database restores and imports

(2026-10-medusajs-medusa-release-notes)

Redeploy the Cloud environment after restoring or importing its database. [Database restore and import guidance](https://github.com/medusajs/medusa/pull/17396)

## Logging and health checks

### Custom logger (2.10.0)

Set the top-level `logger` option in `medusa-config.ts` to a class that implements the `Logger` interface. [Logger interface](https://github.com/medusajs/medusa/blob/a1949a3c4d079e04233d80edd09f56248d711f41/packages/core/types/src/logger/index.ts#L1-L18)

```ts
import { defineConfig } from "@medusajs/framework/utils"
import { MyCustomLogger } from "./custom-logger"

export default defineConfig({ logger: MyCustomLogger })
```

### Health checks in all running modes (2.2.0)

The health endpoint is available in every running mode, including worker mode.

### Health endpoint logging (2.6.0)

Health-check requests are omitted from the application's request logs.
