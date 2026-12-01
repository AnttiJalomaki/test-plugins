---
name: arch-knowledge-patch
description: Arch Linux
version: null
license: MIT
metadata:
  author: Nevaberry
---


# Arch Linux Compatibility Guidance

Load this skill for Arch Linux upgrades, pacman and PKGBUILD maintenance,
service migrations, desktop transitions, security updates, and Arch service outages.
Use the topic references for complete conditions and migration instructions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Operations and Security](references/operations-and-security.md) | Urgent security updates, SSH, TPM2 unlocking, AUR review, outage workarounds, package-source licensing |
| [Package Management](references/package-management.md) | Pacman repositories, signatures, downloader sandbox, diagnostics, makepkg configuration, package metadata, repository databases |
| [Runtime and Desktop Transitions](references/runtime-and-desktop-transitions.md) | Firmware, NVIDIA, Plasma X11, Wine, Discord, .NET, Waydroid, VirtualBox VNC |
| [Service Migrations](references/service-migrations.md) | Redis and Valkey, Zabbix, Dovecot, iptables, Kea, Varnish and Vinyl Cache |

## Breaking changes and upgrade interventions

### Restore SSH access after the OpenSSH upgrade

After upgrading to `openssh-9.8p1`, the existing daemon cannot accept new
connections. On remote hosts, restart it immediately after the upgrade:

```sh
systemctl try-restart sshd
```

### Update pacman configuration and local repository access

Remove the retired `[community]`, `[community-testing]`, `[testing]`,
`[testing-debug]`, `[staging]`, and `[staging-debug]` entries from
`/etc/pacman.conf` to avoid database sync errors. Use the `.pacnew` shipped
with `pacman>=6.0.2-7` as a reference.

Pacman now defaults to `SigLevel = Required` for both repository databases and
packages; leaving `SigLevel` unset requires valid signatures for both.

Merge the pacman configuration `.pacnew` to apply Arch's new download-user
default. For local repositories, set the tree's group to `alpm` and ensure
the download user can read files and traverse every directory in the path (`+x`).

```sh
chown -R :alpm /path/to/local/repo
```

### Adjust makepkg configuration and source handling

- Makepkg removes `GITFLAGS` support. Review workflows that use it to pass Git fetch flags.
- Set `BUILDENV` and global `OPTIONS` in `makepkg.conf`; PKGBUILDs cannot override them.
- `options=(!buildenv)` now leaves `MAKEFLAGS` and `CHOST` active. Review builds that relied on suppressing either setting.
- Put required Git settings in `/etc/makepkg.d/gitconfig`, the only Git configuration makepkg now uses.
- Git checksums are stabilized for repositories using `.gitattributes` and no longer depend on the user's Git configuration. If an existing PKGBUILD's Git source checksum changes, regenerate and verify it once.
- If a build relies on makepkg's `PYTHON_HASHSEED` handling, use the corresponding `libmakepkg-dropins` drop-in.
- Keep each value in the PKGBUILD `arch` array unique; makepkg prevents repeated values.

### Migrate Dovecot configuration or retain the older branch

Dovecot 2.4 cannot start with a configuration from 2.3 or earlier. Migrate
before starting it using *Upgrading Dovecot CE from 2.3 to 2.4*.

Dovecot 2.4 removes replication. If replication is required or migration must
be deferred, use `dovecot23` from `[extra]` and the matching packages needed:
`pigeonhole23`, `dovecot23-fts-elastic`, and `dovecot23-fts-xapian`.
Arch announced upstream critical security fixes for 2.3 until further notice.

### Resolve firmware conflicts and select the NVIDIA driver

Starting with `20250613.12fe085f-5`, `linux-firmware` is a metapackage pulling
in the default vendor firmware packages. Upgrades from `20250508.788aadc8-2`
or earlier can hit NVIDIA symlink `exists in filesystem` errors under
`/usr/lib/firmware/nvidia/`. Remove the old package and reinstall it in the
full upgrade, as root:

```sh
pacman -Rdd linux-firmware
pacman -Syu linux-firmware
```

Driver 590 drops Pascal (GTX 10xx) and older GPU support and can leave the
graphical environment unusable. On affected systems, uninstall the installed
`nvidia`, `nvidia-dkms`, or `nvidia-lts` package and install `nvidia-580xx-dkms`
from the AUR. Turing, including GTX 1650, and newer GPUs automatically switch
to the open kernel modules on upgrade.

### Preserve desktop sessions and application runtimes

- Plasma 6.4 installs only Wayland by default. Install `plasma-x11-session` when upgrading an X11 setup to retain the X11 login session.
- Pure WoW64 `wine` and `wine-staging` no longer require `[multilib]`. Recreate existing 32-bit prefixes and reinstall their applications after upgrading.
- After updating to glibc 2.41, upgrade Discord to `0.0.84-1` to fix the corrupt-installation warning. Arch received no reports of text chat failures and recommended Discord Canary, the browser client, or Flatpak for audio until the fix could be installed.
- The .NET 9.0 to 10.0 upgrade can fail with unsatisfied dependencies. If a 9.0 package is still needed, install its `-9.0` variant during the full upgrade, then remove the unversioned package.

