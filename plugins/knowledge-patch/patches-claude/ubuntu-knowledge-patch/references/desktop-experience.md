# Desktop Experience and Graphics

## Desktop features and sign-in

### GNOME 50 on Ubuntu Desktop
Version boundary: Changed in 26.04

Ubuntu Desktop ships GNOME 50.

Source: <https://discourse.ubuntu.com/t/ubuntu-26-04-resolute-raccoon-lts-released/80833>

### Myna speech-to-text preview
Version boundary: Added in Ubuntu 26.10

Myna is an early Ubuntu Desktop preview that runs transcription locally. It is not preinstalled. Hold a configurable key to dictate into the focused app.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### GNOME Remote Desktop authentication
Version boundary: Added in Ubuntu 26.10 with GNOME 51

Remote Desktop supports remote smartcards and Kerberos authentication. Remote Login can also use SSH servers that use socket activation.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Fingerprint sign-in
Version boundary: Removed in Ubuntu 26.10 with GNOME 51

You must enter a password at the desktop login screen. After signing in, you can still unlock the screen with a fingerprint.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Initial setup and Ubuntu Insights

### Ubuntu Insights in initial setup
Version boundary: Changed in Ubuntu 25.10

GNOME Initial Setup integrates Ubuntu Insights in place of Ubuntu Report, and Insights can collect metrics periodically on an opt-in basis. Consent given to Ubuntu Report does not carry over.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### System-wide Ubuntu Insights opt-out
Version boundary: Added in Ubuntu 26.10

A system-wide opt-out causes Ubuntu Insights to treat individual opt-ins as opt-outs for system report collection. Users with sufficient permissions can set it in Settings or through the Ubuntu Insights CLI.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Raspberry Pi Desktop images

### Raspberry Pi Desktop provisioning
Version boundary: Changed in Ubuntu 25.04

Raspberry Pi Desktop images use `gnome-initial-setup` for first-boot setup. These images now support cloud-init for initial user creation, package installation, and other customization.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Raspberry Pi Desktop package seed
Version boundary: Changed in Ubuntu 25.10

New Raspberry Pi Desktop images use the `desktop-minimal` seed, while existing installations retain their applications on upgrade because `ubuntu-desktop` remains manually installed. Before running the removal command below, mark any applications you want to keep as manually installed with APT.

```sh
sudo apt purge ubuntu-desktop --autoremove
```

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Raspberry Pi Desktop swap provisioning
Version boundary: Changed in Ubuntu 25.10

Cloud-init creates the Desktop swap file. To customize its size, edit `user-data` on the boot partition before the first boot.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

## Graphics drivers and ROCm

### NVIDIA drivers on offline Desktop installs
Version boundary: unversioned, documented as of 2025-10-09

When you select the NVIDIA driver option during an offline install, the installer installs Nouveau. Install online or update the drivers after installation.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### NVIDIA 615 upgrade and GPU support
Version boundary: Changed in Ubuntu 26.10

Transitional packages move NVIDIA 595 and 610 users to 615, including server variants and both DKMS and prebuilt modules. The 615 series ships only open kernel modules and supports Turing and newer GPUs. `nvidia-driver-615` and `nvidia-driver-615-server` pull in their `-open` counterparts. The 580 series still offers both open and proprietary kernel modules.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### ROCm compiler, targets, and ABI
Version boundary: Changed in Ubuntu 26.10 with ROCm 10.0

Ubuntu Universe builds ROCm with the AMD LLVM fork from `llvm-toolchain-rocm`, which ships `clang-rocm`, `lld-rocm`, and `hipcc-rocm`. The `gfx10-3-generic` and `gfx11-generic` builds extend support to additional RDNA 2 and RDNA 3/3.5 GPUs and APUs, and `gfx950` adds Instinct MI350 support. Rebuild software that uses AMD SMI for the new `libamd_smi.so.27` SONAME. rocSPARSE removes `rocsparse_indextype_u16`.

Use `sudo apt install rocm` for the whole stack or `sudo apt install rocm-dev` for development libraries and headers only.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Application installation

### Flatpak application installation
Version boundary: unversioned, documented as of 2026-12-21

The Ubuntu 25.10 release notes report that missing or incorrect AppArmor rules in the `fusermount3` profile cause Flatpak application installs to fail (LP #2122161).

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>
