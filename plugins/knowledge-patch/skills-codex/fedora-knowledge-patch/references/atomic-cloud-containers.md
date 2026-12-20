# Atomic, Cloud, and Container Workflows

## Atomic Desktop administration

### Update authorization on Atomic Desktops
Version boundary: Changed in Fedora 41

The rpm-ostree Polkit policy lets regular users update the system and refresh repository metadata without authentication. Administrators can also install and remove packages, roll back the image, cancel transactions, and clean up deployments without a password, with kernel argument changes and rebases requiring authentication.

Source: <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>

### TPM-backed LUKS unlock on Atomic Desktops
Version boundary: Added in Fedora 41

The Atomic Desktop initramfs now includes support for unlocking a LUKS partition with the TPM.

Source: <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>

### Read-only root on Atomic Desktops
Version boundary: Changed in Fedora 42

Fedora Atomic Desktops now use composefs by default, mounting the root filesystem `/` read-only.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#composefs-by-default>

### Automatic updates on Kinoite
Version boundary: Changed in Fedora 43

Kinoite enables automatic system updates by default through Plasma Discover, which stages them with rpm-ostree. Users can change the frequency or disable automatic updates.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Enable_auto-updates_by_default_in_Fedora_Kinoite>

### FUSE 2 on Atomic Desktops
Version boundary: Removed in Fedora 44

All Fedora Atomic Desktops drop the FUSE 2 binaries and libraries from their images.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Atomic_Desktops:_Drop_FUSE_2_libraries>

### Legacy Polkit rules on Atomic Desktops
Version boundary: Removed in Fedora 44

Fedora Atomic Desktops drop compatibility with legacy Polkit `.pkla` rules.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Atomic_Desktops:_Drop_compatibility_for_pkla_polkit_rules>

## CoreOS and IoT deployments

### Composefs root on CoreOS and IoT
Version boundary: Changed in Fedora 41

Fedora CoreOS and Fedora IoT mount `/` read-only using composefs by default.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#composefs-by-default>

### Fedora CoreOS update transport
Version boundary: Changed in Fedora 42

New Fedora 42-based CoreOS disk images fetch updates from `quay.io/fedora/fedora-coreos` over OCI and continue to use `rpm-ostree` to apply them. The Fedora 42 rollout leaves the old OSTree repository active until Fedora 43 and plans a barrier release to migrate existing nodes.

Source: <https://fedoraproject.org/wiki/Changes/CoreOSOstree2OCIUpdates>, <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#coreos-updates-oci>

### Fedora IoT first-boot provisioning
Version boundary: Changed in Fedora 42

Fedora IoT replaces the Zezere provisioning server with `systemd-firstboot` for initial configuration.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#zezere-retirement>

### CoreOS builds with Podman
Version boundary: Changed in Fedora 43

Fedora CoreOS is defined by a Containerfile that uses the Fedora bootc base image. From the directory containing the CoreOS Containerfile and build context, build it with Podman.

```sh
podman build -t fedora-coreos .
```

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Build_Fedora_CoreOS_using_Containerfile>, <https://fedoramagazine.org/announcing-fedora-linux-43/>

### Fedora CoreOS update payload builds
Version boundary: Changed in Fedora 44

The approved change calls for moving Fedora CoreOS update payload builds from Jenkins to Konflux.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Bootable and OCI container images

### DNF and bootc on image-mode systems
Version boundary: Added in Fedora 41

Use DNF5 to install packages during a container build, `rpm-ostree` for host package layering, and `bootc` for deployments where the image provides it. At release, the Atomic Desktop bootable container builds included DNF5 and `bootc`, with the official registry still serving OSTree mirrors without either tool.

