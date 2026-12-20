# Migrations and Observability

Batch attribution: `changelog` and `2026-11-sqlx-release-notes`.
Individual change versions are retained below where the guidance supplies them.

## Constructing and configuring a migrator

SQLx 0.9 adds `Migrator::with_migrations()` for an explicit migration set,
and `set_ignore_missing()` and `set_locking()` now return `&mut Self`.
Custom migration drivers need to update their `Migrate` implementations
for the 0.9 trait changes.

## Migration filename validation

SQLx 0.9.1 rejects `.sql` files in the migration directory whose filenames
fail validation. Name migrations with a numeric version and a description,
for example `20261117000000_create_users.sql`, and move unrelated SQL files
out of the directory.

## Migrations outside a transaction

Put `-- no-transaction` on the first line of a PostgreSQL migration in 0.8
or a SQLite migration in 0.9 to run it outside a transaction.

PostgreSQL example:

```sql
-- no-transaction
CREATE INDEX CONCURRENTLY users_email_idx ON users (email);
```

## CLI migration target

Since 0.7.2, use `--target-version` with `sqlx migrate run` or
`sqlx migrate revert` to select the target migration version.

```sh
sqlx migrate run --target-version 3
```

## Database-specific transaction starts and state

In 0.8.5, use `Connection::begin_with()` to start a transaction with a
database-specific command and `Connection::is_in_transaction()` to check
the connection's transaction state.

```rust
use sqlx::Connection;

let tx = sqlite_conn.begin_with("BEGIN IMMEDIATE").await?;
tx.commit().await?;
```
