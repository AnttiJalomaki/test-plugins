# Upgrade foundations

## Remote upgrade and boot prerequisites

### OpenSSH prerequisite for remote upgrades (13-known-issues)

Before upgrading Bookworm over SSH, update its OpenSSH packages to `1:9.2p1-2+deb12u7` or later via `bookworm-updates`. Earlier versions can leave the host unreachable over SSH if the upgrade session is interrupted.

### Space for a separate `/boot` (13-known-issues)

Before upgrading, check that a separate `/boot` is at least 768 MB in size and has about 300 MB free for the larger kernel and firmware packages.

### Encrypted volumes need `systemd-cryptsetup` (13-known-issues)

Automatic discovery and mounting of encrypted filesystems moved to `systemd-cryptsetup`. Verify it is installed before rebooting, especially on hosts configured to skip APT recommendations.

### Plain-mode dm-crypt defaults (13-known-issues)

Plain mode now defaults to `aes-xts-plain64` and `sha256`, so reopening an older volume depends on recording its original `cipher`, `size` and `hash` in `/etc/crypttab`. For volumes created with Bookworm’s defaults, use `cipher=aes-cbc-essiv:sha256,size=256,hash=ripemd160` in the options field.

## Temporary files and filesystem layout

### tmpfs for `/tmp` after the first reboot (13-known-issues)

The default `/tmp` tmpfs mounts on the first reboot after upgrading and can use up to 50% of memory. If you need to recover files hidden by the mount, run `mount --bind / /mnt`, recover them from `/mnt/tmp` and run `umount /mnt` when done.

Use `/etc/fstab` to select a different filesystem or mask `tmp.mount` and reboot to keep `/tmp` on the root filesystem. To set a different maximum, run `systemctl edit tmp.mount` and add a mount override.

```ini
[Mount]
Options=mode=1777,nosuid,nodev,size=2G
```

### Local /tmp mounts take precedence (13.5)

The systemd upgrade workaround for `/tmp` now defers to a local `tmp.mount` unit or an `/etc/fstab` entry for `/tmp`.

### Temporary-file cleanup on upgrades (13-known-issues)

New installations reap files in `/tmp` after 10 days of disuse and in `/var/tmp` after 30 days. Upgrades create `/etc/tmpfiles.d/tmp.conf` to preserve the previous cleanup policy. Review that file before removing it to opt in or editing it to set a custom policy.

For example, a local `/etc/tmpfiles.d/local-tmp-files.conf` can exempt a path from age-based cleanup.

```text
x /var/tmp/keep-this-file
```

### systemd `unmerged-bin` message (13-known-issues)

`System is tainted: unmerged-bin` reports that `/usr/bin` and `/usr/sbin` are separate. Keep the directories separate for future Debian upgrades.

### Removable merged-`/usr` packages (13-whats-new)

On Trixie systems with a merged `/usr`, `usrmerge` and `usr-is-merged` are removable dummy packages.

### exFAT formatting sector size (13.3)

`mkfs.exfat` defaults to 512-byte sectors for Windows compatibility.

## Kernel settings and device identity

### Boot-time sysctls and unprivileged ping (13-known-issues)

Move local settings from `/etc/sysctl.conf` to `/etc/sysctl.d/*.conf` for `systemd-sysctl`. Check that `linux-sysctl-defaults` is installed or set `net.ipv4.ping_group_range` locally for the groups that need ping, since `iputils-ping` now uses that setting for access to ICMP datagram sockets.

### Network interface names can change on reboot (13-known-issues)

Interfaces using `i40e` or firmware exposing ACPI `_SUN` can receive new names. Pin names that must stay fixed with `systemd.link` files before the upgrade. To check the name proposed by systemd, run `udevadm test-builtin net_setup_link /sys/class/net/enp1s0` after `apt full-upgrade` and inspect `ID_NET_NAME` before rebooting.

### Missing SCSI device properties (13-known-issues)

Some udev database properties from `sg3-utils-udev` can be missing on SCSI devices after reboot into Trixie. Audit any rules or scripts that rely on those properties. [Bug 1109923](https://bugs.debian.org/1109923)

### DKMS service removal (13.2)

`dkms` drops `dkms.service`, resolving a dependency cycle with `cloud-init-network.service`. Update any local units that depend on the removed service. DKMS now warns when it finds no kernel headers.

### ikvswitch setup defaults (13.2)

`ikvswitch` defaults to Trixie when setting up a system and writes its sysctl settings to a `sysctl.d` fragment.

### irqbalance service permissions (13.2)

The packaged `irqbalance` service now has write access to `/proc/irq`.

## Sessions and login accounting

### SSH user environment files (13-known-issues)

`openssh-server` now skips `~/.pam_environment` by default for new sessions. Move dependent environment settings into the appropriate shell startup file or another session setup mechanism.

### Login accounting packages (13-known-issues)

Install `wtmpdb` with `libpam-wtmpdb` for login history and `lastlog2` with `libpam-lastlog2` for last-login records. Use `lslogins --failed` for information like that formerly shown by `lastb`.

### wtmpdb log location and rotation (13.2)

`wtmpdb` stores its login logs in the system log directory and uses `logrotate` to rotate and prune them.

## Timezone names, rules, and lookup

### Legacy timezone names (13-known-issues)

Aliases such as `US/*` moved to `tzdata-legacy`. The system timezone is migrated to an equivalent name, but services such as PostgreSQL can retain an alias in their own configuration or data and may need the legacy package.

### Moldova time zone transitions (13.4)

The updated `tzdata` applies EU transition times to Moldova from 2022 onward, which can affect historical local-time conversions.

### British Columbia timezone data (13.5)

The `tzdata` update changes timezone rules for British Columbia. Perl applications that use `DateTime::TimeZone` get timezone database 2026a from the updated `libdatetime-timezone-perl` package.

### Timezone database changes (2026-11-debian-release-notes)

`tzdata` updates Manitoba and the Northwest Territories, applies permanent daylight saving time to Cuba, and corrects historical timestamps for Brazil, Colombia, Iran, Ireland, and Ukraine. `libdatetime-timezone-perl` updates its Olson database to `2026f`, including the Manitoba changes.

### GLib timezone symlinks (13.5)

The updated `glib2.0` handles the timezone symlinks used by Debian and Ubuntu when resolving the system timezone.
