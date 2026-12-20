---
name: drizzle-knowledge-patch
description: Use when working with Drizzle ORM and Drizzle Kit release changes, migrations, queries, drivers, or Zod schema validation.
---

# Drizzle ORM knowledge patch

## References

- [Migrations and Drizzle Kit](references/migrations-and-kit.md)
- [Queries and Runtime](references/queries-and-runtime.md)
- [Schema Validation](references/schema-validation.md)

## Breaking changes, deprecations, and fixes

- [Relational Queries v1 removal](references/queries-and-runtime.md#relational-queries-v1-removal)
- [Prepared and raw query APIs](references/queries-and-runtime.md#prepared-and-raw-query-apis)
- [SQLite dialect and migrator exports](references/queries-and-runtime.md#sqlite-dialect-and-migrator-exports)
- [PostgreSQL array utility imports](references/queries-and-runtime.md#postgresql-array-utility-imports)
- [Codecs for custom PostgreSQL columns](references/queries-and-runtime.md#codecs-for-custom-postgresql-columns)
- [Effect version and PostgreSQL API](references/queries-and-runtime.md#effect-version-and-postgresql-api)
- [`drizzle-zod` deprecation](references/schema-validation.md#drizzle-zod-deprecation)
- [SQL identifier and alias escaping](references/queries-and-runtime.md#sql-identifier-and-alias-escaping)

## Common workflows

- [Kit JSON output and SDK](references/migrations-and-kit.md#kit-json-output-and-sdk)
- [Non-interactive migration hints](references/migrations-and-kit.md#non-interactive-migration-hints)
- [SQLite migration branches](references/migrations-and-kit.md#sqlite-migration-branches)
- [PostgreSQL and MySQL migration branches](references/migrations-and-kit.md#postgresql-and-mysql-migration-branches)
- [Netlify DB driver](references/queries-and-runtime.md#netlify-db-driver)
- [Entity-level casing](references/queries-and-runtime.md#entity-level-casing)
- [Opt-in JIT mappers](references/queries-and-runtime.md#opt-in-jit-mappers)
- [Select schemas for views and enums](references/schema-validation.md#select-schemas-for-views-and-enums)
- [Field refinements and replacements](references/schema-validation.md#field-refinements-and-replacements)
- [Zod instance and coercion options](references/schema-validation.md#zod-instance-and-coercion-options)
