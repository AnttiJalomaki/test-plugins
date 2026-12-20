---
name: drizzle-knowledge-patch
description: Use when working with Drizzle ORM queries, drivers, or schema validation, or with Drizzle Kit migrations.
---

# Drizzle ORM knowledge patch

## References

- [Migrations and Drizzle Kit](references/migrations-and-kit.md)
- [Queries and Runtime](references/queries-and-runtime.md)
- [Schema Validation](references/schema-validation.md)

## Breaking changes, deprecations, and fixes

### Relational Queries v1 removal
Version boundary: Removed in v1.0.0-rc.1 (PostgreSQL), v1.0.0-rc.3 (MySQL), and v1.0.0-rc.4 (SQLite)

Move calls from the old `db._query` API to Relational Queries v2. SQLite entity types also drop the old `TSchema` and `TFullSchema` generic arguments.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### `drizzle-zod` deprecation
Version boundary: Deprecated in drizzle-orm@1.0.0-beta.15

Install `zod` and import `createSelectSchema`, `createInsertSchema`, and `createUpdateSchema` from `drizzle-orm/zod`. The deprecated `drizzle-zod` package can still be used, and new updates go directly into Drizzle ORM.

Source: <https://orm.drizzle.team/docs/zod>

### SQL identifier and alias escaping
Version boundary: Changed in 0.45.2

Drizzle ORM now correctly escapes identifiers passed to `sql.identifier()` and aliases passed to `sql.as()`, fixing a potential SQL injection vulnerability.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/0.45.2>

## Common workflows

- [Kit JSON output and SDK](references/migrations-and-kit.md#kit-json-output-and-sdk)
- [Non-interactive migration hints](references/migrations-and-kit.md#non-interactive-migration-hints)
- [Empty relational filters](references/queries-and-runtime.md#empty-relational-filters)
- [Select schemas for views and enums](references/schema-validation.md#select-schemas-for-views-and-enums)
- [Field refinements and replacements](references/schema-validation.md#field-refinements-and-replacements)
