# Installation, Boot, and Installation Images

## Anaconda interfaces and installation options

### Workstation installer storage controls
Version boundary: Changed in Fedora 42

Anaconda's web UI is initially the default only on Fedora Workstation. The guided flow offers a Reinstall Fedora option, and custom partitioning is available from the ⋮ menu on the Installation Method step.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_anaconda_webui_enabled_by_default_on_workstation>, <https://fedoramagazine.org/whats-new-fedora-workstation-42/>

### Anaconda WebUI on KDE and Spins
Version boundary: Changed in Fedora 43

The Anaconda WebUI becomes the default installer interface for Fedora KDE Plasma Desktop and most Fedora Spins. Some Spins may transition later, depending on readiness and their installation requirements.

Source: <https://fedoramagazine.org/announcing-fedora-linux-43/>, <https://linuxiac.com/fedora-43-officially-released/>, <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Anaconda_WebUI_for_Fedora_Spins_by_default>

### Remote Anaconda installation over RDP
Version boundary: Changed in Fedora 42

Remote graphical installations now require an RDP client. Anaconda removes `inst.vnc`, `inst.vncpassword`, `inst.vncconnect`, and the Kickstart `vnc` command.

```text
inst.rdp inst.rdp.username=installer inst.rdp.password=example-password
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_anaconda_is_now_a_native_wayland_application>

### Kickstart files in OCI registries
Version boundary: Added in Fedora 42

Fedora publishes Kickstart files for network installation of bootable-container systems as OCI artifacts for each stable release. The files remain available from the RPM repositories.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#kickstarts-as-oci-artifacts>

### Anaconda package installation
Version boundary: Changed in Fedora 43

Anaconda uses DNF5 for RPM installation and drops package modularity support. Installer configurations that select RPMs through DNF module streams can no longer do so.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Switch_Anaconda_installer_to_DNF5>, <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Remove_DNF_modularity_support_from_Anaconda>

### Network profiles on new Anaconda installations
Version boundary: Changed in Fedora 44

Anaconda writes NetworkManager profiles to the installed system only for devices configured during installation through boot options, Kickstart, or the installer UI. It no longer creates a default profile for every wired device.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Stop_Creating_Default_Network_Profiles_By_Anaconda>

## Disk layout and encryption

### OPAL2 drive encryption in Anaconda
Version boundary: Added in Fedora 41

Anaconda can use native hardware encryption on TCG OPAL2-compliant drives as an option when configuring disk encryption.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Self_Encrypting_Drives_Support_in_the_Installer>

### TPM-backed LUKS unlock on Atomic Desktops
Version boundary: Added in Fedora 41

The Atomic Desktop initramfs now includes support for unlocking a LUKS partition with the TPM.

Source: <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>

### GPT defaults on additional installer architectures
Version boundary: Changed in Fedora 42

Anaconda extends the GPT disk-label default to `ppc64le` and `s390x`, making GPT the default on all supported architectures.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_gpt_is_now_used_by_default_on_all_architectures>, <https://fedoraproject.org/wiki/Releases/42/ChangeSet#Anaconda_Installer_Using_GPT_on_all_architectures_by_Default>

### Anaconda's default boot partition
Version boundary: Changed in Fedora 43

Anaconda's default size for a new `/boot` partition increases from 1 GiB to 2 GiB.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#2G_/boot_partition>

### GPT required for x86 UEFI installation
Version boundary: Changed in Fedora 43

Anaconda requires GPT for x86 installations in UEFI mode and rejects MBR-partitioned disks in that mode.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Disallow_UEFI_on_MBR_for_x86_in_Anaconda>

## Boot loaders and initramfs

### Automatic boot-loader updates on Atomic Desktops
Version boundary: Added in Fedora 41

At release, `bootupd` automatically updates the boot loader at boot on UEFI systems. New Atomic Desktop installations use a static GRUB configuration that reads Boot Loader Specification entries.

Source: <https://fedoramagazine.org/whats-new-for-fedora-atomic-desktops-in-fedora-41/>, <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#bootupd-silverblue-kinoite>

### Boot-loader updates on Fedora IoT
Version boundary: Added in Fedora 41

Fedora IoT includes `bootupd` to apply boot-loader updates on image-based installations.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Enable_bootupd_for_Fedora_Atomic_Desktops_and_Fedora_IoT>

### UEFI boot entries on release live media
Version boundary: Changed in Fedora 42

Booting the original Fedora 42 live media on a UEFI system adds a boot entry even when Fedora is never installed. This primarily affects dual-boot systems and machines used only to try the live image.

Source: <https://fedoramagazine.org/announcing-fedora-linux-42/>

### Plymouth framebuffer and scaling
Version boundary: Changed in Fedora 42

Plymouth now uses the EFI framebuffer by default through simpledrm. Use `plymouth.use-simpledrm=0` to wait for the GPU driver as before, or use `plymouth.force-scale=1` or `plymouth.force-scale=2` to override automatic boot-splash scaling on all displays.

```sh
sudo grubby --update-kernel=ALL --args="plymouth.use-simpledrm=0"
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#plymouth-simpledrm>

