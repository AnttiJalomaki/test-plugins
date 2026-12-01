# Upgrading and configuration

## Runtime, modules, and security updates

### Node.js and TypeScript minimums (7.0.0-guide)

Prisma 7 requires Node.js 20.19.0 or later and, for TypeScript projects, TypeScript 5.4.0 or later.

### ES module configuration (7.0.0-guide)

Prisma 7 ships as an ES module. Set `"type": "module"` in `package.json`. The upgrade guide uses these `tsconfig.json` settings for TypeScript projects.

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ES2023"
  }
}
```

### Higher Node.js and TypeScript minimums (6.0.0)

Prisma 6 raises the minimum supported versions of both Node.js and TypeScript. Check both versions against the upgrade requirements before updating. [Prisma 6 upgrade guide](https://www.prisma.io/docs/orm/more/upgrade-guides/upgrading-versions/upgrading-to-prisma-6)

### Reserved model names (6.0.0-guide)

Rename any models named `async`, `await`, or `using` before upgrading to Prisma 6, which reserves these names.

### Security update for `effect` (6.19.3)

On the 6.x release line, upgrade to 6.19.3 to get the `effect` dependency update that fixes a security vulnerability.

### Dependency security updates (2026-10-prisma-orm-release-notes)

Upgrade to 7.10.1 for security updates to `mysql2`, `fast-uri`, `deepmerge-ts`, `mariadb`, and `source-map-js`. The update brings the `mariadb` dependency of `@prisma/adapter-mariadb` to 3.5.4. [Release notes](https://github.com/prisma/orm/releases/tag/7.10.1)

## Client and CLI connection configuration

### Client connection options (7.0.0)

`PrismaClient` now requires `adapter` for direct connections or `accelerateUrl` for Accelerate. Migrate calls that pass `datasources` or `datasourceUrl`, and pass an existing Accelerate URL directly to the new option.

```ts
import { PrismaClient } from './generated/prisma/client'
import { withAccelerate } from '@prisma/extension-accelerate'

const prisma = new PrismaClient({
  accelerateUrl: process.env.DATABASE_URL!,
}).$extends(withAccelerate())
```

### Datasource settings for introspection and migrations (7.0.0)

Introspection and migrations now require `prisma.config.ts`. Keep the provider in `schema.prisma`, move `url` and any `shadowDatabaseUrl` to the config, and set its `url` to the former `directUrl` if you used a separate migration connection.

```ts
import { defineConfig, env } from 'prisma/config'

export default defineConfig({
  datasource: {
    url: env('DATABASE_URL'),
    shadowDatabaseUrl: env('SHADOW_DATABASE_URL'),
  },
})
```

### Accelerate URLs in Prisma Config (7.0.0-guide)

CLI commands can use the same `prisma://` or `prisma+postgres://` URL as the application through `datasource.url` in `prisma.config.ts`. A separate direct URL for migrations is optional.

### Legacy CLI configuration (7.0.0)

Remove the `engine` and `adapter` options from Prisma Config. Move `package.json` settings `prisma.schema` and `prisma.seed` to `schema` and `migrations.seed` in Prisma Config.

### Datasource URL in Prisma Config (6.18.0)

Set `engine` to `'classic'` to configure a `datasource.url` for the Rust schema engine in `prisma.config.ts`. Prisma uses this URL in place of the URL in `schema.prisma`.

```ts
import { defineConfig, env } from 'prisma/config'

export default defineConfig({
  engine: 'classic',
  datasource: {
    url: env('DATABASE_URL'),
  },
})
```

## Prisma Config authoring

### Config setup and stabilization

**Early Access `prisma.config.ts` (6.4.0).**

Place `prisma.config.ts` in the directory where you run the Prisma CLI and set `earlyAccess: true`. For the `prismaSchemaFolder` Preview feature, use `schema: { kind: 'multi', folderPath: 'custom/prisma' }` in place of the single-file setting below.

```ts
export default {
  earlyAccess: true,
  schema: {
    kind: 'single',
    filePath: 'custom/prisma/schema.prisma',
  },
}
```

With this config file present, the CLI skips automatic `.env` loading. If your project uses a `.env` file, install `dotenv` and add `import 'dotenv/config'` to the config file.

**Prisma Config exports moved (6.5.0).**

Replace the `@prisma/config` import with `defineConfig` from `prisma/config`. You can also use `satisfies PrismaConfig` with the type imported from `prisma`.

**Prisma Config is generally available (6.13.0).**

Remove `earlyAccess` from stable configs and use `experimental` to opt in to features such as CLI driver adapters. Prisma accepts `prisma.config.{js,ts,mjs,cjs,mts,cts}` and `.config/prisma.{js,ts,mjs,cjs,mts,cts}`, and `migrations.seed` sets the seed command.

