---
name: drizzle-knowledge-patch
description: "Drizzle ORM"
---

# Drizzle knowledge patch

## References

- [Migrations and Drizzle Kit](references/migrations-and-kit.md)
- [Queries and Runtime](references/queries-and-runtime.md)
- [Schema Validation](references/schema-validation.md)

## Breaking changes and deprecations

### Relational Queries v1 removal
Version boundary: Removed in v1.0.0-rc.1 (PostgreSQL), v1.0.0-rc.3 (MySQL), and v1.0.0-rc.4 (SQLite)

Move calls from the old `db._query` API to Relational Queries v2. SQLite entity types also drop the old `TSchema` and `TFullSchema` generic arguments.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### `drizzle-zod` deprecation
Version boundary: Deprecated in drizzle-orm@1.0.0-beta.15

Install `zod` and import `createSelectSchema`, `createInsertSchema`, and `createUpdateSchema` from `drizzle-orm/zod`. The deprecated `drizzle-zod` package can still be used, and new updates go directly into Drizzle ORM.

Source: <https://orm.drizzle.team/docs/zod>

### Other upgrade notes

- [Prepared and raw query APIs](references/queries-and-runtime.md#prepared-and-raw-query-apis)
- [SQLite dialect and migrator exports](references/migrations-and-kit.md#sqlite-dialect-and-migrator-exports)
- [Effect version and PostgreSQL API](references/queries-and-runtime.md#effect-version-and-postgresql-api)
- [Cast codecs and proxy parsing](references/queries-and-runtime.md#cast-codecs-and-proxy-parsing)
- [SQLite proxy executors](references/queries-and-runtime.md#sqlite-proxy-executors)
- [Replica routing](references/queries-and-runtime.md#replica-routing)

## Common workflows

- [Check migrations and resolve branch conflicts](references/migrations-and-kit.md#migration-checks-and-branches).
- [Use Kit JSON output, the SDK, and non-interactive migration hints](references/migrations-and-kit.md#cli-sdk-and-automation).
- [Set casing for tables, views, and schemas](references/queries-and-runtime.md#entity-level-casing).
- [Configure relational filters, query strategies, and caching](references/queries-and-runtime.md#relational-queries).
- [Select insert columns, insert from a query, and count rows](references/queries-and-runtime.md#inserts-joins-and-counts).
- [Configure client parsers and codecs](references/queries-and-runtime.md#driver-parsing-and-codecs).
- [Generate and customize Zod schemas](references/schema-validation.md#schema-generation-and-customization).
