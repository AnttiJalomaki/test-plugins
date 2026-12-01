# Database-Specific Behavior

Batch attribution: `0.9.0`, `changelog`, and `2026-11-sqlx-release-notes`.
Individual change versions are retained below where the guidance supplies them.

## MySQL

### RSA authentication without TLS

For MySQL connections without TLS, enable `mysql-rsa` alongside `mysql` when
`caching_sha2_password` or `sha256_password` requires RSA password encryption.

```toml
[dependencies]
sqlx = { version = "0.9.0", features = ["runtime-tokio", "mysql", "mysql-rsa"] }
```

### TLS server name

Use `MySqlConnectOptions::tls_sni_servername()` or the `tls-sni-servername`
URL parameter to supply a TLS SNI name separately from the connection host.

```text
mysql://user@192.0.2.10/app?tls-sni-servername=db.example.com
```

### Affected-row counts

SQLx can now enable or disable the MySQL `CLIENT_FOUND_ROWS` connection flag.
For an `UPDATE`, `rows_affected()` counts matched rows with the flag enabled
and changed rows with it disabled.

### Connection collations

In 0.9, SQLx sends `SET NAMES utf8mb4` by default and lets the server select
the collation. Setting `charset()` or `collation()` on `MySqlConnectOptions`
implies `set_names(true)`.

### MySQL 9 vector columns

SQLx 0.9.1 can decode MySQL 9 `VECTOR` columns in query results.

## PostgreSQL

### Advisory lock guards

In 0.9, remove the lifetime argument from explicit `PgAdvisoryLockGuard`
types. Advisory lock acquisition is now cancellation-safe.

### Options and passfile escaping

SQLx 0.9 automatically escapes values passed to `PgConnectOptions::options()`,
so pass values without pre-escaping them. It also interprets backslash escapes
in the password field of `.pgpass`.

### Connection address and TLS name

In 0.9.1, `hostaddr` (`PGHOSTADDR`) supplies the IP address to connect to and
bypasses DNS resolution. Set `host` (`PGHOST`) alongside it to supply the
server name for TLS SNI when applicable.

```sh
export PGHOST=db.example.com PGHOSTADDR=192.0.2.10
```

### Interval infinity checks

`PgInterval` now provides infinity checks. Use them before treating a
PostgreSQL interval as a finite duration.

## IPv6 connection URLs

SQLx 0.9.1 supports bracketed IPv6 literals in connection URLs and passes
the IP address to TLS where applicable, for example
`postgres://user:password@[::1]:5432/database`.

## SQLite

### Feature flags and extension loading

In 0.9, enable `sqlite-deserialize` for `SqliteConnection::serialize()` and
`deserialize()`, or `sqlite-unlock-notify` for SQLite unlock notifications.
Enable `sqlite-load-extension` for `SqliteConnectOptions::extension()` or
`extension_with_entrypoint()`. Extension loading requires unsafe opt-in,
including when configuring extension paths and entry points for the macros
or CLI in `sqlx.toml`.

### Value ownership and decoding

In 0.9, `SqliteValue` is `!Sync` and `SqliteValueRef` is `!Send`. Clone an
owned value or protect shared access with a `Mutex`, and convert a value
reference to owned before sending it across threads. Once a value has been
decoded as a borrowed `&str` or `&[u8]`, decoding that value as a different
type returns an error.

### Read-only statement counts

A read-only SQLite statement now reports zero from `rows_affected()`,
including after a write on the same connection.
