# Installation, Boot, Filesystems, and Recovery

## Installation media and configuration

### Desktop and Server hardware requirements
Version boundary: Changed in 26.04

For comfortable use, Ubuntu Desktop requires a 2 GHz dual-core processor or better, at least 6 GB of RAM, and 25 GB of free storage. Ubuntu Server requirements vary by use case and start as low as 1.5 GB of RAM and 4 GB of storage.

Source: <https://documentation.ubuntu.com/release-notes/26.04/>

### arm64 installation media with 64 KiB pages
Version boundary: Added in Ubuntu 24.10

The `arm64+largemem` ISO includes a kernel with a 64 KiB page size. Larger pages can increase throughput at the cost of increased memory use, making the ISO better suited to servers with ample memory.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Offline server autoinstall fallback
Version boundary: unversioned, documented as of 2024-10-10

If the package mirror is inaccessible and completing the server installation offline is acceptable, set this in the autoinstall configuration.

```yaml
apt:
  fallback: offline-install
```

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Unconfigured interfaces delay server boot
Version boundary: unversioned, documented as of 2024-10-10

The server installer assumes `dhcp4` for interfaces left unconfigured, so boot can wait several minutes if they fail to get a lease. Remove unused interfaces from `/etc/netplan/50-cloud-init.conf` or mark them `optional: true`, which persists on ISO-installed systems because cloud-init is disabled there.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Local autoinstall imports on Desktop
Version boundary: Added in Ubuntu 24.10

The Desktop installer accepts a local file path when importing an autoinstall configuration.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Desktop dual boot with BitLocker
Version boundary: Added in Ubuntu 25.04

The Desktop installer can install Ubuntu alongside BitLocker partitions when there is enough unallocated space or a sufficiently large, resizable partition. Encrypted Ubuntu installations and other advanced options are also available when setting up dual boot.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Snapdragon X2 Elite installer keyboard
Version boundary: unversioned, documented as of 2026-12-20

On some Snapdragon X2 Elite systems, the built-in keyboard can fail in the live installer. Install with an external USB keyboard connected if affected.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Disk encryption and recovery

### Separate `systemd-cryptsetup` package
Version boundary: Changed in Ubuntu 24.10

`systemd-cryptsetup`, `systemd-cryptenroll`, and `systemd-veritysetup` move into the `systemd-cryptsetup` package. The main `systemd` package lists it under `Suggests`, so systems that use these tools need to install suggested packages or install `systemd-cryptsetup` explicitly.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### TPM-backed disk encryption management
Version boundary: Added in Ubuntu 25.10

TPM-backed disk encryption supports setting and managing passphrases and regenerating the recovery key. You can manage the recovery key in Security Center.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### TPM-backed encryption on more hardware
Version boundary: Added in Ubuntu 26.10, also backported to Ubuntu Desktop 26.04.1

You can install with TPM-backed full-disk encryption on a machine without a hardware root of trust, provided you set a PIN or passphrase on the TPM-backed key.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### TPM-backed encryption in autoinstall
Version boundary: Added in Subiquity 26.10

TPM-backed encryption autoinstalls can use the `accepted-errors` directive. Subiquity recognizes the `no-hardware-root-of-trust` error kind from `snapd`. In virtual machines, accepting `running-in-vm` may still result in an installer error. A fix is in progress.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Release upgrades with TPM-backed encryption
Version boundary: unversioned, documented as of 2026-12-20

At the 26.10 release, systems using TPM-backed full-disk encryption cannot upgrade from Ubuntu 26.04 LTS to 26.10. Support is anticipated during the 26.10 lifecycle.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### GRUB customization with TPM-backed encryption
Version boundary: unversioned, documented as of 2026-12-20

On systems using TPM-backed full-disk encryption, `snapd` manages the boot configuration. Running `update-grub` after conventional GRUB customizations might leave the system unable to boot. A fix is in progress.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Boot storage and firmware

