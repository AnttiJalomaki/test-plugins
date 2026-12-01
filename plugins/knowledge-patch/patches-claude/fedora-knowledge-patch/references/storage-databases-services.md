# Storage, Databases, and Network Services

## PostgreSQL stream migration

### PostgreSQL 15 retirement (Fedora 42)

Fedora 42 retires PostgreSQL 15 and offers 16 by default and 17 as an alternative. Back up the data before upgrading the package set, then migrate by dump and restore or install `postgresql-upgrade` and run `postgresql-setup --upgrade` for the fast upgrade to 16. [Migration steps](https://web.archive.org/web/2025/https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#postgresql-15-retirement)

### PostgreSQL 18 is the default stream (Fedora 43)

The default PostgreSQL server and `libpq` stream move from 16 to 18 under Fedora’s versioned packaging. Plan a major-version data migration when switching an existing server to the new default. [PostgreSQL change](https://fedoraproject.org/wiki/Changes/PostgreSQL_18)

## MySQL stream selection and package names

### MySQL 8.4 is the default stream (Fedora 43)

The default MySQL stream moves from 8.0 to 8.4. Use versioned RPM names such as `mysql8.0-server` or `mysql8.4-server` to select the server stream explicitly. [MySQL packaging change](https://fedoraproject.org/wiki/Changes/switch_distribution_default_MySQL_from_8.0_to_8.4)

### Legacy community-mysql RPM names are removed (Fedora 44)

Update dependency declarations and provisioning that still use `community-mysql*` names to the current MySQL names, such as `mysql-server`. [MySQL package names](https://fedoraproject.org/wiki/Changes/Remove_community-mysql_names)

## MariaDB stream selection and system upgrades

### MariaDB 11.8 is the distribution default (Fedora 44)

Unversioned RPM names such as `mariadb-server` now select the 11.8 stream. Keep `mariadb10.11-server` if you need to stay on 10.11 and perform the database upgrade explicitly when switching streams. [MariaDB upgrade](https://fedoraproject.org/wiki/Changes/switch_distribution_default_MariaDB_from_10.11_to_11.8#Upgrade/compatibility_impact)

### MariaDB stream on system upgrade (44-ga-release)

Upgrading Fedora to 44 preserves the installed MariaDB stream. An existing 10.11 installation stays on 10.11 through the OS upgrade. [Fedora 44 release announcement](https://fedoramagazine.org/announcing-fedora-linux-44/)

## Valkey and directory service migration

### Redis to Valkey on upgrade (Fedora 41)

`valkey-compat` replaces the installed `redis` RPM and migrates configuration and data for common setups. The Valkey systemd units provide Redis aliases such as `redis.service`, so check custom configurations and unit overrides when verifying the migration.

### 389 Directory Server switches to LMDB (Fedora 43)

Migrate instances using Berkeley DB to LMDB before upgrading to Fedora 43’s `389-ds-base` 3.1.3. [Directory Server change](https://fedoraproject.org/wiki/Changes/389_Directory_Server_3.1.3)

## VDO, Stratis, and disk encryption

### Kernel VDO support (Fedora 41)

Fedora 41 ships the `dm-vdo` device mapper target and the `vdo` tools, including `vdostats`. Manage VDO volumes with `lvm2` and check the migration requirements for any volume created with the older `kvdo` module. [kvdo documentation](https://github.com/dm-vdo/kvdo)

### Stratis snapshot reversion (Fedora 41)

Use the `stratis filesystem schedule-revert` subcommand to queue a snapshot to replace its originating filesystem, or `stratis filesystem cancel-revert` to cancel it. The change takes effect the next time the pool starts, for example after stopping and restarting the pool.

### Stratis encryption bindings (Fedora 42)

Stratis 3.8 supports up to 15 encryption bindings per pool, including multiple keyring keys or Clevis bindings. For `stratis pool start`, use `--unlock-method=any`, select a binding with `--token-slot`, or supply a passphrase with `--capture-key` or `--keyfile-path`. Unbinding requires `--token-slot`, and rebinding requires it when multiple bindings use the same mechanism.

### OPAL2 encryption in Anaconda (Fedora 41)

When configuring disk encryption during installation, Anaconda can optionally use native hardware encryption on TCG OPAL2 drives.

## File management and network services

### Cockpit Files replaces Navigator (Fedora 42)

`cockpit-files` replaces `cockpit-navigator` and puts the File browser under Tools. Creating symlinks still requires another tool.

### Apache Traffic Server 10 configuration (Fedora 42)

The `trafficserver` upgrade converts `/etc/trafficserver/records.config` to `records.yaml`. Update automation that manages the old file and check any plugins or features against the 10.x upgrade notes. [Upgrade notes](https://web.archive.org/web/20251209014623/https://docs.trafficserver.apache.org/en/10.0.x/release-notes/upgrading.en.html)

### OpenDMARC tool packages (Fedora 42)

Install the supporting tools you use separately from `opendmarc`: `opendmarc-check`, `opendmarc-expire`, `opendmarc-import`, `opendmarc-importstats`, `opendmarc-params`, or `opendmarc-reports`.
