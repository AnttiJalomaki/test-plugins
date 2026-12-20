---
name: ubuntu-knowledge-patch
description: Ubuntu release changes from 24.10 through 26.10 and administration guidance for release upgrades, package changes, installation, networking, services, and platform compatibility.
---

# Ubuntu knowledge patch

Load this skill when installing, upgrading, or administering Ubuntu and the release or package version matters.

## References

- [Cloud Images, Provisioning, and Containers](references/cloud-containers.md)
- [Desktop Experience and Graphics](references/desktop-experience.md)
- [Installation, Boot, Filesystems, and Recovery](references/installation-boot.md)
- [Networking, Identity, Time, and Security](references/networking-security.md)
- [Services, Data Stores, and Administration](references/services-data.md)
- [Upgrades, Packages, and Release Lifecycle](references/upgrades-packaging.md)
- [Virtualization, Routing, and Hardware Platforms](references/virtualization-platforms.md)

## Breaking changes and deprecations

- [systemd boot and temporary filesystem defaults](references/installation-boot.md#systemd-boot-and-temporary-filesystem-defaults) and [System V init script generation](references/installation-boot.md#system-v-init-script-generation)
- [Release upgrades with TPM-backed encryption](references/installation-boot.md#release-upgrades-with-tpm-backed-encryption) and [GRUB customization](references/installation-boot.md#grub-customization-with-tpm-backed-encryption)
- [OpenSSH packages for Kerberos](references/networking-security.md#openssh-packages-for-kerberos) and [Purging replaced OpenSSH packages](references/networking-security.md#purging-replaced-openssh-packages)
- [MySQL upgrade and native-password accounts](references/services-data.md#mysql-upgrade-and-native-password-accounts) and [RabbitMQ storage and upgrades](references/services-data.md#rabbitmq-storage-and-upgrades)
- [Samba AD/DC upgrade prerequisite](references/services-data.md#samba-addc-upgrade-prerequisite) and [Valkey migration from Redis](references/services-data.md#valkey-migration-from-redis)
- [PKCS#11 engine migration](references/networking-security.md#pkcs11-engine-migration) and [Postfix Berkeley DB maps](references/services-data.md#postfix-berkeley-db-maps)
- [Kernel module packaging](references/upgrades-packaging.md#kernel-module-packaging) and [QEMU interfaces and host compatibility](references/virtualization-platforms.md#qemu-interfaces-and-host-compatibility)

## Common workflows

- Plan a release upgrade using [Direct upgrade starting points](references/upgrades-packaging.md#direct-upgrade-starting-points) and [Automatic upgrade rollout](references/upgrades-packaging.md#automatic-upgrade-rollout).
- Configure installations using [Offline server autoinstall fallback](references/installation-boot.md#offline-server-autoinstall-fallback), [Local autoinstall imports on Desktop](references/installation-boot.md#local-autoinstall-imports-on-desktop), or [TPM-backed encryption in autoinstall](references/installation-boot.md#tpm-backed-encryption-in-autoinstall).
- Check [APT dependency resolution](references/upgrades-packaging.md#apt-dependency-resolution) and [APT repository package filters](references/upgrades-packaging.md#apt-repository-package-filters) when changing packages or repositories.
- Configure [network readiness](references/networking-security.md#network-configuration-and-readiness) and [time synchronization](references/networking-security.md#time-synchronization-and-timezone).
- Review [cloud-init provisioning and boot](references/cloud-containers.md#cloud-init-provisioning-and-boot) and [Raspberry Pi Server first-boot networking](references/cloud-containers.md#raspberry-pi-server-first-boot-networking).
- Find the [Ubuntu Server documentation move](references/services-data.md#ubuntu-server-documentation-move).