### RAID boot package removals
Version boundary: Removed in Ubuntu 24.10

`kpartx` now provides the boot functionality previously packaged as `kpartx-boot`. Ubuntu also removes `dmraid`, for which `mdadm` is a possible alternative.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### U-Boot before server installation
Version boundary: unversioned, documented as of 2025-04-17

On systems that boot via U-Boot, you should update U-Boot to the Plucky version before installation. Subiquity does not run `flash-kernel` and `grub-update` during installation, so the first boot uses the device tree from U-Boot.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### iPXE boot files and UEFI chainloading
Version boundary: unversioned, documented as of 2025-10-09

For physical boot through GRUB, install `grub-ipxe` and point the boot configuration at `ipxe.efi` for UEFI or `ipxe.lkrn` for x86 BIOS. The UEFI ROMs in `ipxe-qemu` supply network drivers only, so to run iPXE scripts in an x86-64 QEMU UEFI guest, chainload `ipxe.efi` from the `ipxe` package.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Raspberry Pi boot partition and firmware
Version boundary: Changed in Ubuntu 25.10

The new boot partition layout tests newly written boot assets before committing them as known good, and it requires Raspberry Pi 4 boot firmware dated 2022-11-25 or later. Run `sudo rpi-eeprom-update` to check the date, and if it is older, run `sudo rpi-eeprom-update -a` from Ubuntu 24.04 or later and reboot.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### NVMe over TCP firmware installation
Version boundary: unversioned, documented as of 2025-10-09

Installing to a remote NVMe drive via NVMe over TCP firmware support can leave the system unbootable. Use an autoinstall directive or adjust the installed system before reboot to work around the issue (LP #2127072).

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Boot storage requirements
Version boundary: Changed in Subiquity 26.10

Subiquity adds `/boot` storage requirements in preparation for signed GRUB. A future release will drop bootloader support for configurations including encrypted `/boot`, RAID-5/6, Apple partition tables, and Btrfs, HFS+, XFS, and ZFS filesystems. Upgrader checks to block unsafe upgrades are still in development.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### iPXE boot capabilities
Version boundary: Added in Ubuntu 26.10 with iPXE 2.0.0

iPXE supports UEFI Secure Boot and can download and boot `autoexec.ipxe`. It also supports RISC-V and LoongArch64.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Boot and system services

### systemd boot and temporary filesystem defaults
Version boundary: Changed in Ubuntu 24.10

systemd 256.5 refuses to boot with legacy or hybrid cgroup v1 hierarchies unless `SYSTEMD_CGROUP_ENABLE_LEGACY_FORCE=1` is set on the kernel command line. Ubuntu also ships the upstream `tmp.mount` by default, which makes `/tmp` a `tmpfs`.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Dracut on Ubuntu Desktop
Version boundary: Changed in Ubuntu 25.10

Ubuntu Desktop defaults to Dracut, which uses systemd in the initial ramdisk and supports Bluetooth and NVMe over Fabrics. Ubuntu Server and Raspberry Pi Desktop continue to use `initramfs-tools`, which remains supported and can still be selected on Desktop.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### D-Bus implementation
Version boundary: Changed in Ubuntu 26.10

`dbus-broker` replaces `dbus-daemon` as the default implementation for both the system bus and each user’s session bus.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### System V init script generation
Version boundary: Removed in Ubuntu 26.10

`systemd-sysv-generator` no longer generates systemd services from `/etc/init.d` scripts at runtime. Ubuntu Archive packages that depended on it now ship systemd services or were removed if they were no longer maintained.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Kernel crash dumps

### Kernel crash dump default
Version boundary: Changed in Ubuntu 24.10

Desktop and Server installations now enable kernel crash dumps by default.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### s390x kdump-tools release upgrade
Version boundary: Changed in Ubuntu 25.10

An Ubuntu Server upgrade from 25.04 to 25.10 on s390x may report an error processing `kdump-tools`. You can complete the upgrade, then you need to reboot the system manually.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>
