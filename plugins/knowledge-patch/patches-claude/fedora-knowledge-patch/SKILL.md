---
name: fedora-knowledge-patch
description: Use for Fedora Linux 41–44 upgrades, installation, administration, and packaging, and for proposed Podman 6.0 changes.
---

# Fedora Linux knowledge patch

## Reference files

- [Atomic, Cloud, and Container Workflows](references/atomic-cloud-containers.md)
- [Desktop, Hardware, and Applications](references/desktop-hardware-apps.md)
- [Installation, Boot, and Installation Images](references/installation-boot-images.md)
- [Languages, Toolchains, and Packaging Workflows](references/languages-toolchains-packaging.md)
- [Networking, Security Policy, and Identity](references/networking-security-identity.md)
- [Orchestration, Virtualization, CI, and Observability](references/orchestration-virtualization-observability.md)
- [Package Management, RPM, and Base-System Packaging](references/packages-rpm-dnf.md)
- [Storage, Databases, and Network Services](references/storage-databases-services.md)

## Breaking changes

- [DNF5 transaction history and DNF4 fallback](references/packages-rpm-dnf.md#dnf5-transaction-history-and-dnf4-fallback), [NetworkManager ifcfg profiles](references/networking-security-identity.md#networkmanager-ifcfg-profiles), [Legacy network-scripts](references/networking-security-identity.md#legacy-network-scripts)
- [OpenSSL rejects SHA-1 signatures by default](references/networking-security-identity.md#openssl-rejects-sha-1-signatures-by-default), [FIPS provisioning without fips-mode-setup](references/networking-security-identity.md#fips-provisioning-without-fips-mode-setup), [OpenSSL certificate bundle paths](references/networking-security-identity.md#openssl-certificate-bundle-paths)
- [/usr/bin and /usr/sbin unification](references/packages-rpm-dnf.md#usrbin-and-usrsbin-unification), [Read-only root on Atomic Desktops](references/atomic-cloud-containers.md#read-only-root-on-atomic-desktops)
- [GPT required for x86 UEFI installation](references/installation-boot-images.md#gpt-required-for-x86-uefi-installation), [Anaconda package installation](references/installation-boot-images.md#anaconda-package-installation), [GNOME X11 sessions](references/desktop-hardware-apps.md#gnome-x11-sessions)
- [Fedora's RPM 6 defaults](references/packages-rpm-dnf.md#fedoras-rpm-6-defaults), [Older RPM package compatibility](references/packages-rpm-dnf.md#older-rpm-package-compatibility), [RPM scriptlet and trigger failures](references/packages-rpm-dnf.md#rpm-scriptlet-and-trigger-failures)
- [PostgreSQL 15 retirement](references/storage-databases-services.md#postgresql-15-retirement), [389 Directory Server database backend](references/storage-databases-services.md#389-directory-server-database-backend), [MariaDB default stream and 10.11 alternative](references/storage-databases-services.md#mariadb-default-stream-and-1011-alternative), [MariaDB stream on system upgrade](references/storage-databases-services.md#mariadb-stream-on-system-upgrade)
- [CMake policy compatibility and RPM names](references/languages-toolchains-packaging.md#cmake-policy-compatibility-and-rpm-names), [OpenJDK 21 packages](references/languages-toolchains-packaging.md#openjdk-21-packages), [Ansible templating and managed-node compatibility](references/orchestration-virtualization-observability.md#ansible-templating-and-managed-node-compatibility)

## Deprecations

- [OpenSSL ENGINE support](references/networking-security-identity.md#openssl-engine-support), [RPM keyring commands](references/packages-rpm-dnf.md#rpm-keyring-commands)
- [pytest-runner package](references/languages-toolchains-packaging.md#pytest-runner-package), [Legacy Python RPM build macros](references/languages-toolchains-packaging.md#legacy-python-rpm-build-macros), [python-async-timeout deprecation](references/languages-toolchains-packaging.md#python-async-timeout-deprecation)
- [Rust GTK 3 bindings](references/languages-toolchains-packaging.md#rust-gtk-3-bindings), [Older Rust GTK bindings](references/languages-toolchains-packaging.md#older-rust-gtk-bindings)
- [YASM deprecation](references/languages-toolchains-packaging.md#yasm-deprecation), [Fedora packages using Python Mock](references/languages-toolchains-packaging.md#fedora-packages-using-python-mock)

## Common workflows

- [DNF5 automatic updates and transaction hooks](references/packages-rpm-dnf.md#dnf5-automatic-updates-and-transaction-hooks), [Cross-release repository queries](references/packages-rpm-dnf.md#cross-release-repository-queries), [Expired DNF5 repository keys](references/packages-rpm-dnf.md#expired-dnf5-repository-keys)
- [DNF and bootc on image-mode systems](references/atomic-cloud-containers.md#dnf-and-bootc-on-image-mode-systems), [Fedora CoreOS update transport](references/atomic-cloud-containers.md#fedora-coreos-update-transport), [CoreOS builds with Podman](references/atomic-cloud-containers.md#coreos-builds-with-podman)
- [Automatic boot-loader updates on Atomic Desktops](references/installation-boot-images.md#automatic-boot-loader-updates-on-atomic-desktops), [Boot-loader updates on Fedora IoT](references/installation-boot-images.md#boot-loader-updates-on-fedora-iot), [GRUB and shim updates](references/installation-boot-images.md#grub-and-shim-updates)
- [Workstation installer storage controls](references/installation-boot-images.md#workstation-installer-storage-controls), [Remote Anaconda installation over RDP](references/installation-boot-images.md#remote-anaconda-installation-over-rdp), [Anaconda WebUI on KDE and Spins](references/installation-boot-images.md#anaconda-webui-on-kde-and-spins)
- [User-installed pip packages after the Python 3.13 upgrade](references/languages-toolchains-packaging.md#user-installed-pip-packages-after-the-python-313-upgrade), [Node.js symlinks managed by RPMs](references/languages-toolchains-packaging.md#nodejs-symlinks-managed-by-rpms)
- [RPM signing and multiple signatures](references/packages-rpm-dnf.md#rpm-signing-and-multiple-signatures), [RPM signer and build-time signing configuration](references/packages-rpm-dnf.md#rpm-signer-and-build-time-signing-configuration)
- [Versioned Kubernetes and CRI packages](references/orchestration-virtualization-observability.md#versioned-kubernetes-and-cri-packages), [Parallel Helm 4 and Helm 3 packages](references/orchestration-virtualization-observability.md#parallel-helm-4-and-helm-3-packages)
- [NVIDIA driver enrollment with Secure Boot](references/desktop-hardware-apps.md#nvidia-driver-enrollment-with-secure-boot), [NTSYNC for Wine and Steam](references/desktop-hardware-apps.md#ntsync-for-wine-and-steam), [Explicit NTSYNC autoloading](references/desktop-hardware-apps.md#explicit-ntsync-autoloading)

## Prerelease guidance

- [Podman 6.0 prerelease](references/atomic-cloud-containers.md#podman-60-prerelease)
