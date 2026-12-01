# Upgrades, security, and settings

Each batch attribution scopes the guidance that follows it; related changes are grouped by topic.

## Credentials, authentication, and TLS

### Active ACME certificate inspection

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`showCertificate()` returns the TLS certificate currently being served on an ACME-configured server, including after a certificate reload.

### Arrow Flight Basic authentication

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

The Arrow Flight server accepts unpadded Base64 in Basic credentials and requires the `:` separator between username and password.

### Basic authentication under HTTP header restrictions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

When `http_forbid_headers` forbids `Authorization`, the server also rejects Basic credentials supplied through URL userinfo for `url`, `urlCluster`, `URL` tables, URL wildcards, web disks, and `format_avro_schema_registry_url`. The restriction also covers `credentials` on DDL-defined `HTTP` dictionaries and `user` and `password` on the experimental `Elasticsearch` engine.

### Cluster-wide one-time password replay protection

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Enable the server option `totp_track_used_codes_in_keeper` to enforce one use per code across servers sharing Keeper or ZooKeeper. Used codes survive restarts under `totp_used_codes_keeper_path` (default `/clickhouse/access/one_time_passwords`), and TOTP authentication fails while that service is unavailable.

### Credential masking in logs and metadata

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Settings displays and logs mask credentials in values such as `format_avro_schema_registry_url` and `url_base`, and `system.asynchronous_insert_log.query` masks table-function credentials. For the `URL` database engine, the base URL password appears as `[HIDDEN]` in `SHOW CREATE DATABASE`, `system.databases.engine_full`, and the query log.

### Credential modes on persistent object-storage tables

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`S3`, `S3Queue`, `AzureBlobStorage`, and `AzureQueue` retain the credential mode of their shared client. With inherited credentials disabled in a reading session, the server rejects reads from `S3` and `S3Queue` tables built with the setting enabled, even with explicit credentials or `NOSIGN`. For Azure tables, the restriction applies when the cached client uses the server identity. After a restart or credential rotation, detach and attach in a session with the desired setting to rebuild the client.

### Credentials in client process arguments

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`clickhouse-client` clears the values of `--jwt`, `--ssh-key-passphrase`, `--one-time-password`, and `--oauth-client-secret` from its process arguments. `clickhouse-keeper-client` does the same for `--password` and `--identity`.

### Default connection user

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Set `default_session_user` in the server configuration or override it per endpoint in `protocols` to select the user for connections that omit a username. An empty value requires an explicit username, and interserver connections use their own credentials.

### Duplicate usernames across user directories

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

26.8.51.4, 26.9.42.15, 26.10.18.3, and 26.11.6.4 reject logins when a username exists in multiple user directories, such as LDAP and local storage. `CREATE USER` without `IN`, `CREATE USER OR REPLACE`, and `ALTER USER ... RENAME TO` also reject names in use in another directory.

### Empty MySQL TLS overrides

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

An empty `ssl_ca_pem`, `ssl_cert_pem`, or `ssl_key_pem` override is rejected when the MySQL named collection stores that credential as inline PEM.

### Forwarded addresses

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Forwarded client-address headers accept numeric IP addresses. Invalid values are ignored for forwarded-address quota attribution and cause authentication to fail when `auth_use_forwarded_address` is enabled.

### Grants for copying credential-bearing table definitions

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`CREATE TABLE x AS src` inherits credentials embedded in the source engine definition and requires `SELECT` on `src` whenever that definition can carry credentials, even when `SHOW CREATE TABLE` masks them. This change is in 26.8.32.14-lts, 26.9.21.9-stable, and 26.10.2.103-stable.

### Grants on authentication methods

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

A `GRANTS (...)` clause on an authentication method in `CREATE USER` or `ALTER USER ... ADD IDENTIFIED` restricts sessions using that credential to the intersection of the method's grants and the user's access.

```sql
ALTER USER app ADD IDENTIFIED WITH password BY 'replace-with-secret'
    VALID UNTIL '2026-12-31' GRANTS (SELECT ON db.events)
```

### Missing TOTP codes

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

For a user with TOTP, omitting the code now returns `REQUIRED_SECOND_FACTOR` regardless of the supplied password, with HTTP status 403. When `clickhouse-client` prompts for both values, press Enter at the password prompt for a `no_password` user, then enter the code.

### MongoDB server credentials

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Using `MONGODB-OIDC`, `MONGODB-AWS`, `GSSAPI`, `MONGODB-X509`, or `tlsCertificateKeyFile` with `mongodb()` or a `MongoDB` table requires `s3_allow_server_credentials_in_user_queries = 1` in the reading session. Move dictionaries that use these mechanisms or options from SQL DDL to server configuration.

### MySQL certificate verification

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

In 26.8.28.14-lts, the `mysql` table function, `MySQL` table and database engines, and MySQL dictionaries verify both the certificate chain and the hostname when configured with `ssl_ca` or `ssl_ca_pem`. Before upgrading, check that the configured CA signs the MySQL server certificate and that the certificate lists the host or IP address ClickHouse uses.

### MySQL protocol authentication with TOTP

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

MySQL clients connecting as a user configured with `plaintext_password` or `double_sha1_password` plus a time-based one-time password must support the `sha256_password` plugin and send the password and current code together, for example `password+123456`.

### MySQL TLS material in SQL

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `ssl_ca_pem`, `ssl_cert_pem`, and `ssl_key_pem` to pass PEM content in SQL arguments, dictionaries, and SQL-created named collections. Reserve file-path settings `ssl_ca`, `ssl_cert`, and `ssl_key` for server configuration.

### NATS credentials

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `nats_credentials` for inline `.creds` content in SQL, or set a path using `nats.credential_file` in server configuration or `nats_credential_file` in a server-defined named collection. Existing tables keep working, and `<nats_credential_file overridable="false">` pins the configured path against inline overrides.

### NATS TLS files

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `nats_ca_file` on a NATS table to trust a private CA for broker verification. Set `nats_client_cert_file` and `nats_client_key_file` for client-certificate authentication.

### One-time password reuse

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

A user configured with `time_based_one_time_password` can authenticate at most once per configured `period`. Reusing an accepted code or supplying a code from an earlier time step is rejected.

### Outbound TLS hostname verification

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Outbound TLS verifies that the peer certificate names the connected host, including secure native, Keeper, and HTTPS connections. For an address that differs from the certificate name, connect using a matching hostname or pass `--tls-sni-override <hostname>` to the client. The old behavior is available through `openSSL.client.extendedVerification = false`, and loopback is exempt unless `verificationMode` is `strict`.

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

26.8.26.12-lts turns outbound TLS hostname verification off by default following a regression with `clickhouse-client --tls-sni-override`. Set `openSSL.client.extendedVerification` to `true` to require the peer certificate to name the connected host.

### PostgreSQL TLS options

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

PostgreSQL engines, the table function, and PostgreSQL dictionaries accept `sslmode` and inline `sslrootcert_pem`, `sslcert_pem`, and `sslkey_pem`. To use file paths via `sslrootcert`, `sslcert`, or `sslkey`, put them in a server-configured named collection.

