# Services, Data Stores, and Administration

## Apache modules and proxy configuration

### Apache proxy configuration (Ubuntu 24.10)

Apache 2.4.62 accepts an optional third argument to `ProxyRemote` for Basic authentication to the upstream proxy. `ProxyPassMatch` ignores `enablereuse=on` and logs a warning if a backreference expands into the target hostname or port.

### Apache TLS module (Ubuntu 25.04)

The bundled experimental `mod_tls` was removed and is available as a standalone module. Review deployments that load it as part of the stock Apache installation.

### Apache systemd socket activation (Ubuntu 25.10)

Apache 2.4.64 supports systemd socket activation through `mod_systemd`.

### Apache HTTP/2 response header limit (Ubuntu 25.10)

`mod_http2` adds `H2MaxHeaderBlockLen` to cap HTTP/2 response header block size. For example, set `H2MaxHeaderBlockLen 65536` in the Apache configuration.

## HAProxy configuration and defaults

### HAProxy 3.0 compatibility (Ubuntu 25.04)

Rename `tune.ssl.ocsp-update` to `tune.ocsp-update` and remove `enabled` from dynamic server configuration. HAProxy also detects accidental multiple commands sent to the Runtime API and parses nonstandard URIs more strictly.

### HAProxy configuration compatibility (2026-12-ubuntu-documentation)

