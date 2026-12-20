# Clients, Authentication, and Command-Line Tools

See [PostgreSQL 19 Beta 3 release availability](migration-and-compatibility.md#august-2026-release-availability) for prerelease information.

## Authentication and session authorization

### Session authorization after a privilege change
Version boundary: Changed in 17.0

`SET SESSION AUTHORIZATION` checks the initial session user's superuser status when the command runs, replacing the check against the status at connection time.

Source: postgres-17.0.md

### RADIUS authentication
Version boundary: Removed in 19.0

The server no longer supports RADIUS authentication.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### MD5 authentication warnings
Version boundary: Added in 19.0

The server warns after successful MD5 password authentication. You can disable the warning with `md5_password_warnings`.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Password expiration warnings
Version boundary: Added in 19.0

`password_expiration_warning_threshold` controls how far in advance the server warns that a password will expire. The default warning period is seven days.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Accepting delegated Kerberos credentials
Version boundary: unversioned, documented as of 2026-12-20

Enable the server setting `gss_accept_delegation` to accept delegated Kerberos credentials.

```conf
gss_accept_delegation = on
```

Source: <https://www.postgresql.org/about/featurematrix/>

### TLS 1.3 cipher suite allowlist
Version boundary: unversioned, documented as of 2026-12-20

Use the server setting `ssl_tls13_ciphers` to control which cipher suites are allowed for TLS 1.3 connections.

Source: <https://www.postgresql.org/about/featurematrix/>

## libpq and notifications

### libpq fast-path calls
Version boundary: Deprecated in 18.4

`PQfn()` is deprecated because its interface cannot check the output buffer size for non-integer results.

Source: <https://www.postgresql.org/docs/release/18.4/>

### Buffered pipeline synchronization in libpq
Version boundary: Added in 17.0

`PQsendPipelineSync()` queues a synchronization point and flushes to the server only when the output buffer reaches its size threshold. `PQpipelineSync()` sends a synchronization point and flushes the buffer.

Source: postgres-17.0.md

### Notification processing errors
Version boundary: Changed in 17.8

An error while a backend processes a `NOTIFY` message is now fatal and closes the listening connection. The disconnect signals that the listener may have missed notifications.

Source: <https://www.postgresql.org/docs/17/release-17-8.html>

## psql and pgbench

### `pgbench` database and debug options
Version boundary: Changed in 17.0

Use `pgbench --debug` in place of the old debug flag `-d`. `-d` now takes a database name and is short for `--dbname`.

```sh
pgbench --debug -d benchdb
```

Source: postgres-17.0.md

### Null display in psql crosstabs
Version boundary: Changed in 19.0

The `\crosstabview` command now honors `\pset null` for NULL display.

Source: <https://www.postgresql.org/docs/19/release-19.html>

### Inspecting server settings in psql
Version boundary: unversioned, documented as of 2026-12-20

Use `\dconfig` in psql to list server configuration settings.

Source: <https://www.postgresql.org/about/featurematrix/>