### Rejected eMudhra certificate chains

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Chains containing the affected eMudhra intermediates or their issuing roots, `emSign Root TLS CA - G3` and `emSign ECC Root CA - G3`, are rejected even if the operating system still trusts them.

### Relative user expiry

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`CREATE USER` and `ALTER USER` accept `VALID FOR <interval>` and store the resulting absolute `VALID UNTIL` deadline calculated at execution time. `system.users.valid_until` now uses `Array(DateTime64(0))`.

### Reloading TLS CA certificates

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Rotate the CA file configured by `openSSL.server.caConfig`, `openSSL.client.caConfig`, or a composable protocol's `caConfig` without restarting. The file is reloaded when it changes or on `SYSTEM RELOAD CONFIG`, including CAs used for Keeper Raft connections.

### Repeated authentication methods

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`ALTER USER ... ADD IDENTIFIED WITH` skips methods already present on the user, except for randomly salted `sha256_password`, `scram_sha256_password`, and `bcrypt_password` methods. Changes to TOTP secrets in the user configuration also take effect on reload.

### SCRAM authentication for TOTP users

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

SCRAM-SHA-256 rejects authentication for users configured with a time-based one-time password because its proof cannot carry the second factor.

### Server credential discovery and explicit S3 roles

*Batch: `26.7`.*

User SQL that accesses S3 now needs explicit or operator-provisioned credentials or `NOSIGN`, and named collections default `use_environment_credentials` to `0`. To opt back into server credential discovery, including STS via `role_arn`, enable `s3_allow_server_credentials_in_user_queries` and set `use_environment_credentials = 1` on the request or in the server's `<s3>` config.

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

A query that supplies `extra_credentials(role_arn = ...)` can assume that role with `s3_allow_server_credentials_in_user_queries = 0`. That setting still controls access to inherited server credentials.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`allow_server_credentials_in_user_queries` is the new name for `s3_allow_server_credentials_in_user_queries` and also controls whether user SQL can use the server's Azure workload or managed identity. With the setting disabled, supply an account name and key, a connection string, or a SAS token.

### Server credentials in wrapper disks

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Dynamic `disk(...)` definitions using `from_env`, `from_zk`, or `include` retain their identity when reattached after upgrading or when the session's credential setting changes. With `s3_allow_server_credentials_in_user_queries = 0`, a wrapper disk also rejects access to a disk that uses server credentials.

### SSH key count limits

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Each SSH key counts separately toward `max_authentication_methods_per_user`, including keys listed in one `ssh_key` authentication method.

### Startup and restore with restricted S3 credentials

*Batch: `26.7`.*

The default `s3_load_table_anonymously_if_credentials_restricted` setting lets affected `S3` and `S3Queue` tables, dynamic S3 disks, and `DataLakeCatalog` databases load anonymously at startup or during `RESTORE`. Supply permitted credentials before accessing them.

### TLS certificate rotation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

When the replacement TLS certificate and private key do not match, the server keeps serving with the previous pair until both replacement files match.

### User tokens

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

With the `CREATE TOKEN` privilege, run `CREATE TOKEN VALID FOR INTERVAL 30 DAY GRANTS (SELECT ON db.events)` to add a generated credential to the current user and return the secret and its expiry. The grant also permits the equivalent `ALTER USER ... ADD IDENTIFIED` on one's own user, and an omitted validity clause defaults to `create_token_default_ttl_seconds` (30 minutes by default).

### Warnings for passwordless default users

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

In 26.11.6.4, `system.warnings` reports when the server listens on a non-loopback address and the `default` user or the user selected by `default_session_user` can log in from any host without a password. The warning is reevaluated when users change or the server configuration reloads.

## Privileges, visibility, and security contexts

### Access checks for table function descriptions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

`DESCRIBE TABLE` of a table function and `viewIfPermitted` with an `ELSE` table function enforce the function's normal read privileges, including `CREATE TEMPORARY TABLE` for functions that require it in a writable session. Read-only sessions can use these forms with functions permitted in read-only mode, such as `numbers`.

### Access checks for TimeSeries functions

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

`timeSeriesSamples`, `timeSeriesTags`, `timeSeriesMetrics`, `timeSeriesSelector`, `prometheusQuery`, and `prometheusQueryRange` require the relevant privileges on both the TimeSeries table and the target. The first three require a table-level grant on the target, and reads through any of the six are denied if the effective TimeSeries `SELECT` row policy filters rows. These checks also apply to series selection on the Prometheus HTTP and remote-read endpoints.

### Access to Alias table metadata

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

Inspecting an `Alias` table's schema, row count, size, or existence checks access to the target table.

### Active role policies on remote shards

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

In 26.9.29.5 stable and 26.8.38.9 LTS, remote nodes on clusters without an interserver secret apply row policies for the roles activated by `SET ROLE` on the initiator.

### Column grants for index hints and PREWHERE aliases

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

`indexHint` requires column-level `SELECT` on the columns it references, even when they are used only inside the hint. For an `ALIAS` column referenced in `PREWHERE`, grant `SELECT` on the alias name itself.

### Column privileges for filters supplied through settings

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Expressions in `additional_table_filters` and `parallel_replicas_custom_key` require column-level `SELECT` and stay outside the bodies of `SQL SECURITY DEFINER` and `SQL SECURITY NONE` views.

### DDL access checks for QueryRunner and execution statements

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`PARALLEL WITH`, `EXECUTE AS`, and the `QueryRunner` engine enforce the access checks for `CREATE TABLE` and `CREATE DATABASE`, including `readonly` and `allow_ddl`.

### Definer identity on remote refreshes

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

A scheduled `SQL SECURITY DEFINER` refreshable materialized view that reads a `Distributed` table uses the definer's identity on remote shards when the cluster has an interserver `<secret>`.

### Dictionary access in queries and definitions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

Dictionary privileges are checked before loading a dictionary or reading its definition through `dictionary`, `dictGet`-family functions, `naiveBayesClassifier`, or `Dictionary` engine tables. Grant access even for operations that only resolve the reference, such as `DESCRIBE`, `CREATE VIEW`, or defining a column with `DEFAULT dictGet(...)`.

### Drop privileges for distributed replacement

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

Inside a `Replicated` database or for `CREATE OR REPLACE ... ON CLUSTER`, the required drop privilege now matches the type of the object being replaced. For example, replacing a dictionary requires `DROP DICTIONARY`.

### Duplicate storage policy directories

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Each storage policy must use distinct data directories. Before upgrading, keep only one disk per shared directory in each policy, including when a cache or encrypted disk shares the directory of its underlying disk. One invalid policy can prevent startup even when no existing table uses it.

### Durability of SQL access entities

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`fsync_metadata` now covers SQL-managed users, roles, grants, quotas, row policies, and settings profiles stored on local disk.

### Engine grant for the executable table function

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

With `table_engines_require_grant` enabled, `executable(...)` requires `TABLE ENGINE ON Executable`, matching the table engine.

