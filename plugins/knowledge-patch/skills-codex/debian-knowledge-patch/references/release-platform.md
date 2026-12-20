# Release and platform

## Release support

### Bookworm transitions to Long Term Support
Version boundary: Changed in Debian 12.15

Bookworm's final point release ends support from the Debian Release Team, Debian Security Team, and Debian Backports. The Debian Long Term Support team continues to cover some architectures through June 30, 2028.

Source: <https://www.debian.org/News/2026/2026071102.en.html>

### Debian 13 support deadlines
Version boundary: Added in Debian 13.0

Debian 13 has full Debian support until August 9, 2028, followed by Long Term Support (LTS) until June 30, 2030. LTS covers fewer architectures.

Source: <https://www.debian.org/releases/trixie/>

## Architecture compatibility and images

### armel upgrade eligibility
Version boundary: Changed in Debian 13 (trixie)

Trixie is the last armel release and provides no armel installer. Existing systems can upgrade with the packaged kernel on a Raspberry Pi 1, Zero or Zero W, or with a third-party kernel.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Automatic PAC and BTI on arm64
Version boundary: Added in Debian 13 (trixie)

On arm64, Debian enables Pointer Authentication (PAC) and Branch Target Identification (BTI) automatically on hardware that supports them.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### 64-bit time_t ABI on 32-bit ARM
Version boundary: Changed in Debian 13 (trixie)

On `armel` and `armhf`, many libraries have a new 64-bit `time_t` ABI under the same SONAME, so third-party software and packages need to be rebuilt and checked for possible silent data loss.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Cloud images for ppc64el
Version boundary: unversioned, documented as of 2025-08-09

Debian publishes Trixie images for `ppc64el` in the OpenStack (generic), PlainVM and NoCloud variants.

Source: <https://www.debian.org/News/2025/20250809>

### ppc64el KVM guest page sizes
Version boundary: Changed in Debian 13 (trixie)

On ppc64el, QEMU’s default 64 KiB guest-page setting fails with KVM on Trixie’s default kernel. Set `cap-hpt-max-page-size=4096` for guests that can use 4 KiB pages, or install `linux-image-powerpc64le-64k` on the host if the guest requires 64 KiB.

```sh
kvm -machine pseries,cap-hpt-max-page-size=4096 -m 4G -hda guest.img
```

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

## Installation and rescue

### HTTP Boot for installer and live images
Version boundary: Added in Debian 13 (trixie)

The Debian Installer and Debian Live images can boot over HTTP on supported UEFI or U-Boot firmware. In TianoCore, open **Device Manager → Network Device List**, select the interface, then open **HTTP Boot Configuration** and enter the full URL of the Debian ISO.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Btrfs subvolume rescue
Version boundary: Added in Debian 13.0

The Debian Installer has initial, restricted rescue support for Debian installations on a Btrfs subvolume.

Source: <https://www.debian.org/News/2025/20250809>

### Installer partition size units
Version boundary: Changed in Debian 13.0

The Debian Installer changes the default partitioning unit from MB to GB.

Source: <https://www.debian.org/News/2025/20250809>

### APT sources for installation media
Version boundary: Changed in Debian 13.0

The Debian Installer disables APT `cdrom:` sources when the installation medium is anything other than a real CD, including USB sticks, SD cards and ISO files. APT cannot use those sources after installation.

Source: <https://www.debian.org/News/2025/20250809>

### Debian Edu installer profile selection
Version boundary: Changed in Debian 13.8

`debian-edu-install` corrects its network-card count and no longer selects `LTSP-Server` unconditionally.

Source: <https://www.debian.org/News/2026/20261121>

## Installer and netboot kernel ABIs

### Installer kernel ABI
Version boundary: Changed in Debian 12.15

The Debian installer was rebuilt with Linux kernel ABI `6.1.0-50`.

Source: <https://www.debian.org/News/2026/2026071102.en.html>

### Initial netboot installer packages
Version boundary: Changed in Debian 13.0

The initial Trixie release lacked updated `debian-installer-netboot-images` packages such as `debian-installer-13-netboot-amd64`. Debian said it would publish the updated packages through `trixie-updates` as soon as possible after 13.0.

Source: <https://www.debian.org/releases/stable/errata>

### Installer kernel ABI and netboot images
Version boundary: Changed in Debian 13.1

