# Upgrades, security, and settings

## Contents

- [Credentials, named collections, and source access](#credentials-named-collections-and-source-access)
- [TLS and authentication](#tls-and-authentication)
- [Privileges, row policies, and metadata visibility](#privileges-row-policies-and-metadata-visibility)
- [Host and filesystem restrictions](#host-and-filesystem-restrictions)
- [Settings constraints and access administration](#settings-constraints-and-access-administration)
- [Upgrade configuration and compatibility](#upgrade-configuration-and-compatibility)

## Credentials, named collections, and source access

### Credential masking in logs and metadata

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Settings displays and logs mask credentials in values such as `format_avro_schema_registry_url` and `url_base`, and `system.asynchronous_insert_log.query` masks table-function credentials. For the `URL` database engine, the base URL password appears as `[HIDDEN]` in `SHOW CREATE DATABASE`, `system.databases.engine_full`, and the query log.

### Credentials in client process arguments

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`clickhouse-client` clears the values of `--jwt`, `--ssh-key-passphrase`, `--one-time-password`, and `--oauth-client-secret` from its process arguments. `clickhouse-keeper-client` does the same for `--password` and `--identity`.

### Grants for copying credential-bearing table definitions

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`CREATE TABLE x AS src` inherits credentials embedded in the source engine definition and requires `SELECT` on `src` whenever that definition can carry credentials, even when `SHOW CREATE TABLE` masks them. This change is in 26.8.32.14-lts, 26.9.21.9-stable, and 26.10.2.103-stable.

### Kafka file paths in named collections

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

In 26.10.14.14 and 26.11.2.4, `Kafka` rejects file-based `librdkafka` settings such as `kafka.ssl_ca_location`, `kafka.ssl_key_location`, and `kafka.sasl_kerberos_keytab` from collections defined with `CREATE NAMED COLLECTION`. Before upgrading, move those collections into server configuration or use inline PEM settings such as `kafka.ssl_ca_pem` for TLS material, so existing tables keep consuming and producing.

### MongoDB server credentials

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Using `MONGODB-OIDC`, `MONGODB-AWS`, `GSSAPI`, `MONGODB-X509`, or `tlsCertificateKeyFile` with `mongodb()` or a `MongoDB` table requires `s3_allow_server_credentials_in_user_queries = 1` in the reading session. Move dictionaries that use these mechanisms or options from SQL DDL to server configuration.

### MySQL TLS material and encrypted keys

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

**MySQL TLS material in SQL.** Use `ssl_ca_pem`, `ssl_cert_pem`, and `ssl_key_pem` to pass PEM content in SQL arguments, dictionaries, and SQL-created named collections. Reserve file-path settings `ssl_ca`, `ssl_cert`, and `ssl_key` for server configuration.

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Empty MySQL TLS overrides.** An empty `ssl_ca_pem`, `ssl_cert_pem`, or `ssl_key_pem` override is rejected when the MySQL named collection stores that credential as inline PEM.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Encrypted MySQL client keys.** Set `ssl_key_passphrase` alongside `ssl_key` or `ssl_key_pem` to use an encrypted client key with the MySQL table and database engines, the `mysql` table function, or a MySQL dictionary source.

### NATS TLS files

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

Set `nats_ca_file` on a NATS table to trust a private CA for broker verification. Set `nats_client_cert_file` and `nats_client_key_file` for client-certificate authentication.

### NATS credentials

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Use `nats_credentials` for inline `.creds` content in SQL, or set a path using `nats.credential_file` in server configuration or `nats_credential_file` in a server-defined named collection. Existing tables keep working, and `<nats_credential_file overridable="false">` pins the configured path against inline overrides.

### Named collection storage and override rules

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

**Named collection storage type.** Inspect the effective storage type with `SELECT getServerSetting('named_collections_storage_type')`. In `system.server_settings`, the corresponding name is `named_collections_storage.type`.

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

**Named collection overrides.** Starting in 26.8.29.10-lts, overriding a stored key requires `SHOW NAMED COLLECTIONS SECRETS` on the collection, including overrides through aliases such as `kafka_*`, engine or table-function `SETTINGS`, dictionary source definitions, and relative `url` resolution via `s3_base` or `url_base`. Adding new keys remains allowed, `allow_named_collection_override_by_default` is obsolete, and before upgrading you must remove any stored table's `SETTINGS` or alias override of a `NOT OVERRIDABLE` key or make that key overridable to prevent startup failure.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Expression overrides in named collections.** A stored table definition records the value of an expression used to override a named collection key when the table is created. For example, a computed `path` in `IcebergLocal(nc, path = concat('t_', toString(now64(9))))` keeps the same value after attach or restart.

### OAuth token response timeout

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

With `http_client = 'gcp_oauth'`, bearer-token requests have a 10-second response timeout independent of the data transfer timeout. This covers S3 backups and restores, GCS disks, and the `s3` table function.

### PostgreSQL TLS options

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

PostgreSQL engines, the table function, and PostgreSQL dictionaries accept `sslmode` and inline `sslrootcert_pem`, `sslcert_pem`, and `sslkey_pem`. To use file paths via `sslrootcert`, `sslcert`, or `sslkey`, put them in a server-configured named collection.

### Server credentials and explicit object-storage identities

(25.8; batch `25.1-25.12`; 2026-01-14)

**IAM roles in `s3()`.** Supply an IAM role with `extra_credentials(role_arn = ...)`, as in `SELECT * FROM s3('s3://mybucket/path.csv', CSVWithNames, extra_credentials(role_arn = 'arn:aws:iam::111111111111:role/Reader'))`.

(batch `26.7`; 2026-07-22)

**S3 credentials in user queries.** User SQL that accesses S3 now needs explicit or operator-provisioned credentials or `NOSIGN`, and named collections default `use_environment_credentials` to `0`. To opt back into server credential discovery, including STS via `role_arn`, enable `s3_allow_server_credentials_in_user_queries` and set `use_environment_credentials = 1` on the request or in the server's `<s3>` config.

(batch `26.7`; 2026-07-22)

**Startup and restore with restricted S3 credentials.** The default `s3_load_table_anonymously_if_credentials_restricted` setting lets affected `S3` and `S3Queue` tables, dynamic S3 disks, and `DataLakeCatalog` databases load anonymously at startup or during `RESTORE`. Supply permitted credentials before accessing them.

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

**Explicit S3 roles.** A query that supplies `extra_credentials(role_arn = ...)` can assume that role with `s3_allow_server_credentials_in_user_queries = 0`. That setting still controls access to inherited server credentials.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Azure credentials in user queries.** `allow_server_credentials_in_user_queries` is the new name for `s3_allow_server_credentials_in_user_queries` and also controls whether user SQL can use the server's Azure workload or managed identity. With the setting disabled, supply an account name and key, a connection string, or a SAS token.

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

**Credential modes on persistent object-storage tables.** `S3`, `S3Queue`, `AzureBlobStorage`, and `AzureQueue` retain the credential mode of their shared client. With inherited credentials disabled in a reading session, the server rejects reads from `S3` and `S3Queue` tables built with the setting enabled, even with explicit credentials or `NOSIGN`. For Azure tables, the restriction applies when the cached client uses the server identity. After a restart or credential rotation, detach and attach in a session with the desired setting to rebuild the client.

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

**Azure extra credentials in stored definitions.** Azure table definitions preserve `extra_credentials(client_id = ..., tenant_id = ...)` across attach and restart. These arguments also work with `azureBlobStorageCluster` and parallel replicas.

### Server credentials in wrapper disks

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Dynamic `disk(...)` definitions using `from_env`, `from_zk`, or `include` retain their identity when reattached after upgrading or when the session's credential setting changes. With `s3_allow_server_credentials_in_user_queries = 0`, a wrapper disk also rejects access to a disk that uses server credentials.

## TLS and authentication

### Active ACME certificate inspection

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`showCertificate()` returns the TLS certificate currently being served on an ACME-configured server, including after a certificate reload.

### Amazon MSK IAM authentication

(batch `26.7`; 2026-07-22)

Set `kafka_sasl_mechanism = 'AWS_MSK_IAM'` on a Kafka table to authenticate to Amazon MSK using an IAM role.

### Arrow Flight Basic authentication

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

The Arrow Flight server accepts unpadded Base64 in Basic credentials and requires the `:` separator between username and password.

### Basic authentication under HTTP header restrictions

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

When `http_forbid_headers` forbids `Authorization`, the server also rejects Basic credentials supplied through URL userinfo for `url`, `urlCluster`, `URL` tables, URL wildcards, web disks, and `format_avro_schema_registry_url`. The restriction also covers `credentials` on DDL-defined `HTTP` dictionaries and `user` and `password` on the experimental `Elasticsearch` engine.

### Cluster-wide one-time password replay protection

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Enable the server option `totp_track_used_codes_in_keeper` to enforce one use per code across servers sharing Keeper or ZooKeeper. Used codes survive restarts under `totp_used_codes_keeper_path` (default `/clickhouse/access/one_time_passwords`), and TOTP authentication fails while that service is unavailable.

### Default connection user

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Set `default_session_user` in the server configuration or override it per endpoint in `protocols` to select the user for connections that omit a username. An empty value requires an explicit username, and interserver connections use their own credentials.

### Duplicate usernames across user directories

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

26.8.51.4, 26.9.42.15, 26.10.18.3, and 26.11.6.4 reject logins when a username exists in multiple user directories, such as LDAP and local storage. `CREATE USER` without `IN`, `CREATE USER OR REPLACE`, and `ALTER USER ... RENAME TO` also reject names in use in another directory.

### Forwarded addresses

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Forwarded client-address headers accept numeric IP addresses. Invalid values are ignored for forwarded-address quota attribution and cause authentication to fail when `auth_use_forwarded_address` is enabled.

### Grants on authentication methods

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

A `GRANTS (...)` clause on an authentication method in `CREATE USER` or `ALTER USER ... ADD IDENTIFIED` restricts sessions using that credential to the intersection of the method's grants and the user's access.

```sql
ALTER USER app ADD IDENTIFIED WITH password BY 'replace-with-secret'
    VALID UNTIL '2026-12-31' GRANTS (SELECT ON db.events)
```

### HTTP access-denied status

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

The HTTP interface returns `403 Forbidden` for `ACCESS_DENIED` exceptions. Update callers that handled these errors as HTTP `500`.

### Missing TOTP codes

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

For a user with TOTP, omitting the code now returns `REQUIRED_SECOND_FACTOR` regardless of the supplied password, with HTTP status 403. When `clickhouse-client` prompts for both values, press Enter at the password prompt for a `no_password` user, then enter the code.

### MySQL certificate verification

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

In 26.8.28.14-lts, the `mysql` table function, `MySQL` table and database engines, and MySQL dictionaries verify both the certificate chain and the hostname when configured with `ssl_ca` or `ssl_ca_pem`. Before upgrading, check that the configured CA signs the MySQL server certificate and that the certificate lists the host or IP address ClickHouse uses.

### MySQL protocol authentication with TOTP

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

MySQL clients connecting as a user configured with `plaintext_password` or `double_sha1_password` plus a time-based one-time password must support the `sha256_password` plugin and send the password and current code together, for example `password+123456`.

### One-time password reuse

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

A user configured with `time_based_one_time_password` can authenticate at most once per configured `period`. Reusing an accepted code or supplying a code from an earlier time step is rejected.

### OpenSSL protocol and cipher restrictions

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Use `tlsv1_3` in `openSSL.server.disableProtocols` or `openSSL.client.disableProtocols` to disable TLS 1.3. The server trims whitespace around `cipherList` and reports invalid cipher lists.

### Outbound TLS hostname verification

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

**Outbound TLS host verification.** Outbound TLS verifies that the peer certificate names the connected host, including secure native, Keeper, and HTTPS connections. For an address that differs from the certificate name, connect using a matching hostname or pass `--tls-sni-override <hostname>` to the client. The old behavior is available through `openSSL.client.extendedVerification = false`, and loopback is exempt unless `verificationMode` is `strict`.

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

**Outbound TLS hostname verification on 26.8 LTS.** 26.8.26.12-lts turns outbound TLS hostname verification off by default following a regression with `clickhouse-client --tls-sni-override`. Set `openSSL.client.extendedVerification` to `true` to require the peer certificate to name the connected host.

### Rejected eMudhra certificate chains

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Chains containing the affected eMudhra intermediates or their issuing roots, `emSign Root TLS CA - G3` and `emSign ECC Root CA - G3`, are rejected even if the operating system still trusts them.

### Relative user expiry

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`CREATE USER` and `ALTER USER` accept `VALID FOR <interval>` and store the resulting absolute `VALID UNTIL` deadline calculated at execution time. `system.users.valid_until` now uses `Array(DateTime64(0))`.

### Reloading TLS CA certificates

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Rotate the CA file configured by `openSSL.server.caConfig`, `openSSL.client.caConfig`, or a composable protocol's `caConfig` without restarting. The file is reloaded when it changes or on `SYSTEM RELOAD CONFIG`, including CAs used for Keeper Raft connections.

### Repeated authentication methods

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

`ALTER USER ... ADD IDENTIFIED WITH` skips methods already present on the user, except for randomly salted `sha256_password`, `scram_sha256_password`, and `bcrypt_password` methods. Changes to TOTP secrets in the user configuration also take effect on reload.

### SCRAM authentication for TOTP users

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

SCRAM-SHA-256 rejects authentication for users configured with a time-based one-time password because its proof cannot carry the second factor.

### SSH key count limits

(batch `2026-08-clickhouse-clickhouse-release-notes-2`; 2026-08-30)

Each SSH key counts separately toward `max_authentication_methods_per_user`, including keys listed in one `ssh_key` authentication method.

### TLS certificate rotation

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

When the replacement TLS certificate and private key do not match, the server keeps serving with the previous pair until both replacement files match.

### User tokens

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

With the `CREATE TOKEN` privilege, run `CREATE TOKEN VALID FOR INTERVAL 30 DAY GRANTS (SELECT ON db.events)` to add a generated credential to the current user and return the secret and its expiry. The grant also permits the equivalent `ALTER USER ... ADD IDENTIFIED` on one's own user, and an omitted validity clause defaults to `create_token_default_ttl_seconds` (30 minutes by default).

### Warnings for passwordless default users

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

In 26.11.6.4, `system.warnings` reports when the server listens on a non-loopback address and the `default` user or the user selected by `default_session_user` can log in from any host without a password. The warning is reevaluated when users change or the server configuration reloads.

## Privileges, row policies, and metadata visibility

### Access checks for TimeSeries functions

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

`timeSeriesSamples`, `timeSeriesTags`, `timeSeriesMetrics`, `timeSeriesSelector`, `prometheusQuery`, and `prometheusQueryRange` require the relevant privileges on both the TimeSeries table and the target. The first three require a table-level grant on the target, and reads through any of the six are denied if the effective TimeSeries `SELECT` row policy filters rows. These checks also apply to series selection on the Prometheus HTTP and remote-read endpoints.

### Access checks for table function descriptions

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

`DESCRIBE TABLE` of a table function and `viewIfPermitted` with an `ELSE` table function enforce the function's normal read privileges, including `CREATE TEMPORARY TABLE` for functions that require it in a writable session. Read-only sessions can use these forms with functions permitted in read-only mode, such as `numbers`.

### Access to Alias table metadata

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

Inspecting an `Alias` table's schema, row count, size, or existence checks access to the target table.

### Active role policies on remote shards

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

In 26.9.29.5 stable and 26.8.38.9 LTS, remote nodes on clusters without an interserver secret apply row policies for the roles activated by `SET ROLE` on the initiator.

### Clustered QueryRunner security

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`QueryRunner` tables in cluster mode support `SQL SECURITY` when the cluster uses an interserver secret.

### Column grants for index hints and PREWHERE aliases

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

`indexHint` requires column-level `SELECT` on the columns it references, even when they are used only inside the hint. For an `ALIAS` column referenced in `PREWHERE`, grant `SELECT` on the alias name itself.

### Column privileges for filters supplied through settings

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Expressions in `additional_table_filters` and `parallel_replicas_custom_key` require column-level `SELECT` and stay outside the bodies of `SQL SECURITY DEFINER` and `SQL SECURITY NONE` views.

### DDL access checks for QueryRunner and execution statements

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`PARALLEL WITH`, `EXECUTE AS`, and the `QueryRunner` engine enforce the access checks for `CREATE TABLE` and `CREATE DATABASE`, including `readonly` and `allow_ddl`.

### DataLakeCatalog external ID masking

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`SHOW CREATE DATABASE` and `system.databases.engine_full` mask the `aws_external_id` engine setting.

### Definer identity on remote refreshes

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

A scheduled `SQL SECURITY DEFINER` refreshable materialized view that reads a `Distributed` table uses the definer's identity on remote shards when the cluster has an interserver `<secret>`.

### Dictionary access in queries and definitions

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

Dictionary privileges are checked before loading a dictionary or reading its definition through `dictionary`, `dictGet`-family functions, `naiveBayesClassifier`, or `Dictionary` engine tables. Grant access even for operations that only resolve the reference, such as `DESCRIBE`, `CREATE VIEW`, or defining a column with `DEFAULT dictGet(...)`.

### Drop privileges for distributed replacement

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

Inside a `Replicated` database or for `CREATE OR REPLACE ... ON CLUSTER`, the required drop privilege now matches the type of the object being replaced. For example, replacing a dictionary requires `DROP DICTIONARY`.

### Engine grant for the executable table function

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

With `table_engines_require_grant` enabled, `executable(...)` requires `TABLE ENGINE ON Executable`, matching the table engine.

### Engine grants for cluster restores

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`RESTORE ... ON CLUSTER` checks the engine grants for restored tables, including the inner tables of materialized views. A `File` table, for example, requires `TABLE ENGINE ON File` or `READ, WRITE ON FILE`.

### Engine grants for replica conversion

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`ATTACH TABLE ... AS REPLICATED` and `ATTACH TABLE ... AS NOT REPLICATED` check the `TABLE ENGINE` grant for the target engine before rewriting the detached table's definition.

### Engine grants for source table functions

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

In 26.10.9.12 stable, `CREATE TABLE ... AS s3(...)` and other external-source table definitions created with table functions require the corresponding `TABLE ENGINE ON <engine>` privilege even when the user has a filtered source grant. The engine check also applies to copying such a table with `CREATE TABLE ... AS src` and restoring it locally.

### Engine grants on URL table attachments

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`ATTACH TABLE` with `ENGINE = URL(...)` checks the `TABLE ENGINE` grant for the backend selected by the URL scheme. For example, an `s3://` URL requires `TABLE ENGINE ON S3`.

### FileLog source grants

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

Creating a `FileLog` table now requires both `READ ON FILE` and `WRITE ON FILE`.

### Filtered grants for external source paths

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`BACKUP`, `RESTORE`, and source functions such as `s3`, `url`, and `azureBlobStorage` require a grant on the whole source for paths with dot or empty segments, fragments, name-changing escapes, S3 URI queries, or URL alternatives outside the path. For a filtered grant, the pattern must match glob characters both literally and percent-encoded.

### Filtered writes to generated destinations

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`INSERT INTO FUNCTION` for `url`, `s3`, `azureBlobStorage`, and `hdfs` checks the filtered `WRITE` grant against every final destination, including paths generated by partitioning and filenames generated by `s3_create_new_file_on_insert`. When the renamed S3 object falls outside the grant, use `s3_truncate_on_insert` if overwriting the original object is intended.

### Function privileges in MergeTree definitions

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Creating a `MergeTree` table checks the creator's privileges for functions used in keys, TTL, skip indexes, and projections. AI functions are prohibited in those expressions, background-computed `DEFAULT` and `MATERIALIZED` expressions, and mutations, so populate columns via lightweight `UPDATE` or `INSERT ... SELECT`.

### Grant options when replacing current grants

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`GRANT CURRENT GRANTS ... WITH REPLACE OPTION` requires the issuing user to hold the grant option for each privilege the statement revokes from the grantee.

### Grants for explicit filesystem table schemas

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

`CREATE TABLE ... AS filesystem(...)` with an explicit column list requires both `READ ON FILE` and `WRITE ON FILE`, including `ON CLUSTER`. The same check applies when copying such a table with `CREATE TABLE ... AS src`, attaching it by name, or restoring it locally.

### Grants for inferred Distributed and Buffer schemas

(batch `2026-08-clickhouse-clickhouse-release-notes-3`; 2026-08-30)

A directly executed `CREATE TABLE` that omits the column list for `Distributed` or `Buffer` requires `SHOW COLUMNS` on the local source or destination table, respectively. This check applies to local execution, with DDL queue replay outside its scope.

### Grants for moving processed queue objects

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Setting `after_processing_move_uri` or `after_processing_move_connection_string` on `S3Queue` or `AzureQueue` requires `WRITE ON S3` or `WRITE ON AZURE` on the destination and an endpoint permitted by `remote_url_allow_hosts`. `ALTER TABLE ... MODIFY SETTING` also requires `SELECT` on the table.

### Grants for renaming processed files

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Reading a `File` source with `rename_files_after_processing` requires both `READ ON FILE` and `WRITE ON FILE`. For `fileCluster`, the initiator checks the grant, and a query-scoped rename rule on a `Filesystem` database applies only to that query.

### Grants for replacing tables, views, and dictionaries

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`CREATE OR REPLACE` for tables, views, and dictionaries and `REPLACE TABLE` check `CREATE` and `DROP` on the named object, plus `INSERT` if the statement populates it. Object-level grants suffice for the replacement's internal staging.

### Grants for restoring external targets

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`RESTORE` requires `SELECT` and `INSERT` on each external target of a restored materialized view with `TO` or a restored `TimeSeries` table. Targets of objects skipped by the restore are exempt.

### Grants for setting and macro lookups

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`getServerSetting`, `getMergeTreeSetting`, and `getMacro` require `SELECT` on `system.server_settings`, `system.merge_tree_settings`, and `system.macros`, respectively.

### Grants for text index transforms

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

The index creator needs privileges for functions used in `preprocessor` and `postprocessor` expressions. Creating or adding such an index with `ON CLUSTER` requires `distributed_ddl_entry_format_version >= 8` and enabling `distributed_ddl_use_initial_user_and_roles = 1` on every host.

### Grants for viewIfPermitted fallback inserts

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

`INSERT INTO FUNCTION viewIfPermitted(... ELSE f(...))` requires the write grant for `f`, such as `WRITE ON URL` for a `url(...)` fallback.

### Grants on subcolumns

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Grants and revokes on a parent column apply to its subcolumns, including dynamic JSON paths. An exact subcolumn grant or revoke takes precedence, as in ``GRANT SELECT(`payload.a`) ON db.events TO analyst``.

### HTTP dictionary secrets in metadata

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

**HTTP dictionary header visibility.** Headers for `HTTP` dictionary sources are masked in `SHOW CREATE DICTIONARY`, `system.tables`, and query logs. To reveal them in metadata, use the existing `display_secrets_in_show_and_select` mechanism.

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

**HTTP dictionary URL visibility.** The `url` of an `HTTP` dictionary source is hidden in `SHOW CREATE`, `system.tables`, and the query log. In `system.dictionaries`, the URL's userinfo is hidden.

### HTTP handler administration grants

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

In 26.10.9.12 stable and 26.8.43.13 LTS, `CREATE HANDLER`, `ALTER HANDLER`, `DROP HANDLER`, and `SHOW HANDLERS` belong to `HANDLER ADMIN`. After upgrading, explicitly grant handler privileges to administrators whose stored grants rely on the old `CREATE`, `ALTER`, or `DROP` groups, and explicitly revoke `HANDLER ADMIN` from users with `ALL` who should have no handler privileges.

```sql
GRANT HANDLER ADMIN ON *.* TO http_admin;
```

### INFORMATION_SCHEMA privilege views

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`INFORMATION_SCHEMA` now includes `USER_PRIVILEGES`, `SCHEMA_PRIVILEGES`, `TABLE_PRIVILEGES`, and `COLUMN_PRIVILEGES`. They expose positive non-wildcard grants, omit object-specific grants of parameterized privileges, and show their `ON *` form as global.

### Introspection offsets and privileges

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Pass offsets inside the main executable to `addressToSymbol`, and use `system.symbols` for symbols from that executable. `flameGraph` requires the `INTROSPECTION` grant.

### Local database replica synchronization grant

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

`SYSTEM SYNC DATABASE REPLICA db` requires the `SYSTEM SYNC DATABASE REPLICA` privilege on the database even without `ON CLUSTER`. For example, use `GRANT SYSTEM SYNC DATABASE REPLICA ON db.* TO replica_operator`.

### Local transaction log synchronization privilege

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

With experimental transactions enabled, local `SYSTEM SYNC TRANSACTION LOG` now requires the `SYSTEM_SYNC_TRANSACTION_LOG` privilege, which already applies to the `ON CLUSTER` form.

### MergeTree diagnostic access checks

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Describing `mergeTreeCodecBlockCounts` requires `SELECT` on the source table. `mergeTreeTextIndex` denies reads whenever a row policy applies to the source table, regardless of the columns it uses.

### MergeTree index inspection with row policies

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`mergeTreeIndex` denies reads from a table with a `SELECT` row policy.

### ON CLUSTER command privileges

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`SYSTEM STOP/START CLEANUP` and `SYSTEM STOP/START VIRTUAL PARTS UPDATE` on a cluster check `SYSTEM CLEANUP` and `SYSTEM VIRTUAL PARTS UPDATE` respectively. Cluster-wide cache commands also check their individual privileges, for example `SYSTEM SYNC FILESYSTEM CACHE`.

### Object and source grants in XML

(batch `2026-11-clickhouse-clickhouse-release-notes-8`; 2026-11-24)

In the users configuration's `grants` section, `GRANT` and `REVOKE` on database, table, or column objects act on those objects. For example, `REVOKE ALL ON db.tbl` leaves `READ, WRITE ON db('tbl')` in place.

### Persisted MergeTree diagnostic tables

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`CREATE TABLE ... AS`, explicit attach, restore, and Replicated database recovery now reject proxies over `mergeTreeIndex`, `mergeTreeProjection`, `mergeTreeAnalyzeIndexes`, `mergeTreeAnalyzeIndexesUUID`, `mergeTreeTextIndex`, and `mergeTreeCodecBlockCounts`. Find old definitions in `system.tables` with `engine = 'Proxy'` and replace them with direct reads of the functions.

### Persisted TimeSeries target tables

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`CREATE TABLE ... AS`, explicit attach, restore, and Replicated database recovery reject proxies whose outer function is `timeSeriesSamples`, `timeSeriesData`, `timeSeriesTags`, or `timeSeriesMetrics`. Identify matching definitions with the metadata query below and drop them immediately after a restart, before any reads bind them to the live TimeSeries target and cause a later drop to delete its data.

```sql
SELECT database, name, create_table_query FROM system.tables WHERE engine = 'Proxy'
```

### Persistence of revoked grant options

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

In 26.8.50.9 and 26.9.42.15, a `REVOKE GRANT OPTION FOR` appears in `SHOW GRANTS` and `system.grants` and survives restarts even when another revoked database, table, column, or named collection shares a prefix with the object name. In affected builds the grant option could return after a restart.

### Persisting viewIfPermitted

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`CREATE TABLE ... AS viewIfPermitted(...)` raises `BAD_ARGUMENTS`, including when `viewIfPermitted` is nested inside another table function. Existing definitions still load, so drop those tables and invoke the function directly in queries to apply the querying user's permissions.

### Privilege checks for backup locations

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

**Source grants for backups.** `BACKUP` requires `WRITE` on the backup location's source, such as `WRITE ON S3`, `WRITE ON AZURE`, or `WRITE ON FILE`. `RESTORE` and `ENGINE = Backup` require the corresponding `READ` grant when reading that location, while `Disk(...)` locations are governed by `backups.allowed_disk`.

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

**Source grants for Disk backups.** An allowlisted `Disk(...)` destination now also requires a source grant. `BACKUP ... TO Disk(...)` requires `WRITE ON DISK`, while `RESTORE ... FROM Disk(...)` and `CREATE DATABASE ... ENGINE = Backup(..., Disk(...))` require `READ ON DISK`.

### Privileges for altering views

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Only the complete `ALTER TABLE` grant implies `ALTER VIEW`. To authorize a specific view change, grant the corresponding `ALTER VIEW` privilege directly.

### Privileges for cluster-wide KILL and SYSTEM commands

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

`KILL TRANSACTION ... ON CLUSTER` requires `KILL TRANSACTION` and `SELECT` on `system.transactions`, and `KILL PART_MOVE_TO_SHARD ... ON CLUSTER` requires `SELECT` on `system.part_moves_between_shards`, `ALTER MOVE PARTITION`, and `MOVE PARTITION BETWEEN SHARDS`. Starting or stopping the thread fuzzer on a cluster requires `SYSTEM THREAD FUZZER`, and `SYSTEM RESET COVERAGE ON CLUSTER` requires `SYSTEM`.

### Privileges for cluster-wide truncation

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`TRUNCATE DATABASE ... ON CLUSTER` and `TRUNCATE [ALL] TABLES FROM ... ON CLUSTER` both require `DROP DATABASE`.

### Privileges for replacing access entities

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`CREATE OR REPLACE` for users, roles, quotas, settings profiles, and row policies requires the corresponding `DROP` privilege in addition to `CREATE`.

### Privileges for replacing access entities on restore

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`RESTORE ... SETTINGS create_access = 'replace'` requires the appropriate `DROP` privilege for each access entity being replaced. The restore checks the required privileges independently of partial revokes in the backup.

### Query log rows for view security contexts

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Work under `SQL SECURITY DEFINER` or `NONE` views is logged in a child `system.query_log` row with `is_initial_query = 0` and the caller's `initial_query_id`. `system.user_query_log` exposes only the authenticated user's top-level rows. Add `is_initial_query = 1` to user-based row policies on `system.query_log` to retain that visibility boundary.

### Query parameters in row policy filters

(batch `2026-10-clickhouse-clickhouse-release-notes-2`; 2026-10-24)

`CREATE ROW POLICY` and `ALTER ROW POLICY` substitute query parameters while storing the policy, including `{db:Identifier}` in a table qualifier. An unresolved identifier parameter in a filter such as `additional_table_filters` raises `UNKNOWN_QUERY_PARAMETER`.

### Revoking filtered source grants

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`REVOKE <privilege> ON <source>('<regexp>') FROM <user>` removes the grant with that exact filter and fails if it would create a partial revoke. Omit the filter to revoke the privilege across the source.

### Row policies on Alias tables

(batch `2026-09-clickhouse-clickhouse-release-notes-3`; 2026-09-21)

Reads through an `Alias` table apply the row policies of both the alias and its target.

### S3 grants scoped to a URL

(25.8; batch `25.1-25.12`; 2026-01-14)

The `S3(...)` grant target takes a URL pattern. For example, `GRANT READ ON S3('s3://foo/.*') TO reader` grants reads within the `foo` bucket.

### SQL security privileges for MODIFY QUERY

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

`ALTER TABLE ... MODIFY QUERY` on a `SQL SECURITY DEFINER` view requires `SET DEFINER` on the definer, and on a `SQL SECURITY NONE` view it requires `ALLOW SQL SECURITY NONE`. Issue the `ON CLUSTER` form from a host that has the view to avoid `UNKNOWN_TABLE`.

### Scoped UNDROP TABLE grants

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Recovery operators can receive `UNDROP TABLE` on one table or database, for example `GRANT UNDROP TABLE ON db.events TO recovery_operator`.

### Secret arguments in EXPLAIN

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

`EXPLAIN AST`, including with `optimize = 1`, masks secret function arguments under the same visibility rules as `SHOW CREATE`. `EXPLAIN PLAN actions = 1` also masks a secret argument whose value comes from a subquery or the other side of a join.

### Source grants for explicit RocksDB directories

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

For local `CREATE TABLE` with `ENGINE = EmbeddedRocksDB(ttl, rocksdb_dir, read_only)`, an explicit `rocksdb_dir` requires `READ ON FILE` plus `WRITE ON FILE` when `read_only = 0`.

### Source grants on cached Filesystem and HDFS tables

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

Reads and `EXISTS TABLE` in `Filesystem` and `HDFS` databases check `READ ON FILE` and `READ ON HDFS`, respectively, even when the table is cached. HDFS lookups also recheck `remote_url_allow_hosts`.

### Table visibility in EXPLAIN

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`EXPLAIN QUERY TREE` and `EXPLAIN SYNTAX` require visibility into at least one column of each table identifier they resolve.

### Table-level access for loop through an Alias

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

`loop` requires table-level `SELECT` on the target of an `Alias` table as well as on the alias itself. The target grant is checked even when the query reads zero rows.

### Visibility in Merge metadata

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

Metadata-only `count()` and `system.tables` totals for `Merge` include only matched tables visible through `SHOW TABLES`. Size totals in `system.columns` include only columns visible through `SHOW COLUMNS` on each matched table.

### Visibility of table definitions and dependencies

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Reading schema fields such as `create_table_query`, `engine_full`, and key expressions in `system.tables` now requires `SHOW COLUMNS` on the table and on its target if it is an `Alias`. `INFORMATION_SCHEMA.VIEWS.view_definition` also requires `SHOW COLUMNS`, and dependency and target names require `SHOW TABLES` on the referenced tables. A dictionary's CREATE query still uses the `SHOW DICTIONARIES` check, while its row in `system.tables` requires `SHOW TABLES`.

### Workload and resource administration grants

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`CREATE WORKLOAD`, `CREATE RESOURCE`, `DROP WORKLOAD`, and `DROP RESOURCE` require explicit grants when a role previously relied on the `CREATE` or `DROP` groups. `ALL` still includes them, so update grant lists that revoke `CREATE` or `DROP` from `ALL` and should also exclude these privileges.

## Host and filesystem restrictions

### Azure disk endpoint allowlists

(batch `2026-11-clickhouse-clickhouse-release-notes-7`; 2026-11-24)

Azure disks defined in server configuration are exempt from `remote_url_allow_hosts`, including when selected by a data lake table. Newly defined `disk(...)` endpoints, URLs supplied to table functions or engines, and redirect destinations still require an allowed host. An existing table on a SQL-defined disk whose endpoint was removed from the allowlist loads with a warning and can still use the disk.

### Filesystem database table paths

(batch `2026-11-clickhouse-clickhouse-release-notes-10`; 2026-11-30)

26.10.16.15 and 26.11.5.8 require each table in a `Filesystem` database to be backed by a file inside that database's directory.

### Filesystem isolation and distributed caches

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

With `filesystem_isolation` enabled, the server can access configured `distributed_cache_server` working directories, caches, and TLS certificates, and the `distributed_cache_client` certificate chain.

### Hive metastore host allowlist

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

The Hive metastore catalog checks destinations against `remote_url_allow_hosts`.

### Host allowlists for object-storage endpoints

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`remote_url_allow_hosts` filters SQL-supplied S3 and Azure endpoints before schema, metadata, or container requests.

### Kafka and NATS broker allowlists

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

`CREATE TABLE` for Kafka and NATS checks addresses supplied in `kafka_broker_list`, `nats_url`, or `nats_server_list` against `remote_url_allow_hosts`. An address outside the allowlist raises `UNACCEPTABLE_URL`.

### Local disk paths in ALTER TABLE

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

`ALTER TABLE ... MODIFY SETTING disk = disk(...)` now enforces `custom_local_disks_base_directory` for local disks, just as `CREATE TABLE` does. An out-of-bounds path leaves neither a registered disk nor a new directory.

### MySQL database connection hosts

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

The `MySQL` database engine enforces `remote_url_allow_hosts` and rejects host arguments that encode a connection string, plugin URL, or host list. Use an explicit `socket` for a Unix socket connection to `localhost`, which otherwise uses TCP on the supplied port.

### PostgreSQL database host allowlist

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`CREATE DATABASE` and user-issued `ATTACH DATABASE` for `PostgreSQL` and `MaterializedPostgreSQL` now enforce `remote_url_allow_hosts` and reject unlisted hosts with `UNACCEPTABLE_URL`. Existing databases continue to load at startup.

### Server filesystem isolation

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

The default server config sets `filesystem_isolation` to `best_effort`, restricting the process to a mount namespace containing paths it needs from its configuration. List additional paths, such as interpreters for executable user-defined functions, in `filesystem_isolation_paths`.

### Startup with preloaded libraries

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

The server refuses to start when the dynamic loader injects shared libraries through `/etc/ld.so.preload`, `ld.so --preload`, or loader auditing.

### Startup with restricted HDFS hosts

(batch `2026-09-clickhouse-clickhouse-release-notes-4`; 2026-09-21)

Stored `HDFS` database definitions can load during startup even when their hosts are excluded from `remote_url_allow_hosts`.

## Settings constraints and access administration

### Constraints on settings assigned with a profile

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

When one request selects a settings profile and assigns other settings, those assignments must satisfy the selected profile's `CONST`, `MIN`, `MAX`, and `readonly` constraints. This applies to `SET`, query `SETTINGS`, HTTP URL parameters, and Arrow Flight session options.

### DDL controls for named collections

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

`CREATE NAMED COLLECTION`, `ALTER NAMED COLLECTION`, and `DROP NAMED COLLECTION` are rejected in read-only mode or with `allow_ddl = 0`.

### Durability of SQL access entities

(batch `2026-11-clickhouse-clickhouse-release-notes-6`; 2026-11-24)

`fsync_metadata` now covers SQL-managed users, roles, grants, quotas, row policies, and settings profiles stored on local disk.

### Feature tiers and constraints for MergeTree settings

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

`allow_feature_tier` recognizes `merge_tree_`-prefixed settings in profiles and permits server defaults from `compatibility` or the `merge_tree` configuration. Setting aliases enforce the same constraints, and assigning the current value is allowed under `CONST`.

### Masking policy DDL

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

26.10.12.13 rejects `ATTACH MASKING POLICY` as a SQL statement. Use `CREATE MASKING POLICY` to define a policy from SQL.

### Private preview feature tier

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

`allow_feature_tier` now uses `0` for all tiers, `1` for private preview and above, `2` for beta and production, and `3` for production only. Change an existing production-only value from `2` to `3`.

### Profile event quotas

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

SQL quotas and `users.xml` can set limits on named profile events. The values and limits appear in `profile_events` and `max_profile_events` in the system quota tables.

```sql
CREATE QUOTA network_egress FOR INTERVAL 1 DAY
MAX S3GetObject = 100000, NetworkSendBytes = '100G' TO user1;
```

### Profile switching for users defined in XML

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

Users defined in `users.xml` retain their own `CONST`, `MIN`, and `MAX` constraints when switching profiles with `SET profile`, a query's `SETTINGS profile` clause, or the HTTP `profile` parameter.

### Quota intervals without commas

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`CREATE QUOTA` and `ALTER QUOTA` apply every `FOR INTERVAL` block even when the separating commas are omitted.

```sql
CREATE QUOTA request_limits
    FOR INTERVAL 1 HOUR MAX QUERIES = 100
    FOR INTERVAL 1 DAY MAX QUERIES = 1000;
```

### Read-only role changes

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

**Restricting SET ROLE in read-only sessions.** The server setting `access_control_improvements.readonly_restricts_set_role` defaults to `false`. Set it to `true` to make `SET ROLE` raise `READONLY` whenever `readonly` is nonzero.

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

**Default roles in read-only sessions.** With `access_control_improvements.readonly_restricts_set_role` enabled, `SET DEFAULT ROLE` is rejected in read-only sessions in 26.10.14.14 and 26.11.3.10.

### SQL access rules for XML users

(batch `2026-11-clickhouse-clickhouse-release-notes-5`; 2026-11-24)

Enable `access_control_improvements.forbid_sql_access_entities_targeting_users_config` to prevent SQL-created quotas, row policies, and settings profiles from applying to users defined in `users.xml`.

### SQL restrictions in read-only sessions

(batch `2026-11-clickhouse-clickhouse-release-notes-9`; 2026-11-26)

Read-only sessions reject role grants and revocations, local privilege revocations, `GRANT CURRENT GRANTS`, `ALTER DATABASE ... MODIFY COMMENT` and `MODIFY SETTING`, `KILL TRANSACTION`, `INSERT INTO FUNCTION`, and temporary tables with engines other than `Memory`. With `readonly = 1`, `CREATE TEMPORARY VIEW` also fails, and `SELECT` with `rename_files_after_processing` fails whenever `readonly` is nonzero. `allow_ddl = 0` also blocks `ALTER DATABASE`.

### Settings constraints in nested queries

(batch `2026-09-clickhouse-clickhouse-release-notes-1`; 2026-09-21)

**Settings constraints in nested queries.** A `SETTINGS` clause inside a subquery, CTE, or view respects the user's constraints. It drops forbidden changes and clamps values to their `MIN` and `MAX` bounds, while a violation in the outer query still raises an error.

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

**Nested query settings validation.** Unknown names or uncastable values in nested `SETTINGS` clauses now raise errors. Restrictions on `use_query_cache` also apply inside subqueries and CTEs, and nested settings forwarded to shards honor the initiator's constraints.

### Settings constraints on resets

(batch `2026-08-clickhouse-clickhouse-release-notes-4`; 2026-08-30)

`SET setting_name = DEFAULT` checks the user's settings profile constraints, including `MIN`, `MAX`, and `CONST`.

### Updating individual access settings

(batch `26.7`; 2026-07-22)

Use `ALTER USER analyst SET max_threads = 8` to update a single setting in place. `ALTER ROLE` and `ALTER SETTINGS PROFILE` also accept `SET` as an alias for `MODIFY SETTING`, while the bare `SETTINGS` clause replaces the full list.

### User settings in the web terminal and SSH

(batch `2026-10-clickhouse-clickhouse-release-notes-1`; 2026-10-16)

The web terminal and SSH sessions now apply settings from profiles, roles, and `CREATE USER ... SETTINGS`, including `readonly`, resource limits, and `additional_table_filters`.

## Upgrade configuration and compatibility

### Compatibility and backported defaults

(batch `2026-11-clickhouse-clickhouse-release-notes-2`; 2026-11-21)

A `compatibility` pin preserves new defaults that shipped on the pinned branch for settings such as `azure_validate_etag_on_read` and `enable_row_mask_update_coalescing`. In 26.10.9.12 stable, `compatibility = '26.8'` selects `iceberg_manifest_decode_concurrency = 4`.

### Distributed DDL queue format

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

`distributed_ddl_entry_format_version` no longer accepts 1 or 2. Before upgrading, set it to at least 4 on older servers and drain the queue, since an older server can also write legacy entries with value 3. Run CREATE separately on hosts that rely on different `default_database` values in a cross-replication cluster. `CREATE TABLE ... ON CLUSTER ... CLONE AS` is now rejected.

### Distributed connections cannot be zero

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Set `max_distributed_connections` to at least 1 in queries, sessions, and profiles. Before upgrading, correct any zero values in user configuration and run `SYSTEM FLUSH DISTRIBUTED` to drain old queued inserts that used zero, since an affected file blocks the files behind it.

### Explicit XML substitutions file

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

To keep loading substitutions from the previous default file, add `<include_from>/etc/metrika.xml</include_from>` to each affected configuration. Separately loaded `users.xml` and XML dictionaries need their own element.

### Interserver secrets with pre-23.3 servers

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Clusters with an interserver `<secret>` cannot exchange distributed queries with servers older than 23.3 because the legacy nonce-free mode was removed.

### Invalid Seconds settings from older servers

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

When an older server sends a negative or overflowing `Seconds` setting such as `max_execution_time = -1`, the native client skips that value with a warning and continues connecting. This applies to `clickhouse-client`, `remote`, and `Distributed` connections without an interserver `secret`.

### Legacy native protocol settings

(batch `2026-11-clickhouse-clickhouse-release-notes-4`; 2026-11-24)

Clients and servers using native protocol revisions below 54429 cannot send settings in the old binary encoding to a newer server. Queries without settings still work.

### Library dictionary source removal

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Move `SOURCE(LIBRARY(...))` dictionaries to a supported source before upgrading. Existing library-source definitions raise `UNKNOWN_ELEMENT_IN_CONFIG`, and `dictionaries_lib_path` is obsolete.

### Mandatory analyzer

(batch `2026-09-clickhouse-clickhouse-release-notes-2`; 2026-09-21)

`enable_analyzer` and `allow_experimental_analyzer` are obsolete and assignments of `0` are rejected. The analyzer stays active across all `compatibility` versions.

### MySQL dictionary local file loading

(batch `2026-09-clickhouse-clickhouse-release-notes-5`; 2026-09-30)

A MySQL source declared with `CREATE DICTIONARY` raises `BAD_ARGUMENTS` on load if `enable_local_infile` is enabled on the source or a `REPLICA`, including through inheritance from the source. With the default `dictionaries_lazy_load` this surfaces on first use, so remove the option before upgrading or move the dictionary into server configuration if it requires local file loading.

### Server configuration validation

(batch `2026-08-clickhouse-clickhouse-release-notes-1`; 2026-08-30)

Unknown top-level server configuration elements now fail startup and `SYSTEM RELOAD CONFIG` with `UNKNOWN_ELEMENT_IN_CONFIG`. To keep accepting them, set `<skip_check_for_incorrect_settings>1</skip_check_for_incorrect_settings>` or start the server with `--skip_check_for_incorrect_settings=1`.

### Unused data directory cleanup

(batch `2026-11-clickhouse-clickhouse-release-notes-3`; 2026-11-24)

26.8.45.6 LTS, 26.9.37.5 stable, and 26.10.11.12 stable leave unused directories in `store/` untouched. The server settings `database_catalog_unused_dir_hide_timeout_sec`, `database_catalog_unused_dir_rm_timeout_sec`, and `database_catalog_unused_dir_cleanup_period_sec` are obsolete and have no effect.

### Validation for Seconds settings

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

Starting in 26.8.38.9 LTS and 26.9.30.7 stable, settings such as `max_execution_time` and `lock_acquire_timeout` reject negative values and values that round to `2^63` microseconds with `BAD_ARGUMENTS`. Before upgrading, remove negative values from server configuration, settings profiles, users, and table definitions, and drain asynchronous `Distributed` insert queues.

### gRPC logging setting removal

(batch `2026-11-clickhouse-clickhouse-release-notes-1`; 2026-11-16)

gRPC library logging is removed, and the server ignores `grpc.verbose_logs`.