### Engine grants for cluster restores

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`RESTORE ... ON CLUSTER` checks the engine grants for restored tables, including the inner tables of materialized views. A `File` table, for example, requires `TABLE ENGINE ON File` or `READ, WRITE ON FILE`.

### Engine grants for replica conversion

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

`ATTACH TABLE ... AS REPLICATED` and `ATTACH TABLE ... AS NOT REPLICATED` check the `TABLE ENGINE` grant for the target engine before rewriting the detached table's definition.

### Engine grants for source table functions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

In 26.10.9.12 stable, `CREATE TABLE ... AS s3(...)` and other external-source table definitions created with table functions require the corresponding `TABLE ENGINE ON <engine>` privilege even when the user has a filtered source grant. The engine check also applies to copying such a table with `CREATE TABLE ... AS src` and restoring it locally.

### Engine grants on URL table attachments

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`ATTACH TABLE` with `ENGINE = URL(...)` checks the `TABLE ENGINE` grant for the backend selected by the URL scheme. For example, an `s3://` URL requires `TABLE ENGINE ON S3`.

### FileLog source grants

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Creating a `FileLog` table now requires both `READ ON FILE` and `WRITE ON FILE`.

### Filesystem cache inspection grant

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`SHOW FILESYSTEM CACHES`, `DESCRIBE FILESYSTEM CACHE`, and `system.filesystem_cache_settings` require the global privilege `SHOW FILESYSTEM CACHES`. Grant it with `GRANT SHOW FILESYSTEM CACHES ON *.* TO cache_operator`.

### Filtered grants for external source paths

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

`BACKUP`, `RESTORE`, and source functions such as `s3`, `url`, and `azureBlobStorage` require a grant on the whole source for paths with dot or empty segments, fragments, name-changing escapes, S3 URI queries, or URL alternatives outside the path. For a filtered grant, the pattern must match glob characters both literally and percent-encoded.

### Function privileges in MergeTree definitions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Creating a `MergeTree` table checks the creator's privileges for functions used in keys, TTL, skip indexes, and projections. AI functions are prohibited in those expressions, background-computed `DEFAULT` and `MATERIALIZED` expressions, and mutations, so populate columns via lightweight `UPDATE` or `INSERT ... SELECT`.

### Grant options when replacing current grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`GRANT CURRENT GRANTS ... WITH REPLACE OPTION` requires the issuing user to hold the grant option for each privilege the statement revokes from the grantee.

### Grants for explicit filesystem table schemas

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

`CREATE TABLE ... AS filesystem(...)` with an explicit column list requires both `READ ON FILE` and `WRITE ON FILE`, including `ON CLUSTER`. The same check applies when copying such a table with `CREATE TABLE ... AS src`, attaching it by name, or restoring it locally.

### Grants for inferred Distributed and Buffer schemas

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

A directly executed `CREATE TABLE` that omits the column list for `Distributed` or `Buffer` requires `SHOW COLUMNS` on the local source or destination table, respectively. This check applies to local execution, with DDL queue replay outside its scope.

### Grants for moving processed queue objects

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Setting `after_processing_move_uri` or `after_processing_move_connection_string` on `S3Queue` or `AzureQueue` requires `WRITE ON S3` or `WRITE ON AZURE` on the destination and an endpoint permitted by `remote_url_allow_hosts`. `ALTER TABLE ... MODIFY SETTING` also requires `SELECT` on the table.

### Grants for renaming processed files

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Reading a `File` source with `rename_files_after_processing` requires both `READ ON FILE` and `WRITE ON FILE`. For `fileCluster`, the initiator checks the grant, and a query-scoped rename rule on a `Filesystem` database applies only to that query.

### Grants for replacing tables, views, and dictionaries

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`CREATE OR REPLACE` for tables, views, and dictionaries and `REPLACE TABLE` check `CREATE` and `DROP` on the named object, plus `INSERT` if the statement populates it. Object-level grants suffice for the replacement's internal staging.

### Grants for restoring external targets

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`RESTORE` requires `SELECT` and `INSERT` on each external target of a restored materialized view with `TO` or a restored `TimeSeries` table. Targets of objects skipped by the restore are exempt.

### Grants for setting and macro lookups

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`getServerSetting`, `getMergeTreeSetting`, and `getMacro` require `SELECT` on `system.server_settings`, `system.merge_tree_settings`, and `system.macros`, respectively.

### Grants for text index transforms

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

The index creator needs privileges for functions used in `preprocessor` and `postprocessor` expressions. Creating or adding such an index with `ON CLUSTER` requires `distributed_ddl_entry_format_version >= 8` and enabling `distributed_ddl_use_initial_user_and_roles = 1` on every host.

### Grants for viewIfPermitted fallback inserts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

`INSERT INTO FUNCTION viewIfPermitted(... ELSE f(...))` requires the write grant for `f`, such as `WRITE ON URL` for a `url(...)` fallback.

### Grants on subcolumns

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Grants and revokes on a parent column apply to its subcolumns, including dynamic JSON paths. An exact subcolumn grant or revoke takes precedence, as in ``GRANT SELECT(`payload.a`) ON db.events TO analyst``.

### HTTP access-denied status

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

The HTTP interface returns `403 Forbidden` for `ACCESS_DENIED` exceptions. Update callers that handled these errors as HTTP `500`.

### HTTP dictionary header visibility

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

Headers for `HTTP` dictionary sources are masked in `SHOW CREATE DICTIONARY`, `system.tables`, and query logs. To reveal them in metadata, use the existing `display_secrets_in_show_and_select` mechanism.

### HTTP dictionary URL visibility

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

The `url` of an `HTTP` dictionary source is hidden in `SHOW CREATE`, `system.tables`, and the query log. In `system.dictionaries`, the URL's userinfo is hidden.

### HTTP handler administration grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

In 26.10.9.12 stable and 26.8.43.13 LTS, `CREATE HANDLER`, `ALTER HANDLER`, `DROP HANDLER`, and `SHOW HANDLERS` belong to `HANDLER ADMIN`. After upgrading, explicitly grant handler privileges to administrators whose stored grants rely on the old `CREATE`, `ALTER`, or `DROP` groups, and explicitly revoke `HANDLER ADMIN` from users with `ALL` who should have no handler privileges.

```sql
GRANT HANDLER ADMIN ON *.* TO http_admin;
```

### INFORMATION_SCHEMA privilege views

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`INFORMATION_SCHEMA` now includes `USER_PRIVILEGES`, `SCHEMA_PRIVILEGES`, `TABLE_PRIVILEGES`, and `COLUMN_PRIVILEGES`. They expose positive non-wildcard grants, omit object-specific grants of parameterized privileges, and show their `ON *` form as global.

### Interserver secrets with pre-23.3 servers

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Clusters with an interserver `<secret>` cannot exchange distributed queries with servers older than 23.3 because the legacy nonce-free mode was removed.

### Introspection offsets and privileges

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Pass offsets inside the main executable to `addressToSymbol`, and use `system.symbols` for symbols from that executable. `flameGraph` requires the `INTROSPECTION` grant.

