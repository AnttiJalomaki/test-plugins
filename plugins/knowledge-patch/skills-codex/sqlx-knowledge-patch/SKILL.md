---
name: sqlx-knowledge-patch
description: "SQLx"
---

# SQLx Knowledge Patch

## References

- [Installation and Configuration](references/installation-and-configuration.md)
- [Queries, Macros, and Types](references/queries-macros-and-types.md)
- [Database-Specific Behavior](references/database-specific-behavior.md)
- [Migrations and Observability](references/migrations-and-observability.md)

## Breaking changes and deprecations

### Supported Rust toolchain
Version boundary: Changed in 0.9.0

SQLx declares Rust 1.94.0 as the supported version for the 0.9.0 release cycle.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### CLI installation from Cargo
Version boundary: Changed in 0.9.0

`cargo install --locked sqlx-cli` no longer works after SQLx dropped its tracked lockfile. `cargo install sqlx-cli` uses current compatible dependencies, and users who need reproducible builds can maintain their own lockfile.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### Runtime and TLS features
Version boundary: Changed in 0.9.0

Replace removed combined features such as `runtime-tokio-native-tls` with separate features such as `runtime-tokio` and `tls-native-tls`. SQLx adds `runtime-smol` and `runtime-async-global-executor` as alternatives for users of the deprecated `async-std` crate.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### Owned queries and arguments
Version boundary: Changed in 0.9.0

The `query*()` functions accept `impl SqlSafeStr`, implemented for `&'static str` and `AssertSqlSafe`, so runtime SQL strings need `AssertSqlSafe`. The `Arguments` trait, `SqliteArguments`, and `AnyArguments` lose their lifetime parameter, and wrapping owned SQL lets callers return a `Query<'static, DB>`.

```rust
let sql = String::from("SELECT $1::int");
let query = sqlx::query::<sqlx::Postgres>(sqlx::AssertSqlSafe(sql)).bind(42_i32);
```

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## Common workflows

### Per-crate `sqlx.toml` configuration
Version boundary: Added in 0.9.0

The `sqlx-toml` feature lets each crate choose its database URL environment variable, set global query macro type overrides, rename or relocate `_sqlx_migrations`, and select characters to ignore when hashing migrations. The CLI enables the feature by default, while the library requires opting in.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### Offline query configuration
Version boundary: Changed in 0.9.0

The `offline` feature is now optional, allowing builds without `serde`. Query macros give `SQLX_OFFLINE_DIR` from the process environment precedence.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>
