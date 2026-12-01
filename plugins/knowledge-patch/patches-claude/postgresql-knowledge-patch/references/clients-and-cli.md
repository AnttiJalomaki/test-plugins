# Clients, Authentication, and Command-Line Tools

## Authentication and session identity

### RADIUS authentication removal

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

PostgreSQL 19 removes RADIUS authentication. Replace any `radius` rules in `pg_hba.conf` before upgrading.

### MD5 authentication warnings

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

Successful MD5 password authentication now issues a warning. Set `md5_password_warnings = off` to suppress it.

### Password expiration warnings

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`password_expiration_warning_threshold` sets how early the server warns that a password is about to expire. It defaults to seven days.

### Session authorization after a privilege change

*Source batch: `17.0`.*

`SET SESSION AUTHORIZATION` checks whether the original login role is a superuser at the time the command runs. A promotion or demotion after login can therefore change which session identities the connection can assume.

### OAuth validator configuration

*Source batch: `18.0`.*

Use the `oauth` authentication method in `pg_hba.conf` and configure the token-validator library in `oauth_validator_libraries`. An OAuth-enabled source build uses `--with-libcurl`.

### TLS configuration

*Source batch: `18.0`.*

`ssl_groups` accepts a colon-separated list such as `ssl_groups = 'X25519:prime256v1'`, defaults to a list that includes X25519, and accepts `ssl_ecdh_curve` as a compatibility alias. Set TLS 1.3 cipher suites separately with `ssl_tls13_ciphers`, also as a colon-separated list.

### Accepting delegated Kerberos credentials

*Source batch: `release-catalog`.*

On PostgreSQL 16, enable `gss_accept_delegation` on the server to accept Kerberos credentials that GSSAPI clients delegate. [Server setting](https://www.postgresql.org/docs/16/runtime-config-connection.html#GUC-GSS-ACCEPT-DELEGATION)

```conf
gss_accept_delegation = on
```

## libpq cancellation and pipelines

### Encrypted and nonblocking libpq cancellation

*Source batch: `17.0`.*

Create a cancellation connection with `PQcancelCreate()`, use `PQcancelBlocking()` or drive `PQcancelStart()` and `PQcancelPoll()`, then release it with `PQcancelFinish()`. The cancellation connection can use encryption when the original connection uses it.

### Buffered libpq pipeline synchronization

*Source batch: `17.0`.*

`PQsendPipelineSync(conn)` queues a pipeline synchronization point and can send buffered data when the output buffer reaches its size threshold. Use `PQflush(conn)` to drive immediate transmission.

## psql and pgbench

### psql pipelines

*Source batch: `18.0`.*

Use `\startpipeline` to queue commands without waiting after each one and `\endpipeline` to collect results and return to normal execution.

```text
\startpipeline
SELECT 1;
SELECT 2;
\endpipeline
```

### Stopping a psql watch on a row count

*Source batch: `17.0`.*

Use `\watch min_rows=1` after a query to end the watch when the query returns zero rows.

### Null values in psql crosstabs

*PostgreSQL 19; source batch: `2026-11-postgresql-release-notes`.*

`\crosstabview` now uses the display string set with `\pset null`.

### Inspecting configuration in psql

*Source batch: `release-catalog`.*

Use `\dconfig work_mem` in psql to display the value of a named server configuration parameter. [psql `\dconfig`](https://www.postgresql.org/about/featurematrix/detail/psql-dconfig/)

### pgbench database and debug options

*Source batch: `17.0`.*

In scripts, use `pgbench --debug shop` to turn on debug output. The short option `-d` now takes the database name, as does `--dbname`.

## Notification recovery

### Notification processing errors

*Source batch: `17.0`.*

From 17.8, a server error while processing a received `NOTIFY` closes the listening connection. Reconnect, issue `LISTEN` again, and refresh application state if missed notifications could leave it stale.
