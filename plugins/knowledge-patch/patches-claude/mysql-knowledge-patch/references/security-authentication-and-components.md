# Security, Authentication, and Components

## Privileges and role activation

### Spatial reference system privilege

Attribution: `9.2-9.3`.

In 9.2, `CREATE_SPATIAL_REFERENCE_SYSTEM` authorizes `CREATE`, `CREATE OR REPLACE`, and `DROP SPATIAL REFERENCE SYSTEM`. Grant it with `GRANT CREATE_SPATIAL_REFERENCE_SYSTEM ON *.* TO 'operator'@'localhost';` and migrate away from the deprecated use of `SUPER` for these statements.

### Privilege reload deprecation

Attribution: `9.2-9.3`.

In 9.2, `FLUSH PRIVILEGES`, use or grant of the `FLUSH_PRIVILEGES` privilege, and `mysqladmin flush-privileges` and `mysqladmin reload` emit deprecation warnings. The deprecation also covers privilege reloads via `SIGHUP` and `mysqladmin refresh` and clearing the caching SHA-2 cache via `FLUSH PRIVILEGES`.

### Authentication policy during account creation

Attribution: `9.2-9.3`.

In 9.2, `CREATE USER` ignores the global `authentication_policy` when the caller has `AUTHENTICATION_POLICY_ADMIN`. For callers without that privilege, omitted mandatory authentication factors come from the global policy.

### Mandatory-role activation

Attribution: `9.4-9.6`.

9.5 defaults `activate_mandatory_roles` to `ON`, activating mandatory roles alongside the account's default roles at login. `activate_all_roles_on_login=ON` takes precedence and activates all granted and mandatory roles.

### Double quotes in the schema privilege revocation routine

Attribution: `9.7.0`.

`revoke_schema_privileges_from_all_accounts_except` now accepts double quotes with `ANSI_QUOTES` enabled.

## Password storage and authentication

### Caching SHA-2 upgrade behavior

Attribution: `9.2-9.3`.

In 9.2, `sha2_cache_cleaner` is removed, and the upgrade logic for accounts originating in 5.7 migrates `mysql.sys` and `mysql.session` to `caching_sha2_password`.

### Authentication defaults

Attribution: `9.4-9.6`.

In 9.5, `caching_sha2_password_digest_rounds` defaults to `10000`. SASL LDAP defaults to `authentication_ldap_sasl_auth_method_name=SCRAM-SHA-256` and deprecates `SCRAM-SHA-1`.

### PBKDF2 password storage

Attribution: `9.7.0`.

`caching_sha2_password` supports PBKDF2 with SHA-512 for stored password hashes, including accounts connecting over X Protocol. Administrators can enforce the storage format without changing clients.

### WebAuthn in Community Edition

Attribution: `2026-10-mysql-release-notes`.

Community source and server packages include the `authentication_webauthn` server plugin and its applicable dependencies, enabling FIDO devices for multifactor and passwordless authentication.

## Connection delays and account locks

### Connection Control component

Attribution: `9.2-9.3`.

In 9.2, `INSTALL COMPONENT 'file://component_connection_control';` installs the replacement for both deprecated Connection Control plugins. Migrate their settings to the component variables and query `performance_schema.connection_control_failed_login_attempts` for counts previously exposed in Information Schema.

### Unknown-user login handling

Attribution: `9.4-9.6`.

In 9.5, `component_connection_control.exempt_unknown_users` can exempt unknown-user logins from connection delays, and `component_connection_control_exempted_unknown_users` counts the exemptions. In 9.6, logins for nonexistent users consistently return error `1045` (access denied).

### Temporary account-lock visibility

Attribution: `9.4-9.6`.

In 9.6, query `performance_schema.temporary_account_locks` for temporary locks. In `performance_schema.host_cache`, `COUNT_ACCOUNT_LOCKED_ERRORS` counts permanent account lock errors and `COUNT_TEMPORARY_ACCOUNT_LOCKED_ERRORS` counts temporary ones.

## Keyrings, hashing, firewall, and masking

### Vault keyring component

Attribution: `9.2-9.3`.

In 9.3, the Enterprise `component_keyring_hashicorp` supplies Vault storage with AppRole authentication. The Vault keyring plugin and its system variables are deprecated.

### KMIP keyring component

Attribution: `9.4-9.6`.