### Library dictionary source removal

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Move `SOURCE(LIBRARY(...))` dictionaries to a supported source before upgrading. Existing library-source definitions raise `UNKNOWN_ELEMENT_IN_CONFIG`, and `dictionaries_lib_path` is obsolete.

### Local database replica synchronization grant

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

`SYSTEM SYNC DATABASE REPLICA db` requires the `SYSTEM SYNC DATABASE REPLICA` privilege on the database even without `ON CLUSTER`. For example, use `GRANT SYSTEM SYNC DATABASE REPLICA ON db.* TO replica_operator`.

### Local transaction log synchronization privilege

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

With experimental transactions enabled, local `SYSTEM SYNC TRANSACTION LOG` now requires the `SYSTEM_SYNC_TRANSACTION_LOG` privilege, which already applies to the `ON CLUSTER` form.

### Masking policy DDL

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

26.10.12.13 rejects `ATTACH MASKING POLICY` as a SQL statement. Use `CREATE MASKING POLICY` to define a policy from SQL.

### MergeTree index inspection with row policies

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`mergeTreeIndex` denies reads from a table with a `SELECT` row policy.

### Object and source grants in XML

*Batch: `2026-11-clickhouse-clickhouse-release-notes-8`.*

In the users configuration's `grants` section, `GRANT` and `REVOKE` on database, table, or column objects act on those objects. For example, `REVOKE ALL ON db.tbl` leaves `READ, WRITE ON db('tbl')` in place.

### ON CLUSTER command privileges

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`SYSTEM STOP/START CLEANUP` and `SYSTEM STOP/START VIRTUAL PARTS UPDATE` on a cluster check `SYSTEM CLEANUP` and `SYSTEM VIRTUAL PARTS UPDATE` respectively. Cluster-wide cache commands also check their individual privileges, for example `SYSTEM SYNC FILESYSTEM CACHE`.

### Persistence of revoked grant options

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

In 26.8.50.9 and 26.9.42.15, a `REVOKE GRANT OPTION FOR` appears in `SHOW GRANTS` and `system.grants` and survives restarts even when another revoked database, table, column, or named collection shares a prefix with the object name. In affected builds the grant option could return after a restart.

### Persisting viewIfPermitted

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`CREATE TABLE ... AS viewIfPermitted(...)` raises `BAD_ARGUMENTS`, including when `viewIfPermitted` is nested inside another table function. Existing definitions still load, so drop those tables and invoke the function directly in queries to apply the querying user's permissions.

### Privileges for altering views

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Only the complete `ALTER TABLE` grant implies `ALTER VIEW`. To authorize a specific view change, grant the corresponding `ALTER VIEW` privilege directly.

### Privileges for cluster-wide KILL and SYSTEM commands

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`KILL TRANSACTION ... ON CLUSTER` requires `KILL TRANSACTION` and `SELECT` on `system.transactions`, and `KILL PART_MOVE_TO_SHARD ... ON CLUSTER` requires `SELECT` on `system.part_moves_between_shards`, `ALTER MOVE PARTITION`, and `MOVE PARTITION BETWEEN SHARDS`. Starting or stopping the thread fuzzer on a cluster requires `SYSTEM THREAD FUZZER`, and `SYSTEM RESET COVERAGE ON CLUSTER` requires `SYSTEM`.

### Privileges for cluster-wide truncation

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`TRUNCATE DATABASE ... ON CLUSTER` and `TRUNCATE [ALL] TABLES FROM ... ON CLUSTER` both require `DROP DATABASE`.

### Privileges for replacing access entities

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`CREATE OR REPLACE` for users, roles, quotas, settings profiles, and row policies requires the corresponding `DROP` privilege in addition to `CREATE`.

### Privileges for replacing access entities on restore

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`RESTORE ... SETTINGS create_access = 'replace'` requires the appropriate `DROP` privilege for each access entity being replaced. The restore checks the required privileges independently of partial revokes in the backup.

### Query parameters in row policy filters

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

`CREATE ROW POLICY` and `ALTER ROW POLICY` substitute query parameters while storing the policy, including `{db:Identifier}` in a table qualifier. An unresolved identifier parameter in a filter such as `additional_table_filters` raises `UNKNOWN_QUERY_PARAMETER`.

### Revoking filtered source grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`REVOKE <privilege> ON <source>('<regexp>') FROM <user>` removes the grant with that exact filter and fails if it would create a partial revoke. Omit the filter to revoke the privilege across the source.

### Row policies on Alias tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Reads through an `Alias` table apply the row policies of both the alias and its target.

### S3 grants scoped to a URL

*Batch: `25.1-25.12`; 25.8.*

The `S3(...)` grant target takes a URL pattern. For example, `GRANT READ ON S3('s3://foo/.*') TO reader` grants reads within the `foo` bucket.

### Scoped UNDROP TABLE grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

Recovery operators can receive `UNDROP TABLE` on one table or database, for example `GRANT UNDROP TABLE ON db.events TO recovery_operator`.

### Source grants for backup locations

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`BACKUP` requires `WRITE` on the backup location's source, such as `WRITE ON S3`, `WRITE ON AZURE`, or `WRITE ON FILE`. `RESTORE` and `ENGINE = Backup` require the corresponding `READ` grant when reading that location, while `Disk(...)` locations are governed by `backups.allowed_disk`.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

An allowlisted `Disk(...)` destination now also requires a source grant. `BACKUP ... TO Disk(...)` requires `WRITE ON DISK`, while `RESTORE ... FROM Disk(...)` and `CREATE DATABASE ... ENGINE = Backup(..., Disk(...))` require `READ ON DISK`.

### Source grants for explicit RocksDB directories

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

For local `CREATE TABLE` with `ENGINE = EmbeddedRocksDB(ttl, rocksdb_dir, read_only)`, an explicit `rocksdb_dir` requires `READ ON FILE` plus `WRITE ON FILE` when `read_only = 0`.

### Source grants on cached Filesystem and HDFS tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

Reads and `EXISTS TABLE` in `Filesystem` and `HDFS` databases check `READ ON FILE` and `READ ON HDFS`, respectively, even when the table is cached. HDFS lookups also recheck `remote_url_allow_hosts`.

### SQL access rules for XML users

*Batch: `2026-11-clickhouse-clickhouse-release-notes-5`.*

Enable `access_control_improvements.forbid_sql_access_entities_targeting_users_config` to prevent SQL-created quotas, row policies, and settings profiles from applying to users defined in `users.xml`.

### SQL security privileges for MODIFY QUERY

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

`ALTER TABLE ... MODIFY QUERY` on a `SQL SECURITY DEFINER` view requires `SET DEFINER` on the definer, and on a `SQL SECURITY NONE` view it requires `ALLOW SQL SECURITY NONE`. Issue the `ON CLUSTER` form from a host that has the view to avoid `UNKNOWN_TABLE`.

