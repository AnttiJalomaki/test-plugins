# Services and data migrations

## Databases

### Bacula schema-upgrade disk space
Version boundary: Changed in Debian 13 (trixie)

Allow for roughly twice the Bacula database’s current disk usage on the database server, plus enough space to hold a backup dump in `/var/cache/dbconfig-common/backups`. Running out of space during the schema upgrade can corrupt the database.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### PostgreSQL statistics schema permissions
Version boundary: Changed in Debian 13.3

`CREATE STATISTICS` in PostgreSQL 17 now requires `CREATE` privilege on the schema where the statistics object is created.

Source: <https://www.debian.org/News/2026/20260110>

### MariaDB runtime directory
Version boundary: Changed in Debian 13.4

The MariaDB package now uses `tmpfiles.d` to create its runtime directory.

Source: <https://www.debian.org/News/2026/20260314>

### MariaDB upgrades with encryption enabled
Version boundary: Changed in Debian 13.4

Debian's MariaDB package fixes upgrades from MariaDB 10.4 when encryption is enabled.

Source: <https://www.debian.org/News/2026/20260314>

### MobilityDB extension loading and comparison operator
Version boundary: Changed in Debian 13.8

MobilityDB loads on PostgreSQL 17.12 and 18.7. The corrected commutator of `#>` is `#<`.

Source: <https://www.debian.org/News/2026/20261121>

### Minimum PostgreSQL versions for extension packages
Version boundary: Changed in Debian 13.8

`postgresql-common` sets minimum PostgreSQL server versions in extension package dependencies at build time.

Source: <https://www.debian.org/News/2026/20261121>

## Messaging, mail, and file services

### RabbitMQ migration from Bookworm
Version boundary: Changed in Debian 13 (trixie)

With no straightforward direct upgrade path from Bookworm, Debian recommends wiping the RabbitMQ database after upgrading to Trixie and then restarting the service. You can wipe it by deleting `/var/lib/rabbitmq/mnesia` and all its contents.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Puppet-managed RabbitMQ disk nodes
Version boundary: Changed in Debian 13.2

`puppet-module-puppetlabs-rabbitmq` now sets up all RabbitMQ nodes it manages as disk nodes.

Source: <https://www.debian.org/News/2025/20251115>

### Dovecot LMTP username format
Version boundary: Changed in Debian 13.2

Dovecot's LMTP daemon defaults to the global `auth_username_format` value.

Source: <https://www.debian.org/News/2025/20251115>

### Mailman Suite sample Django settings
Version boundary: Changed in Debian 13.5

The `mailman-suite` sample configuration now includes `django.contrib.humanize` among its recommended apps.

Source: <https://www.debian.org/News/2026/20260516>

### Postfix service during upgrades
Version boundary: Changed in Debian 13.6

The Postfix package keeps the daemon running during package upgrades.

Source: <https://www.debian.org/News/2026/20260711>

### Samba VFS packages
Version boundary: Changed in Debian 13 (trixie)

Most modules from `samba-vfs-modules` now ship in `samba`. Ceph and GlusterFS modules ship separately in `samba-vfs-ceph` and `samba-vfs-glusterfs`.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

## Service startup and logging

### DKMS systemd service
Version boundary: Removed in Debian 13.2

The `dkms` package stops shipping `dkms.service`, resolving a dependency cycle with `cloud-init-network.service`.

Source: <https://www.debian.org/News/2025/20251115>

### haveged under SysVinit
Version boundary: Added in Debian 13.2

The `orphan-sysvinit-scripts` package now provides the SysVinit script for `haveged`.

Source: <https://www.debian.org/News/2025/20251115>

### syslog-ng statistics default
Version boundary: Changed in Debian 13.2

`syslog-ng` disables writing log statistics by default.

Source: <https://www.debian.org/News/2025/20251115>

### SLiM foreground mode under runit
Version boundary: Changed in Debian 13.4

The `runit-services` package starts SLiM in the foreground with `slim -n`.

