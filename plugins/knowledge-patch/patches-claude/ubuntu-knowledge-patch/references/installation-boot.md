# Installation, Boot, Filesystems, and Recovery

## Installation media, sizing, and dual boot

### Desktop and Server installation sizing (Ubuntu 26.04)

For a comfortable Desktop installation, plan for a dual-core processor running at 2 GHz or faster, 6 GB of RAM, and 25 GB of free storage. Xubuntu and Lubuntu can run with 2 GB of RAM, and Ubuntu Server requirements start at 1.5 GB of RAM and 4 GB of storage, depending on the deployment.

### 64 KiB-page arm64 installation media (Ubuntu 24.10)

Use the `arm64+largemem` ISO for an Ubuntu installation with a 64 KiB-page kernel.

### Desktop dual boot with BitLocker (Ubuntu 25.04)

The installer can install alongside BitLocker-protected Windows if there is enough unallocated space or a sufficiently large resizable partition. Encrypted Ubuntu installations and other advanced storage options are available for dual boot.

## Autoinstall and initial network configuration

### Local autoinstall imports on Desktop (Ubuntu 24.10)

The Desktop installer accepts a local file path when importing an autoinstall configuration.

### Offline server autoinstall (Ubuntu 24.10)

To continue installing from local media when the APT mirror is inaccessible, set this in the autoinstall configuration.

```yaml
apt:
  fallback: offline-install
```

### Boot waits on unconfigured server interfaces (Ubuntu 24.10)

The server installer assumes DHCPv4 for interfaces left unconfigured. If an unused interface delays boot, remove it from `/etc/netplan/50-cloud-init.conf` or mark it `optional: true`. Edits persist on systems installed from ISO because cloud-init is disabled there.

## TPM-backed encryption and bootloader compatibility

### TPM-backed Desktop encryption hardware requirements (Ubuntu 24.10)

Disable Absolute (Computrace) in firmware before installing with TPM-backed full-disk encryption to avoid a boot failure. The required kernel snap can lack modules such as `vmd`, so configurations that depend on NVMe RAID may require disabling RAID in firmware before installation.

### TPM-backed disk encryption recovery (Ubuntu 25.10)

The installer supports passphrases for TPM-backed full-disk encryption. Use Security Center to manage the recovery key, including regenerating it.

### TPM-backed disk encryption requirements (2026-12-ubuntu-documentation)

Ubuntu Desktop 26.10 and 26.04.1 can install with TPM-backed full-disk encryption on hardware without a hardware root of trust if the TPM-backed key also has a PIN or passphrase. At the 26.10 release, systems using TPM-backed encryption could not upgrade from 26.04 LTS. [Hardware requirements](https://ubuntu.com/desktop/docs/en/latest/reference/hardware-backed-disk-encryption-requirements/)

### TPM-backed encrypted autoinstall (2026-12-ubuntu-documentation)

Subiquity 26.10 adds the `accepted-errors` directive for TPM-backed encryption and recognizes the `no-hardware-root-of-trust` error kind. The `running-in-vm` exception can currently fail with an installer error. [Subiquity release notes](https://github.com/canonical/subiquity/releases/tag/26.10) · [Virtual machine issue](https://bugs.launchpad.net/bugs/2170594)

### GRUB configuration on TPM-encrypted systems (2026-12-ubuntu-documentation)

On systems with TPM-backed full-disk encryption, `snapd` manages boot configuration. Running `update-grub` after conventional GRUB customizations can leave the system unbootable. [Boot issue](https://bugs.launchpad.net/bugs/2157702)

### Boot partition compatibility for signed GRUB (2026-12-ubuntu-documentation)

Subiquity applies new `/boot` requirements ahead of signed GRUB. Review existing installations with encrypted `/boot`, RAID-5/6, Apple partition tables, or Btrfs, HFS+, XFS, or ZFS filesystems for `/boot` before future release upgrades, because the bootloader is expected to drop support for these layouts. [Upgrade issue](https://bugs.launchpad.net/bugs/2170211)

## Boot services, storage, and firmware

### systemd boot and package defaults (Ubuntu 24.10)

systemd 256.5 requires cgroup v2 by default. For a legacy or hybrid cgroup hierarchy, the kernel command-line override is `SYSTEMD_CGROUP_ENABLE_LEGACY_FORCE=1`.
`tmp.mount` now makes `/tmp` a tmpfs by default, and tools such as `systemd-cryptenroll` and `systemd-veritysetup` require the separate, suggested `systemd-cryptsetup` package.

### Desktop initramfs generator (Ubuntu 25.10)

Ubuntu Desktop defaults to Dracut. Ubuntu Server and Raspberry Pi Desktop images continue to use `initramfs-tools`, which remains available for switching back on Desktop.

### RAID boot package changes (Ubuntu 24.10)

`kpartx` now provides the functionality formerly shipped in `kpartx-boot`. The `dmraid` package has been removed, so plan a migration if boot or storage assembly depends on it.

### NVMe over TCP installation (Ubuntu 25.10)

The installer can leave a system unbootable when installing to remote NVMe using firmware NVMe over TCP. Apply the documented autoinstall workaround or correct the target configuration before its first reboot. [Installer issue and workarounds](https://bugs.launchpad.net/bugs/2127072)

### U-Boot installer prerequisite (Ubuntu 25.04)

Update U-Boot to the Plucky version before installing on a U-Boot system. The installer skips the flash-kernel and GRUB update steps, so the first boot uses the device tree from the installed U-Boot.

## Network boot

### iPXE boot packages (Ubuntu 25.10)

For GRUB boot on physical hosts, install `grub-ipxe` and use `ipxe.efi` for UEFI or `ipxe.lkrn` for x86 BIOS. On x86-64 QEMU guests with UEFI, the `ipxe-qemu` ROMs supply only network drivers, so chainload `ipxe.efi` from the `ipxe` package to run iPXE scripts.

### iPXE boot changes (2026-12-ubuntu-documentation)

iPXE 2.0 supports UEFI Secure Boot and can download and execute `autoexec.ipxe`. It also adds support for RISC-V and LoongArch64.
