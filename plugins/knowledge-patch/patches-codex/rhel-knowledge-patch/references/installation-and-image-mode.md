# Installation and Image Mode

## Remote installation and installer defaults

### Remote Anaconda installation over RDP (10.0)

Use `inst.rdp` to start a remote graphical install, with credentials set through `inst.rdp.username` and `inst.rdp.password`. The `inst.vnc`, `inst.vncpassword`, and `inst.vncconnect` boot options were removed.

### Remote installation from Kickstart (10.2)

Enable the Anaconda RDP server directly in Kickstart with `rdp --username installer --password <password>`. Both credential options are optional.

### Anaconda user, repository, and encryption defaults (10.0)

The graphical installer now preselects administrative privileges when creating a user and uses LUKS2 for newly encrypted devices. Use Kickstart to select a different LUKS version and use Kickstart or `inst.addrepo` to add installation repositories.

### Installer media and device selection (10.1)

The DVD, Boot ISO, and `image-installer` ISO now offer a boot menu entry that sets `fips=1`. Anaconda includes `rpm` for installation scripts, honors `BOOTIF=<MAC>` to activate only the selected NIC, and writes filesystem UUIDs for logical volumes in `/etc/fstab`.

### Anaconda boot partition default (10.2)

Automatic partitioning now allocates 2 GiB to `/boot`, up from 1 GiB. You can still reuse a smaller existing partition or specify a smaller size manually.

### Anaconda disk labels (10.0)

GPT now defaults for newly partitioned disks on `ppc64le` and `s390x`, with the DASD disk label retained for DASD drives. Replace deprecated `inst.gpt` with `inst.disklabel=gpt` or use `inst.disklabel=mbr` to request MBR explicitly.

## Kickstart migrations and storage selection

### Kickstart syntax migrations (10.0)

- Replace `auth` and `authconfig` with `authselect`.
- Replace `timezone --isUtc` with `timezone --utc`. Move NTP settings to `timesource --ntp-server` or `timesource --ntp-disable`.
- In `%packages`, use `--exclude-weakdeps` and `--inst-langs` in place of `--excludeWeakdeps` and `--instLangs`.
- Replace `network --teamslaves` and `--teamconfig` with `--bondslaves` and `--bondopts` when converting teams to bonds. Convert existing `teamd` configurations before upgrading, since `teamd` and `libteam` were removed.
- Remove `logging --level` and the `%anaconda` section, including `pwpolicy`. Use Anaconda configuration or boot arguments for installer settings.

### Kickstart iSCSI device ordering (10.0)

Put `iscsi` before any `ignoredisk` command that references the attached disk so the installer can resolve the disk name.

### NVMe over Fabrics installation targets (10.0)

In Anaconda, open **Installation Destination** and select **NVMe Fabrics Devices** when adding a remote NVMe disk.

### GPT tooling on the boot ISO (10.0-update-2)

Use `parted` for GPT operations from `boot.iso`, where `gdisk` is deprecated. Kickstart workflows can still use `gdisk`.

### `gdisk` removed from the boot ISO (10.1-update-2)

The RHEL 10.1 `boot.iso` no longer includes `gdisk`. Update scripts that run directly from the ISO to use `parted` for GPT operations.

### Anaconda busy partition error (10.0-update-2)

Restart the installation if Anaconda reports `Partition(s) have been written, but we have been unable to inform the kernel of the change.` A storage race can leave partitions busy after Anaconda writes the partition table.

## Desktop package selection and Flatpak authentication

### Firefox and Thunderbird Flatpak defaults (10.2)

Anaconda now preinstalls Firefox and Thunderbird as Flatpaks in environments that select them, including installs from offline media and Satellite. To select the AppStream Firefox RPM in a graphical-server Kickstart, use the following package selection.

```kickstart
%packages
@^graphical-server-environment
-redhat-flatpak-preinstall-firefox
firefox
%end
```

### Firefox Flatpak installation (10.0-update-2)

Authenticate to the Flatpak registry with Podman, then install from the `rhel` remote using the new lowercase ID `org.mozilla.firefox`. To persist the login, copy `$XDG_RUNTIME_DIR/containers/auth.json` to `$HOME/.config/flatpak/oci-auth.json` for the current user or to `/etc/flatpak/oci-auth.json` for the system.

