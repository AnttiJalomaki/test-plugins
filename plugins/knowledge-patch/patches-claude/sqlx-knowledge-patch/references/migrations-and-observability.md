# Migrations and Observability

## Migrations

### Migrator API changes
Version boundary: Changed in 0.9.0

`Migrator::set_ignore_missing()` and `set_locking()` now return `&mut Self`, and the `Migrate` trait changes with per-crate configuration support. `sqlx::migrate::resolve_blocking()` becomes doc-hidden and SemVer-exempt.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### Migration filename validation
Version boundary: Changed in 0.9.1

The migrator rejects `.sql` files in the migration directory when their names fail SQLx's migration filename validation.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite migrations outside a transaction
Version boundary: Added in 0.9.0

SQLite migrations now support the `-- no-transaction` directive at the start of the SQL file.

```sql
-- no-transaction
VACUUM;
```

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## Observability

### Pool acquisition tracing field
Version boundary: Changed in 0.9.0

Consumers parsing SQLx tracing fields need to read `acquired_after_secs` in place of `aquired_after_secs`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>