The Debian Installer uses Linux kernel ABI `6.12.43+deb13`. The `debian-installer-netboot-images` packages were also rebuilt for the point release.

Source: <https://www.debian.org/News/2025/20250906>

### Installer and netboot kernel ABI
Version boundary: Changed in Debian 13.2

The Debian Installer and the rebuilt `debian-installer-netboot-images` packages use Linux kernel ABI `6.12.57+deb13`.

Source: <https://www.debian.org/News/2025/20251115>

### Installer and netboot images
Version boundary: Changed in Debian 13.3

The Debian Installer uses Linux kernel ABI `6.12.63+deb13`. The `debian-installer-netboot-images` packages were also rebuilt for the point release.

Source: <https://www.debian.org/News/2026/20260110>

### Installer kernel ABI and netboot images
Version boundary: Changed in Debian 13.4

The Debian Installer uses Linux kernel ABI `6.12.73+deb13`. Debian also rebuilt the `debian-installer-netboot-images` packages for this point release.

Source: <https://www.debian.org/News/2026/20260314>

### Installer kernel ABI and netboot images
Version boundary: Changed in Debian 13.5

The Debian Installer uses Linux kernel ABI `6.12.86+deb13`. The `debian-installer-netboot-images` packages were rebuilt against `proposed-updates`.

Source: <https://www.debian.org/News/2026/20260516>

### Installer kernel ABI
Version boundary: Changed in Debian 13.6

The Debian Installer was rebuilt with Linux kernel ABI `6.12.94+deb13`.

Source: <https://www.debian.org/News/2026/20260711.en.html>

### Installer kernel ABI and netboot images
Version boundary: Changed in Debian 13.8

The Debian installer uses Linux ABI `6.12.117+deb13`. The netboot images were rebuilt against `proposed-updates` for this point release.

Source: <https://www.debian.org/News/2026/20261121>

## Secure Boot, EFI, and GRUB

### Secure Boot database updates with `fwupd`
Version boundary: Added in Debian 12.15

`fwupd` 2.0.20 can update the Secure Boot CA, KEK, and DBX databases. The 2013 UEFI Secure Boot CA used to sign bootloaders has expired.

Source: <https://www.debian.org/News/2026/2026071102.en.html>

### Secure Boot with systemd-boot
Version boundary: Added in Debian 13.0

The Debian Installer now supports Secure Boot with `systemd-boot`.

Source: <https://www.debian.org/News/2025/20250809>

### Secure Boot shim compatibility and revocation level
Version boundary: Changed in Debian 13.6

`shim-signed` supports the 2023 Microsoft UEFI CA and checks for likely boot problems before installation. `shim` sets its SBAT revocation level to `2025021800`.

Source: <https://www.debian.org/News/2026/20260711>

### GRUB detection of ZFS roots
Version boundary: Changed in Debian 13.4

Debian fixes ZFS root detection in `grub2` and the signed GRUB EFI packages for amd64, arm64, and IA32.

Source: <https://www.debian.org/News/2026/20260314>

### GRUB SBAT revision
Version boundary: Changed in Debian 13.8

`grub2` and the signed EFI GRUB packages for amd64, arm64, and ia32 carry a higher SBAT revision.

Source: <https://www.debian.org/News/2026/20261121>

### EFI variable writes at runtime
Version boundary: Added in Debian 13.8

`efivar` supports the UEFI `SetVariable` runtime service.

Source: <https://www.debian.org/News/2026/20261121>

## Firmware and boot media

### ckb-next firmware update verification
Version boundary: Changed in Debian 13.4

`ckb-next` cryptographically verifies firmware updates.

Source: <https://www.debian.org/News/2026/20260314>

### X280 Thunderbolt firmware deployment
Version boundary: Changed in Debian 13.5

`fwupd` can now deploy Thunderbolt controller updates on the X280.

Source: <https://www.debian.org/News/2026/20260516>

### USB storage boot on StarFive boards
Version boundary: Changed in Debian 13.5

`initramfs-tools` includes the Cadence driver so boards using StarFive SoCs can boot from USB storage.

Source: <https://www.debian.org/News/2026/20260516>

### Lowercase cpio headers in unmkinitramfs
Version boundary: Changed in Debian 13.5

`unmkinitramfs` accepts lowercase hexadecimal digits in cpio headers, allowing it to unpack initramfs images produced by tools that write those headers.

Source: <https://www.debian.org/News/2026/20260516>
