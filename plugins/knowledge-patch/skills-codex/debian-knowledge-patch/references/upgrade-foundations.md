# Upgrade foundations

## APT and package upgrades

### Explicit APT proxy precedence
Version boundary: Changed in Debian 13.1

`auto-apt-proxy` checks explicitly configured proxies before checking the network gateway.

Source: <https://www.debian.org/News/2025/20250906>

### Removable merged-/usr packages
Version boundary: Changed in Debian 13 (trixie)

On systems with a merged `/usr`, `usrmerge` and `usr-is-merged` are now dummy packages that can be removed.

Source: debian-13-trixie-wiki.md

### 7zip upgrades from Bookworm
Version boundary: Changed in Debian 13.5

The `7zip` package relaxes the version constraints in `Breaks` and `Replaces` to ease upgrades from Bookworm.

Source: <https://www.debian.org/News/2026/20260516>

## Filesystems, devices, and temporary files

### Missing SCSI device properties
Version boundary: Changed in Debian 13 (trixie)

Because of bug 1109923, some SCSI devices lack properties normally added by `sg3-utils-udev`. If your setup relies on those properties, migrate away from them or prepare to troubleshoot after rebooting into Trixie.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### irqbalance service permissions
Version boundary: Changed in Debian 13.2

The packaged `irqbalance` service allows writes to `/proc/irq`.

Source: <https://www.debian.org/News/2025/20251115>

### systemd unmerged-bin message
Version boundary: Changed in Debian 13 (trixie)

Systemd logs `System is tainted: unmerged-bin` when `/usr/bin` and `/usr/sbin` are separate. Debian recommends ignoring the message because merging the directories manually is unsupported and will break future upgrades.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### exFAT formatting sector size
Version boundary: Changed in Debian 13.3

`mkfs.exfat` now defaults to 512-byte sectors for compatibility with Windows.

Source: <https://www.debian.org/News/2026/20260110>

### Temporary-file cleanup on upgraded systems
Version boundary: Changed in Debian 13 (trixie)

On new installations, `systemd-tmpfiles` deletes files in `/tmp` 10 days after their last use and in `/var/tmp` 30 days after their last use. Upgrades create `/etc/tmpfiles.d/tmp.conf` to preserve the old behavior, so delete that file to opt in to the new defaults or edit it to set custom rules.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Local /tmp mounts take precedence
Version boundary: Changed in Debian 13.5

Systemd's `/tmp` workaround now defers to a local mount unit or an `/etc/fstab` entry for `/tmp`.

Source: <https://www.debian.org/News/2026/20260516>

## Login accounting

### PAM packages for login accounting
Version boundary: Changed in Debian 13 (trixie)

After upgrading, install both `wtmpdb` and `libpam-wtmpdb` to replace `last`, or both `lastlog2` and `libpam-lastlog2` to replace `lastlog`. The `util-linux` command `lslogins --failed` provides information similar to `lastb`.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### wtmpdb log location and rotation
Version boundary: Changed in Debian 13.2

`wtmpdb` stores its logs in the system log directory and uses `logrotate` to rotate and prune them.

Source: <https://www.debian.org/News/2025/20251115>

## Time zones

### Legacy timezone names in application data
Version boundary: Changed in Debian 13 (trixie)

The upgrade replaces the system’s legacy timezone name, such as a `US/*` name, with an equivalent. Install `tzdata-legacy` if an application such as PostgreSQL still needs the old name in its configuration or stored data.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Moldova time zone transitions
Version boundary: Changed in Debian 13.4

`tzdata` reflects Moldova's use of EU clock transition times since 2022.

Source: <https://www.debian.org/News/2026/20260314>

### GLib timezone symlinks
Version boundary: Changed in Debian 13.5

GLib now handles the timezone symlinks used by Debian and Ubuntu.

Source: <https://www.debian.org/News/2026/20260516>

### Time zone data for Cuba and Canada
Version boundary: Changed in Debian 13.8

`tzdata` records year-round daylight saving time for Cuba and updates time zone data for Manitoba and the Northwest Territories. `libdatetime-timezone-perl` incorporates the Manitoba update and uses Olson database `2026f`.

Source: <https://www.debian.org/News/2026/20261121>
