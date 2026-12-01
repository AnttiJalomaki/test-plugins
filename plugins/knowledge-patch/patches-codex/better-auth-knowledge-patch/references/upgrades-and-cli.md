# Upgrades, CLI, and Compatibility

[Return to the skill index](../SKILL.md).

## CLI setup, generation, and migrations

### CLI schema generation (1.3.0)

The CLI supports custom adapters that implement `createSchema`. Schema generation honors `useNumberId`, including `serial` primary keys in generated PostgreSQL Drizzle schemas.

### CLI-managed database indexes (1.4.0)

The CLI now includes database indexes in schema generation and migration. Rerun `generate` or `migrate` for the database workflow you use.

### Standalone auth CLI (1.5-guide)

The new CLI runs as `npx auth`. Its interactive `init` scaffolds the auth configuration, database adapter, and framework integration. `migrate`, `generate`, and `upgrade` are available through this entry point. Use `generate --adapter` to generate a schema without a full auth configuration.

```sh
npx auth init
npx auth generate --adapter drizzle
```

### Required columns in CLI migrations (1.7.1)

The CLI refuses to add a required column without a default to a table that already contains rows. Give the column a default or backfill it in a staged migration before making it required.

### CLI schema and diagnostics

`npx auth@latest migrate` applies schema changes for built-in Kysely connections and honors PostgreSQL's `search_path`. For Prisma and Drizzle, run `npx auth@latest generate --output <path>` and apply the result with your ORM's migration tool. Run `npx auth@latest info --config ./lib/auth.ts --json` for diagnostics with secrets, API keys, and database URLs redacted.

### Programmatic migrations

For built-in Kysely connections, including D1 inside a Worker, inspect `toBeCreated` and `toBeAdded` before applying schema changes with `runMigrations()`.

```ts
import { getMigrations } from "better-auth/db/migration";

const { toBeCreated, toBeAdded, runMigrations } = await getMigrations(auth.options);
if (toBeCreated.length || toBeAdded.length) await runMigrations();
```

### Auth configuration discovery

For CLI discovery, put `auth.ts` in the project root, `lib/`, or `utils/`, optionally under `src/`, `app/`, or `server/`. Export the auth instance as `auth` or as the default export.

### CLI with Bun SQLite

Run CLI commands that load a config importing `bun:sqlite` with Bun itself, for example `bunx --bun auth@latest generate`. The flag keeps the CLI from loading the config under Node.

### Read-only schema checks (2026-09-better-auth-release-notes)

Run `npx auth@latest check` or `npx auth@latest check schema` to validate the configured adapter schema without writing changes. Both commands were added in 1.7.6.

### CLI output and exit codes (2026-11-better-auth-release-notes)

From 1.7.19, prompts go to stderr, missing input in CI or without a terminal exits with code 2, cancellation exits with 130, and command failures exit with 1. Scripts can parse `auth info --json --copy` as JSON and read the `BETTER_AUTH_SECRET` line directly from `auth secret` on stdout. [Noninteractive prompts](https://github.com/better-auth/better-auth/pull/12286) · [Command output](https://github.com/better-auth/better-auth/pull/12287) · [Exit codes](https://github.com/better-auth/better-auth/pull/12275)

### Prisma back-relations in generated schemas (2026-11-better-auth-release-notes)

In 1.7.28, `auth generate` reuses an existing Prisma back-relation even if its field has another name. From 1.7.29, a missing back-relation uses the `@relation` name of the foreign-key side, and generation fails if it cannot add a valid relation. [Existing back-relations](https://github.com/better-auth/better-auth/pull/12896) · [Named relation generation](https://github.com/better-auth/better-auth/pull/12954)

## Runtime and dependency compatibility

### ESM-only distribution (1.4.0)

The package is now ESM-only. Use ESM imports when upgrading integrations that load it as CommonJS.

### Beta installation track

Install `better-auth@beta` to try the next minor release. Changes that require code, configuration, or schema updates go through beta before reaching stable.

### Duplicate request-state modules

For the `No request state found` error, check `better-auth`, `@better-auth/core`, and `better-call` for duplicate resolutions and align compatible dependency versions. For example, run `pnpm why @better-auth/core`. On Next.js, `serverExternalPackages: ["better-auth"]` can keep the server bundler from instantiating an extra copy.

### SQLite peer dependency (2026-09-better-auth-release-notes)

In 1.7.5, the core library dropped its optional `better-sqlite3` peer dependency. Applications that instantiate the driver still declare it directly.

### Shared better-call peer dependency (2026-11-better-auth-release-notes)

From 1.7.24, official packages accept a shared `better-call` 1.4 patch release at or above 1.4.5 as a peer. [Peer range](https://github.com/better-auth/better-auth/pull/12502)

## Coordinated security upgrades

### June security update for the 1.6 line (1.6.0)

The June 2026 security update names `better-auth@1.6.14` as the stable upgrade target at publication. Upgrade directly installed scoped packages such as `@better-auth/sso`, `@better-auth/scim`, and `@better-auth/oauth-provider` alongside core. [June security update](https://better-auth.com/blog/security-update-june-2026)

### Core and legacy OIDC/MCP patch versions (1.6.0)

`better-auth@1.6.11` covers OAuth account-link ownership, device-flow owner binding, organization invitation ownership, and legacy OIDC/MCP refresh-token handling and protocol defaults. The organization invitation fix has a compatibility follow-up in `1.6.14`, and the stable fix for legacy OIDC/MCP redirect URI validation is in `1.6.13`.

### SSO and SCIM patch versions (1.6.0)

Upgrade to `@better-auth/sso@1.6.11` for the provider-registration URL validation and authorization fixes. For session cleanup after SCIM user deletion, update both `better-auth` and `@better-auth/scim` to at least `1.6.11`.

### OAuth Provider patch versions (1.6.0)

OAuth client privilege checks are fixed in `@better-auth/oauth-provider@1.6.5`. For authorization-code redemption, update both core and the OAuth Provider package to at least `1.6.11`, which also covers the OAuth Provider refresh-token rotation fix.

### OAuth resource indicators and SCIM provider ownership (1.6.0)

The June update lists `@better-auth/oauth-provider@1.7.0-beta.4` for the OAuth resource indicator fix and `@better-auth/scim@1.7.0-beta.4` for the SCIM provider ownership fix. If staying on `1.6.x`, check the corresponding advisories for available workarounds. [OAuth advisory](https://github.com/better-auth/better-auth/security/advisories/GHSA-p2fr-6hmx-4528) · [SCIM advisory](https://github.com/better-auth/better-auth/security/advisories/GHSA-j8v8-g9cx-5qf4)

### Magic Link upgrade (2026-09-better-auth-release-notes)

Upgrade to 1.7.7 together on all servers that share verification storage, request fresh Magic Links, and restart pending OAuth and SAML sign-ins. The patch works with the existing database schema. [Advisory and custom storage guidance](https://github.com/better-auth/better-auth/security/advisories/GHSA-965c-763c-88jm)