```ts
import { defineConfig } from 'prisma/config'

export default defineConfig({
  migrations: { seed: 'tsx db/seed.ts' },
})
```

### Custom migration, view, and TypedSQL paths (Early Access) (6.12.0)

Set `migrations.path`, `views.path`, and `typedSql.path` in `prisma.config.ts` to override the Prisma CLI's schema-relative locations for migrations, SQL view definitions, and TypedSQL queries.

```ts
import { defineConfig } from 'prisma/config'

export default defineConfig({
  earlyAccess: true,
  migrations: { path: './db/migrations' },
  views: { path: './db/views' },
  typedSql: { path: './db/queries' },
})
```

### `prisma init` creates Prisma Config (6.18.0)

Running `prisma init` in a new project now creates `prisma.config.ts` automatically.

### Interface types for `env()` (7.1.0)

The `env()` helper in `prisma/config` now accepts an interface as its type argument. Declare the named variables without adding an index signature.

```ts
import { defineConfig, env } from 'prisma/config'

interface Environment {
  DATABASE_URL: string
}

export default defineConfig({
  datasource: { url: env<Environment>('DATABASE_URL') },
})
```

### Generate Prisma Client without a database URL (7.2.0)

`prisma generate` can run with an undefined `datasource.url`. Pass the environment variable directly so the config can load in a build job where the variable is unset.

```ts
import { defineConfig } from 'prisma/config'

export default defineConfig({
  datasource: { url: process.env.DATABASE_URL },
})
```

## Generation, seeding, and environment cleanup

### Explicit generation and seeding (7.0.0)

Package installation and migration commands no longer generate Prisma Client, and migration commands no longer seed automatically. Run `prisma generate` as part of your build and `prisma db seed` when you intend to seed.

### Removed generation flags (7.0.0)

Drop `--data-proxy`, `--accelerate`, `--no-engine`, and `--allow-no-models` from `prisma generate` scripts.

### Removed generation and seeding flags (7.0.0-guide)

Remove `--skip-generate` from `prisma migrate dev` and `prisma db push` scripts, and remove `--skip-seed` from `prisma migrate dev` scripts. Run `prisma generate` explicitly after `prisma db push` when the client needs updating.

### Removed environment variables (7.0.0)

Remove obsolete engine, generation, and retry settings from deployment and CI configuration.

- Engines and retries — `PRISMA_CLI_QUERY_ENGINE_TYPE`, `PRISMA_CLIENT_ENGINE_TYPE`, `PRISMA_QUERY_ENGINE_BINARY`, `PRISMA_QUERY_ENGINE_LIBRARY`, `PRISMA_CLIENT_NO_RETRY`.
- Generation and seeding — `PRISMA_GENERATE_SKIP_AUTOINSTALL`, `PRISMA_SKIP_POSTINSTALL_GENERATE`, `PRISMA_GENERATE_IN_POSTINSTALL`, `PRISMA_GENERATE_DATAPROXY`, `PRISMA_GENERATE_NO_ENGINE`, `PRISMA_MIGRATE_SKIP_GENERATE`, `PRISMA_MIGRATE_SKIP_SEED`.

## Schema commands and migration diff connections

### Introspection command and per-command URLs

**Introspection command and URL (7.0.0).**

Replace `prisma introspect` with `prisma db pull`. Set the connection URL in Prisma Config when replacing a `prisma db pull --url` invocation.

**Per-command database URL for schema commands (7.2.0).**

Pass `--url` to `prisma db pull`, `prisma db push`, or `prisma migrate dev` to select the database for that invocation without changing Prisma Config.

```sh
npx prisma db pull --url "$DATABASE_URL"
npx prisma db push --url "$DATABASE_URL"
npx prisma migrate dev --url "$DATABASE_URL"
```

### `db execute` connection settings (7.0.0-guide)

`prisma db execute` drops `--schema` and `--url`. Set `datasource.url` and any custom `schema` path in `prisma.config.ts`, then run the command.

```sh
prisma db execute --file ./script.sql
```

### Diff sources and targets (7.0.0)

Use `--from-schema` and `--to-schema` for the former `*-schema-datamodel` flags, and use `--from-config-datasource` or `--to-config-datasource` for the former `*-url` and `*-schema-datasource` flags. A diff can read only one configured datasource, so it can no longer compare two distinct database URLs directly.

```sh
npx prisma migrate diff --from-config-datasource --to-schema prisma/schema.prisma
```

### Shadow database for `migrate diff` (7.0.0-guide)

Replace `prisma migrate diff --shadow-database-url` with `datasource.shadowDatabaseUrl` in `prisma.config.ts`.

