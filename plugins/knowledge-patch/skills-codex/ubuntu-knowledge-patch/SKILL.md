---
name: ubuntu-knowledge-patch
description: "Ubuntu"
---

# Ubuntu Knowledge Patch

Use this skill when planning an Ubuntu upgrade, installing or provisioning Ubuntu, or checking release-specific package and configuration behavior.

## References

- [Cloud Images, Provisioning, and Containers](references/cloud-containers.md)
- [Desktop Experience and Graphics](references/desktop-experience.md)
- [Installation, Boot, Filesystems, and Recovery](references/installation-boot.md)
- [Networking, Identity, Time, and Security](references/networking-security.md)
- [Services, Data Stores, and Administration](references/services-data.md)
- [Upgrades, Packages, and Release Lifecycle](references/upgrades-packaging.md)
- [Virtualization, Routing, and Hardware Platforms](references/virtualization-platforms.md)

## Breaking changes and deprecations

### Release upgrades with TPM-backed encryption
Version boundary: unversioned, documented as of 2026-12-20

At the 26.10 release, systems using TPM-backed full-disk encryption cannot upgrade from Ubuntu 26.04 LTS to 26.10. Support is anticipated during the 26.10 lifecycle.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Kernel module packaging
Version boundary: Deprecated in Ubuntu 25.10

The `linux-modules-extra-*` packages are deprecated. All kernel modules now ship in `linux-modules-<version>-<flavor>`.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### System V init script generation
Version boundary: Removed in Ubuntu 26.10

`systemd-sysv-generator` no longer generates systemd services from `/etc/init.d` scripts at runtime. Ubuntu Archive packages that depended on it now ship systemd services or were removed if they were no longer maintained.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

- [GRUB customization with TPM-backed encryption](references/installation-boot.md#grub-customization-with-tpm-backed-encryption)
- [OpenSSH packages for Kerberos](references/networking-security.md#openssh-packages-for-kerberos) and [Purging replaced OpenSSH packages](references/networking-security.md#purging-replaced-openssh-packages)
- [Sudo provider and LDAP migration](references/networking-security.md#sudo-provider-and-ldap-migration)
- [MySQL upgrade and native-password accounts](references/services-data.md#mysql-upgrade-and-native-password-accounts)
- [Samba AD/DC upgrade prerequisite](references/services-data.md#samba-addc-upgrade-prerequisite) and [Valkey migration from Redis](references/services-data.md#valkey-migration-from-redis)
- [Postfix Berkeley DB maps](references/services-data.md#postfix-berkeley-db-maps)

## Common workflows

### Direct upgrade starting points
Version boundary: Added in 26.04

Direct upgrades to 26.04 start from Ubuntu 24.04 LTS or 25.10. Users of older LTS or interim releases must first upgrade to one of these releases.

Source: <https://documentation.ubuntu.com/release-notes/26.04/>

### APT dependency resolution
Version boundary: Changed in Ubuntu 25.10 with APT 3.1.6

The new dependency solver is now the default. Use `apt why` and `apt why-not` to see why it installed or could not install a package.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

- [Automatic upgrade rollout](references/upgrades-packaging.md#automatic-upgrade-rollout) and [Maintenance coverage by edition](references/upgrades-packaging.md#maintenance-coverage-by-edition)
- [Offline server autoinstall fallback](references/installation-boot.md#offline-server-autoinstall-fallback) and [Local autoinstall imports on Desktop](references/installation-boot.md#local-autoinstall-imports-on-desktop)
- [Desktop dual boot with BitLocker](references/installation-boot.md#desktop-dual-boot-with-bitlocker) and [TPM-backed encryption in autoinstall](references/installation-boot.md#tpm-backed-encryption-in-autoinstall)
- [APT solver and key management](references/upgrades-packaging.md#apt-solver-and-key-management) and [APT repository package filters](references/upgrades-packaging.md#apt-repository-package-filters)
- [Netplan wait-online and Raspberry Pi provisioning](references/networking-security.md#netplan-wait-online-and-raspberry-pi-provisioning) and [Netplan authentication, routing, and DNS readiness](references/networking-security.md#netplan-authentication-routing-and-dns-readiness)
- [Chrony replaces systemd-timesyncd](references/networking-security.md#chrony-replaces-systemd-timesyncd)