### Table visibility in EXPLAIN

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`EXPLAIN QUERY TREE` and `EXPLAIN SYNTAX` require visibility into at least one column of each table identifier they resolve.

### Table-level access for loop through an Alias

*Batch: `2026-09-clickhouse-clickhouse-release-notes-4`.*

`loop` requires table-level `SELECT` on the target of an `Alias` table as well as on the alias itself. The target grant is checked even when the query reads zero rows.

### Updating individual access settings

*Batch: `26.7`.*

Use `ALTER USER analyst SET max_threads = 8` to update a single setting in place. `ALTER ROLE` and `ALTER SETTINGS PROFILE` also accept `SET` as an alias for `MODIFY SETTING`, while the bare `SETTINGS` clause replaces the full list.

### Visibility in Merge metadata

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

Metadata-only `count()` and `system.tables` totals for `Merge` include only matched tables visible through `SHOW TABLES`. Size totals in `system.columns` include only columns visible through `SHOW COLUMNS` on each matched table.

### Visibility of table definitions and dependencies

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Reading schema fields such as `create_table_query`, `engine_full`, and key expressions in `system.tables` now requires `SHOW COLUMNS` on the table and on its target if it is an `Alias`. `INFORMATION_SCHEMA.VIEWS.view_definition` also requires `SHOW COLUMNS`, and dependency and target names require `SHOW TABLES` on the referenced tables. A dictionary's CREATE query still uses the `SHOW DICTIONARIES` check, while its row in `system.tables` requires `SHOW TABLES`.

### Workload and resource administration grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`CREATE WORKLOAD`, `CREATE RESOURCE`, `DROP WORKLOAD`, and `DROP RESOURCE` require explicit grants when a role previously relied on the `CREATE` or `DROP` groups. `ALL` still includes them, so update grant lists that revoke `CREATE` or `DROP` from `ALL` and should also exclude these privileges.

### XGBoost dictionary verbosity

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

The `XGBOOST` dictionary layout rejects `verbosity = 3`. Remove that value from existing dictionary definitions before upgrading.

## Settings, profiles, and feature gates

### Compression codec gates and feature tiers

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

**Experimental:** Enable the individual codecs with `enable_alp_codec`, `enable_sz3_codec`, `enable_zxc_codec`, or `enable_quantized_codec`.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`allow_experimental_codecs` is obsolete. Use the per-codec `enable_<codec_name>_codec` gates, with `enable_alp_codec` now in the beta tier.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`ALP` is production-ready. `ZXC` is beta, so `allow_feature_tier = 1` or `2` now allows `enable_zxc_codec`.

### Constraints on settings assigned with a profile

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

When one request selects a settings profile and assigns other settings, those assignments must satisfy the selected profile's `CONST`, `MIN`, `MAX`, and `readonly` constraints. This applies to `SET`, query `SETTINGS`, HTTP URL parameters, and Arrow Flight session options.

### Feature tiers and constraints for MergeTree settings

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`allow_feature_tier` recognizes `merge_tree_`-prefixed settings in profiles and permits server defaults from `compatibility` or the `merge_tree` configuration. Setting aliases enforce the same constraints, and assigning the current value is allowed under `CONST`.

### Invalid Seconds settings from older servers

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

When an older server sends a negative or overflowing `Seconds` setting such as `max_execution_time = -1`, the native client skips that value with a warning and continues connecting. This applies to `clickhouse-client`, `remote`, and `Distributed` connections without an interserver `secret`.

### Legacy native protocol settings

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Clients and servers using native protocol revisions below 54429 cannot send settings in the old binary encoding to a newer server. Queries without settings still work.

### Mandatory analyzer

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`enable_analyzer` and `allow_experimental_analyzer` are obsolete and assignments of `0` are rejected. The analyzer stays active across all `compatibility` versions.

### Nested query settings validation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Unknown names or uncastable values in nested `SETTINGS` clauses now raise errors. Restrictions on `use_query_cache` also apply inside subqueries and CTEs, and nested settings forwarded to shards honor the initiator's constraints.

### Private preview feature tier

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`allow_feature_tier` now uses `0` for all tiers, `1` for private preview and above, `2` for beta and production, and `3` for production only. Change an existing production-only value from `2` to `3`.

### Profile switching for users defined in XML

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

Users defined in `users.xml` retain their own `CONST`, `MIN`, and `MAX` constraints when switching profiles with `SET profile`, a query's `SETTINGS profile` clause, or the HTTP `profile` parameter.

### Read-only role changes

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

The server setting `access_control_improvements.readonly_restricts_set_role` defaults to `false`. Set it to `true` to make `SET ROLE` raise `READONLY` whenever `readonly` is nonzero.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

With `access_control_improvements.readonly_restricts_set_role` enabled, `SET DEFAULT ROLE` is rejected in read-only sessions in 26.10.14.14 and 26.11.3.10.

### Settings constraints on resets

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`SET setting_name = DEFAULT` checks the user's settings profile constraints, including `MIN`, `MAX`, and `CONST`.

### SQL restrictions in read-only sessions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

Read-only sessions reject role grants and revocations, local privilege revocations, `GRANT CURRENT GRANTS`, `ALTER DATABASE ... MODIFY COMMENT` and `MODIFY SETTING`, `KILL TRANSACTION`, `INSERT INTO FUNCTION`, and temporary tables with engines other than `Memory`. With `readonly = 1`, `CREATE TEMPORARY VIEW` also fails, and `SELECT` with `rename_files_after_processing` fails whenever `readonly` is nonzero. `allow_ddl = 0` also blocks `ALTER DATABASE`.

### toTime returns Time by default

*Batch: `26.7`.*

`use_legacy_to_time` now defaults to `0`, so `toTime` returns a `Time` value. Use `toTimeWithFixedDate` or set `use_legacy_to_time = 1` for the fixed-date conversion.

### User settings in the web terminal and SSH

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

The web terminal and SSH sessions now apply settings from profiles, roles, and `CREATE USER ... SETTINGS`, including `readonly`, resource limits, and `additional_table_filters`.

### Validation for Seconds settings

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Starting in 26.8.38.9 LTS and 26.9.30.7 stable, settings such as `max_execution_time` and `lock_acquire_timeout` reject negative values and values that round to `2^63` microseconds with `BAD_ARGUMENTS`. Before upgrading, remove negative values from server configuration, settings profiles, users, and table definitions, and drain asynchronous `Distributed` insert queues.

## Upgrade preparation and persisted compatibility

### AggregatingMergeTree sorting key requirements

*Batch: `26.7`.*

At creation time, `AggregatingMergeTree` now requires columns outside the sorting key to use `AggregateFunction` or `SimpleAggregateFunction`. Set `allow_dimensions_outside_sorting_key = 1` to allow other columns outside the key, where merges can retain an arbitrary value.

### asynchronous inserts by default

*Batch: `26.3-26.6`; 26.3.*

Asynchronous inserts are enabled by default in 26.3 LTS. The server buffers insert data and flushes it when a timeout, size threshold, or queued-insert threshold is reached.

### Azure disk endpoint allowlists

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

