---
name: debian-knowledge-patch
description: "Debian"
---

# Debian knowledge patch

## References

- [Upgrade foundations](references/upgrade-foundations.md) for package transitions, storage, and post-upgrade checks.
- [Release and platform](references/release-platform.md) for support deadlines, architectures, installers, firmware, and boot.
- [Security and networking](references/security-networking.md) for SSH, authentication, certificates, and network configuration.
- [Services and data migrations](references/services-data.md) for databases, backups, virtualization, and service defaults.
- [Packages, toolchains, and desktops](references/packages-toolchains-desktops.md) for package availability, build tools, language runtimes, and desktop compatibility.

## Breaking changes and deprecations

### Standalone i386 upgrades
Version boundary: Changed in Debian 13 (trixie)

Standalone i386 systems have no supported dist-upgrade to Trixie. The remaining i386 packages are intended for legacy uses such as Multi-Arch and chroots.

Source: debian-13-trixie-wiki.md

### MIPS architecture support
Version boundary: Removed in Debian 13 (trixie)

Debian 13 drops MIPS architecture support, so MIPS systems running Bookworm have no supported upgrade to Trixie.

Source: <https://www.debian.org/releases/trixie/release-notes/index.en.html>

- [armel upgrade eligibility](references/release-platform.md#armel-upgrade-eligibility)
- [Debian 14 (forky) upgrade preparations](references/upgrade-foundations.md#debian-14-forky-upgrade-preparations)
- [LXD migration tooling](references/services-data.md#lxd-migration-tooling)
- [Removing unused packages after deborphan](references/upgrade-foundations.md#removing-unused-packages-after-deborphan)

## Common workflows

### OpenSSH prerequisite for remote upgrades
Version boundary: Changed in Debian 13 (trixie)

Before upgrading over SSH, Debian advises updating Bookworm’s OpenSSH to `1:9.2p1-2+deb12u7` or later through stable-updates. An interruption with older OpenSSH packages can prevent you from reconnecting to resume the upgrade.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Space for a separate /boot
Version boundary: Changed in Debian 13 (trixie)

Before upgrading, check that a separate `/boot` partition is at least 768 MB and has about 300 MB free.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

- Before rebooting, see [Network interface names at the first reboot](references/security-networking.md#network-interface-names-at-the-first-reboot).
- For storage and service migrations, see [Existing plain-mode dm-crypt volumes](references/upgrade-foundations.md#existing-plain-mode-dm-crypt-volumes), [RabbitMQ migration from Bookworm](references/services-data.md#rabbitmq-migration-from-bookworm), and [Bacula schema-upgrade disk space](references/services-data.md#bacula-schema-upgrade-disk-space).
- For point-release installer images, see [Installer and netboot kernel ABIs](references/release-platform.md#installer-and-netboot-kernel-abis).