9.5 deprecates `keyring_okv` in favor of `component_keyring_kmip` for KMIP 1.1-compatible servers. Both support `SECRET` keys with OKV server 21.10 or later.

### Legacy hashing component

Attribution: `9.4-9.6`.

`MD5()` and `SHA1()` are deprecated in 9.4. Starting in 9.6, install the `classic_hashing` component to keep using them.

### Enterprise Firewall component migration

Attribution: `9.4-9.6`.

9.4 adds an Enterprise Firewall component to replace the deprecated plugin. Convert account profiles to group profiles before upgrading to the component, including upgrades through Windows Configurator.

### Dynamic data masking policies

Attribution: `9.7.0`.

Enterprise Edition adds column-level masking on base tables. Manage policies with `CREATE MASKING POLICY`, `SHOW CREATE MASKING POLICY`, and `DROP MASKING POLICY`, and attach them in `CREATE TABLE`, `ALTER TABLE ... ADD COLUMN`, or `ALTER TABLE ... ALTER COLUMN`. Policy conditions can use `CURRENT_ROLE_IN(...)` and `CURRENT_USER_IN(...)` with comma-separated roles or usernames, respectively.

## Component availability and HTTPS service

### Community Edition components

Attribution: `9.7.0`.

Community Edition now includes Telemetry, Replication Applier Metrics, Group Replication Flow Control Statistics, Group Replication Resource Manager, and Group Replication Primary Election.

### Embedded REST Service

Attribution: `2026-10-mysql-release-notes`.

The `component_mysql_rest_service` component serves HTTPS from MySQL Server, with dynamic globals under `mysql_rest_service.` including `http_port` (default `33443`), `ssl_cert`, `ssl_key`, `ssl_cipher`, `io_worker_threads` (`0` for automatic sizing), `http_max_connections` (default `1024`), and `http_max_request_body_size` and `http_max_response_body_size` (both default to 16 MiB). The start, stop, and restart UDFs require `MYSQL_REST_SERVICE_ADMIN`, start and restart run asynchronously, and `mysql_rest_service.state` reports `READY` when the listener is up or `WAITING_FOR_METADATA` while startup retries missing metadata.

```sql
INSTALL COMPONENT 'file://component_mysql_rest_service';
SELECT mysql_rest_service_restart();
SHOW GLOBAL STATUS LIKE 'mysql_rest_service.state';
```

## Developing plugins and components

### Plugin API deprecation

Attribution: `9.4-9.6`.

9.4 deprecates the plugin authoring API and `--early-plugin-load`. Loading a keyring plugin now emits a deprecation warning.

### Storage engine database drop callback

Attribution: `9.2-9.3`.

In 9.3, storage engines implementing the handlerton `drop_database_t` callback receive the database name. Update callback implementations that expect a filesystem path.

### Password authentication for component command services

Attribution: `2026-10-mysql-release-notes`.

Set the write-only `MYSQL_COMMAND_PASSWORD` option in `mysql_command_services` to a non-null value, including an empty string, to use local Classic Protocol authentication, or set it to null for an embedded session. These authenticated connections are local and one-shot and reject option-file settings.

### Connection limits for embedded command sessions

Attribution: `2026-10-mysql-release-notes`.

Set `MYSQL_COMMAND_BYPASS_MAX_CONNECTIONS` to `false` before connecting to make an embedded session count against `max_connections` with no access to the reserved extra slot. The default `true` gives the session administrative admission.

### Prepared CALL output in component command services

Attribution: `2026-10-mysql-release-notes`.

For a prepared `CALL`, component consumers can read stored-procedure output parameters as a result set through prepared-statement multi-result handling.

### Account lock state in component security contexts

Attribution: `2026-10-mysql-release-notes`.

After looking up an account with `mysql_account_database_security_context_lookup`, read the Boolean `account_locked` option through `mysql_security_context_options`.

### Substatement detection in components

Attribution: `2026-10-mysql-release-notes`.

Read the Boolean `is_substatement` through the `mysql_thd_attributes` service to distinguish stored-function and trigger execution from top-level statements.

### Performance Schema thread instrumentation API

Attribution: `2026-10-mysql-release-notes`.

The component-facing `psi_thread.h` uses `psi_thread_v7`, and `PSI_THREAD_VERSION` values 4 through 6 are deprecated for plugins.