Azure disks defined in server configuration are exempt from `remote_url_allow_hosts`, including when selected by a data lake table. Newly defined `disk(...)` endpoints, URLs supplied to table functions or engines, and redirect destinations still require an allowed host. An existing table on a SQL-defined disk whose endpoint was removed from the allowlist loads with a warning and can still use the disk.

### CatBoost removal

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Before upgrading, rewrite persisted expressions that use `catboostEvaluate`, replace references to `system.models`, and drain queued `SYSTEM RELOAD MODEL(S) ON CLUSTER` commands. Revoke `SYSTEM RELOAD MODEL` from all users and roles, including those in Keeper-backed access storage, remove the grant from `users.xml`, and regenerate affected `BACKUP ... ACCESS` backups so the new version can parse them.

### Charset and language detection functions removed

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The experimental `detectCharset` and `detectLanguageUnknown` functions were removed. Use `detectLanguage` for language detection.

### Clustered QueryRunner security

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`QueryRunner` tables in cluster mode support `SQL SECURITY` when the cluster uses an interserver secret.

### Compatibility and backported defaults

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

A `compatibility` pin preserves new defaults that shipped on the pinned branch for settings such as `azure_validate_etag_on_read` and `enable_row_mask_update_coalescing`. In 26.10.9.12 stable, `compatibility = '26.8'` selects `iceberg_manifest_decode_concurrency = 4`.

### DataLakeCatalog external ID masking

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`SHOW CREATE DATABASE` and `system.databases.engine_full` mask the `aws_external_id` engine setting.

### DDL controls for named collections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

`CREATE NAMED COLLECTION`, `ALTER NAMED COLLECTION`, and `DROP NAMED COLLECTION` are rejected in read-only mode or with `allow_ddl = 0`.

### Default compression

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Native client/server and server/server traffic now defaults to `ZSTD(3)` (override with `network_compression_method = 'LZ4'` or older `compatibility`), and MergeTree defaults to `LZ4` below 100 MB and `ZSTD(3)` at or above 100 MB based on the part size known at write time, including source part sizes for merges and mutations. Per-column `CODEC(LZ4)` overrides data in MergeTree, Log, and TinyLog, and the server's `<compression>` section overrides the MergeTree part default used by data and some auxiliary files (HTTP `compress=1` frames, StripeLog data, persistent Set/Join files, and MergeTree checksums always use the built-in `ZSTD(3)`).

### Disabling reads from executable sources

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

Set `allow_executable_tables = 0` to block reads through `executable(...)` and the `Executable` and `ExecutablePool` table engines. The setting defaults to `1`.

### Disk scheduling resources

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

The `read_resource` and `write_resource` disk configuration options are removed. Attach the scheduler resource in SQL, for example `CREATE RESOURCE io (READ DISK fast, WRITE DISK fast)`.

### Distinct count rewrite setting

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`count_distinct_optimization` is obsolete and ignored. `optimize_uniq_exact_radix_partitioning` controls radix partitioning when `count(DISTINCT x)` uses `uniqExact` without `GROUP BY`.

### Distributed connections cannot be zero

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Set `max_distributed_connections` to at least 1 in queries, sessions, and profiles. Before upgrading, correct any zero values in user configuration and run `SYSTEM FLUSH DISTRIBUTED` to drain old queued inserts that used zero, since an affected file blocks the files behind it.

### Distributed DDL queue format

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`distributed_ddl_entry_format_version` no longer accepts 1 or 2. Before upgrading, set it to at least 4 on older servers and drain the queue, since an older server can also write legacy entries with value 3. Run CREATE separately on hosts that rely on different `default_database` values in a cross-replication cluster. `CREATE TABLE ... ON CLUSTER ... CLONE AS` is now rejected.

### Encrypted MySQL client keys

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Set `ssl_key_passphrase` alongside `ssl_key` or `ssl_key_pem` to use an encrypted client key with the MySQL table and database engines, the `mysql` table function, or a MySQL dictionary source.

### Exclusive writable table disks

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

A writable disk with `table_disk = true` belongs to one table. A second writable table on the same storage path, an ancestor, or a descendant fails to create or attach. Read-only tables can share the path. Before upgrading, recreate all but one existing writer over a read-only disk. Detach or drop with `SYNC` to release the disk before reusing it. `ALTER` cannot change the disk of an existing table using this option.

### Experimental distributed plan compatibility

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Settings in serialized query plans are transmitted as named string values, allowing workers to skip unknown plan settings. Upgrade both ends of a serialized plan exchange to 26.11 or later because the encoding is incompatible with 26.10 and older.

### Experimental JSON type hints and skip indexes

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

With `allow_experimental_json_lazy_type_hints = 1`, `ALTER TABLE ... MODIFY COLUMN` rejects a type hint change that alters the on-disk type of a JSON subcolumn used by an explicit skip index. Adding a hint for an unrelated JSON path remains a metadata-only change.

### Experimental ZXC codec format change

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

Starting with 26.8.15.10-lts and 26.9.6.6-stable, reading data compressed by the earlier `ZXC` codec fails with `CANNOT_DECOMPRESS`. Re-encode affected columns with a different codec before upgrading, or reinsert the data after upgrading.

### Experimental ZXC v9 compatibility

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The experimental `ZXC` codec now writes format v9 and cannot read v8. Rewrite or export v8 data before upgrading, and re-encode v9 data with a different codec before downgrading.

### Explicit XML substitutions file

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

To keep loading substitutions from the previous default file, add `<include_from>/etc/metrika.xml</include_from>` to each affected configuration. Separately loaded `users.xml` and XML dictionaries need their own element.

### Expression overrides in named collections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

A stored table definition records the value of an expression used to override a named collection key when the table is created. For example, a computed `path` in `IcebergLocal(nc, path = concat('t_', toString(now64(9))))` keeps the same value after attach or restart.

### Filesystem database table paths

*Batch: `2026-11-clickhouse-clickhouse-release-notes-10`.*

26.10.16.15 and 26.11.5.8 require each table in a `Filesystem` database to be backed by a file inside that database's directory.

### Filesystem isolation and distributed caches

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

With `filesystem_isolation` enabled, the server can access configured `distributed_cache_server` working directories, caches, and TLS certificates, and the `distributed_cache_client` certificate chain.

### Filtered writes to generated destinations

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

`INSERT INTO FUNCTION` for `url`, `s3`, `azureBlobStorage`, and `hdfs` checks the filtered `WRITE` grant against every final destination, including paths generated by partitioning and filenames generated by `s3_create_new_file_on_insert`. When the renamed S3 object falls outside the grant, use `s3_truncate_on_insert` if overwriting the original object is intended.

### Full-definition materialized view attachment

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

In 26.10.14.14 and 26.11.3.10, `ATTACH MATERIALIZED VIEW` with a full definition applies the same `SELECT` validation as `CREATE MATERIALIZED VIEW`.

### gRPC logging setting removal

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

gRPC library logging is removed, and the server ignores `grpc.verbose_logs`.