For affected .NET package names and the conditional Waydroid and VirtualBox
VNC file-conflict remedies, use [Runtime and Desktop Transitions](references/runtime-and-desktop-transitions.md).

### Migrate services and custom account references

Valkey replaces Redis in `[extra]`. The Redis deprecation froze package
updates and gave users roughly 14 days to migrate before its move to the AUR.

Starting with `7.4.1-2`, Zabbix's main configurations and systemd units migrate
automatically to the shared `zabbix` user supplied by `zabbix-common`.
Reassign custom files and update custom configuration references to obsolete
per-service users before removing those accounts.

Starting with Kea `1:3.0.3-6`, all Kea services run as `kea`. On existing
installations, update runtime file ownership as root after upgrading and
restart running services. Add accounts needing access to leases, logs, or
configuration under `/var/lib/kea`, `/var/log/kea`, or `/etc/kea` to the `kea` group.

Arch replaces `varnish` with `vinyl-cache`. Before starting the new services,
update binary references from `varnish` to `vinyl`, move configuration and
state directories, fix state ownership, and update user, group, and service
references. Keep the `vcache` account.

Use [Service Migrations](references/service-migrations.md) for the exact
Zabbix account mappings, Kea commands, and Vinyl Cache paths and service names.

### Preserve firewall rules and TPM2 unlocking

`iptables` replaces `iptables-nft` and uses the nft backend by default.
When switching among `iptables-nft`, `iptables`, and `iptables-legacy`, check
`/etc/iptables/iptables.rules.pacsave` and `/etc/iptables/ip6tables.rules.pacsave`
and restore saved rules as needed. Test uncommon xtables extensions or
legacy-only behavior and use `iptables-legacy` if required.

Starting with `mkinitcpio` `42-1`, the `systemd` hook includes
`systemd-pcrosseparator.service`, changing measurements for PCRs 0–7, 9,
and 12–14. Re-enroll TPM2 for a LUKS volume if its unlocking uses this hook
and depends on any of those PCRs. See [Operations and Security](references/operations-and-security.md)
for the pinned-PCR and custom-policy guidance links.

## Urgent security actions

- On every Arch system running an rsync daemon or client, including signed-package mirrors, upgrade `rsync` to `3.4.0-1` or newer and reboot immediately. Anonymous read access to a vulnerable daemon can allow remote code execution; a compromised server can read or overwrite arbitrary files on connected vulnerable clients.
- Upgrade all Arch systems immediately to `ca-certificates-mozilla` `3.131.1-1` or later. It removes or invalidates compromised eMudhra intermediate CA certificates that could otherwise enable man-in-the-middle attacks.
- For publicly exposed PHP applications, immediately upgrade `php` to `8.5.12` or later, `php-legacy` to `8.3.36` or later, or both as applicable. Earlier versions in these branches are vulnerable to remote code execution through `CVE-2026-109618` and `CVE-2026-109619`.
- During the June 2026 malicious AUR adoption and update incident, Arch advised reviewing all PKGBUILD and install-script changes before updating. Report suspicious package commits to Arch staff through `aur-general`.

## Package-management quick reference

### Downloader sandbox and diagnostics

On Linux, pacman confines downloader writes to the download directory.
`DisableSandbox` in `[options]` of `pacman.conf`, or `--disable-sandbox`,
disables this write restriction. The sandbox now also restricts system calls
and exposes finer-grained controls in `pacman.conf` and on the command line.

Repository databases and their signatures now download from the same
location, also fixing database signature downloads with `XferCommand`.
Add `--debug` to see dependency-cycle messages. `pacman -Sg group-name`
now reports an error for an unknown group.

### Makepkg parallelism and architecture-specific packaging

Set `NPROC` in `makepkg.conf` to control makepkg's own parallel operations,
such as stripping files:

```bash
NPROC=4
```

Use PKGBUILD `xdata` for generic package metadata and `options_$arch` for
architecture-specific packaging options. To disable stripping on x86-64:

```bash
options_x86_64=(!strip)
```

A split PKGBUILD can build different subpackages for different architectures.

### Repository database creation and locking

Run `repo-add` with only the database filename to initialize an empty database.
Use `--wait-for-lock` to wait for the repository database lock before updating:

```sh
repo-add local.db.tar.gz
repo-add --wait-for-lock local.db.tar.gz example-1.0-1-x86_64.pkg.tar.zst
```

## Arch service outages

- If Reflector's mirror list endpoint is unavailable, use mirrors in `pacman-mirrorlist`.
- During a main-site outage, obtain the ISO from a mirror carrying it, such as a geomirror. Verify integrity and confirm its signature comes from `0x3E80CA1A8B89F69CBA57D98A76A5EF9054449A5C` or another trusted Arch installation-image signing key.
- If `aur.archlinux.org` is down, clone the package's branch from Arch's GitHub mirror using the command in [Operations and Security](references/operations-and-security.md).
- If `wiki.archlinux.org` is down, use recent article snapshots in `arch-wiki-docs` or `arch-wiki-lite`.
