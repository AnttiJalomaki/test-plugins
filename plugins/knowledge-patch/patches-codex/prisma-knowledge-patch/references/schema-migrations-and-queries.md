# Schema, migrations, and queries

## Schema structure and introspection

### Multi-line schema comments

(6.1.0)

Prisma schemas accept `/* ... */` block comments across multiple lines.

```prisma
/*
 * Fields used for account lookup.
 */
model User {
  id Int @id
}
```

### SQLite supports `Json` fields and enums

(6.2.0)

With a `sqlite` datasource, models can now declare `Json` fields and use schema enums as field types.

```prisma
datasource db {
  provider = "sqlite"
  url      = "file:./dev.db"
}

model User {
  id          Int  @id @default(autoincrement())
  preferences Json
  role        Role
}

enum Role {
  Customer
  Admin
}
```

### Explicit schema folders and migration placement

(6.6.0)

With the `prismaSchemaFolder` Preview feature, set the folder explicitly via `--schema`, `prisma.schema` in `package.json`, or the `schema` string in `prisma.config.ts`. Move the `migrations` directory next to the file containing the `datasource` block. For example, with `./prisma/schema/schema.prisma` as the datasource file, use `--schema ./prisma/schema` and place migrations in `./prisma/schema/migrations`.

### Multi-file schemas are generally available

(6.7.0)

Remove `prismaSchemaFolder` from `previewFeatures` when upgrading. Multi-file schemas are supported by default.

### Multi-schema is generally available

(6.13.0)

Use the datasource's `schemas` list and model-level `@@schema("name")` without enabling the multi-schema Preview feature.

### Stable generator-field ordering after introspection

(6.3.0)

The first `prisma db pull` after upgrading may reorder fields inside `generator` blocks. Subsequent pulls use the same deterministic order.

### PostgreSQL sequence defaults in introspection

(7.8.0)

`prisma db pull` preserves `@default(autoincrement())` when PostgreSQL reports a schema-qualified sequence default such as `pg_catalog.nextval('sequence_name'::regclass)`.

### Symlinks in multi-file schemas

(7.9.0)

Schema-loading commands such as `prisma validate` handle directory symlink cycles and load a schema file once when it is reachable through multiple paths.

## Full-text search and database extensions

### Full-text indexes and PostgreSQL full-text search

(6.0.0)

The `fullTextIndex` feature graduates from Preview. Remove `fullTextIndex` from `previewFeatures` when upgrading.

(6.0.0-guide)

MySQL full-text search is generally available in Prisma 6. Remove `fullTextSearch` from `previewFeatures` for MySQL. PostgreSQL full-text search stays in Preview. Replace `fullTextSearch` with `fullTextSearchPostgres` in the client generator's `previewFeatures`.

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["fullTextSearchPostgres"]
}
```

### PostgreSQL extension migrations

(6.16.0)

The `postgresqlExtensions` Preview feature is deprecated. Create a draft migration and add the extension's SQL to its `migration.sql`.

```sh
npx prisma migrate dev --name add-extension --create-only
```

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

## Views, external tables, and sharding

### Externally managed tables

(6.13.0)

List tables under `tables.external` in Prisma Config to have Prisma Migrate ignore them while keeping their models queryable through Prisma Client. [Externally managed tables](https://www.prisma.io/docs/orm/prisma-schema/data-model/externally-managed-tables)

```ts
import { defineConfig } from 'prisma/config'

export default defineConfig({
  tables: { external: ['users'] },
})
```

### SQL views: restrictions and restored uniqueness (Preview)

(6.13.0)

Remove ID, index, unique, and relation declarations from `view` blocks. View queries lose `findUnique`, cursor pagination, writes, and implicit ordering.

(6.14.0)

Declare `@unique` on a view field whose values are already unique in the view results. This enables relationships involving views in the Prisma schema and restores `findUnique`, cursor pagination, and implicit ordering in Prisma Client.

```prisma
model User {
  id      Int          @id
  summary UserSummary?
}

view UserSummary {
  userId Int  @unique
  user   User @relation(fields: [userId], references: [id])
}
```

```ts
const nextPage = await prisma.userSummary.findMany({
  cursor: { userId: 42 },
  orderBy: { userId: 'asc' },
  skip: 1,
  take: 20,
})
```

### PlanetScale shard keys (Preview)

(6.10.0)

Enable `shardKeys` in the client generator's `previewFeatures`. Add `@shardKey` to a single field or use `@@shardKey([...])` on a model for a multi-column shard key.

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["shardKeys"]
}

model Region {
  code String @id @shardKey
}

model Customer {
  country    String
  customerId String

  @@id([country, customerId])
  @@shardKey([country, customerId])
}
```

