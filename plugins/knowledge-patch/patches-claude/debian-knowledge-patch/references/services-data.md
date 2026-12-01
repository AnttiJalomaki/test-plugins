# Services and data migrations

## Databases, queues, and backups

### RabbitMQ migration from Bookworm (13-known-issues)

The documented upgrade path clears `/var/lib/rabbitmq/mnesia` before restarting the upgraded service, so plan for the loss of stored messages and definitions. Switch OpenStack deployments that rely on HA queues to quorum queues before upgrading.

### Puppet-managed RabbitMQ disk nodes (13.2)

`puppet-module-puppetlabs-rabbitmq` now sets up all RabbitMQ nodes as disk nodes.

### Bacula database upgrade space (13-known-issues)

Allow about twice the database’s current disk usage on the database server, plus space for a backup dump under `/var/cache/dbconfig-common/backups`. Running out of space during the schema upgrade can corrupt the database.

### MariaDB version for upgrades (13-whats-new)

Trixie ships MariaDB 11.8, a major upgrade from Bookworm’s 10.11.

### MariaDB runtime directory (13.4)

The packaged MariaDB service now relies on `tmpfiles.d` to create its runtime directory.

### MariaDB upgrades with encryption (13.4)

The MariaDB update fixes upgrades from version 10.4 when encryption is enabled.

### PostgreSQL statistics schema permissions (13.3)

PostgreSQL 17 now checks that the role running `CREATE STATISTICS` has `CREATE` privilege on the schema where the statistics object will be created.

### PostgreSQL extension package dependencies (2026-11-debian-release-notes)

When building extension packages, `postgresql-common` now sets minimum PostgreSQL server versions in their dependencies. Deploying a rebuilt extension package can therefore require a server update.

### MobilityDB server compatibility and operator metadata (2026-11-debian-release-notes)

The updated MobilityDB extension loads on PostgreSQL 17.12 and 18.7. It declares `#<` as the commutator of `#>`.

## Mail, web services, and directory integration

### Dovecot 2.4 migration (13-known-issues)