### Hard links on plain-rewritable disks

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Set `enable_hard_links` on an `s3_plain_rewritable` disk or an Azure or local object-storage disk using `metadata_type = plain_rewritable` to enable MergeTree ALTER operations and mutations. The setting defaults to off, and older servers cannot read disks after hard links are created.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`enable_hard_links` now defaults to enabled for `plain_rewritable` disks. Set it to `0` before upgrading if servers older than 26.10 must keep reading the disk. Those versions cannot read it after the first hard link is created by a mutation, ALTER, FREEZE, or backup.

### hasColumnInTable arguments

*Batch: `26.7`.*

`hasColumnInTable(database, table, column)` is the supported form. Remove the `hostname`, `username`, and `password` arguments from existing calls.

### Hive metastore host allowlist

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

The Hive metastore catalog checks destinations against `remote_url_allow_hosts`.

### Host allowlists for object-storage endpoints

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

`remote_url_allow_hosts` filters SQL-supplied S3 and Azure endpoints before schema, metadata, or container requests.

### HTTP header validation

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Outgoing HTTP headers and request lines reject CR and LF. In 26.10.2.103-stable, incoming HTTP header values also reject CR, LF, and NUL after RFC 2047 decoding.

### IAM roles in `s3()`

*Batch: `25.1-25.12`; 25.8.*

Supply an IAM role with `extra_credentials(role_arn = ...)`, as in `SELECT * FROM s3('s3://mybucket/path.csv', CSVWithNames, extra_credentials(role_arn = 'arn:aws:iam::111111111111:role/Reader'))`.

### Interserver mode on the TCP proxy listener

*Batch: `2026-10-clickhouse-clickhouse-release-notes-2`.*

Set the server option `tcp_with_proxy_allow_interserver_mode` to `false` to disable native interserver mode on `tcp_with_proxy_port` in 26.9.25.15-stable.

### Join runtime filters move to production

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Join runtime filter settings are now available to production-only settings profiles (`allow_feature_tier = 3`).

### JSON lazy type hints move to beta

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Use `enable_json_lazy_type_hints`, the beta alias of `allow_experimental_json_lazy_type_hints`.

### Kafka and NATS broker allowlists

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

`CREATE TABLE` for Kafka and NATS checks addresses supplied in `kafka_broker_list`, `nats_url`, or `nats_server_list` against `remote_url_allow_hosts`. An address outside the allowlist raises `UNACCEPTABLE_URL`.

### Kafka file paths in named collections

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

In 26.10.14.14 and 26.11.2.4, `Kafka` rejects file-based `librdkafka` settings such as `kafka.ssl_ca_location`, `kafka.ssl_key_location`, and `kafka.sasl_kerberos_keytab` from collections defined with `CREATE NAMED COLLECTION`. Before upgrading, move those collections into server configuration or use inline PEM settings such as `kafka.ssl_ca_pem` for TLS material, so existing tables keep consuming and producing.

### Keeper paths during replicated table conversion

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`ATTACH TABLE ... AS REPLICATED` and the `convert_to_replicated` flag file reject unsafe paths with `BAD_ARGUMENTS` when the database or table name expands to an unsafe component in `default_replica_path`.

### KeeperMap primary keys in rolling upgrades

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

`KeeperMap` reads shared metadata when equivalent keys differ only by redundant outer parentheses. It writes single-expression keys without those parentheses so that 26.4 can read metadata created during supported rolling upgrades and rollbacks.

### Keyed SipHash in query logs

*Batch: `2026-11-clickhouse-clickhouse-release-notes-3`.*

The first argument to keyed SipHash SQL functions is the secret key. In 26.10.12.13, `system.query_log` masks that argument.

### KILL with no matching work

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`kill_throw_if_noop` now defaults to `true`. Set it to `0` or pin `compatibility` below 26.11 to retain the previous default behavior.

### Legacy Distributed spool files

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The server moves `Distributed` asynchronous insert files written by versions older than 19.18 to the `broken` directory without sending them.

### Local disk paths in ALTER TABLE

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

`ALTER TABLE ... MODIFY SETTING disk = disk(...)` now enforces `custom_local_disks_base_directory` for local disks, just as `CREATE TABLE` does. An out-of-bounds path leaves neither a registered disk nor a new directory.

### MySQL database connection hosts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

The `MySQL` database engine enforces `remote_url_allow_hosts` and rejects host arguments that encode a connection string, plugin URL, or host list. Use an explicit `socket` for a Unix socket connection to `localhost`, which otherwise uses TCP on the supplied port.

### Named collection overrides

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

Starting in 26.8.29.10-lts, overriding a stored key requires `SHOW NAMED COLLECTIONS SECRETS` on the collection, including overrides through aliases such as `kafka_*`, engine or table-function `SETTINGS`, dictionary source definitions, and relative `url` resolution via `s3_base` or `url_base`. Adding new keys remains allowed, `allow_named_collection_override_by_default` is obsolete, and before upgrading you must remove any stored table's `SETTINGS` or alias override of a `NOT OVERRIDABLE` key or make that key overridable to prevent startup failure.

### Named collection storage type

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

Inspect the effective storage type with `SELECT getServerSetting('named_collections_storage_type')`. In `system.server_settings`, the corresponding name is `named_collections_storage.type`.

### Names expanded in ReplicatedMergeTree paths

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

A name substituted into a Keeper path through `{database}` or `{table}` must form a single safe path component. New names containing `/`, control characters, or macro syntax, or consisting of `.` or `..`, are rejected. Existing tables can still be loaded and attached.

### Nullable tuples by default

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`Nullable(Tuple(...))` is enabled by default, including inference of nullable structs in Parquet, Arrow, ORC, Avro, and JSON, and extracting a missing tuple from Variant, Dynamic, JSON, or a nullable tuple now returns a whole-tuple `NULL`. For existing keys, TTL expressions, or indexes that depend on extracted Dynamic or Variant tuples, set `allow_nullable_tuple_in_extracted_subcolumns = 0` or older `compatibility` in the default profile before the first startup and reattach any parts already detached (`enable_nullable_tuple_type = 0` restores the old type gate).

### OpenSSL protocol and cipher restrictions

*Batch: `2026-09-clickhouse-clickhouse-release-notes-3`.*

Use `tlsv1_3` in `openSSL.server.disableProtocols` or `openSSL.client.disableProtocols` to disable TLS 1.3. The server trims whitespace around `cipherList` and reports invalid cipher lists.

### Parallel replicas for views with a security context

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

Views declared with `SQL SECURITY DEFINER` or `SQL SECURITY NONE` skip query-tree parallel replicas. Plan-based parallel replicas are still available with `parallel_replicas_plan_based = 1`.

### Per-query filesystem cache write limits

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`filesystem_cache_max_download_size`, `filesystem_cache_skip_download_if_exceeds_per_query_cache_write_limit` (alias `skip_download_if_exceeds_query_cache`), and the disk cache option `enable_filesystem_query_cache_limit` are obsolete and ignored.