```sh
# Specify the release tag when switching Fedora IoT.
sudo bootc switch quay.io/fedora/fedora-iot:41
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#dnf-bootc-image-mode>, <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>, <https://fedoramagazine.org/announcing-fedora-linux-41/#comment-558330>

### Unofficial Sway Atomic and Budgie Atomic image names
Version boundary: Changed in Fedora 41

Users of the unofficial Sericea and Onyx container images should migrate to the `sway-atomic` and `budgie-atomic` repositories under `quay.io/fedora-ostree-desktops`, respectively, before the old names are removed.

Source: <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>

### Atomic Desktop ppc64le images
Version boundary: Removed in Fedora 42

Fedora stops building Atomic Desktop images for `ppc64le`. Users on that architecture must use a package-mode installation or build their own images using bootable containers.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#atomic-ppc64le>

### OCI labels in Fedora container images
Version boundary: Changed in Fedora 44

Image consumers should read `org.opencontainers.image.title` and `org.opencontainers.image.licenses` in place of `org.opencontainers.image.name` and `org.opencontainers.image.license`, respectively.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Container_Images_Labels>

### Konflux pipeline for bootc base images
Version boundary: Changed in Fedora 44

The approved change names Konflux as the draft pipeline tool for building base images with the `bootc` toolchain.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Cloud and WSL images

### Predictable interface names in Fedora Cloud
Version boundary: Changed in Fedora 41

Fedora Cloud removes `net.ifnames=0` from the image kickstart. New images use predictable interface names, so provisioning that assumes `eth0` needs to account for the new names.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#consistent-device-naming-in-fedora-cloud>

### Fedora WSL images
Version boundary: Added in Fedora 42

Fedora provides dedicated WSL images through its Cloud downloads. The WSL online catalog listed Fedora Linux 42 by April 17.

```powershell
wsl --install FedoraLinux-42
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#fedora-wsl>, <https://fedoramagazine.org/whats-new-fedora-workstation-42/#comment-560524>

### Fedora Cloud boot layout
Version boundary: Changed in Fedora 44

Fedora Cloud images place `/boot` in a Btrfs subvolume in place of a separate partition.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Switch_Fedora_Cloud_to_/boot_as_a_Btrfs_subvolume>

## Podman networking

### Netavark firewall backend
Version boundary: Changed in Fedora 41

Netavark now creates Podman's container firewall rules with nftables by default.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#netavark-nftables-default>

## Podman 6.0 prerelease

> **Prerelease (`future-podman-6`):** This guidance may change before stable release.

### BoltDB backend removal and SQLite migration
Version boundary: Removed in Podman 6.0

The Fedora proposal targets Fedora Linux 45 for Podman 6.0. Users with a BoltDB database should first upgrade to Podman 5.8 and reboot to migrate to SQLite before upgrading to 6.0. An upgrade to 6.0 with an unmigrated BoltDB database leaves container state unusable.

Source: <https://fedoraproject.org/wiki/Changes/Podman6>

### slirp4netns and its command-path option
Version boundary: Removed in Podman 6.0

Podman removes `slirp4netns` and its `--network-cmd-path` option. Configurations that relied on `slirp4netns` must use Netavark with Pasta for rootless networking.

Source: <https://fedoraproject.org/wiki/Changes/Podman6>

### cgroups v1 support
Version boundary: Removed in Podman 6.0

Hosts must use cgroups v2 to run Podman 6.0.

Source: <https://fedoraproject.org/wiki/Changes/Podman6>

### Netavark iptables support
Version boundary: Removed in Podman 6.0

As part of the Podman update, Netavark drops iptables support in favor of nftables. The removal affects only users who manually configured iptables.

Source: <https://fedoraproject.org/wiki/Changes/Podman6>

### Configuration for remote clients
Version boundary: Changed in Podman 6.0

The proposed rework for Windows and macOS remote clients will likely separate client and server settings in `containers.conf` and unify parsing for `containers.conf` and `storage.conf`. Existing `containers.conf` files may need to be migrated or split.

Source: <https://fedoraproject.org/wiki/Changes/Podman6>
