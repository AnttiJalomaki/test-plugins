---
name: rhel-knowledge-patch
description: Version-specific RHEL 10 guidance for installation, upgrades, compatibility, and system administration.
---

# RHEL knowledge patch

Load this skill when planning a RHEL 10 installation or upgrade, checking release compatibility, or configuring a RHEL 10 system. Use each item's version boundary when applying its guidance.

## Reference index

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

## Breaking changes and deprecations

- [Graphical Anaconda installation over RDP](references/installation-and-image-mode.md#graphical-anaconda-installation-over-rdp), [Kickstart syntax removals](references/installation-and-image-mode.md#kickstart-syntax-removals), [Anaconda disk label boot option](references/installation-and-image-mode.md#anaconda-disk-label-boot-option), [Kickstart module command](references/installation-and-image-mode.md#kickstart-module-command)
- [Network team migration before upgrade](references/installation-and-image-mode.md#network-team-migration-before-upgrade), [Legacy firewall packages](references/networking.md#legacy-firewall-packages)
- [Podman runtime migration](references/containers.md#podman-runtime-migration), [Podman network backend](references/containers.md#podman-network-backend), [Podman BoltDB migration](references/containers.md#podman-boltdb-migration)
- [FIPS activation and detection](references/security-and-compliance.md#fips-activation-and-detection), [Key exchange in the FUTURE policy](references/security-and-compliance.md#key-exchange-in-the-future-policy)
- [XFS V4 mounts](references/kernel-storage-and-hardware.md#xfs-v4-mounts), [Native NVMe multipathing](references/kernel-storage-and-hardware.md#native-nvme-multipathing)
- [Bootc disk image builder](references/installation-and-image-mode.md#bootc-disk-image-builder), [qcow2-v2 image compatibility](references/virtualization-and-cloud.md#qcow2-v2-image-compatibility)
- [Local identities and the SSSD files provider](references/identity-and-directory-services.md#local-identities-and-the-sssd-files-provider), [Directory Server LMDB migration](references/identity-and-directory-services.md#directory-server-lmdb-migration), [IdM NIS server emulation](references/identity-and-directory-services.md#idm-nis-server-emulation)

## Common workflows

- [In-place upgrades and prerequisites](references/installation-and-image-mode.md#in-place-upgrades-and-prerequisites), [RHEL release dates and kernel builds](references/compatibility-lifecycle-and-support.md#rhel-release-dates-and-kernel-builds)
- [Anaconda and Kickstart](references/installation-and-image-mode.md#anaconda-and-kickstart), [Bootable container installation](references/installation-and-image-mode.md#bootable-container-installation), [Image Builder and disk images](references/installation-and-image-mode.md#image-builder-and-disk-images)
- [Registration and DNF transactions](references/packages-runtimes-and-development.md#registration-and-dnf-transactions), [Satellite channel cloning and Extended Update Support](references/compatibility-lifecycle-and-support.md#satellite-channel-cloning-and-extended-update-support)
- [Cluster configuration, validation, and resource management](references/clustering-and-system-roles.md#cluster-configuration-validation-and-resource-management), [Cluster configuration exports](references/clustering-and-system-roles.md#cluster-configuration-exports)
- [IdM migration and Active Directory integration](references/identity-and-directory-services.md#idm-migration-and-active-directory-integration)
- [Disaster recovery and crash dumps](references/system-services-and-operations.md#disaster-recovery-and-crash-dumps)