### Persisted MergeTree diagnostic tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`CREATE TABLE ... AS`, explicit attach, restore, and Replicated database recovery now reject proxies over `mergeTreeIndex`, `mergeTreeProjection`, `mergeTreeAnalyzeIndexes`, `mergeTreeAnalyzeIndexesUUID`, `mergeTreeTextIndex`, and `mergeTreeCodecBlockCounts`. Find old definitions in `system.tables` with `engine = 'Proxy'` and replace them with direct reads of the functions.

### Persisted TimeSeries target tables

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`CREATE TABLE ... AS`, explicit attach, restore, and Replicated database recovery reject proxies whose outer function is `timeSeriesSamples`, `timeSeriesData`, `timeSeriesTags`, or `timeSeriesMetrics`. Identify matching definitions with the metadata query below and drop them immediately after a restart, before any reads bind them to the live TimeSeries target and cause a later drop to delete its data.

```sql
SELECT database, name, create_table_query FROM system.tables WHERE engine = 'Proxy'
```

### PostgreSQL database host allowlist

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`CREATE DATABASE` and user-issued `ATTACH DATABASE` for `PostgreSQL` and `MaterializedPostgreSQL` now enforce `remote_url_allow_hosts` and reject unlisted hosts with `UNACCEPTABLE_URL`. Existing databases continue to load at startup.

### Query interface and HTTP method types

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`interface` and `http_method` are now `Enum8` in `system.query_log`, `system.query_thread_log`, and `system.processes`, including derived user and union tables, and existing logs move to suffixed tables such as `query_log_0`. Plain selects return names, filters accept `interface = 'TCP'` or `interface = 1`, and arithmetic requires an explicit cast.

### Replicated database lag setting

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`max_replication_lag_to_enqueue` must be at least `1` for `Replicated` databases. An existing `0` in `<database_replicated>` or persisted database settings fails validation during upgrade and must be changed before replay.

### Restoring tables with existing SQL-defined S3 disks

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

In 26.8.28.14-lts, loading stored metadata, short `ATTACH`, and `UNDROP TABLE` can reuse an existing SQL-defined S3 disk even if its endpoint is outside `remote_url_allow_hosts`. A full-definition `CREATE` or `ATTACH` still requires an allowed endpoint.

### Rolling upgrades with lightweight updates

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Lightweight `UPDATE` writes v2 patch parts by default, and upgraded servers can still read v1 parts. During a rolling upgrade from before 26.8, keep `patch_parts_version = 'v1'` or pin `compatibility` to the earlier version until all replicas are upgraded.

### runningConcurrency in table definitions

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`runningConcurrency` is now treated as nondeterministic and evaluated without short-circuiting. Before upgrading, replace it in sorting keys, partition keys, and text index transforms so existing tables can load.

### S3 upload checksums

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

With `s3_disable_checksum` removed, use `s3_upload_checksum_algorithm` to select `MD5`, `CRC32`, or `SHA256`, with an empty value keeping the previous default selection. FIPS builds need `CRC32` or `SHA256` for Object Lock uploads.

### Secret arguments in EXPLAIN

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

`EXPLAIN AST`, including with `optimize = 1`, masks secret function arguments under the same visibility rules as `SHOW CREATE`. `EXPLAIN PLAN actions = 1` also masks a secret argument whose value comes from a subquery or the other side of a join.

### Server configuration validation

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Unknown top-level server configuration elements now fail startup and `SYSTEM RELOAD CONFIG` with `UNKNOWN_ELEMENT_IN_CONFIG`. To keep accepting them, set `<skip_check_for_incorrect_settings>1</skip_check_for_incorrect_settings>` or start the server with `--skip_check_for_incorrect_settings=1`.

### Server filesystem isolation

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The default server config sets `filesystem_isolation` to `best_effort`, restricting the process to a mount namespace containing paths it needs from its configuration. List additional paths, such as interpreters for executable user-defined functions, in `filesystem_isolation_paths`.

### Sharded aggregation removal

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`enable_sharding_aggregator` is now an obsolete no-op. Use `enable_adaptive_aggregator`, which is enabled by default and supports external aggregation.

### SLRU filesystem cache segment size

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Each SLRU cache or split-cache part requires `max_file_segment_size <= max_size * min(slru_size_ratio, 1 - slru_size_ratio)`. With the other defaults, caches smaller than 80 MiB need smaller `max_file_segment_size` and `boundary_alignment` values before startup, attach, or config reload can succeed.

### Snowflake ID conversion names

*Batch: `26.7`.*

Use `snowflakeIDToDateTime`, `snowflakeIDToDateTime64`, `dateTimeToSnowflakeID`, and `dateTime64ToSnowflakeID` in place of the removed `snowflakeToDateTime`, `snowflakeToDateTime64`, `dateTimeToSnowflake`, and `dateTime64ToSnowflake`, respectively. The `allow_deprecated_snowflake_conversion_functions` setting is obsolete.

### Startup with preloaded libraries

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

The server refuses to start when the dynamic loader injects shared libraries through `/etc/ld.so.preload`, `ld.so --preload`, or loader auditing.

### Text index format during rolling upgrades

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

The MergeTree setting `text_index_version` accepts `v0_initial`, `v1_with_codec`, and `v2_with_positions`. Choose a format the oldest server can read while upgrading or preparing to downgrade, or use `compatibility` to select the corresponding version automatically.

### Unified insert deduplication upgrade

*Batch: `26.7`.*

To migrate from a legacy `insert_deduplication_version`, first run an intermediate release with `compatible_double_hashes` for at least `replicated_deduplication_window_seconds` on replicated tables (one hour by default) and at least `non_replicated_deduplication_window` inserts on non-replicated tables with a positive window. Before upgrading to 26.7, remove the setting or set it to `new_unified_hash`, since 26.7 uses the same hash for synchronous and asynchronous inserts and refuses to start with `old_separate_hashes` or `compatible_double_hashes`.

### Unreadable Map parts written by earlier versions

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Parts written with a `Map` inside `Dynamic` whose stored layout and metadata disagree between `basic` and `with_buckets` remain unreadable after upgrading and must be dropped.

### Upgrading text indexes with unicode_word

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

Text indexes created with the `unicode_word` tokenizer in 26.3 can be loaded after upgrading to this release.

### WebAssembly runtime selection

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

`wasmtime` is now the only supported value of `webassembly_udf_engine`, so remove a `wasmedge` override or switch it to `wasmtime` before restarting. Builds without Wasmtime reject WebAssembly UDFs with `SUPPORT_IS_DISABLED`.

### Window view removal

*Batch: `2026-09-clickhouse-clickhouse-release-notes-2`.*

Drop experimental `WINDOW VIEW` definitions before upgrading so the server can parse its metadata at startup. `WATCH` and `windowID` are removed, and the window-view settings are obsolete.

### Workload configuration migration

*Batch: `26.7`.*

The server now ignores the `resources` and `workload_classifiers` configuration sections and logs a warning. Migrate their definitions to `CREATE RESOURCE` and `CREATE WORKLOAD` before upgrading.
