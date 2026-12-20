---
name: ubuntu-knowledge-patch
description: "Ubuntu"
---

# Ubuntu knowledge patch

## References

- [Cloud Images, Provisioning, and Containers](references/cloud-containers.md)
- [Desktop Experience and Graphics](references/desktop-experience.md)
- [Installation, Boot, Filesystems, and Recovery](references/installation-boot.md)
- [Networking, Identity, Time, and Security](references/networking-security.md)
- [Services, Data Stores, and Administration](references/services-data.md)
- [Upgrades, Packages, and Release Lifecycle](references/upgrades-packaging.md)
- [Virtualization, Routing, and Hardware Platforms](references/virtualization-platforms.md)

## Breaking changes and deprecations

- [Kernel module packaging](references/upgrades-packaging.md#kernel-module-packaging), [System V init script generation](references/installation-boot.md#system-v-init-script-generation), and [Sudo provider and LDAP migration](references/networking-security.md#sudo-provider-and-ldap-migration).
- [Release upgrades with TPM-backed encryption](references/installation-boot.md#release-upgrades-with-tpm-backed-encryption), [GRUB customization with TPM-backed encryption](references/installation-boot.md#grub-customization-with-tpm-backed-encryption), and [Boot storage requirements](references/installation-boot.md#boot-storage-requirements).
- [OpenSSH packages for Kerberos](references/networking-security.md#openssh-packages-for-kerberos), [Purging replaced OpenSSH packages](references/networking-security.md#purging-replaced-openssh-packages), and [PKCS#11 engine migration](references/networking-security.md#pkcs11-engine-migration).
- [MySQL upgrade and native-password accounts](references/services-data.md#mysql-upgrade-and-native-password-accounts), [Valkey migration from Redis](references/services-data.md#valkey-migration-from-redis), and [RabbitMQ storage and partition settings](references/services-data.md#rabbitmq-storage-and-partition-settings).
- [Samba AD/DC upgrade prerequisite](references/services-data.md#samba-addc-upgrade-prerequisite), [Dovecot 2.4 migration](references/services-data.md#dovecot-24-migration), and [Postfix Berkeley DB maps](references/services-data.md#postfix-berkeley-db-maps).
- [Removed QEMU interfaces](references/virtualization-platforms.md#removed-qemu-interfaces), [QEMU machine types and 32-bit hosts](references/virtualization-platforms.md#qemu-machine-types-and-32-bit-hosts), and [QEMU hosts and MicroBlaze emulation](references/virtualization-platforms.md#qemu-hosts-and-microblaze-emulation).

## Common workflows

- Plan a release upgrade with [Release upgrades and maintenance](references/upgrades-packaging.md#release-upgrades-and-maintenance) and [APT and package selection](references/upgrades-packaging.md#apt-and-package-selection).
- Install or autoinstall with [Installer media and autoinstall](references/installation-boot.md#installer-media-and-autoinstall), [iPXE boot](references/installation-boot.md#ipxe-boot), and [First-boot networking](references/installation-boot.md#first-boot-networking).
- Provision images and guests with [Cloud-init provisioning](references/cloud-containers.md#cloud-init-provisioning), [LXD, Docker, and runc](references/cloud-containers.md#lxd-docker-and-runc), and [Libvirt setup and guest administration](references/virtualization-platforms.md#libvirt-setup-and-guest-administration).
- Configure networking and time with [Netplan, systemd-networkd, and DHCP](references/networking-security.md#netplan-systemd-networkd-and-dhcp) and [Time synchronization](references/networking-security.md#time-synchronization).
