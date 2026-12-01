# Installation and Configuration

## Toolchain and CLI installation

SQLx 0.9.0 supports Rust 1.94.0 for this release cycle. Install `sqlx-cli`
without `--locked` after the removal of its tracked lockfile.

```sh
cargo install sqlx-cli --version 0.9.0
```

## Runtime and TLS features

SQLx 0.9 removes combined runtime and TLS flags. Replace
`runtime-tokio-native-tls` with `runtime-tokio` and `tls-native-tls`, for
example. Async runtime choices now include `runtime-smol` and
`runtime-async-global-executor`.

## Rustls providers and certificate roots

In 0.8.2, `tls-rustls-ring` selects `ring` and `tls-rustls-aws-lc-rs` selects
`aws-lc-rs`. With 0.8.3, use `tls-rustls-ring-webpki` to pair `ring` with
WebPKI CA certificates or `tls-rustls-ring-native-roots` to use the platform
CA certificates.

```toml
[dependencies]
sqlx = { version = "0.8.3", features = ["postgres", "runtime-tokio", "tls-rustls-ring-native-roots"] }
```

Enable `tls-rustls-aws-lc-rs-native-roots` to use the platform CA certificates
with the Rustls AWS-LC provider.

```toml
[dependencies]
sqlx = { version = "0.9.1", features = ["postgres", "runtime-tokio", "tls-rustls-aws-lc-rs-native-roots"] }
```

## Per-crate configuration

In 0.9, enable `sqlx-toml` in the library to read per-crate configuration.
The CLI enables it by default. Use `sqlx::_config` for the configuration
reference covering custom database URL environment variables, macro type
overrides, migration table names and schemas, characters to ignore when
hashing migrations, and preferences such as choosing `chrono` when `time`
is also enabled.

## Optional offline mode

Offline support is an optional `offline` feature in 0.9 so builds can omit
the Serde dependency from this functionality. The query macros give an
environment-supplied `SQLX_OFFLINE_DIR` precedence.

## CLI dotenv handling

SQLx CLI 0.8.5 restores `.env` file handling, so CLI commands can load
`DATABASE_URL` from a local `.env` file again.

Starting with 0.8.5, the CLI accepts `--no-dotenv` in subcommand arguments,
for example `sqlx migrate run --no-dotenv`.

Batch attribution: `0.8.0`, `changelog`, `2026-11-sqlx-release-notes`.
