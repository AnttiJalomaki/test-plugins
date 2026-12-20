# Upgrade foundations

## Debian 14 (forky) upgrade preparations

### LDAP-backed sudo
Version boundary: Deprecated in Debian 13 (trixie)

Debian plans to remove `sudo-ldap` in Forky. New and existing systems should use `libsss-sudo`, since upgrading before migrating may leave users without their intended sudo privileges.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### OpenSSH GSS-API packages
Version boundary: Changed in Debian 14 (forky)

If you use GSS-API authentication or key exchange, install `openssh-client-gssapi` on clients or `openssh-server-gssapi` on servers while on Trixie. They are dependency-only packages on Trixie and will carry the separately built GSS-API support in Forky.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Docker API 1.21 support
Version boundary: Removed in Debian 14 (forky)

`libnss-docker` requires Docker API 1.21, which Docker Engine 26 in Trixie still supports and Docker Engine 27 or later in Forky will drop. Debian plans to remove `libnss-docker` in Forky unless upstream development resumes.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

## Package management and upgrades

### Removing unused packages after deborphan
Version boundary: Removed in Debian 13 (trixie)

Debian recommends running `apt-mark minimize-manual` before using `apt autoremove` to replace the removed `deborphan` package.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Removable merged-/usr packages
Version boundary: Changed in Debian 13 (trixie)

On systems with a merged `/usr`, `usrmerge` and `usr-is-merged` are now dummy packages that can be removed.

Source: debian-13-trixie-wiki.md

### Explicit APT proxy precedence
Version boundary: Changed in Debian 13.1

`auto-apt-proxy` checks explicitly configured proxies before checking the network gateway.

Source: <https://www.debian.org/News/2025/20250906>

### os-release diversions from live images
Version boundary: Changed in Debian 13.1

`live-build`, `live-boot` and `init-system-helpers` now ensure that diversions of `os-release` created by `live-build` are absent on non-live systems.

Source: <https://www.debian.org/News/2025/20250906>

### 7zip upgrades from Bookworm
Version boundary: Changed in Debian 13.5

The `7zip` package relaxes the version constraints in `Breaks` and `Replaces` to ease upgrades from Bookworm.

Source: <https://www.debian.org/News/2026/20260516>

### debmirror HTTP user agent
Version boundary: Added in Debian 13.5

`debmirror` now sends a `debmirror`-specific `User-Agent` header, so HTTP mirrors can identify its requests.

Source: <https://www.debian.org/News/2026/20260516>

## Storage and filesystem settings

### Existing plain-mode dm-crypt volumes
Version boundary: Changed in Debian 13 (trixie)

The plain-mode defaults are now `cipher=aes-xts-plain64` and `hash=sha256`. For a volume created with Bookworm’s defaults, specify `cipher=aes-cbc-essiv:sha256,size=256,hash=ripemd160` in `/etc/crypttab` so it remains readable after the upgrade.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Missing SCSI device properties
Version boundary: Changed in Debian 13 (trixie)

Because of bug 1109923, some SCSI devices lack properties normally added by `sg3-utils-udev`. If your setup relies on those properties, migrate away from them or prepare to troubleshoot after rebooting into Trixie.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### exFAT formatting sector size
Version boundary: Changed in Debian 13.3

`mkfs.exfat` now defaults to 512-byte sectors for compatibility with Windows.

Source: <https://www.debian.org/News/2026/20260110>

## System state after upgrading

### PAM packages for login accounting
Version boundary: Changed in Debian 13 (trixie)

After upgrading, install both `wtmpdb` and `libpam-wtmpdb` to replace `last`, or both `lastlog2` and `libpam-lastlog2` to replace `lastlog`. The `util-linux` command `lslogins --failed` provides information similar to `lastb`.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### wtmpdb log location and rotation
Version boundary: Changed in Debian 13.2

`wtmpdb` stores its logs in the system log directory and uses `logrotate` to rotate and prune them.

Source: <https://www.debian.org/News/2025/20251115>

### Temporary-file cleanup on upgraded systems
Version boundary: Changed in Debian 13 (trixie)

On new installations, `systemd-tmpfiles` deletes files in `/tmp` 10 days after their last use and in `/var/tmp` 30 days after their last use. Upgrades create `/etc/tmpfiles.d/tmp.conf` to preserve the old behavior, so delete that file to opt in to the new defaults or edit it to set custom rules.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Local /tmp mounts take precedence
Version boundary: Changed in Debian 13.5

Systemd's `/tmp` workaround now defers to a local mount unit or an `/etc/fstab` entry for `/tmp`.

Source: <https://www.debian.org/News/2026/20260516>

### systemd unmerged-bin message
Version boundary: Changed in Debian 13 (trixie)

Systemd logs `System is tainted: unmerged-bin` when `/usr/bin` and `/usr/sbin` are separate. Debian recommends ignoring the message because merging the directories manually is unsupported and will break future upgrades.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>
