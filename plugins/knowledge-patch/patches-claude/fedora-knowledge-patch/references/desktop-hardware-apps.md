# Desktop, Hardware, and Applications

## GNOME sessions and Workstation applications

### GNOME X11 session on Workstation and Silverblue
Version boundary: Changed in Fedora 41

Fedora includes only the Wayland GNOME session on Workstation installation media and in Silverblue’s default image. The GNOME X11 session packages are still available in Fedora 41 repositories and can be layered on Silverblue.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Wayland-only_GNOME_Workstation_Media>, <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>

### Ptyxis is the Workstation terminal default
Version boundary: Changed in Fedora 41

Fedora Workstation uses Ptyxis as its default terminal. GNOME Terminal is also available.

Source: <https://fedoramagazine.org/announcing-fedora-linux-41/>

### GNOME X11 sessions
Version boundary: Removed in Fedora 43

Fedora removes `gnome-session-xsession` and `gnome-classic-session-xsession` and automatically moves Workstation users of GNOME on Xorg to GNOME on Wayland on upgrade. In the final release, GDM itself requires Wayland and can launch other X11 desktop sessions.

Source: <https://fedoraproject.org/wiki/Changes/WaylandOnlyGNOME>, <https://fedoramagazine.org/whats-new-fedora-workstation-43/>

### Workstation's default video player
Version boundary: Changed in Fedora 43

Showtime replaces Totem as the default video player on Fedora Workstation.

Source: <https://fedoramagazine.org/whats-new-fedora-workstation-43/>

## KDE, Budgie, Miracle, and Games Lab

### KDE Plasma Mobile installation options
Version boundary: Added in Fedora 41

Fedora offers KDE Plasma Mobile as an installable Spin and as a bootable container image called Fedora Kinoite Mobile.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#KDE_Plasma_Mobile_Spin_and_Fedora_Kinoite_Mobile>

### Fedora Miracle Spin
Version boundary: Added in Fedora 41

Fedora offers install media for the Miracle Spin, which uses a tiling window manager built on Mir and Wayland.

Source: <https://fedoramagazine.org/announcing-fedora-linux-41/>

### Plasma Setup after installation
Version boundary: Changed in Fedora 44

All Fedora KDE variants use Plasma Setup for initial configuration after installation. Anaconda disables the settings handled by Plasma Setup.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Unified_KDE_Out_of_Box_Experience>

### KDE Plasma Login Manager
Version boundary: Changed in Fedora 44

Plasma Login Manager replaces SDDM as the default login manager across Fedora KDE variants.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#KDE_Plasma_Login_Manager>

### Budgie sessions move to Wayland
Version boundary: Changed in Fedora 44

Fedora's Budgie 10.10 desktop switches its session from X11 to Wayland.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Budgie_10.10>

### Default shell on the MiracleWM Spin
Version boundary: Changed in Fedora 44

The Fedora MiracleWM Spin replaces `nwg-shell` with Dank Material Shell, which is built on QuickShell.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

### Games Lab desktop
Version boundary: Changed in Fedora 44

Fedora Games Lab switches from Xfce to KDE Plasma to use Plasma’s Wayland stack.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Input methods and speech recognition

### Traditional Chinese input method for Taiwan
Version boundary: Changed in Fedora 41

The default IBus input method for the `zh_TW` locale switches from `ibus-libzhuyin` to `ibus-chewing`.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#IBus_Chewing_for_Traditional_Chinese_(Taiwan)_Desktop_by_Default>

### Offline IBus voice input
Version boundary: Added in Fedora 42

`ibus-speech-to-text` provides dictation in applications that accept IBus input methods. Vosk recognizes speech locally using downloadable language models.

Source: <https://fedoraproject.org/wiki/Releases/42/ChangeSet#ibus-speech-to-text>, <https://fedoramagazine.org/whats-new-fedora-workstation-42/>

### IBus Wayland input-method support
Version boundary: Added in Fedora 42

IBus 1.5.32 supports version 2 of the Wayland input-method protocol.

Source: <https://fedoraproject.org/wiki/Releases/42/ChangeSet#IBus_1.5.32>

### Whisper in IBus speech-to-text
Version boundary: Added in Fedora 44

`ibus-speech-to-text` 0.7.0 can use Whisper via `pywhispercpp` alongside the existing Vosk engine.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#ibus-speech-to-text_WhisperCpp_support>

## Power profiles, drivers, and GPU support

### TuneD power profiles
Version boundary: Changed in Fedora 41

GNOME and KDE Plasma default to TuneD with `tuned-ppd`, which provides the interface existing `power-profiles-daemon` clients use. Customize the profiles exposed to the desktop in `/etc/tuned/ppd.conf`.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#tuned-def-pwr-mgmt-daemon>

### NVIDIA driver enrollment with Secure Boot
Version boundary: Added in Fedora 41

GNOME Software can again install the proprietary NVIDIA driver from a third-party repository on Workstation with Secure Boot enabled. During installation, set the password for the Machine Owner Key and enroll the key manually on the next boot.

Source: <https://fedoramagazine.org/announcing-fedora-linux-41/>, <https://fedoramagazine.org/whats-new-fedora-workstation-41/>

### Intel IPU6 cameras in Firefox
Version boundary: Added in Fedora 41

Workstation supports Intel IPU6-attached MIPI cameras using the IPU6 receiver and libcamera's software ISP. Fedora enables PipeWire video in Firefox by default for this path.

Source: <https://fedoramagazine.org/announcing-fedora-linux-41/>, <https://fedoramagazine.org/whats-new-fedora-workstation-41/>

### ROCm support in Fedora PyTorch
Version boundary: Added in Fedora 41

Fedora's ROCm 6.2 packages add support for AI workloads and integrate with Fedora's PyTorch, which moves to version 2.4.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#ROCm_6.2>, <https://fedoraproject.org/wiki/Releases/41/ChangeSet#PyTorch_2.4>

### Intel GPU compute support
Version boundary: Changed in Fedora 42

Updates to `intel-compute-runtime` and `intel-igc` drop support for older Intel GPUs released before 2020. `intel-media-driver` continues to support older generations for now.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#intel-compute-runtime-upgrade>, <https://fedoraproject.org/wiki/Releases/42/ChangeSet#Intel_Compute_Runtime_-_Upgrade_with_HW_cut-off>

## Printing and LibreOffice

### Foomatic command allowlist
Version boundary: Changed in Fedora 43

`foomatic-rip` requires allowlisted values for the PPD options `FoomaticRIPCommandLine`, `FoomaticRIPCommandLinePDF`, and `FoomaticRIPOptionSetting`. Use `foomatic-hash` to scan installed printer drivers and generate the allowlist file.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Foomatic-Rip_rejects_unknown_values>

### LibreOffice Qt 5 integration
Version boundary: Removed in Fedora 44

Fedora drops the LibreOffice KF5 subpackage that provided Qt 5 desktop integration.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Wine and Steam

### NTSYNC for Wine and Steam
Version boundary: Added in Fedora 44

Fedora enables the NTSYNC kernel module through RPM recommendations for selected packages, including Wine and Steam.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Enable_NTSYNC_kernel_module_for_Wine_and_gaming_packages>

### Explicit NTSYNC autoloading
Version boundary: Added in Fedora 44

To load the `ntsync` kernel module on subsequent boots, you can install the autoload package directly.

```sh
sudo dnf install ntsync-autoload
```

Source: <https://fedoramagazine.org/announcing-fedora-linux-44/>
