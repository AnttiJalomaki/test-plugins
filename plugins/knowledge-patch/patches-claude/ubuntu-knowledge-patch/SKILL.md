---
name: ubuntu-knowledge-patch
description: >-
  Ubuntu release changes from 24.10 through 26.10 and dated administration guidance.
  Use for upgrade planning, installation, and version-specific package, service,
  networking, desktop, cloud, or virtualization configuration.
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

- [Release upgrades with TPM-backed encryption](references/installation-boot.md#release-upgrades-with-tpm-backed-encryption), [GRUB customization with TPM-backed encryption](references/installation-boot.md#grub-customization-with-tpm-backed-encryption), and [Boot storage requirements](references/installation-boot.md#boot-storage-requirements).
- [systemd boot and temporary filesystem defaults](references/installation-boot.md#systemd-boot-and-temporary-filesystem-defaults), [System V init script generation](references/installation-boot.md#system-v-init-script-generation), and [Kernel module packaging](references/upgrades-packaging.md#kernel-module-packaging).
- [Sudo provider and LDAP migration](references/networking-security.md#sudo-provider-and-ldap-migration) and [APT solver and key management](references/upgrades-packaging.md#apt-solver-and-key-management).
- [OpenSSH packages for Kerberos](references/networking-security.md#openssh-packages-for-kerberos), [Purging replaced OpenSSH packages](references/networking-security.md#purging-replaced-openssh-packages), and [PKCS#11 engine migration](references/networking-security.md#pkcs11-engine-migration).
- [MySQL upgrade and native-password accounts](references/services-data.md#mysql-upgrade-and-native-password-accounts), [Dovecot 2.4 migration](references/services-data.md#dovecot-24-migration), and [Postfix Berkeley DB maps](references/services-data.md#postfix-berkeley-db-maps).
- [Samba AD/DC upgrade prerequisite](references/services-data.md#samba-addc-upgrade-prerequisite), [HAProxy 3.4.2 configuration compatibility](references/services-data.md#haproxy-configuration-compatibility-1), and [Valkey migration from Redis](references/services-data.md#valkey-migration-from-redis).
- [Removed QEMU interfaces](references/virtualization-platforms.md#removed-qemu-interfaces), [QEMU machine types and 32-bit hosts](references/virtualization-platforms.md#qemu-machine-types-and-32-bit-hosts), and [QEMU hosts and MicroBlaze emulation](references/virtualization-platforms.md#qemu-hosts-and-microblaze-emulation).

## Common workflows

- Plan an upgrade with [direct upgrade starting points](references/upgrades-packaging.md#direct-upgrade-starting-points), the [automatic upgrade rollout](references/upgrades-packaging.md#automatic-upgrade-rollout), and [maintenance coverage by edition](references/upgrades-packaging.md#maintenance-coverage-by-edition).
- Configure an install with the [offline server autoinstall fallback](references/installation-boot.md#offline-server-autoinstall-fallback), [local autoinstall imports on Desktop](references/installation-boot.md#local-autoinstall-imports-on-desktop), or [TPM-backed encryption in autoinstall](references/installation-boot.md#tpm-backed-encryption-in-autoinstall).
- Check [Netplan wait-online and Raspberry Pi provisioning](references/networking-security.md#netplan-wait-online-and-raspberry-pi-provisioning), [Netplan authentication, routing, and DNS readiness](references/networking-security.md#netplan-authentication-routing-and-dns-readiness), and [Raspberry Pi Server first-boot Wi-Fi](references/virtualization-platforms.md#raspberry-pi-server-first-boot-wi-fi).
- Review [Chrony’s Network Time Security default](references/networking-security.md#chrony-uses-network-time-security-by-default) and [the switch from systemd-timesyncd to Chrony](references/networking-security.md#chrony-replaces-systemd-timesyncd).
- Set up [cloud-init provisioning support](references/cloud-containers.md#cloud-init-provisioning-support) and check the [cloud-init datasource declaration on non-x86](references/cloud-containers.md#cloud-init-datasource-declaration-on-non-x86).
- Check [NVIDIA drivers on offline Desktop installs](references/desktop-experience.md#nvidia-drivers-on-offline-desktop-installs) and [NVIDIA 615 upgrade and GPU support](references/desktop-experience.md#nvidia-615-upgrade-and-gpu-support).
