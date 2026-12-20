---
name: debian-knowledge-patch
description: Debian upgrade and release guidance for Bookworm and Trixie, including point releases and preparation for Forky.
---

# Debian knowledge patch

## Reference index

- [Upgrade foundations](references/upgrade-foundations.md) covers APT, storage, and system services, including [temporary-file cleanup on upgraded systems](references/upgrade-foundations.md#temporary-file-cleanup-on-upgraded-systems).
- [Release and platform](references/release-platform.md) covers installation and firmware, including [installer kernel ABIs by release](references/release-platform.md#installer-kernel-abis-by-release).
- [Security and networking](references/security-networking.md) covers security support, authentication, certificates, and [network configuration and protocols](references/security-networking.md#network-configuration-and-protocols).
- [Services and data migrations](references/services-data.md) covers mail, databases, and virtualization, including [RabbitMQ migration from Bookworm](references/services-data.md#rabbitmq-migration-from-bookworm).
- [Packages, toolchains, and desktops](references/packages-toolchains-desktops.md) covers builds, locales, and desktop applications, including [Plasma 6 profile upgrades and application compatibility](references/packages-toolchains-desktops.md#plasma-6-profile-upgrades-and-application-compatibility).

## Breaking changes and deprecations

### Standalone i386 upgrades
Version boundary: Changed in Debian 13 (trixie)

Standalone i386 systems have no supported dist-upgrade to Trixie. The remaining i386 packages are intended for legacy uses such as Multi-Arch and chroots.

Source: debian-13-trixie-wiki.md

### MIPS architecture support
Version boundary: Removed in Debian 13 (trixie)

Debian 13 drops MIPS architecture support, so MIPS systems running Bookworm have no supported upgrade to Trixie.

Source: <https://www.debian.org/releases/trixie/release-notes/index.en.html>

### armel upgrade eligibility
Version boundary: Changed in Debian 13 (trixie)

Trixie is the last armel release and provides no armel installer. Existing systems can upgrade with the packaged kernel on a Raspberry Pi 1, Zero or Zero W, or with a third-party kernel.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### 64-bit time_t ABI on 32-bit ARM
Version boundary: Changed in Debian 13 (trixie)

On `armel` and `armhf`, many libraries have a new 64-bit `time_t` ABI under the same SONAME, so third-party software and packages need to be rebuilt and checked for possible silent data loss.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### LXD migration tooling
Version boundary: Deprecated in Debian 13 (trixie)

Debian recommends moving from LXD to Incus because the `lxd` package is no longer being updated. The `incus-extra` package includes tools to migrate both containers and virtual machines.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

## Preparing for Debian 14 (forky)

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

## Common upgrade workflows

### OpenSSH prerequisite for remote upgrades
Version boundary: Changed in Debian 13 (trixie)

Before upgrading over SSH, Debian advises updating Bookworm’s OpenSSH to `1:9.2p1-2+deb12u7` or later through stable-updates. An interruption with older OpenSSH packages can prevent you from reconnecting to resume the upgrade.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Space for a separate /boot
Version boundary: Changed in Debian 13 (trixie)

Before upgrading, check that a separate `/boot` partition is at least 768 MB and has about 300 MB free.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Network interface names at the first reboot
Version boundary: Changed in Debian 13 (trixie)

Interface names may change on systems using `i40e` or firmware that exposes ACPI `_SUN`, which systemd 257 now uses by default. Pin names with `systemd.link` files before upgrading if they must stay stable, and check `ID_NET_NAME` after the full upgrade and before rebooting to preview the effect of the systemd change alone.

```sh
udevadm test-builtin net_setup_link /sys/class/net/enp1s0
```

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Existing plain-mode dm-crypt volumes
Version boundary: Changed in Debian 13 (trixie)

The plain-mode defaults are now `cipher=aes-xts-plain64` and `hash=sha256`. For a volume created with Bookworm’s defaults, specify `cipher=aes-cbc-essiv:sha256,size=256,hash=ripemd160` in `/etc/crypttab` so it remains readable after the upgrade.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### PAM packages for login accounting
Version boundary: Changed in Debian 13 (trixie)

After upgrading, install both `wtmpdb` and `libpam-wtmpdb` to replace `last`, or both `lastlog2` and `libpam-lastlog2` to replace `lastlog`. The `util-linux` command `lslogins --failed` provides information similar to `lastb`.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Removing unused packages after deborphan
Version boundary: Removed in Debian 13 (trixie)

Debian recommends running `apt-mark minimize-manual` before using `apt autoremove` to replace the removed `deborphan` package.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>
