# Release and platform

## Architecture eligibility and binary compatibility

### i386 and armel upgrade limits (13-known-issues)

Trixie’s i386 packages require SSE2 and are intended for legacy userspace on amd64. Trixie is the last armel release, and its packaged kernels support only the Raspberry Pi 1, Zero and Zero W, so other armel upgrades require a third-party kernel.

### Standalone i386 upgrades (13-whats-new)

Trixie’s in-place upgrade path excludes standalone Bookworm `i386` systems.

### armel installation eligibility (13.0)

Trixie supports `armel` only for upgrades of existing installations.

### 64-bit `time_t` ABI on 32-bit ARM (13-whats-new)

Trixie uses a 64-bit `time_t` ABI on every architecture except `i386`. On `armel` and `armhf`, many libraries kept their SONAME across the ABI change, so rebuild third-party binaries and packages and test them for silent data loss.

### Automatic arm64 control-flow hardening (13-whats-new)

Trixie automatically enables Pointer Authentication (PAC) and Branch Target Identification (BTI) on arm64 hardware that supports them. [Debian PAC and BTI documentation](https://wiki.debian.org/ToolChain/PACBTI)

### ppc64el KVM guest page sizes (13-known-issues)

The default host kernel uses 4 KiB pages, while QEMU tries to expose 64 KiB pages on PowerPC guests. Set `cap-hpt-max-page-size=4096` for guests that support 4 KiB pages, or boot the host using `linux-image-powerpc64le-64k` for guests that require 64 KiB pages.

```sh
kvm -machine pseries,cap-hpt-max-page-size=4096 -m 4G -hda guest.img
```

### Cloud images for PowerPC (13.0-update-2)

For `ppc64el` deployments, use the generic OpenStack, PlainVM, or NoCloud images. Debian publishes the GenericCloud variant for `amd64` and `arm64`.

## Support and distribution metadata

### Debian 13 support deadlines (13.0)

Full Debian support ends on August 9, 2028. Long Term Support covers fewer architectures and runs through June 30, 2030. [Debian LTS](https://wiki.debian.org/LTS)

### Bookworm transitions to Long Term Support (12.15)

Debian 12.15 is Bookworm's final point release and ends support from the Debian Release, Security, and Backports teams. Debian Long Term Support covers some architectures through June 30, 2028.

### Ubuntu 26.10 in distro-info-data (13.5)

The updated `distro-info-data` includes Ubuntu 26.10 (Stonking Stingray), making the release available to tools that read Debian’s distribution metadata.

## Installer, rescue, and netboot deployment

### Netboot installer packages (13.0)

The initial 13.0 release lacks updated `debian-installer-netboot-images` packages such as `debian-installer-13-netboot-amd64`. If you deploy netboot files from these packages, check `trixie-updates` for the corrected versions. [Trixie errata](https://www.debian.org/releases/trixie/errata)

### Installer and netboot kernel ABI

| Attribution | Kernel ABI | Installer / netboot change |
| --- | --- | --- |
| 13.1 | `6.12.43+deb13` | Installer moves to this ABI; netboot images rebuilt. |
| 13.2 | `6.12.57+deb13` | Installer and netboot images move to this ABI. |
| 13.3 | `6.12.63+deb13` | Installer uses this ABI; netboot images rebuilt. |
| 13.4 | `6.12.73+deb13` | Installer moves to this ABI; netboot images rebuilt against updated packages. |
| 13.5 | `6.12.86+deb13` | Installer uses this ABI; netboot images rebuilt. |
| 12.15 | `6.1.0-50` | Bookworm installer rebuilt. |
| 13.6 | `6.12.94+deb13` | Installer rebuilt. |
| 2026-11-debian-release-notes | `6.12.117+deb13` | Debian 13.8 installer moves to this ABI; netboot images rebuilt. |

When refreshing a netboot deployment, update the installer kernel and initrd together from the same image (13.1). Refresh the kernel and initrd together from the updated netboot image (13.5).

### HTTP Boot for installer and live images (13-whats-new)

Supported UEFI and U-Boot firmware can boot the Debian Installer and Debian Live images over HTTP. On TianoCore, open **Device Manager → Network Device List**, select the interface, then open **HTTP Boot Configuration** and enter the full URL to the Debian ISO.

### Btrfs subvolume rescue (13.0-update-2)

Debian Installer rescue mode now has limited support for rescuing Debian installations on Btrfs subvolumes.

### Partition size units (13.0-update-2)

The Debian Installer now defaults to GB when entering partition sizes. The previous default was MB.

### APT sources for installation media (13.0-update-2)

The installer disables APT `cdrom:` sources when the installation medium is a USB stick, SD card, or ISO file, because APT cannot use those sources after installation.

### Secure Boot with systemd-boot (13.0-update-2)

The Debian Installer now supports Secure Boot with `systemd-boot`.

### Debian Edu installer profile selection (2026-11-debian-release-notes)

`debian-edu-install` no longer selects `LTSP-Server` unconditionally. Check profile selection when automating LTSP installations.

## Firmware and boot integration

### Asahi boot updates (13.2)

`asahi-scripts` now explicitly includes `apple_nvmem_spmi` in the initramfs. Its `update-m1n1` command is idempotent and can be rerun after an interrupted update.

### USB storage boot on StarFive boards (13.5)

`initramfs-tools` now includes the Cadence driver in the initramfs so boards with a StarFive SoC can boot from USB storage.

### Lowercase cpio headers in unmkinitramfs (13.5)

`unmkinitramfs` now accepts lowercase hexadecimal digits in cpio headers, allowing it to unpack initramfs images produced by tools that write those headers.

### GRUB detection of ZFS roots (13.4)

GRUB restores identification of ZFS root filesystems. The fix is also in the signed EFI packages for amd64, arm64, and i386.

### Secure Boot database updates with fwupd (12.15)

Bookworm's `fwupd` 2.0.20 can update UEFI Secure Boot CA, KEK, and DBX databases. The 2013 UEFI Secure Boot CA used to sign bootloaders has expired.

### Secure Boot shim and the 2023 UEFI CA (13.6-update-2)

`shim-signed` supports the 2023 Microsoft UEFI CA and checks for likely boot problems before installation, and `shim` sets the SBAT revocation level to `2025021800`. Apply the system manufacturer’s Secure Boot CA, KEK, and DBX updates to prepare for the certificate transition. [Secure Boot CA update guidance](https://wiki.debian.org/SecureBoot/CAChanges#What_should_I_do.3F)

### GRUB Secure Boot generation (2026-11-debian-release-notes)

The GRUB update raises the SBAT generation, including in the signed EFI packages for amd64, arm64, and i386. The generation identifies which GRUB builds are affected by Secure Boot revocations.

### Runtime UEFI variable writes (2026-11-debian-release-notes)

`efivar` adds support for the UEFI `SetVariable` runtime service, which writes firmware variables.

### ThinkPad X280 Thunderbolt firmware (13.5)

The updated `fwupd` fixes firmware deployment for the ThinkPad X280’s Thunderbolt controller.

### ckb-next firmware verification (13.4)

`ckb-next` now verifies firmware updates cryptographically.