```sh
podman login flatpaks.registry.redhat.io
flatpak install rhel org.mozilla.firefox
```

## Image Builder formats, partitioning, and tools

### Image Builder disk and network defaults (10.0)

Public AWS and KVM disk images omit a separate `/boot` partition. RHEL Image Builder removes `net.ifnames=0` so disk images get predictable interface names, defaults the locale and time zone to `C.UTF-8` and UTC, and supports UEFI by default for AWS images.

### Custom partitioning in image builders (10.0)

RHEL Image Builder blueprints and `bootc-image-builder`'s `config.toml` can define custom mount points and mount options, LVM partitions, and LVM swap. For an Anaconda deployment using the `ostreecontainer` Kickstart command, explicitly allocate a separate `/boot` partition in 10.0.

### Image Builder formats and file sources (10.1)

Use the `wsl` image type for WSL2 or `vagrant-libvirt` for a libvirt Vagrant box with a sudo-enabled `vagrant` account. A blueprint file customization can set `URI` to source a file externally.

### Image Builder CLI and web console (10.1)

Install `cockpit-image-builder` in place of the removed `cockpit-composer` web console plugin. The new `image-builder-cli` package offers a single-command image build as a Technology Preview.

### Bootable container and PXE image creation (10.2)

The web console's Image Builder app and the `image-builder-cli` package can create bootable containers and disk images, and the CLI can create stateless PXE images that run in RAM. The `bootc-image-builder` tool is deprecated and remains supported for the RHEL 10 lifecycle.

## Bootable container provisioning and registry access

### Image-mode registry credentials (10.0)

Configure bootc container pull secrets for an authenticated registry. A `podman login` alone leaves `bootc switch` unable to pull from that registry.

### Bootc image creation and deployment (10.0)

`system-reinstall-bootc` deploys a bootable container on a cloud instance by preparing SSH access and invoking `bootc install to-existing-root`. Custom `bootc` base images built with `bootc-base-imgectl` need an update pipeline to incorporate default base image updates.

### Bootc image build and runtime changes (10.1)

`bootc-image-builder` defaults to local container storage, so pre-load the bootc image in the storage visible to the builder before invoking it. Deployed image-mode systems now support creating directories and symlinks at the root before returning the filesystem to read-only mode.

### Bootc Kickstart command (Technology Preview) (10.2)

The new `bootc` command delegates image provisioning and boot loader setup to bootc. The preview is limited to standard mount layouts on one storage device.

```kickstart
bootc --source-imgref=registry:registry.example.com/os/host:10.2 --target-imgref=registry.example.com/os/host:10.2
```

## Image-mode storage, initialization, and crash dumps

### Discards on encrypted image-mode installations (10.0)

New Anaconda installations using `ostreesetup` or `ostreecontainer` enable discards in LUKS2 metadata for the root device. On an existing installation, use `cryptsetup --allow-discards --persistent refresh <luks-device>` to enable the same behavior.

### Image-mode installation and crash dumps (10.1)

Anaconda now supports image-mode deployment on `s390x` through the `ostreecontainer` Kickstart command. Set `crashkernel=` at build or installation time to enable crash dumps on image-mode installations that omit it by default.

### Database initialization in image mode (10.1)

PostgreSQL, MariaDB, and MySQL packages can fail to initialize after image-mode deployment because their database users or working directories are missing.

### Composefs support and cloud image sizing (10.0-update-2)

`composefs` is fully supported for read-only bootc/OSTree and Podman images. Set the root filesystem size in the image when building from the generic base with composefs enabled, because `cloud-init` can skip growing the overlay-backed root filesystem.

## Staged updates and soft reboots

### Bootc update staging (10.2)

Run `bootc upgrade --download-only` to stage an update that stays inactive across reboots. Run `bootc upgrade --from-downloaded` to select the exact staged update for deployment without checking the registry again.

### Soft reboots (10.1)

A soft reboot restarts userspace and can switch an image-mode system to a staged deployment if one is available. Use a full reboot to apply kernel, kpatch, or firmware initialization changes.
