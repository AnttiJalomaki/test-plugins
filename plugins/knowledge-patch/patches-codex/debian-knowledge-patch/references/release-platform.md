# Release and platform

## Support lifecycles and security coverage

### Debian 13 support deadlines (13.0)

Full Debian support ends on August 9, 2028. Long Term Support covers fewer architectures and runs through June 30, 2030. [Debian LTS](https://wiki.debian.org/LTS)

### Bookworm transitions to Long Term Support (12.15)

Debian 12.15 is Bookworm's final point release and ends support from the Debian Release, Security, and Backports teams. Debian Long Term Support covers some architectures through June 30, 2028.

### Browser engine security coverage (13-known-issues)

Debian’s security coverage excludes applications using `qtwebengine-opensource-src` or `qt6-webengine`. Chromium receives six months of security support once Trixie becomes oldstable.

### Package security support (13.3)

Debian now classifies `hdf5` and `zabbix` as receiving limited security support and `wpewebkit` as unsupported.

## Architecture eligibility and ABI changes

### i386 and armel eligibility

Trixie’s i386 packages require SSE2 and are intended for legacy userspace on
amd64. Trixie is the last armel release, and its packaged kernels support only
the Raspberry Pi 1, Zero and Zero W, so other armel upgrades require a
third-party kernel. (13-known-issues)

Trixie’s in-place upgrade path excludes standalone Bookworm `i386` systems.
(13-whats-new)

Trixie supports `armel` only for upgrades of existing installations. (13.0)

### 64-bit `time_t` ABI on 32-bit ARM (13-whats-new)

Trixie uses a 64-bit `time_t` ABI on every architecture except `i386`. On `armel` and `armhf`, many libraries kept their SONAME across the ABI change, so rebuild third-party binaries and packages and test them for silent data loss.

### Automatic arm64 control-flow hardening (13-whats-new)

Trixie automatically enables Pointer Authentication (PAC) and Branch Target Identification (BTI) on arm64 hardware that supports them. [Debian PAC and BTI documentation](https://wiki.debian.org/ToolChain/PACBTI)

## Installer boot, rescue, and media behavior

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

### Netboot installer packages (13.0)

The initial 13.0 release lacks updated `debian-installer-netboot-images` packages such as `debian-installer-13-netboot-amd64`. If you deploy netboot files from these packages, check `trixie-updates` for the corrected versions. [Trixie errata](https://www.debian.org/releases/trixie/errata)

### Installer and netboot kernel ABI

| Batch | Installer kernel ABI | Installer and netboot behavior |
| --- | --- | --- |
| 12.15 | `6.1.0-50` | The Debian Installer was rebuilt with this Linux kernel ABI. |
| 13.1 | `6.12.43+deb13` | The installer moves to this ABI; netboot images were rebuilt. When refreshing a netboot deployment, update the installer kernel and initrd together from the same image. |
| 13.2 | `6.12.57+deb13` | The installer and its netboot images move to this ABI. |
| 13.3 | `6.12.63+deb13` | The installer uses this ABI; netboot images were rebuilt for the point release. |
| 13.4 | `6.12.73+deb13` | The installer moves to this ABI; netboot images are rebuilt against the updated packages. |
| 13.5 | `6.12.86+deb13` | The installer uses this ABI; netboot images are rebuilt. Refresh the kernel and initrd together from the updated netboot image. |
| 13.6 | `6.12.94+deb13` | The Debian Installer was rebuilt with this Linux kernel ABI. |
| 2026-11-debian-release-notes | `6.12.117+deb13` | Debian 13.8 moves the installer to this ABI and rebuilds the netboot images for the point release. |

## Cloud images and PowerPC guests

### Cloud images for PowerPC (13.0-update-2)

For `ppc64el` deployments, use the generic OpenStack, PlainVM, or NoCloud images. Debian publishes the GenericCloud variant for `amd64` and `arm64`.

### ppc64el KVM guest page sizes (13-known-issues)

The default host kernel uses 4 KiB pages, while QEMU tries to expose 64 KiB pages on PowerPC guests. Set `cap-hpt-max-page-size=4096` for guests that support 4 KiB pages, or boot the host using `linux-image-powerpc64le-64k` for guests that require 64 KiB pages.

```sh
kvm -machine pseries,cap-hpt-max-page-size=4096 -m 4G -hda guest.img
```

## Debian Edu deployment

### Debian Edu configuration defaults (13.2)

`debian-edu-config` uses `SERVER_ADDRESS` in its `RewriteRule` in place of a hard-coded `www`. Its default `bundlesequence` drops the desktop bundle.

### Debian Edu installer profile selection (2026-11-debian-release-notes)

`debian-edu-install` no longer selects `LTSP-Server` unconditionally. Check profile selection when automating LTSP installations.
