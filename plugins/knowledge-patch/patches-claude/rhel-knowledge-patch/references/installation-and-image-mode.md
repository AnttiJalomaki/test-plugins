# Installation and Image Mode

## In-place upgrades and prerequisites

### In-place upgrade and legacy cloud network profiles
Version boundary: Added in 10.0

The supported Leapp source is RHEL 9.6 on x86-64-v3, ARMv8.0-A, little-endian POWER9, and IBM Z z14. Upgrades from RHEL 8 require two hops through RHEL 9. Before upgrading a cloud-init installation with legacy `ifcfg` profiles, convert them to NetworkManager keyfiles or Leapp can fail.

For an interface named `enp1s0` using the default cloud-init profile:

```sh
nmcli connection modify "System enp1s0" connection.id "cloud-init enp1s0"
nmcli connection migrate /etc/sysconfig/network-scripts/ifcfg-enp1s0
mv "/etc/NetworkManager/system-connections/cloud-init enp1s0.nmconnection" /etc/NetworkManager/system-connections/cloud-init-enp1s0.nmconnection
nmcli connection reload
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### IBM Power minimum for RHEL 10.0
Version boundary: unversioned, documented as of 2026-12-20

The current hardware requirements list little-endian POWER10 and later. The supported IBM Power path for an in-place upgrade from RHEL 9.6 to 10.0 lists POWER10, correcting the earlier POWER9 entry in this stream.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### In-place upgrade to 10.1
Version boundary: Added in 10.1

Leapp supports upgrading RHEL 9.7 to 10.1 on x86-64-v3, ARMv8.0-A, little-endian POWER9, and IBM z15 or IBM LinuxONE III and later. On ARM, the source system must be running the 4 KiB page-size kernel. Pay-as-you-go systems using RHUI can upgrade on AWS, Azure, and Google Cloud, and Leapp inhibits upgrades on systems using the deprecated `network-legacy` dracut module.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### IBM Power minimum for RHEL 10.1
Version boundary: unversioned, documented as of 2026-12-20

The 10.1 release notes list little-endian POWER10 and later as supported hardware. The supported IBM Power path from RHEL 9.7 to 10.1 lists POWER10, correcting the earlier POWER9 entry in this stream.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### In-place upgrade to 10.2
Version boundary: Changed in 10.2

The supported Leapp source for 10.2 is RHEL 9.8 on x86-64-v3, ARMv8.0-A, little-endian POWER10 or later, and IBM z15 or IBM LinuxONE III or later. Leapp preserves NIC names using the `net.naming-scheme` kernel argument, and the `analysis`, `remediate`, and `upgrade` Ansible roles can automate the upgrade phases.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Network team migration before upgrade
Version boundary: Removed in 10.0

The `teamd` service and `libteam` library were removed. Migrate existing network teams to bonds on RHEL 9 before upgrading.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Leapp LiveMode
Version boundary: Added in 10.1

LiveMode is a Technology Preview that lets Leapp use the standard boot process for an in-place upgrade. It can also be used for upgrade testing and troubleshooting.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Anaconda and Kickstart

### Graphical Anaconda installation over RDP
Version boundary: Changed in 10.0

For remote graphical installation, boot Anaconda with `inst.rdp` and set `inst.rdp.username` and `inst.rdp.password` as needed. The `inst.vnc`, `inst.vncpassword`, and `inst.vncconnect` options were removed.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### RDP in Kickstart
Version boundary: Added in 10.2

Use `rdp` in Kickstart to configure remote graphical installation, for example `rdp --username installer --password example-password`. You can omit either option.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Kickstart syntax removals
Version boundary: Removed in 10.0

Use `authselect` in place of `auth` or `authconfig`,. In `%packages`, use `--exclude-weakdeps` and `--inst-langs` in place of `--excludeWeakdeps` and `--instLangs`. Replace `timezone --isUtc` with `timezone --utc`, and move `--ntpservers` and `--nontp` to `timesource --ntp-server` and `timesource --ntp-disable` respectively. Network teams and their `--teamslaves` and `--teamconfig` options were removed. Use `--bondslaves` and `--bondopts` to configure a bond.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Kickstart module command
Version boundary: Deprecated in 10.1

Anaconda has deprecated the `module` Kickstart command as part of deprecating DNF modularity support. This can affect both uses of `module` and module entries in `%packages`. RHEL 10 distributes no modular content.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Anaconda disk label boot option
Version boundary: Deprecated in 10.1

Use `inst.disklabel=gpt` or `inst.disklabel=mbr` to select the preferred disk label type. The older `inst.gpt` option is deprecated.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Partitioning utilities on boot.iso
Version boundary: Deprecated in 10.0

`gdisk` is deprecated on `boot.iso`. Use a tool such as `parted` for GPT disks in that image. Kickstart can still use `gdisk`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Removal of gdisk from boot.iso
Version boundary: Removed in 10

The 10.1 release notes list `gdisk` as removed from `boot.iso`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### RPM in the installation environment
Version boundary: Added in 10.1

The installation environment now includes the `rpm` command, so Kickstart `%post` scripts can use it during installation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### GPT defaults on IBM Power and IBM Z
Version boundary: Changed in 10.0

Anaconda defaults to GPT for newly partitioned disks on little-endian IBM Power and 64-bit IBM Z. Direct access storage devices (DASD) on IBM Z retain the DASD partition table.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Graphical installer account privileges
Version boundary: Changed in 10.0

Anaconda selects **Add administrative privileges to this user account** by default. Clear it when creating a local account that should have standard privileges.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### FIPS boot menu on installation ISOs
Version boundary: Added in 10.1

The DVD ISO, Boot ISO, and Image Builder `image-installer` ISO now offer a boot menu entry that sets `fips=1` for installation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Encrypted DNS during installation
Version boundary: Added in 10.0

System-wide DNS over TLS is a Technology Preview. On a new installation, specify the DoT resolver on the kernel command line and use Kickstart’s `%certificate` section with `--dir` and `--filename` to import a custom CA into both the installer and the target. For a remote install that needs that CA for DNS, define the source in Kickstart because `inst.repo=` or `inst.stage2=` can trigger a lookup before the certificate is imported.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Logical volume names in new fstab files
Version boundary: Changed in 10.1

Anaconda uses filesystem UUIDs in the `fs_spec` field of `/etc/fstab` for logical volume devices. This keeps mounts valid when LV or volume group names change.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Default Anaconda boot partition size
Version boundary: Changed in 10.2

Anaconda sizes a default separate `/boot` at 2 GiB. You can still reuse a smaller existing partition or configure a smaller one manually.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Anaconda Flatpak defaults
Version boundary: Changed in 10.2

Anaconda preinstalls Firefox and Thunderbird as Flatpaks in environments that select them, including installs from Satellite and offline media. The RPMs remain supported in AppStream for the RHEL 10 lifetime, and this Kickstart excerpt selects the Firefox RPM for Server with GUI.

```text
%packages
@^graphical-server-environment
-redhat-flatpak-preinstall-firefox
firefox
%end
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Firefox Flatpak application ID
Version boundary: Changed in 10.0