Remove `program` sections and resolve duplicate `frontend`, `backend`, `listen`, `defaults`, and `log-forward` names, duplicate server names within a backend, and multiple `-m` match types in an ACL. Update `http-send-name-header` directives that target `connection`, `content-length`, `host`, or `transfer-encoding`, and plan to replace the deprecated `master-worker`, `dispatch`, and `option transparent` directives. [HAProxy 3.3 changes](https://www.haproxy.com/blog/announcing-haproxy-3-3) · [HAProxy 3.4 changes](https://www.haproxy.com/blog/announcing-haproxy-3-4)

### HAProxy default policies (2026-12-ubuntu-documentation)

HAProxy 3.4 defaults to `balance random` and `cpu-policy performance`, and HTTP backends enable `option abortonclose` by default. Set `balance roundrobin` where a backend needs the previous balancing policy.

## Squid and PHP-FPM compatibility

### Squid time-quota helper (Ubuntu 25.04)

Remove `-l` from invocations of the `ext_time_quota_acl` helper when migrating to Squid 6.13.

### Squid compatibility with HTTP and FTP peers (2026-12-ubuntu-documentation)

Squid 7.7 rejects HTTP/1.1 messages with `Transfer-Encoding: identity`. Its FTP control responses now honor `reply_header_max_size`.

### PHP-FPM systemd packaging (2026-12-ubuntu-documentation)

The packaged unit drops `PrivateTmp=true`, and PHP-FPM no longer creates the obsolete PID file. Update local automation that expects this PID file when reopening logs.

## Redis and Valkey migration

### Redis-to-Valkey migration guard (Ubuntu 24.10)

`valkey-redis-compat` attempts to migrate Redis configuration and data and creates `/etc/valkey/REDIS_MIGRATION`, which blocks Valkey from starting automatically. Verify the migrated configuration and data, then remove the marker and start Valkey.

### Valkey Redis migration package (Ubuntu 25.10)

The `valkey-redis-compat` package was removed following the move to Redis 8.0. Complete migrations that depend on the compatibility package before upgrading to 25.10.

## MySQL packages and authentication

### MySQL 8.4 server and backup packages (Ubuntu 25.04)

The MySQL 8.4 server drops 32-bit builds while the client and client library remain available. MySQL Shell and Percona XtraBackup move to their 8.4 lines, and XtraBackup adds support for `keyring_vault`.

### MySQL native-password migration (2026-12-ubuntu-documentation)

The Ubuntu upgrader blocks migration to MySQL 9.7 LTS while accounts or server configuration use `mysql_native_password`. Before upgrading, convert affected accounts and remove any `mysql_native_password=ON` setting under `[mysqld]` in `/etc/mysql/mysql.conf.d/mysqld.cnf`.

```sql
ALTER USER 'user'@'host' IDENTIFIED WITH caching_sha2_password BY 'password';
```

## PostgreSQL maintenance and SASL

### PostgreSQL 17 maintenance after update (Ubuntu 25.10)

After updating to 17.6, check whether self-referential foreign-key constraints on partitioned tables need to be recreated for correct enforcement, and reindex BRIN indexes that use `numeric_minmax_multi_ops`. Existing 17.x installations can upgrade without a dump and restore.

### PostgreSQL SASL backend on i386 (2026-12-ubuntu-documentation)

Starting with Ubuntu 26.04 LTS, the i386 build of `libsasl2-modules-sql` lacks PostgreSQL support. [Package issue](https://bugs.launchpad.net/ubuntu/+source/cyrus-sasl2/+bug/2142320)

## Mail authentication, maps, and reports

### Dovecot 2.4 migration (Ubuntu 25.10)

Convert and review existing 2.3 configuration before upgrading because 2.4 changes configuration syntax and renames settings. Native packages for `i386` and `armhf` are no longer available. [Configuration migration guide](https://doc.dovecot.org/main/installation/upgrade/2.3-to-2.4.html)

### Dovecot LOGIN authentication (2026-12-ubuntu-documentation)

Dovecot 2.4.4 drops `login` from the default `auth_mechanisms`, so add it to that setting on servers with clients that require LOGIN.

### Postfix map migration and JSON output (2026-12-ubuntu-documentation)

Migrate Berkeley DB `hash:` and `btree:` maps to other supported formats because Postfix now warns on use of these map types. Postfix 3.11 adds JSON output to `postconf`, `postalias`, `postmap`, and `postmulti`. [Map migration guide](https://www.postfix.org/NON_BERKELEYDB_README.html) · [Postfix 3.11 announcement](https://www.postfix.org/announcements/postfix-3.11.0.html)

### DMARC report storage and ingestion (2026-12-ubuntu-documentation)

Use `dmarc_sqlite_to_mysql` to migrate a DMARC report store from SQLite to MySQL. The updated `dmarc_receive` accepts gzip, ZIP, and XML reports.

## Samba modules, domain controllers, and logon

### Samba VFS packages (Ubuntu 24.10)

Most modules from `samba-vfs-modules` now ship in `samba`. Install `samba-vfs-ceph` or `samba-vfs-glusterfs` for those backends. Both `samba-vfs-modules` and `samba-vfs-modules-extra` are transitional packages.

### Samba AD/DC upgrade and i386 tools (Ubuntu 25.04)

Install `samba-ad-dc` before upgrading an existing Active Directory domain controller to 25.04 so the upgrade retains the required components. On i386, `python3-samba` is no longer built and `samba-tool` is unavailable.

### Samba 4.22 configuration removals (Ubuntu 25.10)

Remove `nmbd proxy logon`, `cldap port`, and `fruit:posix_rename` from Samba configurations when upgrading to 4.22.

### Samba domain encryption and certificate logon (2026-12-ubuntu-documentation)

Samba 4.24 defaults to AES domain encryption types. It supports Kerberos PKINIT KeyTrust logon and the Windows Strong and Flexible certificate key mappings. [Samba 4.24 release notes](https://www.samba.org/samba/history/samba-4.24.0.html)

## Backup, queues, and archive scanning

### Bacula 15 upgrade order (Ubuntu 25.10)

Upgrade the director and storage daemons together and migrate the catalog schema. `dbconfig-common` performs the schema migration when installed. Older file daemons and `BB02` storage volumes remain usable after the switch to `BB03`.

### RabbitMQ 4.3 upgrade compatibility (2026-12-ubuntu-documentation)

Migrate Mnesia deployments and classic queues using v1 storage before upgrading to RabbitMQ 4.3.2. Review configurations using removed partition-handling strategies and deployments that pin Erlang, since this release uses Erlang 29.

### ClamAV archive scanning (Ubuntu 25.04)

ClamAV 1.4 recognizes ALZ and LHA/LZH archives as `CL_TYPE_ALZ` and `CL_TYPE_LHA_LZH`. Dynamic configuration signatures can toggle both archive handlers and image fuzzy hashing.

## High availability and diagnostics

### Fence-agent package selection (Ubuntu 24.10)

Replace the transitional `fence-agents` package with `fence-agents-base` for agents in `main`, `fence-agents-extra` for agents in `universe`, or both if the cluster uses agents from both sets.

### Migrate high-availability clusters from `crmsh` to `pcs` (server-administration)

Use the Ubuntu Server migration reference when switching an existing high-availability cluster from `crmsh` to `pcs`. [Migration reference](https://documentation.ubuntu.com/server/reference/high-availability/migrate-from-crmsh-to-pcs/#migrate-from-crmsh-to-pcs)

### sos diagnostic commands (Ubuntu 25.04)

The `sosreport` package is now transitional and provides compatibility commands temporarily. Use the `sos` package with `sos report` or `sos collect`, and use `sos upload` to transfer a collected report separately.

### sos temporary storage (Ubuntu 25.10)

`sos` 4.10 uses `/var/tmp` for temporary storage. Update automation that expects this data in `/tmp`.
