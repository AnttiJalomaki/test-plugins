---
name: fedora-knowledge-patch
description: "Fedora Linux"
---

# Fedora Knowledge Patch

## Reference index

- [Atomic, Cloud, and Container Workflows](references/atomic-cloud-containers.md)
- [Desktop, Hardware, and Applications](references/desktop-hardware-apps.md)
- [Installation, Boot, and Installation Images](references/installation-boot-images.md)
- [Languages, Toolchains, and Packaging Workflows](references/languages-toolchains-packaging.md)
- [Networking, Security Policy, and Identity](references/networking-security-identity.md)
- [Orchestration, Virtualization, CI, and Observability](references/orchestration-virtualization-observability.md)
- [Package Management, RPM, and Base-System Packaging](references/packages-rpm-dnf.md)
- [Storage, Databases, and Network Services](references/storage-databases-services.md)

## Breaking changes

- [NetworkManager ifcfg profiles](references/networking-security-identity.md#networkmanager-ifcfg-profiles) and [legacy network-scripts](references/networking-security-identity.md#legacy-network-scripts)
- [SSH-agent PAM authentication](references/networking-security-identity.md#ssh-agent-pam-authentication)
- [GNOME X11 sessions](references/desktop-hardware-apps.md#gnome-x11-sessions)
- [Anaconda package installation](references/installation-boot-images.md#anaconda-package-installation) and [GPT required for x86 UEFI installation](references/installation-boot-images.md#gpt-required-for-x86-uefi-installation)
- [OpenSSL certificate bundle paths](references/networking-security-identity.md#openssl-certificate-bundle-paths)
- [FUSE 2 on Atomic Desktops](references/atomic-cloud-containers.md#fuse-2-on-atomic-desktops) and [legacy Polkit rules on Atomic Desktops](references/atomic-cloud-containers.md#legacy-polkit-rules-on-atomic-desktops)
- [CMake policy compatibility and RPM names](references/languages-toolchains-packaging.md#cmake-policy-compatibility-and-rpm-names) and [TagLib API and ABI](references/languages-toolchains-packaging.md#taglib-api-and-abi)

## Deprecations

- [OpenSSL ENGINE support](references/networking-security-identity.md#openssl-engine-support)
- [pytest-runner package](references/languages-toolchains-packaging.md#pytest-runner-package) and [legacy Python RPM build macros](references/languages-toolchains-packaging.md#legacy-python-rpm-build-macros)
- [YASM deprecation](references/languages-toolchains-packaging.md#yasm-deprecation) and [python-async-timeout deprecation](references/languages-toolchains-packaging.md#python-async-timeout-deprecation)

## Common workflows

- [DNF5 transaction history and DNF4 fallback](references/packages-rpm-dnf.md#dnf5-transaction-history-and-dnf4-fallback) and [DNF5 automatic updates and transaction hooks](references/packages-rpm-dnf.md#dnf5-automatic-updates-and-transaction-hooks)
- [Workstation installer storage controls](references/installation-boot-images.md#workstation-installer-storage-controls) and [remote Anaconda installation over RDP](references/installation-boot-images.md#remote-anaconda-installation-over-rdp)
- [DNF and bootc on image-mode systems](references/atomic-cloud-containers.md#dnf-and-bootc-on-image-mode-systems) and [Fedora CoreOS update transport](references/atomic-cloud-containers.md#fedora-coreos-update-transport)
- [User-installed pip packages after the Python 3.13 upgrade](references/languages-toolchains-packaging.md#user-installed-pip-packages-after-the-python-313-upgrade)
- [RPM formats and queries](references/packages-rpm-dnf.md#rpm-formats-and-queries) and [signing RPMs and managing keys](references/packages-rpm-dnf.md#signing-rpms-and-managing-keys)
- [PostgreSQL 15 retirement](references/storage-databases-services.md#postgresql-15-retirement), [MariaDB default stream and 10.11 alternative](references/storage-databases-services.md#mariadb-default-stream-and-1011-alternative), and [MariaDB stream on system upgrade](references/storage-databases-services.md#mariadb-stream-on-system-upgrade)
