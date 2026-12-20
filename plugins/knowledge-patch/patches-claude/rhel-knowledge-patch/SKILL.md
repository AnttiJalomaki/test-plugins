---
name: rhel-knowledge-patch
description: Use when installing, upgrading, or administering RHEL and checking release-specific behavior.
---

# RHEL knowledge patch

## Reference files

- [Clustering and System Roles](references/clustering-and-system-roles.md)
- [Compatibility, Lifecycle, and Support](references/compatibility-lifecycle-and-support.md)
- [Containers](references/containers.md)
- [Identity and Directory Services](references/identity-and-directory-services.md)
- [Installation and Image Mode](references/installation-and-image-mode.md)
- [Kernel, Storage, and Hardware](references/kernel-storage-and-hardware.md)
- [Networking](references/networking.md)
- [Packages, Runtimes, and Development](references/packages-runtimes-and-development.md)
- [Security and Compliance](references/security-and-compliance.md)
- [System Services and Operations](references/system-services-and-operations.md)
- [Virtualization and Cloud](references/virtualization-and-cloud.md)

## Breaking changes

- [Network team migration before upgrade](references/installation-and-image-mode.md#network-team-migration-before-upgrade)
- [Kickstart syntax removals](references/installation-and-image-mode.md#kickstart-syntax-removals)
- [FIPS activation and detection](references/security-and-compliance.md#fips-activation-and-detection)
- [Key exchange in the FUTURE policy](references/security-and-compliance.md#key-exchange-in-the-future-policy)
- [XFS V4 mounts](references/kernel-storage-and-hardware.md#xfs-v4-mounts)
- [Podman runtime migration](references/containers.md#podman-runtime-migration)
- [Podman network backend](references/containers.md#podman-network-backend)
- [IdM NIS server emulation](references/identity-and-directory-services.md#idm-nis-server-emulation)

## Deprecations

- [Kickstart module command](references/installation-and-image-mode.md#kickstart-module-command)
- [Anaconda disk label boot option](references/installation-and-image-mode.md#anaconda-disk-label-boot-option)
- [Bootc disk image builder](references/installation-and-image-mode.md#bootc-disk-image-builder)
- [Legacy firewall packages](references/networking.md#legacy-firewall-packages)
- [FTP packages](references/system-services-and-operations.md#ftp-packages)
- [MySQL 8.0 and Python 3.11 container images](references/containers.md#mysql-80-and-python-311-container-images)
- [i440fx machine type and live migration](references/virtualization-and-cloud.md#i440fx-machine-type-and-live-migration)

## Common workflows

- [In-place upgrades](references/installation-and-image-mode.md#in-place-upgrades)
- [Remote graphical installation](references/installation-and-image-mode.md#remote-graphical-installation)
- [Installing bootable containers](references/installation-and-image-mode.md#installing-bootable-containers)
- [DNF filelists metadata](references/packages-runtimes-and-development.md#dnf-filelists-metadata)
- [DNS resolution and encryption](references/networking.md#dns-resolution-and-encryption)
- [Resource management](references/clustering-and-system-roles.md#resource-management)
- [IdM-to-IdM migration](references/identity-and-directory-services.md#idm-to-idm-migration)
- [Extended Update Support and Satellite](references/compatibility-lifecycle-and-support.md#extended-update-support-and-satellite)
