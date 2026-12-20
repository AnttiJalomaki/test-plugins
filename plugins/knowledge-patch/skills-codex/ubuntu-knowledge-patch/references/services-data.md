# Services, Data Stores, and Administration

## MySQL and PostgreSQL

### MySQL 8.4 server and backup packages
Version boundary: Changed in Ubuntu 25.04

MySQL moves to the 8.4 LTS series and removes 32-bit server support, while Ubuntu continues to ship the 8.4 client and client library. Percona XtraBackup moves to the matching 8.4 series and supports the `keyring_vault` component.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### PostgreSQL 17 maintenance after upgrade
Version boundary: Changed in Ubuntu 25.10 with PostgreSQL 17.6

Upgrading from PostgreSQL 17.x does not require a dump and restore, but self-referential foreign keys on partitioned tables may need to be recreated for correct enforcement. Reindexing BRIN indexes using `numeric_minmax_multi_ops` after the update is advisable.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### MySQL upgrade and native-password accounts
Version boundary: Changed in Ubuntu 26.10

Ubuntu moves from MySQL 8.4 LTS to 9.7 LTS. Before upgrading, remove any `mysql_native_password=ON` setting and migrate accounts that still use the removed plugin. The release upgrader blocks the upgrade if it finds either the setting or affected accounts.

```sql
ALTER USER 'user'@'host' IDENTIFIED WITH caching_sha2_password BY 'replace-with-a-strong-password';
```

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### PostgreSQL support in i386 Cyrus SASL
Version boundary: Removed in Ubuntu 26.04 LTS

`libsasl2-modules-sql` no longer supports PostgreSQL on i386. The package still supports PostgreSQL on the other supported architectures.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Redis and Valkey

### Redis-to-Valkey migration guard
Version boundary: Added in Ubuntu 24.10

Installing `valkey-redis-compat` attempts to migrate Redis configuration and data and creates `/etc/valkey/REDIS_MIGRATION`, which prevents automatic service startup. Verify the migration before removing the file so the Valkey services can be started.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Valkey migration from Redis
Version boundary: Removed in Ubuntu 25.10

Ubuntu removes `valkey-redis-compat` because Valkey is no longer a drop-in replacement for Redis 8.0. If you plan to switch from Redis to Valkey, make the switch before upgrading Ubuntu.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

## RabbitMQ

### RabbitMQ package upgrade limits
Version boundary: unversioned, documented as of 2026-12-21

