# Desktop Experience and Graphics

## Sessions, sign-in, and remote access

### GNOME 50 desktop baseline (Ubuntu 26.04)

Ubuntu 26.04 LTS Desktop ships GNOME 50 on Wayland.

### GNOME 51 sign-in and Wi-Fi compatibility (2026-12-ubuntu-documentation)

Use a password for initial GNOME sign-in. Fingerprint authentication is limited to unlocking an existing session, and GNOME Settings drops support for joining WEP networks.

### GNOME remote access (2026-12-ubuntu-documentation)

GNOME 51 Remote Desktop supports remote smartcards and Kerberos authentication. Remote Login supports SSH servers using socket activation.

### Default D-Bus implementation (2026-12-ubuntu-documentation)

Ubuntu 26.10 uses `dbus-broker` for both the system bus and per-user session buses.

## Terminals and local dictation

### Desktop terminal selection (Ubuntu 25.04)

`xdg-terminal-exec` is installed by default and lets users select the terminal used by Ctrl+Alt+T and by desktop entries for terminal applications.

### Local dictation with Myna (2026-12-ubuntu-documentation)

Myna is an optional technology preview for local speech-to-text on Ubuntu Desktop. Hold its configurable push-to-talk key to dictate into the focused app. [Myna preview](https://ubuntu.com/blog/myna-speech-to-text-technology-preview-available)

## Graphics and video drivers

### Desktop video acceleration (Ubuntu 25.04)

`libva` moved to Main, and selecting third-party drivers during installation enables VA-API support. On an existing installation, install the driver metapackage with `sudo apt install va-driver-all`.

### NVIDIA driver branch migration (2026-12-ubuntu-documentation)

The 595 and 610 driver series, including server variants, upgrade to 615 through transitional DKMS and prebuilt module packages. The 615 series requires Turing or newer GPUs and ships the open kernel modules via `nvidia-driver-615-open` and `nvidia-driver-615-server-open`, while the 580 series offers both module variants.

## Ubuntu Insights consent and opt-out

### Ubuntu Insights consent (Ubuntu 25.10)

Ubuntu Insights replaces Ubuntu Report in GNOME Initial Setup and collects metrics periodically after opt-in. Users who consented to Ubuntu Report must opt in again to share metrics through Ubuntu Insights.

### System-wide Ubuntu Insights opt-out (2026-12-ubuntu-documentation)

Set the system-level opt-out in Settings or through the Ubuntu Insights CLI with sufficient privileges. It overrides individual opt-ins to system report collection.
