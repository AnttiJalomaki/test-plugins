---
name: rhel-knowledge-patch
description: "RHEL"
---

# RHEL knowledge patch

## References

- [Installation and Image Mode](references/installation-and-image-mode.md)
- [Compatibility, Lifecycle, and Support](references/compatibility-lifecycle-and-support.md)
- [Packages, Runtimes, and Development](references/packages-runtimes-and-development.md)
- [Security and Compliance](references/security-and-compliance.md)
- [Networking](references/networking.md)
- [Kernel, Storage, and Hardware](references/kernel-storage-and-hardware.md)
- [Identity and Directory Services](references/identity-and-directory-services.md)
- [Clustering and System Roles](references/clustering-and-system-roles.md)
- [Containers](references/containers.md)
- [Virtualization and Cloud](references/virtualization-and-cloud.md)
- [System Services and Operations](references/system-services-and-operations.md)

## Breaking changes and deprecations

- The hardware corrections list POWER10 for the supported IBM Power upgrade paths to RHEL 10.0 and 10.1. [RHEL 10.0 correction](references/installation-and-image-mode.md#ibm-power-minimum-for-rhel-100) · [RHEL 10.1 correction](references/installation-and-image-mode.md#ibm-power-minimum-for-rhel-101)
- Installer changes include [Kickstart syntax removals in 10.0](references/installation-and-image-mode.md#kickstart-syntax-removals), [the Anaconda disk label option deprecation in 10.1](references/installation-and-image-mode.md#anaconda-disk-label-boot-option), and [the Kickstart module command deprecation in 10.1](references/installation-and-image-mode.md#kickstart-module-command).
- Review [network team migration before a 10.0 upgrade](references/networking.md#network-team-migration-before-upgrade), [legacy firewall package deprecations in 10.0](references/networking.md#legacy-firewall-packages), and [XFS V4 mount removal in 10.0](references/kernel-storage-and-hardware.md#xfs-v4-mounts).
- Check [FIPS activation and detection in 10.0](references/security-and-compliance.md#fips-activation-and-detection), [the FUTURE key exchange restriction in 10.2](references/security-and-compliance.md#key-exchange-in-the-future-policy), and [the certificate bundle paths restored in 10.2](references/security-and-compliance.md#certificate-bundle-paths-restored).
- For container and image builds, review [the Podman runtime migration in 10.0](references/containers.md#podman-runtime-migration), [Podman network backend changes in 10.0](references/containers.md#podman-network-backend), and [the bootc disk image builder deprecation in 10.2](references/installation-and-image-mode.md#bootc-disk-image-builder).
- For identity services, review [the SSSD files provider removal in 10.0](references/identity-and-directory-services.md#local-identities-and-the-sssd-files-provider), [the Directory Server LMDB migration in 10.0](references/identity-and-directory-services.md#directory-server-lmdb-migration), and [the IdM NIS server emulation removal in 10.2](references/identity-and-directory-services.md#idm-nis-server-emulation).
- For virtual machines, check [the live dump option removal in 10.1](references/virtualization-and-cloud.md#live-vm-dumps), [qcow2-v2 deprecation in 10.1](references/virtualization-and-cloud.md#qcow2-v2-image-compatibility), and [i440fx machine type deprecation in RHEL 10](references/virtualization-and-cloud.md#i440fx-machine-type-and-live-migration).

## Common workflows

- Check the supported source release and Leapp requirements for [in-place upgrades](references/installation-and-image-mode.md#in-place-upgrades).
- Configure [Anaconda and Kickstart](references/installation-and-image-mode.md#anaconda-and-kickstart) and consult the release-specific [DNS over TLS guidance](references/networking.md#name-resolution-and-dns-over-tls).
- Build a disk image with [Image Builder](references/installation-and-image-mode.md#image-builder-and-disk-images) or manage [bootable containers and image-mode updates](references/installation-and-image-mode.md#bootable-containers-and-image-mode-administration).
- Configure [registration features](references/packages-runtimes-and-development.md#feature-selection-during-registration), check [DNF transaction and metadata behavior](references/packages-runtimes-and-development.md#dnf-transactions-and-repository-metadata), or select an [Extended Update Support repository release](references/compatibility-lifecycle-and-support.md#eus-repository-release-selection).
- Validate or query [cluster configuration and resources](references/clustering-and-system-roles.md#cluster-configuration-and-resource-management).
- Look up [general availability dates, kernel builds, and errata](references/compatibility-lifecycle-and-support.md#general-availability-and-errata).
