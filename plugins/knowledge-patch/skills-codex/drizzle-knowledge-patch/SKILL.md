---
name: drizzle-knowledge-patch
description: "Drizzle ORM"
---

# Drizzle ORM knowledge patch

## References

- [Migrations and Drizzle Kit](references/migrations-and-kit.md)
- [Queries and Runtime](references/queries-and-runtime.md)
- [Schema Validation](references/schema-validation.md)

## Breaking changes and deprecations

### Relational Queries v1 removal
Version boundary: Removed in v1.0.0-rc.1 (PostgreSQL), v1.0.0-rc.3 (MySQL), and v1.0.0-rc.4 (SQLite)

Move calls from the old `db._query` API to Relational Queries v2. SQLite entity types also drop the old `TSchema` and `TFullSchema` generic arguments.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Prepared and raw query APIs
Version boundary: Removed in v1.0.0-rc.2 (`typings`) and v1.0.0-rc.4 (result mapping methods)

Prepared query builders no longer expose `typings`. The `PreparedQuery` interface drops `mapResult`, and PostgreSQL and SQLite raw queries drop both `mapResult` and `mapBatchResult`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### SQLite dialect and migrator exports
Version boundary: Changed in v1.0.0-rc.4

`SQLiteSyncDialect` and `SQLiteAsyncDialect` were removed. The generic SQLite migrators are now `migrateSync` and `migrateAsync` in `drizzle-orm/sqlite-core/async/session`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### `drizzle-zod` deprecation
Version boundary: Deprecated in drizzle-orm@1.0.0-beta.15

Install `zod` and import `createSelectSchema`, `createInsertSchema`, and `createUpdateSchema` from `drizzle-orm/zod`. The deprecated `drizzle-zod` package can still be used, and new updates go directly into Drizzle ORM.

Source: <https://orm.drizzle.team/docs/zod>

## Common workflows

### Netlify DB driver
Version boundary: Added in 0.45.3

Install `@netlify/db` and import `drizzle` from `drizzle-orm/netlify-db`. Calling `drizzle()` without arguments reads `NETLIFY_DB_URL` and `NETLIFY_DB_DRIVER`.

```bash
npm i @netlify/db
```

```typescript
import { drizzle } from 'drizzle-orm/netlify-db';

const db = drizzle();
const result = await db.execute('select 1');
```

You can also pass a connection URL with `drizzle(process.env.DATABASE_URL)` or control the driver by supplying your own client with `drizzle({ client: netlifyDbClient })`.

Source: <https://github.com/drizzle-team/drizzle-orm/releases/tag/0.45.3>

### Kit JSON output and SDK
Version boundary: Added in v1.0.0-rc.4

Pass `--output json` to `generate`, `push`, `pull`, `up`, `export`, or `check` for a typed envelope with status, errors, and payloads. The `drizzle-kit/cli` SDK exposes `generate()`, `push()`, `pull()`, `up()`, `exportSql()`, and `check()` with typed options and results matching the CLI contract.

```sh
npx drizzle-kit generate --output json
```

Source: <https://github.com/drizzle-team/drizzle-orm/releases>

### Non-interactive migration hints
Version boundary: Changed in v1.0.0-rc.4

JSON output and text output with non-TTY stdin run without prompts. Resolve pending renames and destructive changes (`confirm_data_loss`) by supplying a structured hints array through `--hints` or `--hints-file` when Kit reports `missing_hints` in JSON or missing decisions in text.

Source: <https://github.com/drizzle-team/drizzle-orm/releases>
