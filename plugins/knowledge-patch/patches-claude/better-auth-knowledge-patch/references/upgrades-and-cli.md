# Upgrades, CLI, and Compatibility

## CLI setup and command output

### Standalone auth CLI

_Source: `1.5-guide`._

The new CLI runs as `npx auth`. Its interactive `init` scaffolds the auth configuration, database adapter, and framework integration. `migrate`, `generate`, and `upgrade` are available through this entry point. Use `generate --adapter` to generate a schema without a full auth configuration.

```sh
npx auth init
npx auth generate --adapter drizzle
```

### Auth configuration discovery

For CLI discovery, put `auth.ts` in the project root, `lib/`, or `utils/`, optionally under `src/`, `app/`, or `server/`. Export the auth instance as `auth` or as the default export.

### CLI schema and diagnostics

`npx auth@latest migrate` applies schema changes for built-in Kysely connections and honors PostgreSQL's `search_path`. For Prisma and Drizzle, run `npx auth@latest generate --output <path>` and apply the result with your ORM's migration tool. Run `npx auth@latest info --config ./lib/auth.ts --json` for diagnostics with secrets, API keys, and database URLs redacted.

### CLI output and exit codes

_Source: `2026-11-better-auth-release-notes`._

From 1.7.19, prompts go to stderr, missing input in CI or without a terminal exits with code 2, cancellation exits with 130, and command failures exit with 1. Scripts can parse `auth info --json --copy` as JSON and read the `BETTER_AUTH_SECRET` line directly from `auth secret` on stdout. [Noninteractive prompts](https://github.com/better-auth/better-auth/pull/12286) · [Command output](https://github.com/better-auth/better-auth/pull/12287) · [Exit codes](https://github.com/better-auth/better-auth/pull/12275)

### CLI with Bun SQLite

Run CLI commands that load a config importing `bun:sqlite` with Bun itself, for example `bunx --bun auth@latest generate`. The flag keeps the CLI from loading the config under Node.

## Schema generation, migrations, and checks

### CLI schema generation

_Source: `1.3.0`._

The CLI supports custom adapters that implement `createSchema`. Schema generation honors `useNumberId`, including `serial` primary keys in generated PostgreSQL Drizzle schemas.

### CLI-managed database indexes

_Source: `1.4.0`._

The CLI now includes database indexes in schema generation and migration. Rerun `generate` or `migrate` for the database workflow you use.

### Programmatic migrations

For built-in Kysely connections, including D1 inside a Worker, inspect `toBeCreated` and `toBeAdded` before applying schema changes with `runMigrations()`.

```ts
import { getMigrations } from "better-auth/db/migration";

const { toBeCreated, toBeAdded, runMigrations } = await getMigrations(auth.options);
if (toBeCreated.length || toBeAdded.length) await runMigrations();
```

### Required columns in CLI migrations

_Source: `1.7.1`._

The CLI refuses to add a required column without a default to a table that already contains rows. Give the column a default or backfill it in a staged migration before making it required.

### Database validation at startup and migration time

_Source: `2026-09-better-auth-release-notes`._

In 1.7.3, the Kysely, Drizzle, and Prisma adapters validate the database schema during initialization by default, including in production. Detected mismatches block auth requests, and `auth generate` can flag required fields the library never writes while `auth migrate` stops if those columns require manual repair.

### Read-only schema checks

_Source: `2026-09-better-auth-release-notes`._

Run `npx auth@latest check` or `npx auth@latest check schema` to validate the configured adapter schema without writing changes. Both commands were added in 1.7.6.

### Prisma back-relations in generated schemas

_Source: `2026-11-better-auth-release-notes`._

In 1.7.28, `auth generate` reuses an existing Prisma back-relation even if its field has another name. From 1.7.29, a missing back-relation uses the `@relation` name of the foreign-key side, and generation fails if it cannot add a valid relation. [Existing back-relations](https://github.com/better-auth/better-auth/pull/12896) · [Named relation generation](https://github.com/better-auth/better-auth/pull/12954)

## Package and runtime compatibility

### ESM-only distribution

_Source: `1.4.0`._

The package is now ESM-only. Use ESM imports when upgrading integrations that load it as CommonJS.

### Minimal server entry point

_Source: `1.4.0`._

With an adapter such as Prisma, Drizzle, or MongoDB, import `betterAuth` from `better-auth/minimal` to omit Kysely from the server bundle. Use the main entry point for direct database connections.

### Zod and client-derived types

_Source: `1.3.0`._

Validation schemas now use Zod 4. The `inferAuth` utility infers auth types from the client.

### SQLite peer dependency

_Source: `2026-09-better-auth-release-notes`._

In 1.7.5, the core library dropped its optional `better-sqlite3` peer dependency. Applications that instantiate the driver still declare it directly.

### Shared better-call peer dependency

_Source: `2026-11-better-auth-release-notes`._

From 1.7.24, official packages accept a shared `better-call` 1.4 patch release at or above 1.4.5 as a peer. [Peer range](https://github.com/better-auth/better-auth/pull/12502)

### Beta installation track

Install `better-auth@beta` to try the next minor release. Changes that require code, configuration, or schema updates go through beta before reaching stable.

## Coordinated security upgrades

### June security update for the 1.6 line

_Source: `1.6.0`._

The June 2026 security update names `better-auth@1.6.14` as the stable upgrade target at publication. Upgrade directly installed scoped packages such as `@better-auth/sso`, `@better-auth/scim`, and `@better-auth/oauth-provider` alongside core. [June security update](https://better-auth.com/blog/security-update-june-2026)

### Core and legacy OIDC/MCP patch versions

_Source: `1.6.0`._

`better-auth@1.6.11` covers OAuth account-link ownership, device-flow owner binding, organization invitation ownership, and legacy OIDC/MCP refresh-token handling and protocol defaults. The organization invitation fix has a compatibility follow-up in `1.6.14`, and the stable fix for legacy OIDC/MCP redirect URI validation is in `1.6.13`.

### SSO and SCIM patch versions

_Source: `1.6.0`._

Upgrade to `@better-auth/sso@1.6.11` for the provider-registration URL validation and authorization fixes. For session cleanup after SCIM user deletion, update both `better-auth` and `@better-auth/scim` to at least `1.6.11`.

### OAuth Provider patch versions

_Source: `1.6.0`._

OAuth client privilege checks are fixed in `@better-auth/oauth-provider@1.6.5`. For authorization-code redemption, update both core and the OAuth Provider package to at least `1.6.11`, which also covers the OAuth Provider refresh-token rotation fix.

### OAuth resource indicators and SCIM provider ownership

_Source: `1.6.0`._

The June update lists `@better-auth/oauth-provider@1.7.0-beta.4` for the OAuth resource indicator fix and `@better-auth/scim@1.7.0-beta.4` for the SCIM provider ownership fix. If staying on `1.6.x`, check the corresponding advisories for available workarounds. [OAuth advisory](https://github.com/better-auth/better-auth/security/advisories/GHSA-p2fr-6hmx-4528) · [SCIM advisory](https://github.com/better-auth/better-auth/security/advisories/GHSA-j8v8-g9cx-5qf4)

### Magic Link upgrade

_Source: `2026-09-better-auth-release-notes`._

Upgrade to 1.7.7 together on all servers that share verification storage, request fresh Magic Links, and restart pending OAuth and SAML sign-ins. The patch works with the existing database schema. [Advisory and custom storage guidance](https://github.com/better-auth/better-auth/security/advisories/GHSA-965c-763c-88jm)

### OAuth Proxy upgrades

_Source: `2026-09-better-auth-release-notes`._

The legacy `/oauth-proxy-callback` endpoint was deprecated in 1.7.3 and is slated for removal in the next minor release. Upgrade every OAuth Proxy participant together when deploying 1.7.7. [OAuth Proxy upgrade guide](https://www.better-auth.com/docs/plugins/oauth-proxy#upgrading-existing-deployments)
