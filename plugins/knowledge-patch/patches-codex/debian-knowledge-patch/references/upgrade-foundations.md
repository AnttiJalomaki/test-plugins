# Upgrade foundations

## Remote upgrade and boot space

### OpenSSH prerequisite for remote upgrades (13-known-issues)

Before upgrading Bookworm over SSH, update its OpenSSH packages to `1:9.2p1-2+deb12u7` or later via `bookworm-updates`. Earlier versions can leave the host unreachable over SSH if the upgrade session is interrupted.

### Space for a separate `/boot` (13-known-issues)

Before upgrading, check that a separate `/boot` is at least 768 MB in size and has about 300 MB free for the larger kernel and firmware packages.

## Encrypted filesystems

### Encrypted volumes need `systemd-cryptsetup` (13-known-issues)

Automatic discovery and mounting of encrypted filesystems moved to `systemd-cryptsetup`. Verify it is installed before rebooting, especially on hosts configured to skip APT recommendations.

### Plain-mode dm-crypt defaults (13-known-issues)

Plain mode now defaults to `aes-xts-plain64` and `sha256`, so reopening an older volume depends on recording its original `cipher`, `size` and `hash` in `/etc/crypttab`. For volumes created with Bookworm’s defaults, use `cipher=aes-cbc-essiv:sha256,size=256,hash=ripemd160` in the options field.

## Temporary mounts and cleanup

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

## System settings and filesystem layout

### Boot-time sysctls and unprivileged ping (13-known-issues)

Move local settings from `/etc/sysctl.conf` to `/etc/sysctl.d/*.conf` for `systemd-sysctl`. Check that `linux-sysctl-defaults` is installed or set `net.ipv4.ping_group_range` locally for the groups that need ping, since `iputils-ping` now uses that setting for access to ICMP datagram sockets.

### ikvswitch setup defaults (13.2)

`ikvswitch` defaults to Trixie when setting up a system and writes its sysctl settings to a `sysctl.d` fragment.

### systemd `unmerged-bin` message (13-known-issues)

`System is tainted: unmerged-bin` reports that `/usr/bin` and `/usr/sbin` are separate. Keep the directories separate for future Debian upgrades.

### Removable merged-`/usr` packages (13-whats-new)

On Trixie systems with a merged `/usr`, `usrmerge` and `usr-is-merged` are removable dummy packages.

### exFAT formatting sector size (13.3)

`mkfs.exfat` defaults to 512-byte sectors for Windows compatibility.

## Device names, kernel services, and initramfs

### Network interface names can change on reboot (13-known-issues)

Interfaces using `i40e` or firmware exposing ACPI `_SUN` can receive new names. Pin names that must stay fixed with `systemd.link` files before the upgrade. To check the name proposed by systemd, run `udevadm test-builtin net_setup_link /sys/class/net/enp1s0` after `apt full-upgrade` and inspect `ID_NET_NAME` before rebooting.

### Missing SCSI device properties (13-known-issues)

Some udev database properties from `sg3-utils-udev` can be missing on SCSI devices after reboot into Trixie. Audit any rules or scripts that rely on those properties. [Bug 1109923](https://bugs.debian.org/1109923)

### DKMS service removal (13.2)

`dkms` drops `dkms.service`, resolving a dependency cycle with `cloud-init-network.service`. Update any local units that depend on the removed service. DKMS now warns when it finds no kernel headers.

### Asahi boot updates (13.2)

`asahi-scripts` now explicitly includes `apple_nvmem_spmi` in the initramfs. Its `update-m1n1` command is idempotent and can be rerun after an interrupted update.

### USB storage boot on StarFive boards (13.5)

`initramfs-tools` now includes the Cadence driver in the initramfs so boards with a StarFive SoC can boot from USB storage.

### Lowercase cpio headers in unmkinitramfs (13.5)

`unmkinitramfs` now accepts lowercase hexadecimal digits in cpio headers, allowing it to unpack initramfs images produced by tools that write those headers.

### GRUB detection of ZFS roots (13.4)

GRUB restores identification of ZFS root filesystems. The fix is also in the signed EFI packages for amd64, arm64, and i386.

## Secure Boot and firmware

### Secure Boot database updates with fwupd (12.15)

Bookworm's `fwupd` 2.0.20 can update UEFI Secure Boot CA, KEK, and DBX databases. The 2013 UEFI Secure Boot CA used to sign bootloaders has expired.

### Secure Boot shim and the 2023 UEFI CA (13.6-update-2)

`shim-signed` supports the 2023 Microsoft UEFI CA and checks for likely boot problems before installation, and `shim` sets the SBAT revocation level to `2025021800`. Apply the system manufacturer’s Secure Boot CA, KEK, and DBX updates to prepare for the certificate transition. [Secure Boot CA update guidance](https://wiki.debian.org/SecureBoot/CAChanges#What_should_I_do.3F)

### GRUB Secure Boot generation (2026-11-debian-release-notes)

The GRUB update raises the SBAT generation, including in the signed EFI packages for amd64, arm64, and i386. The generation identifies which GRUB builds are affected by Secure Boot revocations.

### Runtime UEFI variable writes (2026-11-debian-release-notes)

`efivar` adds support for the UEFI `SetVariable` runtime service, which writes firmware variables.

### ckb-next firmware verification (13.4)

`ckb-next` now verifies firmware updates cryptographically.

### ThinkPad X280 Thunderbolt firmware (13.5)

The updated `fwupd` fixes firmware deployment for the ThinkPad X280’s Thunderbolt controller.

## Login environment and accounting

### SSH user environment files (13-known-issues)

`openssh-server` now skips `~/.pam_environment` by default for new sessions. Move dependent environment settings into the appropriate shell startup file or another session setup mechanism.

### Login accounting packages (13-known-issues)

Install `wtmpdb` with `libpam-wtmpdb` for login history and `lastlog2` with `libpam-lastlog2` for last-login records. Use `lslogins --failed` for information like that formerly shown by `lastb`.

### wtmpdb log location and rotation (13.2)

`wtmpdb` stores its login logs in the system log directory and uses `logrotate` to rotate and prune them.

### `run0` authentication (13-whats-new)

Use `run0 apt update` to run a command with elevated privileges. With Debian’s default policy, members of the `sudo` group authenticate with their own password.

## Timezone names and data

### Legacy timezone names (13-known-issues)

Aliases such as `US/*` moved to `tzdata-legacy`. The system timezone is migrated to an equivalent name, but services such as PostgreSQL can retain an alias in their own configuration or data and may need the legacy package.

### GLib timezone symlinks (13.5)

The updated `glib2.0` handles the timezone symlinks used by Debian and Ubuntu when resolving the system timezone.

### Moldova time zone transitions (13.4)

The updated `tzdata` applies EU transition times to Moldova from 2022 onward, which can affect historical local-time conversions.

### British Columbia timezone data (13.5)

The `tzdata` update changes timezone rules for British Columbia. Perl applications that use `DateTime::TimeZone` get timezone database 2026a from the updated `libdatetime-timezone-perl` package.

### Timezone database changes (2026-11-debian-release-notes)

`tzdata` updates Manitoba and the Northwest Territories, applies permanent daylight saving time to Cuba, and corrects historical timestamps for Brazil, Colombia, Iran, Ireland, and Ukraine. `libdatetime-timezone-perl` updates its Olson database to `2026f`, including the Manitoba changes.
