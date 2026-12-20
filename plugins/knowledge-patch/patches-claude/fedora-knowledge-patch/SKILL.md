---
name: fedora-knowledge-patch
description: Use for Fedora Linux upgrades, installation, administration, and RPM packaging changes across Fedora 41–44 and the listed prerelease changes.
---

# Fedora Linux knowledge patch

## References

- [Atomic, Cloud, and Container Workflows](references/atomic-cloud-containers.md)
- [Desktop, Hardware, and Applications](references/desktop-hardware-apps.md)
- [Installation, Boot, and Installation Images](references/installation-boot-images.md)
- [Languages, Toolchains, and Packaging Workflows](references/languages-toolchains-packaging.md)
- [Networking, Security Policy, and Identity](references/networking-security-identity.md)
- [Orchestration, Virtualization, CI, and Observability](references/orchestration-virtualization-observability.md)
- [Package Management, RPM, and Base-System Packaging](references/packages-rpm-dnf.md)
- [Storage, Databases, and Network Services](references/storage-databases-services.md)

## Breaking changes and deprecations

- **Fedora 41** — [NetworkManager ifcfg profiles](references/networking-security-identity.md#networkmanager-ifcfg-profiles), [Legacy network-scripts](references/networking-security-identity.md#legacy-network-scripts), [OpenSSL rejects SHA-1 signatures by default](references/networking-security-identity.md#openssl-rejects-sha-1-signatures-by-default), [OpenSSL ENGINE support](references/networking-security-identity.md#openssl-engine-support)
- **Fedora 42** — [Remote Anaconda installation over RDP](references/installation-boot-images.md#remote-anaconda-installation-over-rdp), [/usr/bin and /usr/sbin unification](references/packages-rpm-dnf.md#usrbin-and-usrsbin-unification), [FIPS provisioning without fips-mode-setup](references/networking-security-identity.md#fips-provisioning-without-fips-mode-setup), [PostgreSQL 15 retirement](references/storage-databases-services.md#postgresql-15-retirement)
- **Fedora 43** — [GNOME X11 sessions](references/desktop-hardware-apps.md#gnome-x11-sessions), [Anaconda package installation](references/installation-boot-images.md#anaconda-package-installation), [Legacy Python RPM build macros](references/languages-toolchains-packaging.md#legacy-python-rpm-build-macros), [Standard Test Interface jobs](references/orchestration-virtualization-observability.md#standard-test-interface-jobs)
- **Fedora 44** — [FUSE 2 on Atomic Desktops](references/atomic-cloud-containers.md#fuse-2-on-atomic-desktops), [Legacy Polkit rules on Atomic Desktops](references/atomic-cloud-containers.md#legacy-polkit-rules-on-atomic-desktops), [OpenSSL certificate bundle paths](references/networking-security-identity.md#openssl-certificate-bundle-paths), [CMake policy compatibility and RPM names](references/languages-toolchains-packaging.md#cmake-policy-compatibility-and-rpm-names)
- **Podman 6.0 prerelease** — [Podman 6.0](references/atomic-cloud-containers.md#podman-60)

## Common workflows

- Package upgrades and updates — [DNF5 transaction history and DNF4 fallback](references/packages-rpm-dnf.md#dnf5-transaction-history-and-dnf4-fallback), [DNF5 automatic updates and transaction hooks](references/packages-rpm-dnf.md#dnf5-automatic-updates-and-transaction-hooks), [Expired DNF5 repository keys](references/packages-rpm-dnf.md#expired-dnf5-repository-keys), [PackageKit uses DNF5](references/packages-rpm-dnf.md#packagekit-uses-dnf5)
- Atomic and image-mode systems — [DNF and bootc on image-mode systems](references/atomic-cloud-containers.md#dnf-and-bootc-on-image-mode-systems), [Update authorization on Atomic Desktops](references/atomic-cloud-containers.md#update-authorization-on-atomic-desktops), [Fedora CoreOS update transport](references/atomic-cloud-containers.md#fedora-coreos-update-transport)
- Installation and boot — [Workstation installer storage controls](references/installation-boot-images.md#workstation-installer-storage-controls), [Anaconda WebUI on KDE and Spins](references/installation-boot-images.md#anaconda-webui-on-kde-and-spins), [GRUB and shim updates](references/installation-boot-images.md#grub-and-shim-updates)
- Building and signing RPMs — [Fedora's RPM 6 defaults](references/packages-rpm-dnf.md#fedoras-rpm-6-defaults), [RPM keyring commands](references/packages-rpm-dnf.md#rpm-keyring-commands), [RPM signer and build-time signing configuration](references/packages-rpm-dnf.md#rpm-signer-and-build-time-signing-configuration), [Ninja default for the RPM CMake macro](references/languages-toolchains-packaging.md#ninja-default-for-the-rpm-cmake-macro)
- Application and database upgrades — [User-installed pip packages after the Python 3.13 upgrade](references/languages-toolchains-packaging.md#user-installed-pip-packages-after-the-python-313-upgrade), [Default Django stream](references/languages-toolchains-packaging.md#default-django-stream), [MariaDB default stream and 10.11 alternative](references/storage-databases-services.md#mariadb-default-stream-and-1011-alternative), [MariaDB stream on system upgrade](references/storage-databases-services.md#mariadb-stream-on-system-upgrade)
