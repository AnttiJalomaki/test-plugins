# Clients and drivers

## Contents

- [Client runtime and connections](#client-runtime-and-connections)
- [Authentication, authorization, and HTTP headers](#authentication-authorization-and-http-headers)
- [Result types, metadata, and errors](#result-types-metadata-and-errors)
- [Spooling results](#spooling-results)
- [CLI interaction](#cli-interaction)

## Client runtime and connections

### CLI TLS with single-label hostnames

(479-update-2)

The CLI can now connect over TLS using a single-label server hostname such as `coordinator`. [#27478](https://github.com/trinodb/trino/issues/27478)

### Java 11 required for clients

(470)

Run the JDBC driver and CLI on Java 11 or later.

### JDBC connection validation

(469)

`Connection.isValid(int)` checks the connection and credentials. Enable the new `validateConnection` connection property with a JDBC URL such as `jdbc:trino://trino.example:8080?validateConnection=true`.

### JDBC data sources

(472)

The JDBC driver provides a `javax.sql.DataSource` implementation for applications that obtain JDBC connections through a data source.


## Authentication, authorization, and HTTP headers

### Custom HTTP headers in clients

(479)

Use the JDBC connection option `extraHeaders` or the CLI flag `--extra-header` to send custom HTTP headers with client requests.

### JDBC external authentication token cache

(481)

Set `externalAuthenticationTokenCache=SYSTEM` in the JDBC connection properties to persist external authentication tokens in `~/.trino/` for reuse across client processes.

### JDBC OAuth2 token refresh

(481)

JDBC connections using `accessToken` refresh OAuth2 tokens transparently when the server has `http-server.authentication.oauth2.refresh-tokens=true`.

### JDBC roles across session authorization changes

(472)

The JDBC driver preserves roles when executing `SET SESSION AUTHORIZATION` or `RESET SESSION AUTHORIZATION`.

### OAuth 2.0 client credentials

(2026-10-trino-release-notes)

The server includes the token endpoint and scope in the `WWW-Authenticate` challenge for the client credentials flow. The JDBC parameters are `oauth2ClientId`, `oauth2ClientSecret`, `oauth2TokenEndpoint`, and `oauth2Scope`, with CLI equivalents `--oauth2-client-id`, `--oauth2-client-secret`, `--oauth2-token-endpoint`, and `--oauth2-scope`. [#15836](https://github.com/trinodb/trino/issues/15836)


## Result types, metadata, and errors

### `DESCRIBE OUTPUT` with older client type support

(482-update-2)

`DESCRIBE OUTPUT` now respects the client's support for the `number` type when reporting result-column types. [#29671](https://github.com/trinodb/trino/issues/29671)

### JDBC and CLI result deserialization

(469-update-2)

The JDBC driver and CLI can deserialize query results containing `SetDigest`, `BingTile`, and `Color` values.

### JDBC and CLI result fetching

(475)

The JDBC driver and CLI avoid canceling a query while the client fetches its results.

### JDBC column class metadata

(480)

`ResultSetMetaData.getColumnClassName` now returns corrected class names for `map`, `row`, `time with time zone`, `timestamp with time zone`, `varbinary`, and `null`.

### JDBC query statistics

(469)

`io.trino.jdbc.QueryStats` exposes `planningTimeMillis`, `analysisTimeMillis`, `finishingTimeMillis`, `physicalInputBytes`, `physicalWrittenBytes`, `internalNetworkInputBytes`, and `physicalInputTimeMillis`.

### JDBC result read errors

(483-update-2)

The JDBC driver reports errors encountered while reading results that could previously leave a query hanging indefinitely. [#30007](https://github.com/trinodb/trino/issues/30007)

### JDBC temporal getter exceptions

(2026-10-trino-release-notes)

`ResultSet.getTime()` and `getTimestamp()` now throw `SQLException` for columns of incompatible types. [#5315](https://github.com/trinodb/trino/issues/5315)

### Scientific notation in JDBC decimal binding

(481-update-2)

JDBC's `setBigDecimal()` now accepts values whose `BigDecimal.toString()` uses scientific notation, such as `0E-10`. [#23523](https://github.com/trinodb/trino/issues/23523)


## Spooling results

### Client spooling and memory failures

(477-update-2)

Release 477 fixes an out-of-memory failure that could occur when the client spooling protocol was enabled. [#25999](https://github.com/trinodb/trino/issues/25999)

### Partitioned spooling layout

(479-update-2)

Release 479 fixes configuration of the partitioned storage layout for the spooling protocol. [#27247](https://github.com/trinodb/trino/issues/27247)

### Spooling connector-defined types

(482-update-2)

The spooling protocol can serialize result columns with custom types supplied by connectors. [#29711](https://github.com/trinodb/trino/issues/29711)

### Spooling protocol session settings

(469)

The spooling client protocol can be configured through session properties.

### Spooling results with variable row sizes

(483-update-2)

The spooling protocol can return results whose row sizes vary widely in cases that previously failed. [#30112](https://github.com/trinodb/trino/issues/30112)

### Spooling with private certificate chains

(469-update-2)

The JDBC driver and CLI can use the spooling protocol with clusters that use their own certificate chain.


## CLI interaction

### CLI output themes

(483)

Use the CLI option `--theme` to select colorized output.

### CLI query history navigation

(477)

Use Alt+↑ and Alt+↓ to navigate query history in the CLI.
