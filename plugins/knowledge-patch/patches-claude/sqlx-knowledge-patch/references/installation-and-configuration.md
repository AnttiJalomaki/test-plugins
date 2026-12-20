# Installation and Configuration

## Rust toolchain and CLI

### Supported Rust toolchain
Version boundary: Changed in 0.9.0

SQLx declares Rust 1.94.0 as the supported version for the 0.9.0 release cycle.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### CLI `--no-dotenv` placement
Version boundary: Changed in 0.8.5

The CLI now accepts `--no-dotenv` in subcommand arguments, for example `sqlx migrate run --no-dotenv`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## Connection configuration

### Native roots with Rustls and AWS-LC
Version boundary: Added in 0.9.1

Enable `tls-rustls-aws-lc-rs-native-roots` to use native certificate roots with the Rustls AWS-LC backend.

```toml
[dependencies]
sqlx = { version = "0.9.1", features = ["tls-rustls-aws-lc-rs-native-roots"] }
```

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### IPv6 connection URLs
Version boundary: Changed in 0.9.1

Connection URLs support bracketed IPv6 literals, for example `postgres://user:password@[::1]:5432/database`. SQLx passes the IP address to the TLS layer for SNI, if applicable.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>
