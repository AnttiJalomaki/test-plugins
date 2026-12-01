# Atomic, Cloud, and Container Workflows

## Building and customizing image-mode systems

### DNF and bootc on image-mode systems (41)

Use DNF5 during bootable container builds and `rpm-ostree` for local package changes on a running OSTree system. To stage a Fedora IoT bootc deployment for the next boot, run `sudo bootc switch quay.io/fedora/fedora-iot:41` from Fedora IoT. At release, the Atomic Desktop images on `quay.io/fedora` were OSTree mirrors without DNF5 and bootc.

### Read-only composefs roots (41; 42)

Fedora CoreOS and IoT mount `/` as a read-only composefs filesystem in Fedora 41; Atomic Desktops use composefs for that mount in Fedora 42. Move customizations that write into the root image into the image build. For Atomic Desktops, customizations that need to write into that mount must be made when building the image.

### Atomic Desktop LUKS unlock through TPM (41)

Fedora 41 Atomic Desktop initramfs images include support for unlocking a TPM-enrolled LUKS volume at boot.

### Alternatives on Atomic Desktops (41)

The `alternatives` command works again on Fedora 41 Atomic Desktops, so scripts can use it to select among installed implementations.

### FUSE 2 leaves Atomic Desktop images (44)

Fedora Atomic Desktops remove FUSE 2 binaries and libraries from the base image. Check AppImages and other applications that depend on the old libraries when upgrading. [FUSE 2 change](https://fedoraproject.org/wiki/Changes/AtomicDesktopDropFuse2)

## Atomic Desktop authorization and updates

### Atomic Desktop update authorization (41)

The rpm-ostree polkit policy lets regular users update the system and refresh repository metadata without authentication. Administrators can still layer or remove packages, roll back, cancel transactions, and clean up deployments without a password, while rebasing and changing kernel arguments now require authentication.

### Atomic Desktops drop polkit pkla compatibility (44)

Migrate local `.pkla` policies to JavaScript `.rules` files before updating an Atomic Desktop that relies on them. [Polkit compatibility](https://fedoraproject.org/wiki/Changes/AtomicDesktopDropPklaCompat)

### Kinoite automatic updates (43)

Kinoite now uses Plasma Discover to stage system updates automatically through rpm-ostree for the next reboot. Adjust the update frequency or disable automatic updates in System Settings. [Kinoite update policy](https://fedoraproject.org/wiki/Changes/KDEKinoiteAutoUpdateByDefault)

## Image names, labels, and architecture availability

### Unofficial Atomic Desktop image names (41)

If you pull the unofficial images from `quay.io/fedora-ostree-desktops`, change `sericea` to `sway-atomic` and `onyx` to `budgie-atomic` in your image references.

### Fedora container image label keys (44)

Update image metadata consumers to read `org.opencontainers.image.title` and `org.opencontainers.image.licenses` in place of `org.opencontainers.image.name` and `org.opencontainers.image.license`. [Container image labels](https://fedoraproject.org/wiki/Changes/ContainerImagesLabels)

### Atomic Desktop images for `ppc64le` are discontinued (42)

Fedora 42 stops publishing Atomic Desktop builds for `ppc64le`. Use a package-mode install on that architecture or build a custom image from a `ppc64le` bootable container.

## CoreOS update transport and builds

### CoreOS OCI transition and legacy endpoint retirement

**42:**

New Fedora 42-based CoreOS installations pull updates from `quay.io/fedora/fedora-coreos` and continue to use `rpm-ostree` to apply them. The rollout migrates existing nodes through a barrier release, with the old OSTree repository planned to remain active until Fedora 43. [Change page](https://fedoraproject.org/wiki/Changes/CoreOSOstree2OCIUpdates#Upgrade/compatibility_impact)

**43:**

The legacy CoreOS repository at `ostree.fedoraproject.org` stops receiving updates with Fedora 43. Complete the OCI transition on nodes still tracking that endpoint to receive further releases. [CoreOS publishing change](https://fedoraproject.org/wiki/Changes/CoreOSStopPublishingOSTree)

### CoreOS Containerfile builds (43)

Build Fedora CoreOS with `podman build` from its Containerfile, which starts from the Fedora bootc base image. This lets local and CI builds use the standard container build workflow. [CoreOS build change](https://fedoraproject.org/wiki/Changes/BuildFCOSUsingContainerfile)

## IoT and Cloud provisioning

### Fedora IoT first boot replaces Zezere (42)

Fedora IoT 42 replaces Zezere with `systemd-firstboot` for initial configuration. Update provisioning that depends on the Zezere service. [Fedora IoT provisioning](https://web.archive.org/web/20251209014623/https://docs.fedoraproject.org/en-US/iot/ignition/)

### Fedora Cloud interface names (41)

New Fedora Cloud images omit `net.ifnames=0` from the kernel command line and use predictable interface names. Update provisioning scripts that assume `eth0` or `eth1`.

### Fedora Cloud puts /boot on Btrfs (44)

New Fedora Cloud images use a Btrfs subvolume for `/boot` in place of a separate boot partition. Update image tooling that expects to find `/boot` on its own block partition. [Cloud image layout](https://fedoraproject.org/wiki/Changes/BtrfsBootForCloud)

### Fedora WSL images (42)

Fedora Cloud publishes a dedicated WSL image. When `wsl --list --online` lists `FedoraLinux-42`, run `wsl --install FedoraLinux-42` from Windows. [Cloud images](https://web.archive.org/web/20251209014623/https://fedoraproject.org/cloud/download) · [WSL listing](https://fedoramagazine.org/whats-new-fedora-workstation-42/#comment-560524)

## Podman firewall diagnostics

### Netavark nftables default (41)

Fedora's Netavark now creates Podman firewall rules using nftables by default. Inspect nftables when diagnosing container forwarding or filtering.

## Proposed Podman migration

### BoltDB requires a staged migration to SQLite (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Podman 6.0, targeted for Fedora Linux 45, removes BoltDB and cannot use container state still stored in it. If you use BoltDB, upgrade to Podman 5.8 and reboot to migrate to SQLite before installing Podman 6.0.

### Slirp4netns and its command-path option are removed (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Switch rootless configurations that rely on `slirp4netns` to Pasta with Netavark before upgrading. Podman 6.0 also removes `--network-cmd-path`, so remove the flag from scripts and service definitions that pass it.

### Cgroups v2 is required (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

Podman 6.0 drops cgroups v1 support. Switch hosts still using cgroups v1 to cgroups v2 before upgrading.

### Netavark drops iptables (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

If you explicitly configured Netavark to use iptables, switch its firewall backend to nftables before upgrading.

### Netavark preserves container network order (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

The proposal changes Netavark to preserve network order for containers attached to multiple networks.

### Remote-client configuration may need migration (future-podman-6)

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

The proposal reworks `containers.conf` to distinguish remote-client settings from server settings and plans to unify parsing for `containers.conf` and `storage.conf`. Existing `containers.conf` files, especially those used by Windows and macOS remote clients, may need to be migrated or split.