Port and test the configuration in staging before upgrading a production server. Dovecot 2.4 removes the replicator, so deployments that use it need a replacement before the upgrade. [Dovecot upgrade guide](https://doc.dovecot.org/main/installation/upgrade/2.3-to-2.4.html)

### Dovecot LMTP username format (13.2)

Unless overridden for LMTP, `lmtpd` now uses the global `auth_username_format` value. A global username-normalization setting therefore applies to LMTP delivery as well.

### Postfix service during upgrades (13.6-update-2)

The `postfix` package keeps the daemon running during package upgrades.

### Apache SSI query strings (13.3)

Apache stops passing request query strings to server-side include `#exec` directives. Review SSI pages that rely on the query string reaching an invoked command.

### LemonLDAP::NG Ajax responses (13.2)

LemonLDAP::NG omits the session ID from Ajax responses.

### LemonLDAP::NG OpenID Connect settings (13.5)

LemonLDAP::NG now honors a configured non-default OIDC signature algorithm and registers the front-channel logout URL.

### Mailman Suite sample Django settings (13.5)

The sample configuration now includes `django.contrib.humanize` in its recommended apps. To mirror the sample in a custom Django configuration, add it to `INSTALLED_APPS`.

### policyd-rate-limit Python compatibility (13.4)

`policyd-rate-limit` now works with Python 3.12 and later.

### Samba feature packages (13-known-issues)

Install `samba-ad-dc` for Active Directory domain controllers. Most VFS modules now ship in `samba`, with separate `samba-vfs-ceph` and `samba-vfs-glusterfs` packages for those backends.

### ProFTPD purge behavior (13.2)

Purging `proftpd-dfsg` now preserves `/srv/ftp`.

## Virtual machines and containers

### libvirt driver and storage packages (13-known-issues)

Libvirt ships drivers and storage backends in separate packages, so check that the required components are still installed after upgrading. For conffiles marked obsolete, see `/usr/share/doc/libvirt-common/NEWS.Debian.gz`.

### libvirt TLS certificate key usage (13.2)

Libvirt now accepts TLS certificates whose key usage omits `keyEncipherment`.

### libvirt snapshot permissions (13.3)

Libvirt now omits world-read permission when creating snapshots.

### libvirt zero detection across backing images (13.3)

Libvirt applies the disk's `detect_zeroes` setting at every layer of the backing chain.

### `libnss-docker` depends on Docker API 1.21 (13-known-issues)

Replace configurations that depend on `libnss-docker` before moving to Forky. It requires API 1.21, which is available in Trixie’s Docker Engine 26 and is being removed from the Docker Engine in Forky.

### LXD migration tooling (13-known-issues)

For the migration from LXD to Incus, install `incus-extra` for the tools that transfer existing containers and virtual machines.

### LXC startup under SysVinit (13.3)

The `lxc` SysVinit script now declares a dependency on `lxc-net`, so SysVinit can bring up container networking before starting LXC.

### open-vm-tools SDMP script default (13.2)

`open-vm-tools` disables execution of the SDMP `get-versions.sh` script by default.

### libguestfs DHCP dependency (13.4)

The `libguestfs` update adds a dependency on `isc-dhcp-client`.

### passt AppArmor profile (13.4)

The `passt` AppArmor profile now uses ABI 4.0 to allow user namespace creation.

### debvm console mode (13.4)

`debvm` now uses the console only in non-graphical mode.

### debvm resolver setup (13.4)

`debvm`'s `customize-resolved.sh` now explicitly installs `systemd-resolved` in the guest.

## OpenStack deployment and authorization

### Ironic kickstart and image validation (13.6-update-2)

Ironic sandboxes kickstart template rendering and applies stricter checks to file-based image paths. Review custom templates and local image references if deployments fail after the update.

### Keystone account status (13.6-update-2)

Keystone corrects how it applies `user_enabled_invert`. If you use this setting, verify that Keystone interprets enabled and disabled directory accounts as intended.

### OpenStack Aodh alarm query scope (2026-11-debian-release-notes)

Aodh now enforces project scope for alarm queries with `all_projects=false`.

### OpenStack Glance image source restrictions (2026-11-debian-release-notes)

Glance applies URI filtering to legacy image import tasks and blocks access to internal services through image imports and HTTP image locations.

### OpenStack Manila helper and share policy (2026-11-debian-release-notes)

Manila permits running `privsep-helper` via `sudo`. It also enforces authorization for resource-lock searches and applies policy controls to public shares.

### OpenStack Nova scheduler hints (2026-11-debian-release-notes)

Nova strips internal scheduler hints from requests to create servers.

### OpenStack Watcher authorization (2026-11-debian-release-notes)

Watcher enforces `oslo.policy` authorization for API access.

## Service startup, logs, and device state

### haveged under SysVinit (13.2)

Install `orphan-sysvinit-scripts` to get the `haveged` init script on SysVinit systems.

### D-Bus service startup under runit (13.4)

The `runit-services` helper `dbus-dep.fixer` now starts only D-Bus services even when the SysV override is set.

### syslog-ng statistics default (13.2)

`syslog-ng` disables writing log statistics by default.

### Chrony reference clock access (13.4)

Chrony opens the reference clock with write access for compatibility with newer kernels. Allow for that access mode when setting device permissions.

### NUT calibration status (2026-11-debian-release-notes)

NUT now clears the `CAL` status flag when the UPS finishes calibration.

## GeoIP data

### Older IP allocation data in geoip-database (12.15)

Bookworm's `geoip-database` reverts to allocation data from around December 2019. Applications that use it can report outdated IP geolocation even after updating the package.

### GeoIP data on Trixie (13.6-update-2)

Trixie’s `geoip-database` reverts to an older, freely distributable database. For current allocation data, switch applications to directly licensed GeoLite data.