## Partial and concurrent indexes

### Partial and filtered indexes

(7.4.0)

Enable `partialIndexes` in the schema generator to use `where` on `@@index` and `@@unique` with PostgreSQL, SQLite, SQL Server, or CockroachDB. Migrations and introspection support both database-specific SQL predicates via `raw()` and object literals for simple conditions.

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["partialIndexes"]
}

model Post {
  id        Int     @id
  slug      String
  title     String
  published Boolean

  @@unique([slug], where: raw("published = true"))
  @@index([title], where: { published: { not: false } })
}
```

### Field-level partial uniqueness

(7.4.0)

Starting in 7.4.1, `where` also works on field-level `@unique`. In the example above, move the constraint from `@@unique` to the `slug` field.

```prisma
slug String @unique(where: { published: true })
```

### PostgreSQL and SQL Server partial-index comparison

(7.4.0)

Use 7.4.2 for corrected comparison of partial-index predicates on PostgreSQL and SQL Server.

### Partial-index migration behavior

(7.5.0)

Migrations now preserve manually created partial indexes when the `partialIndexes` Preview flag is off. Predicate comparison recognizes equivalent quoted and unquoted identifiers, avoiding unnecessary index recreation.

### Partial uniqueness in `findUnique`

(7.5.0)

A partial unique index alone no longer qualifies its fields as a unique selector for `findUnique`. Prisma omits these indexes from DMMF `uniqueFields` and `uniqueIndexes`.

### Concurrent index creation in PostgreSQL migrations

(7.4.0)

PostgreSQL migration scripts can run `CREATE INDEX CONCURRENTLY`. Put the statement in a migration without an explicit transaction block.

```sql
CREATE INDEX CONCURRENTLY "Post_title_idx" ON "Post" ("title");
```

### Concurrent indexes in shadow database replay

(7.8.0)

`prisma migrate dev` can now replay PostgreSQL migrations containing `CREATE INDEX CONCURRENTLY` in the shadow database without triggering PostgreSQL’s transaction-block error.

## Migration resets and agent consent

### Migration resets require an explicit command

(6.5.0)

`prisma migrate dev` exits with an error when it detects schema drift or cannot apply a migration cleanly. To reset the development database and discard its data, run `npx prisma migrate reset` explicitly.

### Destructive commands and agent consent

(6.15.0)

When Prisma detects an AI coding assistant invoking a destructive command such as `prisma migrate reset --force`, the CLI requires explicit confirmation before resetting the database, even with `--force`.

(6.17.0)

Prisma's existing confirmation requirement for destructive commands now applies to invocations from `codex`.

(7.9.0)

`prisma db push --accept-data-loss` now requires explicit user consent when an agent is detected, including through the `AI_AGENT` or `AGENT` environment variables. The `migrate-reset` tool was removed from `prisma mcp`, so run resets through the CLI.

(7.10.0)

The agent safety checkpoint also requires consent when an interactive `prisma db push` presents a data-loss confirmation.

## Migration structure, history, and shadow databases

### PostgreSQL implicit many-to-many migrations

(6.0.0-guide)

The first migration you generate after upgrading replaces the unique index on `("A", "B")` with a composite primary key on every implicit many-to-many join table. Create a dedicated migration after upgrading to keep these changes together.

```sh
bunx prisma migrate dev --name upgrade-to-v6
```

### Rolled-back migrations in `migrate status`

(7.9.0)

`prisma migrate status` reports a rolled-back migration as unapplied when it is still on disk.

### PostgreSQL primary-key renames in migrations

(7.9.0)

Generated PostgreSQL migrations put primary-key constraint renames in a separate `ALTER TABLE` statement, so the migration can apply other changes to the same table.

### Main database rejected as a shadow database

(2026-10-prisma-orm-release-notes)

Prisma Migrate 7.10.1 returns `P3025` when the shadow database URL points to the main database. Use a separate shadow database for `prisma migrate diff --from-migrations` because earlier versions could drop and rebuild the main schema and report an empty diff when both URLs pointed to it. [Migration fix](https://github.com/prisma/prisma-engines/pull/5851)

## Transactions and savepoints

### Interactive transactions surface commit errors

(6.3.0)

An awaited interactive `$transaction()` now rejects if the database raises an error at commit, including errors raised by triggers. Handle the rejection around the `$transaction()` call.

### PlanetScale commit failures

(7.4.0)

With the PlanetScale adapter, an awaited `$transaction()` rejects when `COMMIT` fails.

### Nested interactive transactions

(7.5.0)

Call `$transaction()` on the client passed to an interactive transaction callback to nest a transaction on a SQL database with savepoint support. The nested callback uses a savepoint in the outer transaction, so an outer rollback undoes the inner writes even if the inner callback completed successfully.

```ts
await prisma.$transaction(async (tx) => {
  await tx.$transaction(async (inner) => {
    await inner.user.create({ data: { email: 'alice@example.com' } })
  })
  throw new Error('Roll back the outer transaction')
})
```

### D1 savepoint behavior

(7.8.0)

`@prisma/adapter-d1` treats savepoint creation, rollback, and release as no-ops. A rollback to a savepoint therefore leaves writes in place.

### Rollback after a transaction startup timeout

(7.9.0)

If interactive transaction startup exceeds `maxWait`  and a transaction opens after the timeout, Prisma rolls it back before returning the connection to the pool.

### Reuse options across interactive transactions

(2026-10-prisma-orm-release-notes)

In 7.10.1, a nested `tx.$transaction(callback, options)` leaves the options object unchanged, so you can reuse it in a later top-level `prisma.$transaction(callback, options)`. Before 7.10.1, the later call could raise `P2028` if the original outer transaction had committed or run as a savepoint inside that transaction if it was still open. [Transaction fix](https://github.com/prisma/orm/pull/30368)

## Query filters, parameters, and pagination

### Limit bulk updates and deletes

(6.3.0)

Top-level `updateMany()` and `deleteMany()` accept `limit` to cap how many matching records each call modifies or deletes.

```ts
await prisma.user.deleteMany({
  where: { active: false },
  limit: 100,
})
```

### Case-insensitive JSON string filters

(6.4.0)

Set `mode: 'insensitive'` alongside `string_contains`, `string_starts_with`, or `string_ends_with` to match JSON string values without regard to case.

```ts
await prisma.user.findMany({
  where: {
    pets: {
      path: ['favorites', 'catBreed'],
      string_contains: 'Van',
      mode: 'insensitive',
    },
  },
})
```

### Case-insensitive JSON equality

(7.8.0)

Use `equals` with `mode: 'insensitive'` to compare a JSON string without regard to case. The equality filter now honors the mode.

```ts
await prisma.user.findMany({ where: { jsonField: { equals: 'active', mode: 'insensitive' } } })
```

### PostgreSQL JSON list equality

(7.8.0)

Equality filters on PostgreSQL `Json[]` fields now handle array operands without a type mismatch or invalid `jsonb` cast.

```ts
await prisma.user.findMany({ where: { jsonListField: { equals: [{ active: true }] } } })
```

### Mapped enum runtime values after the reversion

(7.0.0; 7.0.0-guide, after the v7 reversion)

Prisma 7.0.0 initially used the mapped value as the generated runtime value. Prisma 7.3.0 restored the v6 behavior. Generated TypeScript uses the schema member name. For `PENDING @map("pending")`, `SuggestionStatus.PENDING` evaluates to `"PENDING"` and the database stores `"pending"`.

### Mapped enum parameters

(7.8.0)

Parameterized queries now bind the database label declared by a mapped enum member’s `@map`.

### Query parameter limits

(7.8.0)

Prisma corrects the database parameter limit check behind `P2029`, addressing both false rejections and missed limit violations.

### Atomic parameter chunking

(7.10.0)

When Prisma splits a statement into chunks to fit a database parameter limit, it runs the chunks in a transaction. A failure in a later chunk rolls back the earlier writes.

### Cursor pagination on 7.4

(7.4.0)

Use 7.4.2 for cursor pagination on the 7.4 series. The 7.4.1 patch fixes a pagination regression with parameterized values, and 7.4.2 addresses a separate cursor failure.

### Cursor pagination with `@db.Date`

(7.5.0)

7.5.0 fixes cursor-based pagination on `@db.Date` columns.

## Query result precision and null or date values

### PostgreSQL relation joins preserve `BigInt` precision

(7.3.0)

Queries using `relationJoins` on PostgreSQL preserve exact `BigInt` field values in joined records, including values above `Number.MAX_SAFE_INTEGER`.

### `BigInt` precision in MySQL and CockroachDB relation joins

(7.4.0)

Related records returned through JSON aggregation preserve `BigInt` values above `Number.MAX_SAFE_INTEGER` on MySQL and CockroachDB.

### `Prisma.DbNull` in bundled apps

(7.5.0)

Prisma Client preserves the `Prisma.DbNull` sentinel during serialization in affected bundles, including Next.js, so JSON field queries can represent database `NULL`.

### `DateTime` with `unixepoch-ms` timestamps

(7.5.0)

With `unixepoch-ms` timestamps, `DateTime` fields now return valid JavaScript dates in cases that previously produced `Invalid Date`.

### Invalid dates in raw SQL

(7.9.0)

`$queryRaw` and `$executeRaw` now raise a validation error for an invalid `Date` argument. Pass `null` explicitly when you intend to send SQL `NULL`.

## Prisma Next contract hashes and migration snapshots

### Bare hexadecimal content hashes

(0.17.0)

Use bare hex in contracts, migration manifests, refs, CLI output, and database markers. Loaders reject the old `sha256:` prefix. The format change preserves the contract digest but changes `migrationHash` values. Use the upgrade recipe's codemod to convert checked-in migration trees.

### Shared migration contract snapshots

(0.17.0)

Each migrations root stores snapshots at `migrations/snapshots/<hex>/`, and each `migration.ts` imports its starting and ending contracts from that store. Convert existing sibling snapshots and ref-paired copies with `scripts/migrate-migrations-layout.mjs`, which verifies that the layout conversion preserves each `migrationHash`.

### SQL index and policy names

(0.17.0)

SQL indexes and row-level security policies carry exact names in the contract. Use `@@map` to adopt a live object by its existing name. Migrations can now rename these objects in place.

### Contract inference for existing databases

(0.17.0)

`contract infer` captures indexes, policy blocks, and `@@rls`, infers one-to-one relations from unique indexes, and signs the database so you can verify the inferred contract against the adopted database.

## Prisma Next schema types and query results

### PostgreSQL native types in field declarations

(0.17.0)

Replace `@db.*` attributes with native types in field type position. `Json` now maps to PostgreSQL `json`, so use `Jsonb` to preserve `jsonb` storage for fields authored as `Json` before 0.16. `Date` now uses the `pg/date@1` codec.

```prisma
model User {
  id   Uuid @id
  name VarChar(255)
}
```

### Relation and aggregate return types

(0.17.0)

Values loaded through `.include()` now decode 64-bit integers to `bigint`, decimals to exact strings, and temporal columns through their codecs. Regenerate the contract and update aggregate consumers to expect `bigint` from `count()` and strings from decimal sums.

### Count-only mutation method names

(0.17.0)

Replace `createCount(...)`, `updateCount(...)`, and `deleteCount()` with `createAndCount(...)`, `updateAndCount(...)`, and `deleteAndCount()`, respectively. These mutation methods return `Promise<number>`.

### Indexes in both schema authoring formats

(0.17.0)

Author expression, partial, and unique indexes in either PSL or the TypeScript builder. [Index authoring change](https://github.com/prisma/prisma-next/pull/1048)

### Decoded MongoDB write results

(0.17.0)

Read MongoDB write results as values decoded by their type codecs. Update callers that expect the raw wire representation.

## Prisma 8 schema and migration features

### Row-level security policy authoring

(product-updates)

Prisma 8 lets you define PostgreSQL row-level security policies in Prisma Schema Language or TypeScript. [Release notes](https://www.prisma.io/changelog/2026-07-17)

### Native PostgreSQL enums in Prisma 8

(product-updates)

Prisma 8 schemas can read native PostgreSQL enum types. [Release notes](https://www.prisma.io/changelog/2026-07-09)

### Scalar list fields in Prisma 8

(product-updates)

Prisma 8 supports scalar list fields in Prisma Schema Language. [Release notes](https://www.prisma.io/changelog/2026-07-03)

### MongoDB enums in Prisma 8

(product-updates)

Prisma 8 supports enum declarations for MongoDB models. [Release notes](https://www.prisma.io/changelog/2026-07-03)

### Preview Prisma 8 migrations

(product-updates)

Prisma 8 can preview a migration before you apply it. [Release notes](https://www.prisma.io/changelog/2026-06-05)

### Prisma 8 migration safeguards

(product-updates)

Prisma 8 removes the reset command and the shadow database from its migration workflow. Migrations verify each step. [Migration safeguards](https://www.prisma.io/blog/stop-your-ai-agent-dropping-your-database)