### Local D1 CLI connections (7.0.0)

Replace `db pull --local-d1` or `migrate diff --from-local-d1` and `--to-local-d1` by pointing Prisma Config at the local D1 database file. For a diff, select that connection with `--from-config-datasource` or `--to-config-datasource`.

```ts
import { listLocalDatabases } from '@prisma/adapter-d1'
import { defineConfig } from 'prisma/config'

const database = listLocalDatabases().pop()
if (!database) throw new Error('No local D1 database found')

export default defineConfig({ datasource: { url: `file://${database}` } })
```

### D1 and Turso/LibSQL schema commands (Early Access) (6.6.0)

Connect the CLI through `migrate.adapter` in `prisma.config.ts`. Early Access is limited to `prisma db push`, `prisma db pull`, and `prisma migrate diff`.

```ts
import type { PrismaConfig } from 'prisma'
import { PrismaD1HTTP } from '@prisma/adapter-d1'
import 'dotenv/config'

type Env = {
  CLOUDFLARE_D1_TOKEN: string
  CLOUDFLARE_ACCOUNT_ID: string
  CLOUDFLARE_DATABASE_ID: string
}

export default {
  earlyAccess: true,
  schema: 'prisma/schema.prisma',
  migrate: {
    async adapter(env) {
      return new PrismaD1HTTP(env)
    },
  },
} satisfies PrismaConfig<Env>
```

## Prisma 7 and Prisma 8 coexistence

### Prisma 7 and 8 in the same project (7.10.0)

Install `@prisma/prisma7` alongside `prisma@8` and pair the Prisma 7 CLI with the matching `@prisma/client`. Run Prisma 7 commands with `npx prisma7` and Prisma 8 commands with `npx prisma`.

```sh
npm install --save-dev prisma@8 @prisma/prisma7@7.10.0
npm install @prisma/client@7.10.0
npx prisma7 generate
```

Prisma 7 resolves an explicit `--config` first, then root-level `prisma7.config.*`, then `.config/prisma7.*`, then legacy `prisma.config.*` files. It accepts `.js`, `.ts`, `.mjs`, `.cjs`, `.mts`, and `.cts`. Prisma 7's `init` writes `prisma7.config.ts`, and a load error in a version-specific config stops discovery.

```ts
// prisma7.config.ts
import { defineConfig } from '@prisma/prisma7/config'

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
})
```

## Prisma Next facade and contract upgrades

### Database facade packages (0.17.0)

Replace direct `@prisma-next/*` dependencies with one facade for your database (`@prisma/orm-postgres`, `@prisma/orm-sqlite`, or `@prisma/orm-mongo`) plus any `@prisma/orm-extension-*` packs you use. Regenerate the contract to rewrite generated imports to facade entry points. The package switch itself preserves `contractHash`. [Application upgrade recipe](https://github.com/prisma/prisma/blob/v0.17.0/skills/upgrade/prisma-next-upgrade/upgrades/0.16-to-0.17/) · [Extension author upgrade recipe](https://github.com/prisma/prisma/blob/v0.17.0/skills/extension-author/prisma-8-extension-upgrade/upgrades/0.16-to-0.17/)

```json
{
  "dependencies": {
    "@prisma/orm-postgres": "0.17.0"
  }
}
```

### Configuration key renames (0.17.0)

Replace `extensionPacks` with `extensions` in `prisma-next.config.ts`, the TypeScript builder, client options, and the emitted contract. This change alters contract hashes, so re-emit the contract and re-anchor your migrations. Use `contract.source.format` in place of `contract.source.sourceFormat` and pass `output` to the facade's `defineConfig` in place of `outputPath`.

### Bare hexadecimal content hashes (0.17.0)

Use bare hex in contracts, migration manifests, refs, CLI output, and database markers. Loaders reject the old `sha256:` prefix. The format change preserves the contract digest but changes `migrationHash` values. Use the upgrade recipe's codemod to convert checked-in migration trees.

### Shared migration contract snapshots (0.17.0)

Each migrations root stores snapshots at `migrations/snapshots/<hex>/`, and each `migration.ts` imports its starting and ending contracts from that store. Convert existing sibling snapshots and ref-paired copies with `scripts/migrate-migrations-layout.mjs`, which verifies that the layout conversion preserves each `migrationHash`.

### Structured errors (0.17.0)

Use `isStructuredError(error)` and branch on the envelope's `NAMESPACE.SUBCODE` code. Replace catches based on removed error classes or legacy codes. The envelope's `docsUrl` points to the reference for that code.

```ts
if (isStructuredError(error) && error.code === 'PSL.PARSE_FAILED') {
  report(error.meta.diagnostics)
}
```
