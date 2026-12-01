---
name: sqlx-knowledge-patch
description: SQLx
version: "0.9.1"
license: MIT
metadata:
  author: Nevaberry
---


# SQLx Knowledge Patch

Use this skill when configuring SQLx, updating affected APIs, writing queries
and type mappings, or managing migrations. Load the relevant reference for
the full conditions and examples behind the quick guidance below.

## Reference index

| Reference | Topics |
| --- | --- |
| [Installation and Configuration](references/installation-and-configuration.md) | Toolchain, CLI installation, runtime and TLS features, SQLite linking, per-crate configuration, offline support, CLI environment files |
| [Queries, Macros, and Types](references/queries-macros-and-types.md) | SQL strings, argument ownership, decoding, macro inference, derives, PostgreSQL types, query environment lookup |
| [Database-Specific Behavior](references/database-specific-behavior.md) | MySQL authentication, TLS and row counts; PostgreSQL connection options and locks; SQLite values and extensions; IPv6 URLs |
| [Migrations and Observability](references/migrations-and-observability.md) | Migrator APIs, migration filenames, transaction control, CLI migration targets, connection transaction state |

## Breaking changes and compatibility checks

### Separate runtime and TLS features

SQLx 0.9 removes combined runtime and TLS flags. Replace
`runtime-tokio-native-tls` with `runtime-tokio` and `tls-native-tls`, for example.
Async runtime choices also include `runtime-smol` and `runtime-async-global-executor`.

### Runtime SQL strings

In 0.9, `query*()` functions accept `impl SqlSafeStr`. Static SQL strings still
work directly. Wrap trusted dynamically assembled SQL with `AssertSqlSafe`
and bind values separately.

```rust
let sql = String::from("SELECT name FROM users WHERE id = $1");
let query = sqlx::query::<sqlx::Postgres>(sqlx::AssertSqlSafe(sql)).bind(42_i64);
```

### Owned arguments and method signatures

In 0.9, remove the lifetime parameter from `Arguments`, `SqliteArguments`,
and `AnyArguments` in custom implementations and signatures. Owned SQL and
owned arguments allow a function to return a `Query<'static, DB>`.

`RawSql` methods take a `DB` type parameter, usually inferred from the executor.
`fetch_optional()` returns `sqlx::Result<Option<DB::Row>>`.
Remove the lifetime argument from explicit `PgAdvisoryLockGuard` types as well.

### SQLite value ownership

In 0.9, `SqliteValue` is `!Sync` and `SqliteValueRef` is `!Send`.
Clone an owned value or protect shared access with a `Mutex`; convert a value
reference to owned before sending it across threads. After decoding a value
as a borrowed `&str` or `&[u8]`, decoding it as a different type returns an error.

### Decoding and inferred types

In 0.9, decoding `Cow` always produces `Cow::Owned`, independently of the row lifetime.
PostgreSQL macros use generic plans for nullability inference, which can change
which fields become `Option<T>`. MySQL text with a nonbinary collation can infer
as `String` where macros previously inferred `Vec<u8>`.

In 0.8, SQLite integer decoding reports overflow instead of truncating values;
macros can infer `i64` for columns previously inferred as `i32`.
Failed `#[sqlx(try_from = "T")]` conversions return `Error::ColumnDecode`, so
`#[sqlx(default)]` applies to a missing column and leaves conversion errors visible.

### PostgreSQL array mappings

In 0.8, `PgTypeInfo::with_name("_status")` interprets the underscore as array notation.
Use `PgTypeInfo::with_name(r#""_status""#)` for a type literally named `_status`.
The `sqlx::Type` derive generates `PgHasArrayType` for enums in 0.8 and by default
for newtype structs in 0.9. Use `#[sqlx(no_pg_array)]` to keep a manual array implementation.

### Enum representation

In 0.9.1, deriving `sqlx::Type` on an enum with `#[repr(C)]` is a compile-time error.
For integer-backed mappings, use an explicit integer representation such as `#[repr(i32)]`.

### Migration compatibility

Custom migration drivers need to update their `Migrate` implementations for
the 0.9 trait changes. In 0.9.1, SQLx rejects `.sql` files in the migration
directory whose filenames fail validation. Use a numeric version and a
description, such as `20261117000000_create_users.sql`, and move unrelated SQL files out.

### Query macro environment lookup

In 0.9.1, query macros look for `.env` only within the Cargo workspace.
Put the file inside the workspace or export values such as `DATABASE_URL`
in the build environment.

