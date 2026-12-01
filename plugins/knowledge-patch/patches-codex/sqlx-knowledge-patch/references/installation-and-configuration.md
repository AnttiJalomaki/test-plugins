# Installation and Configuration

Batch attribution: `0.8.0`, `changelog`, and `2026-11-sqlx-release-notes`.
Individual change versions are retained below where the guidance supplies them.

## Toolchain and CLI installation

SQLx 0.9.0 supports Rust 1.94.0 for this release cycle. Install `sqlx-cli`
without `--locked` after the removal of its tracked lockfile.

```sh
cargo install sqlx-cli --version 0.9.0
```

## Runtime and TLS features

SQLx 0.9 removes combined runtime and TLS flags. Replace
`runtime-tokio-native-tls` with `runtime-tokio` and `tls-native-tls`, for example.
Async runtime choices now include `runtime-smol` and `runtime-async-global-executor`.

## Rustls providers and certificate roots

In 0.8.2, `tls-rustls-ring` selects `ring` and `tls-rustls-aws-lc-rs` selects
`aws-lc-rs`. With 0.8.3, use `tls-rustls-ring-webpki` to pair `ring` with
WebPKI CA certificates or `tls-rustls-ring-native-roots` to use the platform
CA certificates.

```toml
[dependencies]
sqlx = { version = "0.8.3", features = ["postgres", "runtime-tokio", "tls-rustls-ring-native-roots"] }
```

### Native roots with Rustls and AWS-LC

Enable `tls-rustls-aws-lc-rs-native-roots` to use the platform CA certificates
with the Rustls AWS-LC provider.

```toml
[dependencies]
sqlx = { version = "0.9.1", features = ["postgres", "runtime-tokio", "tls-rustls-aws-lc-rs-native-roots"] }
```

## System SQLite linking

In 0.8.3, `sqlite-unbundled` links a system SQLite library, which must be
installed or supplied at build time. SQLx recommends SQLite 3.20.0 or newer
to avoid link errors.

```toml
[dependencies]
sqlx = { version = "0.8.3", features = ["runtime-tokio", "sqlite-unbundled"] }
```

### SQLite preupdate hooks

In 0.8.4, enable `sqlite-preupdate-hook` to use SQLite's preupdate API. When
combining it with `sqlite-unbundled`, use a SQLite library built with preupdate
support to avoid link errors.

```toml
[dependencies]
sqlx = { version = "0.8.4", features = ["runtime-tokio", "sqlite", "sqlite-preupdate-hook"] }
```

### SQLite dependency compatibility

In 0.9, SQLx depends on a range of `libsqlite3-sys` versions so Cargo can select
a version compatible with other SQLite dependencies. The upper bound in 0.9.0
is `<0.38.0` and may increase in compatible releases. SQLx 0.9.1 allows
`libsqlite3-sys` versions through the `0.40.x` series.

## Per-crate sqlx.toml configuration

In 0.9, enable `sqlx-toml` in the library to read per-crate configuration.
The CLI enables it by default. Use `sqlx::_config` for the configuration
reference covering:

- Custom database URL environment variables.
- Macro type overrides.
- Migration table names and schemas.
- Characters to ignore when hashing migrations.
- Preferences such as choosing `chrono` when `time` is also enabled.

## Optional offline mode

Offline support is an optional `offline` feature in 0.9 so builds can omit the
Serde dependency from this functionality. The query macros give an
environment-supplied `SQLX_OFFLINE_DIR` precedence.

## CLI environment files

SQLx CLI 0.8.5 restores `.env` file handling, so CLI commands can load
`DATABASE_URL` from a local `.env` file again.

Starting with 0.8.5, the CLI accepts `--no-dotenv` in subcommand arguments,
for example `sqlx migrate run --no-dotenv`.
