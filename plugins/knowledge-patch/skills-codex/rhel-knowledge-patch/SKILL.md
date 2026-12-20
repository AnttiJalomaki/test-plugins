---
name: rhel-knowledge-patch
description: "RHEL"
---

# RHEL Knowledge Patch

Load this skill when planning a RHEL upgrade, adapting installation or administration workflows, or checking release-specific behavior.

## References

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

- [Kickstart syntax removals](references/installation-and-image-mode.md#kickstart-syntax-removals) and [Graphical Anaconda installation over RDP](references/installation-and-image-mode.md#graphical-anaconda-installation-over-rdp)
- [Network team migration before upgrade](references/networking.md#network-team-migration-before-upgrade) and [DNF filelists metadata](references/packages-runtimes-and-development.md#dnf-filelists-metadata)
- [FIPS activation and detection](references/security-and-compliance.md#fips-activation-and-detection) and [Key exchange in the FUTURE policy](references/security-and-compliance.md#key-exchange-in-the-future-policy)
- [Local identities and the SSSD files provider](references/identity-and-directory-services.md#local-identities-and-the-sssd-files-provider) and [Directory Server LMDB migration](references/identity-and-directory-services.md#directory-server-lmdb-migration)
- [XFS V4 mounts](references/kernel-storage-and-hardware.md#xfs-v4-mounts) and [CVE data for OpenSCAP workflows](references/security-and-compliance.md#cve-data-for-openscap-workflows)
- [Podman runtime migration](references/containers.md#podman-runtime-migration) and [Podman network backend](references/containers.md#podman-network-backend)

## Deprecations

- [Anaconda disk label boot option](references/installation-and-image-mode.md#anaconda-disk-label-boot-option) and [Kickstart module command](references/installation-and-image-mode.md#kickstart-module-command) and [Bootc disk image builder](references/installation-and-image-mode.md#bootc-disk-image-builder)
- [Legacy firewall packages](references/networking.md#legacy-firewall-packages) and [FTP packages](references/system-services-and-operations.md#ftp-packages)
- [qcow2-v2 image compatibility](references/virtualization-and-cloud.md#qcow2-v2-image-compatibility) and [i440fx machine type and live migration](references/virtualization-and-cloud.md#i440fx-machine-type-and-live-migration)
- [MySQL 8.0 and Python 3.11 container images](references/containers.md#mysql-80-and-python-311-container-images)

## Common workflows

- [RHEL 10.0 in-place upgrade](references/installation-and-image-mode.md#in-place-upgrade-and-legacy-cloud-network-profiles) and [IBM Power minimum for RHEL 10.0](references/installation-and-image-mode.md#ibm-power-minimum-for-rhel-100)
- [In-place upgrade to 10.1](references/installation-and-image-mode.md#in-place-upgrade-to-101), [IBM Power minimum for RHEL 10.1](references/installation-and-image-mode.md#ibm-power-minimum-for-rhel-101), and [Leapp LiveMode](references/installation-and-image-mode.md#leapp-livemode)
- [In-place upgrade to 10.2](references/installation-and-image-mode.md#in-place-upgrade-to-102)
- [Bootable containers in Kickstart](references/installation-and-image-mode.md#bootable-containers-in-kickstart) and [Separate boot partition for ostreecontainer](references/installation-and-image-mode.md#separate-boot-partition-for-ostreecontainer)
- [Bootc update finalization](references/installation-and-image-mode.md#bootc-update-finalization) and [Transient DNF on image-mode hosts](references/installation-and-image-mode.md#transient-dnf-on-image-mode-hosts)
- [EUS repository release selection](references/compatibility-lifecycle-and-support.md#eus-repository-release-selection) and [Release dates, errata, and kernel builds](references/compatibility-lifecycle-and-support.md#release-dates-errata-and-kernel-builds)
- [Pacemaker CIB schema on upgrade](references/clustering-and-system-roles.md#pacemaker-cib-schema-on-upgrade) and [pcs waits and resource queries](references/clustering-and-system-roles.md#pcs-waits-and-resource-queries)
- [IdM-to-IdM migration](references/identity-and-directory-services.md#idm-to-idm-migration) and [SSH public keys in IdM migrations](references/identity-and-directory-services.md#ssh-public-keys-in-idm-migrations)