## Installation and configuration quick reference

### Toolchain and CLI

SQLx 0.9.0 supports Rust 1.94.0 for this release cycle. Install `sqlx-cli`
without `--locked` after removal of its tracked lockfile.

```sh
cargo install sqlx-cli --version 0.9.0
```

### Rustls providers and certificate roots

In 0.8.2, `tls-rustls-ring` selects `ring` and `tls-rustls-aws-lc-rs` selects `aws-lc-rs`.
With 0.8.3, use `tls-rustls-ring-webpki` for `ring` with WebPKI CA certificates,
or `tls-rustls-ring-native-roots` for platform CA certificates.
`tls-rustls-aws-lc-rs-native-roots` uses platform CA certificates with the Rustls AWS-LC provider.

### Per-crate sqlx.toml configuration and offline support

In 0.9, enable `sqlx-toml` in the library to read per-crate configuration;
the CLI enables it by default. `sqlx::_config` documents database URL environment
variables, macro type overrides, migration table names and schemas, ignored
characters when hashing migrations, and preferences such as choosing `chrono`
when `time` is also enabled.

Offline support is an optional `offline` feature so builds can omit the Serde
dependency from this functionality. Query macros give an environment-supplied
`SQLX_OFFLINE_DIR` precedence.

### SQLite build and API features

In 0.8.3, `sqlite-unbundled` links a system SQLite library, which must be installed
or supplied at build time. SQLx recommends SQLite 3.20.0 or newer to avoid link errors.
In 0.8.4, `sqlite-preupdate-hook` enables the preupdate API; with `sqlite-unbundled`,
use a SQLite library built with preupdate support to avoid link errors.

In 0.9, enable `sqlite-deserialize` for `SqliteConnection::serialize()` and
`deserialize()`, or `sqlite-unlock-notify` for unlock notifications.
Enable `sqlite-load-extension` for `SqliteConnectOptions::extension()` or
`extension_with_entrypoint()`. Extension loading requires unsafe opt-in, including
extension paths and entry points configured for macros or the CLI in `sqlx.toml`.

## Connection and query quick reference

### MySQL authentication and TLS names

For connections without TLS, enable `mysql-rsa` alongside `mysql` when
`caching_sha2_password` or `sha256_password` requires RSA password encryption.
Use `MySqlConnectOptions::tls_sni_servername()` or the `tls-sni-servername`
URL parameter to provide a TLS SNI name separately from the connection host.

### PostgreSQL connection options

In 0.9, `PgConnectOptions::options()` automatically escapes values, so pass them
without pre-escaping. SQLx also interprets backslash escapes in `.pgpass` password fields.
In 0.9.1, `hostaddr` (`PGHOSTADDR`) supplies the connection IP and bypasses DNS;
set `host` (`PGHOST`) alongside it to supply the TLS SNI name when applicable.

### Nullable JSON fields

Use `#[sqlx(json(nullable))]`, available in 0.8.5, to decode SQL `NULL` as `None`
and a non-NULL JSON document as the inner type of an `Option<T>` field.

```rust
#[derive(sqlx::FromRow)]
struct User {
    #[sqlx(json(nullable))]
    tags: Option<Vec<String>>,
}
```

### Pointer and byte-array types

SQLx 0.9 adds `Type`, `Encode`, and `Decode` for `Box`, `Arc`, `Rc`, and `Cow`,
including `Arc<str>`, `Arc<[u8]>`, and the corresponding `Rc` types.
Fixed-size byte arrays (`[u8; N]`) implement `sqlx::Type` for `MySql`, `Sqlite`, and `Any`.

## Migration and transaction quick reference

### Constructing a migrator

In 0.9, `Migrator::with_migrations()` accepts an explicit migration set;
`set_ignore_missing()` and `set_locking()` return `&mut Self`.

### Running outside a transaction

Put `-- no-transaction` on the first line of a PostgreSQL migration in 0.8
or a SQLite migration in 0.9 to run it outside a transaction.

### Selecting a migration target

Since 0.7.2, `--target-version` selects the target for `sqlx migrate run`
or `sqlx migrate revert`.

```sh
sqlx migrate run --target-version 3
```

### Transaction commands and state

In 0.8.5, use `Connection::begin_with()` for a database-specific transaction
command and `Connection::is_in_transaction()` to check transaction state.
See the migration reference for the `BEGIN IMMEDIATE` example.