The Firefox Flatpak ID changed from `org.mozilla.Firefox` to `org.mozilla.firefox`. Use the lowercase ID for installation and launch.

```sh
flatpak install rhel org.mozilla.firefox
flatpak run org.mozilla.firefox
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## Bootable container installation

### Kickstart boot partition for bootable containers
Version boundary: unversioned, documented as of 2025-05-20

Anaconda installations using the `ostreecontainer` Kickstart command fail without a dedicated `/boot` partition. Define one in Kickstart or create it manually during installation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Separate boot partition for ostreecontainer
Version boundary: Changed in 10.2

Anaconda can install an `ostreecontainer` image without a distinct `/boot` partition. UEFI bootable-container installations still require an EFI System Partition and a separate `/boot` in addition to the root partition because of a known issue.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Bootable containers in Kickstart
Version boundary: Added in 10.2

The `bootc` Kickstart command is a Technology Preview that uses bootc to provision the OS and set up the boot loader. It supports standard partitioning layouts and mount points.

```text
bootc --source-imgref=<transport>:<registry>/<namespace>/<name>:<tag> --target-imgref=<registry>/<namespace>/<name>:<tag>
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Image Builder and disk images

### Image Builder web console package
Version boundary: Removed in 10.1

Install `cockpit-image-builder` for the Image Builder web interface. The old `cockpit-composer` package was removed.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Image Builder command-line preview
Version boundary: Added in 10.1

