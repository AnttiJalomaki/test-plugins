# Migrations and Local Development

## Choose the target database

### Local defaults for Wrangler commands

Starting in Wrangler 3.33.0, `wrangler d1 execute` and `wrangler d1 migrations apply` target the local database by default. Use `--remote` to target the deployed database or `--local` to select the local database explicitly.

```sh
wrangler d1 migrations apply example-db --remote
```

### Remote D1 binding in `wrangler dev`

Set `"remote": true` on a D1 binding to use the deployed database from a local Worker. Writes through that binding update the deployed database.

```jsonc
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "example-db",
      "database_id": "<UUID>",
      "remote": true
    }
  ]
}
```

## Configure and generate migrations

### Applied migrations table

Wrangler records applied migrations in the `d1_migrations` table by default. Set `migrations_table` on the D1 binding in your Wrangler config to use a different table name.

```toml
[[d1_databases]]
binding = "DB"
database_name = "example-db"
database_id = "<UUID>"
migrations_table = "schema_migrations"
```

### Nested migrations with `migrations_pattern` (2026-migrations-pattern)

Set `migrations_pattern` on a D1 binding so `wrangler d1 migrations apply` discovers files in nested layouts such as `migrations/0001_init/migration.sql`. The glob is relative to the Wrangler config file and defaults to `${migrations_dir}/*.sql`. An explicit pattern requires an explicit `migrations_dir` and must start with that directory.

```jsonc
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "my-database",
      "database_id": "<UUID>",
      "migrations_dir": "migrations",
      "migrations_pattern": "migrations/*/migration.sql"
    }
  ]
}
```

Use `migrations/**/*.sql` to match SQL files at any depth. The migrations table records each file's path relative to `migrations_dir`, such as `0001_init/migration.sql`.

`wrangler d1 migrations create` writes files at the top level of `migrations_dir`. For a pattern that only matches nested files, use the ORM's generator, such as `drizzle-kit generate`.

## Develop and test locally

### Local D1 persistence by Wrangler version

Wrangler v3 and later keep local D1 data across `wrangler dev` runs by default. In Wrangler v2, pass `--persist` to keep the data.

### Pages local D1 configuration

Pages local development supports local D1 databases only. In the Pages project's Wrangler config, set `preview_database_id` to the binding name and keep `database_id` set to the database's UUID.

```jsonc
{
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "example-db",
      "database_id": "<UUID>",
      "preview_database_id": "DB"
    }
  ]
}
```

### Local D1 migrations for Wrangler tests

For a Worker tested with `unstable_dev()`, set the binding's `preview_database_id` to a user-defined value such as `local-test-db`. Apply migrations with `--local` before starting the test server so the Worker uses the migrated database.

```sh
wrangler d1 migrations apply example-db --local
```

```js
import assert from "node:assert/strict";
import { unstable_dev } from "wrangler";

const worker = await unstable_dev("src/index.ts");
try {
  const response = await worker.fetch("/api/users/?limit=2");
  assert.equal(response.status, 200);
} finally {
  await worker.stop();
}
```
