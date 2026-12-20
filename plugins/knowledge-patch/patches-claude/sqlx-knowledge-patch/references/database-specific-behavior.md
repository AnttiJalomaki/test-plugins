# Database-Specific Behavior

## MySQL

### MySQL RSA authentication without TLS
Version boundary: Changed in 0.9.0

RSA password encryption for `caching_sha2_password` and `sha256_password` requires the separate `mysql-rsa` Cargo feature when TLS is off. Prefer TLS and only enable `mysql-rsa` if you must connect without TLS to a server that requires RSA authentication.

```toml
[dependencies]
sqlx = { version = "0.9.0", features = ["runtime-tokio", "mysql", "mysql-rsa"] }
```

Source: <https://docs.rs/crate/sqlx/0.9.0>

### MySQL TLS server name
Version boundary: Added in 0.9.1

Use `MySqlConnectOptions::tls_sni_servername` or the `tls-sni-servername` URL parameter to set the TLS SNI name separately from the connection host.

```text
mysql://user@192.0.2.10/app?tls-sni-servername=db.example.com
```

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### MySQL text and connection collations
Version boundary: Changed in 0.9.0

Nonbinary collations are treated as compatible with `str`, so some text columns that previously inferred `Vec<u8>` now infer `String`. SQLx sends `SET NAMES utf8mb4` by default and lets the server pick the collation, while either `MySqlConnectOptions::charset()` or `MySqlConnectOptions::collation()` implies `set_names(true)`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### MySQL affected-row counts
Version boundary: Added in 0.9.1

SQLx can enable or disable the MySQL `CLIENT_FOUND_ROWS` connection flag. It controls whether an `UPDATE` reports matched rows or changed rows.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### MySQL 9 vector columns
Version boundary: Added in 0.9.1

The MySQL driver can decode MySQL 9 `VECTOR` columns in query results.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## PostgreSQL

### PostgreSQL `hostaddr` and TLS
Version boundary: Changed in 0.9.1

Set `hostaddr` or `PGHOSTADDR` to the connection IP address to bypass DNS resolution. SQLx still uses `host` for TLS Server Name Indication (SNI), if applicable.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### PostgreSQL connection escaping
Version boundary: Changed in 0.9.0

`PgConnectOptions::options()` automatically escapes option values, so manual escaping may produce incorrect results. SQLx now also interprets backslash escapes in the password field of `.pgpass`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### PostgreSQL advisory lock guard
Version boundary: Changed in 0.9.0

`PgAdvisoryLockGuard` loses its lifetime parameter, and PostgreSQL advisory lock acquisition is now cancellation-safe.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### PostgreSQL type names with leading underscores
Version boundary: Changed in 0.8.0

`PgTypeInfo::with_name()` interprets a leading underscore as the array of the corresponding unprefixed type. Quote a literal type name to bypass that inference, for example `PgTypeInfo::with_name("\"_custom\"")`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### PostgreSQL newtype arrays
Version boundary: Changed in 0.9.0

`#[derive(sqlx::Type)]` generates `PgHasArrayType` by default for newtype structs. Remove a conflicting manual implementation or add `#[sqlx(no_pg_array)]` to keep it.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### PostgreSQL interval infinity checks
Version boundary: Added in 0.9.1

`PgInterval` provides checks for infinity, so code can distinguish infinite intervals from finite ones.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## SQLite

### SQLite dependency version range
Version boundary: Changed in 0.9.0

SQLx specifies a range of `libsqlite3-sys` versions, with an exclusive upper bound of `0.38.0` in 0.9.0. Backwards-compatible SQLx releases may raise the upper bound, and only major releases may raise the minimum.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite dependency compatibility
Version boundary: Changed in 0.9.1

`sqlx-sqlite` now allows `libsqlite3-sys` versions through `0.40.x`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite API feature gates and extension loading
Version boundary: Changed in 0.9.0

Enable the non-default `sqlite-deserialize` feature for both `SqliteConnection::serialize()` and `deserialize()`, `sqlite-load-extension` for `SqliteConnectOptions::extension()` and `extension_with_entrypoint()`, or `sqlite-unlock-notify` for internal unlock notification support. SQLite extension loading, including via `sqlx.toml` for query macros and the CLI, is now unsafe.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite value sharing and decoding
Version boundary: Changed in 0.9.0

`SqliteValue` is now `!Sync` (clone it or wrap it in a `Mutex`), and `SqliteValueRef` is now `!Send` (convert it to an owned value). Once a SQLite value or a reference derived from it has been decoded as a borrowed `&[u8]` or `&str`, decoding the same value as another type returns an error.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite integer decoding
Version boundary: Changed in 0.8.0

SQLite integer decoding returns an overflow error when a value does not fit the target Rust type. Some `query!()` results may infer `i64` where they previously inferred `i32`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite read-only statement counts
Version boundary: Changed in 0.9.1

Read-only SQLite statements report zero from `rows_affected()`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>