Source: <https://www.debian.org/News/2026/20260314>

### D-Bus service startup under runit
Version boundary: Changed in Debian 13.4

In `runit-services`, `dbus-dep.fixer` now checks for existing service definitions correctly and starts only D-Bus services, even with the SysV override.

Source: <https://www.debian.org/News/2026/20260314>

## Virtual machines and containers

### libvirt driver and storage packages
Version boundary: Changed in Debian 13 (trixie)

Each `libvirt-daemon` driver and storage backend now ships in its own binary package, so check that the components you use are still installed after upgrading. If conffiles are marked obsolete, see `/usr/share/doc/libvirt-common/NEWS.Debian.gz` for verification and recovery steps.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### ppc64el KVM guest page sizes
Version boundary: Changed in Debian 13 (trixie)

On ppc64el, QEMU’s default 64 KiB guest-page setting fails with KVM on Trixie’s default kernel. Set `cap-hpt-max-page-size=4096` for guests that can use 4 KiB pages, or install `linux-image-powerpc64le-64k` on the host if the guest requires 64 KiB.

```sh
kvm -machine pseries,cap-hpt-max-page-size=4096 -m 4G -hda guest.img
```

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### libvirt TLS certificate key usage
Version boundary: Changed in Debian 13.2

For libvirt TLS certificates, `keyEncipherment` is now optional in the Key Usage extension.

Source: <https://www.debian.org/News/2025/20251115>

### open-vm-tools SDMP script default
Version boundary: Changed in Debian 13.2

`open-vm-tools` disables execution of the SDMP `get-versions.sh` script by default.

Source: <https://www.debian.org/News/2025/20251115>

### libvirt snapshot permissions
Version boundary: Changed in Debian 13.3

Newly created libvirt snapshots are no longer world-readable.

Source: <https://www.debian.org/News/2026/20260110>

### libvirt zero detection across backing images
Version boundary: Changed in Debian 13.3

Libvirt applies the `detect_zeroes` settings to every layer in the backing chain.

Source: <https://www.debian.org/News/2026/20260110>

### LXC startup under SysVinit
Version boundary: Changed in Debian 13.3

The LXC SysVinit script now depends on `lxc-net`.

Source: <https://www.debian.org/News/2026/20260110>

### LXD storage pool volume permissions
Version boundary: Changed in Debian 13.3

LXD applies more restrictive permissions to storage pool volumes.

Source: <https://www.debian.org/News/2026/20260110>

### debvm console mode
Version boundary: Changed in Debian 13.4

`debvm` uses the console only in `nographics` mode.

Source: <https://www.debian.org/News/2026/20260314>

### debvm resolver setup
Version boundary: Changed in Debian 13.4

The `debvm` customization script `customize-resolved.sh` now explicitly installs `systemd-resolved`.

Source: <https://www.debian.org/News/2026/20260314>

### libguestfs DHCP dependency
Version boundary: Changed in Debian 13.4

`libguestfs` now depends on `isc-dhcp-client`.

Source: <https://www.debian.org/News/2026/20260314>

### passt user namespaces under AppArmor
Version boundary: Changed in Debian 13.4

The packaged `passt` AppArmor profile uses ABI 4.0 to allow user namespace creation.

Source: <https://www.debian.org/News/2026/20260314>

## Cloud services

### Ironic kickstart and image validation
Version boundary: Changed in Debian 13.6

Ironic renders kickstart templates in a sandbox and restricts unsafe file image paths. It also improves validation and checksum handling for image downloads.

Source: <https://www.debian.org/News/2026/20260711>

### Glance image import and location restrictions
Version boundary: Changed in Debian 13.8

Glance blocks access to internal services through image imports and HTTP image locations. URI filtering also applies to legacy import tasks.

Source: <https://www.debian.org/News/2026/20261121>

### Manila privilege separation through sudo
Version boundary: Changed in Debian 13.8

Manila can run `privsep-helper` through `sudo`.

Source: <https://www.debian.org/News/2026/20261121>
