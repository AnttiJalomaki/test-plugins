# Storage, Databases, and Network Services

## File browsing, filesystems, and storage pools

### Device Mapper VDO
Version boundary: Added in Fedora 41

Fedora provides the `dm-vdo` target for inline deduplication, compression, and thin provisioning and the `vdo` user tools, including `vdoformat` and `vdostats`. The release notes strongly recommend managing the volumes with `lvm2` and direct users of existing `kvdo` volumes to the `kvdo` documentation before upgrading.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#dm-vdo-and-vdo-user-tools>

### Stratis snapshot reversion
Version boundary: Added in Fedora 41

Use the Stratis filesystem subcommands `schedule-revert` and `cancel-revert` to manage a pending snapshot reversion. The snapshot overwrites its origin filesystem when the pool next starts, such as after stopping and restarting the pool.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#Stratis-3.7>

### Stratis encryption bindings
Version boundary: Changed in Fedora 42

Stratis 3.8 allows up to 15 encryption bindings per pool, including multiple keyring or Clevis bindings. On pool start, `--unlock-method=any` can try available methods, `--token-slot` selects a binding, and `--capture-key` or `--keyfile-path` supplies a passphrase or keyfile. Unbinding now requires `--token-slot`, and rebinding requires it when there is more than one binding of the same type.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#Stratis-3.8>

### Cockpit Files replaces Navigator
Version boundary: Changed in Fedora 42

`cockpit-files` replaces `cockpit-navigator` and appears as **Tools → File browser**. The replacement still lacks support for creating symlinks.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#cockpit-navigator-replaced>

## Database streams and migrations

### Redis-to-Valkey migration
Version boundary: Changed in Fedora 41

The OS upgrade replaces `redis` with `valkey` via `valkey-compat`. The compatibility package migrates data and configuration for most common setups, and the Valkey systemd units provide Redis aliases such as `redis.service`.

Source: <https://fedoraproject.org/wiki/Changes/Replace_Redis_With_Valkey>

### PostgreSQL 15 retirement
Version boundary: Removed in Fedora 42

PostgreSQL 16 is the default and 17 is available as an alternative. To migrate a PostgreSQL 15 cluster using the fast upgrade to 16, stop `postgresql` and back up `/var/lib/pgsql/data/` before replacing the old RPMs, then install `postgresql-upgrade` and run `postgresql-setup --upgrade` before restoring configuration and restarting the service.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#postgresql-15-retirement>

### PostgreSQL default stream
Version boundary: Changed in Fedora 43

PostgreSQL 18 replaces 16 as the default stream for the `postgresql` and `libpq` components in Fedora's versioned package layout.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#PostgreSQL_18>

### MySQL default stream
Version boundary: Changed in Fedora 43

MySQL 8.4 replaces 8.0 as the distribution default. The versioned server packages `mysql8.4-server` and `mysql8.0-server` still select their respective streams explicitly.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Switch_the_distribution_default_version_of_MySQL_from_MySQL_8.0_to_MySQL_8.4>

### Legacy MySQL package names
Version boundary: Removed in Fedora 44

Fedora removes the use of `community-mysql*` names from its packages.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Remove_'community-mysql'_names>

### MariaDB default stream and 10.11 alternative
Version boundary: Changed in Fedora 44

Unversioned packages such as `mariadb-server` now select MariaDB 11.8. Administrators need to handle the database upgrade and can still select 10.11 explicitly with `mariadb10.11-server`.

Source: <https://fedoraproject.org/wiki/Changes/switch_distribution_default_MariaDB_from_10.11_to_11.8>

### MariaDB stream on system upgrade
Version boundary: Changed in Fedora 44

Existing MariaDB 10.11 installations stay on 10.11 when the operating system is upgraded to Fedora 44.

Source: <https://fedoramagazine.org/announcing-fedora-linux-44/>

### 389 Directory Server database backend
Version boundary: Changed in Fedora 43

Starting with `389-ds-base` 3.1.3, the directory server requires LMDB for active databases. Instances still using Berkeley DB must migrate their data.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#389_Directory_Server_-_read-only_BDB_support>

## Network service configuration and tools

### Traffic Server configuration migration
Version boundary: Changed in Fedora 42

The Traffic Server 10 upgrade automatically converts `/etc/trafficserver/records.config` to `records.yaml`. Deployments that use removed features or APIs may need additional changes.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#trafficserver-10>

### OpenDMARC tool subpackages
Version boundary: Changed in Fedora 42

Install supporting tools separately when needed. The split packages are `opendmarc-check`, `opendmarc-expire`, `opendmarc-import`, `opendmarc-importstats`, `opendmarc-params`, and `opendmarc-reports`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#opendmarc-split>
