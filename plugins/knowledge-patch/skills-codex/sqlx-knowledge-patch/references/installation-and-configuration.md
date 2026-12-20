# Installation and Configuration

## CLI options

### CLI `--no-dotenv` placement
Version boundary: Changed in 0.8.5

The CLI now accepts `--no-dotenv` in subcommand arguments, for example `sqlx migrate run --no-dotenv`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

## TLS and connection URLs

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

## SQLite dependencies

### SQLite dependency version range
Version boundary: Changed in 0.9.0

SQLx specifies a range of `libsqlite3-sys` versions, with an exclusive upper bound of `0.38.0` in 0.9.0. Backwards-compatible SQLx releases may raise the upper bound, and only major releases may raise the minimum.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>

### SQLite dependency compatibility
Version boundary: Changed in 0.9.1

`sqlx-sqlite` now allows `libsqlite3-sys` versions through `0.40.x`.

Source: <https://raw.githubusercontent.com/launchbadge/sqlx/main/CHANGELOG.md>
