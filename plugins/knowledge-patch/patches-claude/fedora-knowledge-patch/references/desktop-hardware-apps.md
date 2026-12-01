# Desktop, Hardware, and Applications

## GNOME sessions and terminal

### GNOME X11 sessions on fresh media (Fedora 41)

Fedora 41 Workstation media and Silverblue default to a Wayland-only GNOME session. Install the GNOME X11 session packages from the repositories if required, layering them on Silverblue.

### GDM and GNOME X11 sessions (Fedora 43)

Fedora 43 removes `gnome-session-xsession` and `gnome-classic-session-xsession`, and upgrades move users of those sessions to GNOME on Wayland. GDM itself runs on Wayland and can still launch X11 sessions for other desktops. [GNOME change](https://fedoraproject.org/wiki/Changes/WaylandOnlyGNOME)

### Ptyxis is the Workstation terminal default (41-update-2)

Fedora Workstation 41 uses Ptyxis as its default terminal emulator. GNOME Terminal remains available. [Release announcement](https://fedoramagazine.org/announcing-fedora-linux-41/#:~:text=Ptyxis)

## KDE, Budgie, MiracleWM, and Games Lab

### KDE Plasma Mobile installation options (41-update-2)

Fedora 41 adds an installable KDE Plasma Mobile Spin and a Kinoite Mobile bootable container image. [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#KDE_Plasma_Mobile_Spin_and_Fedora_Kinoite_Mobile)

### Plasma Login Manager replaces SDDM (Fedora 44)

Fedora KDE variants now default to Plasma Login Manager. Review login-screen customizations that depended on SDDM. [Login manager change](https://fedoraproject.org/wiki/Changes/PlasmaLoginManager)

### Budgie moves to Wayland (Fedora 44)

Fedora's Budgie 10.10 desktop moves from X11 to Wayland. Check session scripts and desktop tools that assume an X11 session. [Budgie change](https://fedoraproject.org/wiki/Changes/Budgie_10.10)

### MiracleWM changes its default shell (Fedora 44)

The MiracleWM Spin now uses Dank Material Shell in place of nwg-shell. [MiracleWM change](https://fedoraproject.org/wiki/Changes/DankFedoraMiracleWM)

### Games Lab uses KDE Plasma (Fedora 44)

New Games Lab images use KDE Plasma in place of Xfce. [Games Lab desktop](https://fedoraproject.org/wiki/Changes/Rework_Games_Lab)

## Input methods and dictation

### IBus Chewing is the default for zh_TW (41-update-2)

Fedora 41 desktops use `ibus-chewing` in place of `ibus-libzhuyin` as the default input method for Traditional Chinese (Taiwan). [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#IBus_Chewing_for_Traditional_Chinese_(Taiwan)_Desktop_by_Default)

### IBus voice dictation (Fedora 42)

Install `ibus-speech-to-text` to dictate into IBus-aware applications. It runs Vosk recognition locally using downloadable language models.

### IBus dictation gains a second recognition engine (Fedora 44)

`ibus-speech-to-text` 0.7.0 adds local recognition through `pywhispercpp` alongside Vosk. [Speech recognition change](https://fedoraproject.org/wiki/Changes/ibus-speech-to-text_pywhispercpp)

### IBus Wayland input protocol (Fedora 42)

IBus 1.5.32 supports version 2 of the Wayland input-method protocol for compositors that provide it.

## Power profiles, drivers, and cameras

### TuneD desktop power profiles (Fedora 41)

`tuned-ppd` exposes the existing power-profiles-daemon interface on desktops that switched to TuneD. Edit `/etc/tuned/ppd.conf` to customize the TuneD profiles offered through that interface.

### Secure Boot driver enrollment through GNOME Software (Fedora 41)

When installing the proprietary graphics driver through GNOME Software with Secure Boot enabled, set the requested password and use it on the next reboot to enroll the generated Machine Owner Key. [Machine Owner Key enrollment](https://docs.fedoraproject.org/en-US/quick-docs/mok-enrollment/)

### IPU6 cameras in Firefox (Fedora 41)

Fedora 41 enables PipeWire camera capture by default in Firefox. This is the supported browser path for IPU6-attached MIPI cameras using libcamera's software image processing.

## GPU compute and binary translation

### ROCm support in Fedora's PyTorch (41-update-2)

Fedora 41 integrates ROCm 6.2 with its packaged PyTorch 2.4, enabling GPU workloads on supported hardware with the distribution packages. [Change set](https://fedoraproject.org/wiki/Releases/41/ChangeSet#ROCm_6.2)

### Intel Compute Runtime hardware support (Fedora 42)

`intel-compute-runtime` and `intel-igc` drop compute support for older GPUs released before 2020. Check the upstream legacy platform list before upgrading a compute host with older hardware. [Legacy platforms](https://web.archive.org/web/20260203010849/https://github.com/intel/compute-runtime/blob/master/LEGACY_PLATFORMS.md)

### FEX on AArch64 (Fedora 42)

Fedora 42 integrates FEX and its root filesystem to run x86 and x86-64 binaries on AArch64, using `muvm` on hosts with 16 KiB pages. The AArch64 KDE image also includes the integration. [Change set](https://fedoraproject.org/wiki/Releases/42/ChangeSet#Integrate_FEX_in_Fedora_Linux)

## Application integration and printing

### LibreOffice drops its Qt 5 integration package (Fedora 44)

Fedora removes `libreoffice-KF5`, which supplied LibreOffice integration with Qt 5. Update package lists that explicitly install it. [LibreOffice packaging](https://fedoraproject.org/wiki/Changes/Drop_Libreoffice_KF5)

### Foomatic PPD command allowlist (Fedora 43)

`foomatic-rip` rejects unrecognized values for `FoomaticRIPCommandLine`, `FoomaticRIPCommandLinePDF`, and `FoomaticRIPOptionSetting`. Use `foomatic-hash` to scan installed printer drivers and generate the allowlist file for trusted values. [Printer filter change](https://fedoraproject.org/wiki/Changes/FoomaticRipRejectsUnknownValues)

## Wine, Steam, and NTSYNC

### Wine and Steam recommend NTSYNC support (Fedora 44)

Fedora enables the NTSYNC kernel module for selected packages such as Wine and Steam through RPM recommendations. Check module enablement on installs that skip weak dependencies. [NTSYNC change](https://fedoraproject.org/wiki/Changes/NTSYNC-Contained)

### Explicit NTSYNC autoloading (44-ga-release)

If weak dependencies were skipped, install `ntsync-autoload` and reboot to load the NTSYNC kernel module automatically. [Package installation](https://fedoramagazine.org/announcing-fedora-linux-44/#comment-564991)

```sh
sudo dnf install ntsync-autoload
```
