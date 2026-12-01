# Desktop Experience and Graphics

## GNOME sessions, terminal selection, and remote access

### GNOME 50 desktop baseline (Ubuntu 26.04)

Ubuntu 26.04 LTS Desktop ships GNOME 50 on Wayland.

### Desktop terminal selection (Ubuntu 25.04)

`xdg-terminal-exec` is installed by default and lets users select the terminal used by Ctrl+Alt+T and by desktop entries for terminal applications.

### GNOME remote access

GNOME 51 Remote Desktop supports remote smartcards and Kerberos authentication. Remote Login supports SSH servers using socket activation.

### GNOME 51 sign-in and Wi-Fi compatibility

Use a password for initial GNOME sign-in. Fingerprint authentication is limited to unlocking an existing session, and GNOME Settings drops support for joining WEP networks.

### Default D-Bus implementation

Ubuntu 26.10 uses `dbus-broker` for both the system bus and per-user session buses.

## Ubuntu Insights consent and system opt-out

### Ubuntu Insights consent (Ubuntu 25.10)

Ubuntu Insights replaces Ubuntu Report in GNOME Initial Setup and collects metrics periodically after opt-in. Users who consented to Ubuntu Report must opt in again to share metrics through Ubuntu Insights.

### System-wide Ubuntu Insights opt-out

Set the system-level opt-out in Settings or through the Ubuntu Insights CLI with sufficient privileges. It overrides individual opt-ins to system report collection.

## Local speech-to-text preview

### Local dictation with Myna

Myna is an optional technology preview for local speech-to-text on Ubuntu Desktop. Hold its configurable push-to-talk key to dictate into the focused app. [Myna preview](https://ubuntu.com/blog/myna-speech-to-text-technology-preview-available)

## Video acceleration and NVIDIA drivers

### Desktop video acceleration (Ubuntu 25.04)

`libva` moved to Main, and selecting third-party drivers during installation enables VA-API support. On an existing installation, install the driver metapackage with `sudo apt install va-driver-all`.

### NVIDIA driver branch migration

The 595 and 610 driver series, including server variants, upgrade to 615 through transitional DKMS and prebuilt module packages. The 615 series requires Turing or newer GPUs and ships the open kernel modules via `nvidia-driver-615-open` and `nvidia-driver-615-server-open`, while the 580 series offers both module variants.

## ROCm installation and application compatibility

### ROCm install and ABI changes

Install the full ROCm 10 stack with `sudo apt install rocm` or the development libraries and headers with `sudo apt install rocm-dev`. Use the packaged `clang-rocm`, `lld-rocm`, and `hipcc-rocm` toolchain, rebuild applications using AMD SMI for `libamd_smi.so.27`, and replace any uses of the removed `rocsparse_indextype_u16` type.

## Raspberry Pi desktop setup and package selection

### Raspberry Pi desktop provisioning (Ubuntu 25.04)

Raspberry Pi desktop images switch to `gnome-initial-setup` and support cloud-init for initial users, package installation, and customization. Use `raspi-utils` in place of the legacy `libraspberry-bin` utilities.

### Raspberry Pi Desktop seed (Ubuntu 25.10)

New Raspberry Pi Desktop images use `desktop-minimal`, so applications such as LibreOffice and Thunderbird are absent by default. Upgrades retain the full `ubuntu-desktop` metapackage and its applications.

### Raspberry Pi Desktop swap provisioning (Ubuntu 25.10)

cloud-init creates the desktop swapfile. Set the desired size in `user-data` on the boot partition before first boot.