The `image-builder-cli` package is a Technology Preview alternative to `osbuild-composer` and `composer-cli`. It can build an image with one command and supports building container images for use in subsequent image builds.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### WSL2 images from Image Builder
Version boundary: Added in 10.1

Choose the `wsl` image type to build a RHEL image for WSL2. Double-click the generated file on Windows to deploy it.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### External files in Image Builder blueprints
Version boundary: Added in 10.1

Set the `URI` field in a blueprint file customization to source a file from an external location.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Public disk image defaults
Version boundary: Changed in 10.0

Public disk images such as AWS and KVM images omit a separate `/boot` partition. RHEL disk images default to `C.UTF-8` and UTC and use predictable interface names because Image Builder dropped `net.ifnames=0`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Local image storage for bootc-image-builder
Version boundary: Changed in 10.1

`bootc-image-builder` defaults to local mode. Load or pull the base bootc image into local container storage before building a disk image. The build will no longer fetch a missing base from a remote registry by default.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Bootc disk image builder
Version boundary: Deprecated in 10.2

`bootc-image-builder` remains supported for the RHEL 10 lifetime. Use RHEL Image Builder to create bootable containers and disk images. The `image-builder` command is available as an RPM in AppStream, with a container image planned for a future update.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Stateless PXE images
Version boundary: Added in 10.2

`image-builder-cli` can create stateless PXE images for nodes that run entirely in RAM. Container builds in image mode can produce the `kernel`, `initrd`, and `squashfs` artifacts for this deployment.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Image-mode builds and updates

### Updates for custom bootc base images
Version boundary: Added in 10.0

`bootc-base-imgectl` can create a custom bootc base from an existing base image. A custom base made this way receives updates from the default base only when you incorporate them into the container build pipeline.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Bootc update finalization
Version boundary: Added in 10.2

Run `bootc upgrade --download-only` to stage an update without activating it on reboot. Run `bootc upgrade` to make it eligible for activation, or use `bootc upgrade --from-downloaded` to select the staged version without querying the registry.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Bootc integrity image sealing
Version boundary: Added in 10.2

As a Technology Preview, an organization can sign its boot loader and unified kernel image with its Secure Boot keys. The unified kernel image embeds the digest of the target container root filesystem, extending verification to the bootc image.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Transient DNF on image-mode hosts
Version boundary: Added in 10.0

Use `dnf install --transient make` or set `persistence=transient` in `dnf.conf` for package transactions that reset on reboot. This leaves `/usr` read-only to other processes throughout the transaction.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Root-level paths on running image-mode systems
Version boundary: Added in 10.1

An image-mode system can create directories and symlinks directly under `/` after deployment and return the filesystem to read-only mode afterward.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Database initialization in image mode
Version boundary: unversioned, documented as of 2026-12-20

PostgreSQL, MariaDB, and MySQL cannot initialize in image mode when the required database user or working directory is missing. The release notes list no workaround.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Go-based FIDO Device Onboarding
Version boundary: Added in 10.2

The fully supported Go implementation ships in `go-fdo-client`, `go-fdo-server`, and its `-manufacturer`, `-owner`, and `-rendezvous` subpackages. Using these packages with the original `fdo-*` RPMs or container images is unsupported. The original implementation remains a Technology Preview.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Edge health checks in greenboot-rs
Version boundary: Added in 10.2

The `greenboot-rs` package is a reimplementation of the health-check framework and is fully compatible with existing custom greenboot health checks.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Related tasks

- [Crash-dump configuration for image mode](system-services-and-operations.md#crash-dump-configuration-for-image-mode)