The Ubuntu 24.10 release notes report that some `rabbitmq-server` version hops may be unsupported because of RabbitMQ feature flags (LP #2074309).

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### RabbitMQ storage and partition settings
Version boundary: Removed in Ubuntu 26.10 with RabbitMQ 4.3.2

RabbitMQ removes Mnesia, partition handling strategies, and Classic Queues v1 (CQv1) storage.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Samba

### Samba VFS package layout
Version boundary: Changed in Ubuntu 24.10

The `samba` package absorbs the standard VFS modules, while Ceph and GlusterFS move to `samba-vfs-ceph` and `samba-vfs-glusterfs`. The old `samba-vfs-modules` and `samba-vfs-modules-extra` packages are transitional and can be removed after the release upgrade.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Samba AD/DC upgrade prerequisite
Version boundary: Changed in Ubuntu 25.04

If a Samba Active Directory domain controller was deployed without `samba-ad-dc`, you should install it before upgrading. Upgrading without the package leaves required components missing and breaks domain controller functionality.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Samba administration on i386
Version boundary: Removed in Ubuntu 25.04

Ubuntu no longer builds `python3-samba` for i386 because Samba 4.21 adds a dependency on `python3-cryptography`, which is unavailable for that architecture. This removes `samba-tool` on i386.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Samba configuration removals
Version boundary: Removed in Ubuntu 25.10 with Samba 4.22

Samba removes the `nmbd proxy logon`, `cldap port`, and `fruit:posix_rename` settings.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Samba domain encryption and certificate logon
Version boundary: Changed in Ubuntu 26.10 with Samba 4.24.7

Domain encryption types default to AES. Samba supports Kerberos PKINIT KeyTrust logon and the Windows Strong and Flexible certificate key mappings described in KB5014754.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Web servers and proxies

### Apache experimental TLS module
Version boundary: Removed in Ubuntu 25.04

Apache no longer bundles the experimental Rustls-based `mod_tls`. The module is available as a standalone project.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### HAProxy configuration compatibility
Version boundary: Changed in Ubuntu 25.04 with HAProxy 3.0.7

Rename `tune.ssl.ocsp-update` to `tune.ocsp-update`. HAProxy rejects `enabled` for dynamic servers, parses nonstandard URIs more strictly, and detects accidental multiple commands sent to the Runtime API.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Squid time-quota helper
Version boundary: Removed in Squid 6.13 in Ubuntu 25.04

The `ext_time_quota_acl` helper no longer accepts `-l`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Apache socket activation and header limits
Version boundary: Added in Ubuntu 25.10 with Apache 2.4.64

`mod_systemd` supports systemd socket activation. `mod_http2` 2.0.32 adds `H2MaxHeaderBlockLen` to limit the size of HTTP/2 response headers.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Nginx TLS file caching
Version boundary: Changed in Ubuntu 25.10 with Nginx 1.28

Nginx caches TLS certificates, private keys, and certificate revocation lists at startup or during reconfiguration.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### HAProxy defaults
Version boundary: Changed in Ubuntu 26.10 with HAProxy 3.4.2

The default load-balancing algorithm changes from `roundrobin` to `random` using two choices. `cpu-policy` defaults to `performance`, the thread count is no longer capped at 64, and `mode http` backends enable `option abortonclose` by default.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### HAProxy configuration compatibility
Version boundary: Changed in Ubuntu 26.10 with HAProxy 3.4.2

The `program` section is removed. `master-worker`, `dispatch`, and `option transparent` are deprecated. Duplicate `frontend`, `backend`, `listen`, `defaults`, and `log-forward` names, or duplicate server names within a backend, now cause errors. `http-send-name-header` can no longer target `connection`, `content-length`, `host`, or `transfer-encoding`, and an ACL cannot specify multiple `-m` match types.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### PHP-FPM systemd packaging
Version boundary: Changed in Ubuntu 26.10 with PHP 8.5.9

The `php-fpm` systemd unit drops `PrivateTmp=true` as part of aligning with upstream hardening. The obsolete PID file is no longer created, and `php-fpm-reopenlogs` no longer requires it.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Squid request and response validation
Version boundary: Changed in Ubuntu 26.10 with Squid 7.7

Squid rejects HTTP/1.1 messages with `Transfer-Encoding: identity`. It also applies `reply_header_max_size` to FTP control replies and rejects FTP commands containing CR or LF.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Mail services

### Dovecot 2.4 migration
Version boundary: Changed in Ubuntu 25.10 with Dovecot 2.4

Upgrades from 2.3.x require converting the configuration to the new syntax and reviewing renamed settings so site customizations carry over. Native installation on i386 and armhf is unavailable because upstream dropped 32-bit builds.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Postfix Berkeley DB maps
Version boundary: Deprecated in Ubuntu 26.10 with Postfix 3.11.7

`hash:` and `btree:` maps still work and emit deprecation warnings. These maps should be migrated to other formats.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Postfix JSON output
Version boundary: Added in Ubuntu 26.10 with Postfix 3.11.7

`postconf`, `postalias`, `postmap`, and `postmulti` can produce JSON output.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### DMARC report migration and input formats
Version boundary: Added in Ubuntu 26.10 with libmail-dmarc-perl 1.20260306

Use `dmarc_sqlite_to_mysql` to migrate a SQLite report store to MySQL. `dmarc_receive` accepts gzip, ZIP, and XML report files.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Dovecot authentication and protocol options
Version boundary: Changed in Ubuntu 26.10 with Dovecot 2.4.4

`login` is no longer in the default `auth_mechanisms`, and token authentication has a default `auth-token` Unix socket. The experimental mail UTF-8 feature requires building with `--enable-experimental-mail-utf8` and setting `mail_utf8_extensions=yes`. The experimental IMAP4rev2 feature requires `--enable-experimental-imap4rev2` and `imap4rev2_enabled=yes`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## System administration and diagnostics

### Legacy login accounting
Version boundary: Removed in Ubuntu 25.04

Ubuntu builds systemd without utmp support, so its default tmpfiles configuration no longer creates `/run/utmp`. The release notes flag that `who` needs a coreutils rebuild to work correctly. FreeRADIUS drops `radlast` because it calls the now-unavailable `last` command.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Timezone file creation
Version boundary: Changed in tzdata 2024b-5 in Ubuntu 25.04

`tzdata` stops creating `/etc/timezone` automatically but still updates it when it exists. Read the zone from the `/etc/localtime` symlink, which points into `/usr/share/zoneinfo`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### sos package and commands
Version boundary: Changed in Ubuntu 25.04 with sos 4.9.0

The package is now `sos`, and the transitional `sosreport` package temporarily carries the old `sosreport` and `sos-collector` commands. The new `sos upload` subcommand can upload a collected report or file to a vendor.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### sos temporary storage
Version boundary: Changed in Ubuntu 25.10 with sos 4.10.0

`sos` now uses `/var/tmp` as its temporary directory.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### D-Bus implementation
Version boundary: Changed in Ubuntu 26.10

`dbus-broker` replaces `dbus-daemon` as the default implementation for both the system bus and each user’s session bus.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Backup and cluster administration

### Fence agent package selection
Version boundary: Removed in Ubuntu 24.10

The transitional `fence-agents` package is removed. Install `fence-agents-base` for agents in Main or `fence-agents-extra` for agents in Universe, or both if needed.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Bacula 15 upgrade requirements
Version boundary: Changed in Ubuntu 25.10 with Bacula 15.0.3

You must upgrade the director and storage daemons together, while older file daemons and `BB02` volumes remain compatible. The catalog schema requires migration, which runs automatically when `dbconfig-common` is installed.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>