### Dracut initramfs compression
Version boundary: Changed in Fedora 43

Dracut defaults to zstd for initramfs compression across Fedora variants that use it.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Compress_the_initrd_with_zstd_by_default>

### GRUB and shim updates
Version boundary: Changed in Fedora 44

The first phase of boot-loader update unification separates RPM installation from applying boot-loader updates, including GRUB and shim, to `/boot` and `/boot/efi`. The change excludes `zipl` and `systemd-boot`.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Unification_of_boot_loader_updates,_phase_1>

### mkosi-initrd and kernel installation
Version boundary: Added in Fedora 44

The approved change calls for packaging `mkosi-initrd` as an alternative for building initrds locally and providing a `kernel-install` plugin that builds the initrd when a kernel package is installed.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet>

## Installation and live images

### KDE Plasma Mobile installation options
Version boundary: Added in Fedora 41

Fedora offers KDE Plasma Mobile as an installable Spin and as a bootable container image called Fedora Kinoite Mobile.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#KDE_Plasma_Mobile_Spin_and_Fedora_Kinoite_Mobile>

### Fedora Miracle Spin
Version boundary: Added in Fedora 41

Fedora offers install media for the Miracle Spin, which uses a tiling window manager built on Mir and Wayland.

Source: <https://fedoramagazine.org/announcing-fedora-linux-41/>

### Fedora WSL images
Version boundary: Added in Fedora 42

Fedora provides dedicated WSL images through its Cloud downloads. The WSL online catalog listed Fedora Linux 42 by April 17.

```powershell
wsl --install FedoraLinux-42
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#fedora-wsl>, <https://fedoramagazine.org/whats-new-fedora-workstation-42/#comment-560524>

### Unofficial RISC-V images
Version boundary: Added in Fedora 42

RISC-V builds are available as server, cloud, and container images with unofficial support.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#risc-v-unofficial-images>

### Automatic device-tree selection on AArch64 live images
Version boundary: Added in Fedora 44

Fedora's AArch64 EFI live ISOs select the device-tree blob at boot for Windows on Arm laptops.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Automatic_DTB_selection_for_aarch64_EFI_systems>

## Live USB persistence

> **Prerelease (`44-update-3`):** This guidance may change before stable release.

### Persistent overlays on live USB media
Version boundary: Added in Fedora 45 (planned)

The planned live media update uses `livesys-scripts` and dracut to support automatically enabling persistent overlays when a live image is flashed to a USB stick. An editor’s follow-up says the change appears to have been deferred to Fedora 45.

Source: <https://fedoramagazine.org/announcing-fedora-linux-44-beta/>, <https://fedoramagazine.org/announcing-fedora-linux-44-beta/#comment-564367>
