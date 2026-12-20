# Installation, Boot, and Installation Images

## Installer interfaces and remote access

### Workstation installer storage controls (42)

Workstation defaults to the Anaconda web installer, which adds guided partitioning and a Reinstall Fedora option. For detailed partitioning, open the storage editor from the three-dot menu on the Installation Method step. [Installer notes](https://web.archive.org/web/2025/https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_anaconda_webui_enabled_by_default_on_workstation)

### Anaconda WebUI expands to Spins (43)

The browser-based Anaconda installer is now the default on KDE Plasma Desktop and most Fedora Spins. [Release announcement](https://fedoramagazine.org/announcing-fedora-linux-43/) · [KDE installation](https://linuxiac.com/fedora-43-officially-released/)

### Plasma Setup after installation (44)

On Fedora KDE variants, complete initial system configuration in Plasma Setup after installation. Anaconda omits the settings covered by that setup application. [KDE setup](https://fedoraproject.org/wiki/Changes/Unified_KDE_OOBE)

### Remote Anaconda installation over RDP (42)

Anaconda runs natively on Wayland and uses RDP for remote graphical installation. Update boot arguments to `inst.rdp inst.rdp.username=USER inst.rdp.password=PASSWORD` and remove `inst.vnc`, `inst.vncpassword`, `inst.vncconnect`, and the `vnc` Kickstart command.

## Kickstart, disk layout, encryption, and network provisioning

### Anaconda uses DNF5 and drops modularity (43)

Anaconda now uses DNF5 for RPM installation and drops support for DNF modules. Remove module-stream selections from Kickstarts that will be used with Fedora 43. [DNF5 backend](https://fedoraproject.org/wiki/Changes/Switch_Anaconda_installer_to_DNF5) · [Modularity removal](https://fedoraproject.org/wiki/Changes/Remove_DNF_modularity_support_from_Anaconda)

### GPT default on all installer architectures (42)

Anaconda extends GPT as the default disk label to every supported architecture, including `ppc64le` and `s390x`. Update provisioning that relies on Anaconda choosing MBR on those architectures.

### GPT required for x86 UEFI installation (43)

Anaconda now requires a GPT disk label when installing Fedora in UEFI mode on x86. Prepartitioned MBR targets need GPT before they can be used for a new x86 UEFI install. [Partition table requirement](https://fedoraproject.org/wiki/Changes/Anaconda_Drop_Support_UEFI_on_MBR)

### Default /boot partition size (43)

Anaconda’s default `/boot` allocation rises from 1 GiB to 2 GiB. Account for the larger partition when sizing disks for automatic partitioning. [Partition size change](https://fedoraproject.org/wiki/Changes/2GbootPartition)

### OPAL2 encryption in Anaconda (41)

When configuring disk encryption during installation, Anaconda can optionally use native hardware encryption on TCG OPAL2 drives.

### Anaconda network profiles (44)

On fresh installations, Anaconda creates persistent NetworkManager profiles only for devices configured through boot options, Kickstart, or the installer UI. Explicitly configure each wired interface that needs a profile on the installed system. [Installer networking](https://fedoraproject.org/wiki/Changes/StopCreatingDefaultNetworkProfilesByAnaconda)

### Kickstart files are available as OCI artifacts (42)

Bare-metal network installs of Fedora bootable containers can fetch the matching release’s Kickstart files from an OCI repository. The files are also available through the Fedora RPM repositories. [Change page](https://web.archive.org/web/20251209014623/https://fedoraproject.org/wiki/Changes/KickstartOciArtifacts)

## Live media and architecture-specific images

### EROFS on live media (42)

Fedora live images now use EROFS in place of SquashFS. Update tooling that extracts or inspects the live root filesystem to handle EROFS.

### Initial live media changes UEFI boot entries (42)

Booting the original Fedora 42 live media in UEFI mode can add a firmware boot entry even without installing Fedora. The common issue entry documents avoiding the change and removing the added entry. [Common issue](https://discussion.fedoraproject.org/t/148774)

### Automatic device-tree selection on AArch64 (44)

Fedora's AArch64 live ISOs select the device-tree blob at EFI boot for supported Windows-on-Arm laptops. [Device-tree selection](https://fedoraproject.org/wiki/Changes/Automatic_DTB_selection_for_aarch64_EFI_systems)

### Unofficial RISC-V images (42)

Fedora 42 has unofficial RISC-V images for server, cloud, and container deployments. [Image announcement](https://web.archive.org/web/20251209014623/https://discussion.fedoraproject.org/t/fedora-42-risc-v-non-official-images-are-available/148866)

## Deployed boot loaders

### Automatic bootloader updates on Atomic Desktops (41)

At release, `bootupd` automatically updates the bootloader at startup on UEFI Atomic Desktops. Fresh installations use a static GRUB configuration that reads Boot Loader Specification entries.

### Boot-loader file updates and loader-specific procedures

**44:**

Fedora begins decoupling GRUB and shim package transactions from updates to the actual boot-loader files in `/boot` and `/boot/efi`. Check the deployed boot loader separately from its installed RPM version. [Boot-loader update change](https://fedoraproject.org/wiki/Changes/BootLoaderUpdatesPhase1)

**44-update-2:**

For systems that boot with `zipl` or `systemd-boot`, continue to use the update procedure for that boot loader. [Fedora 44 change set](https://fedoraproject.org/wiki/Releases/44/ChangeSet#Unification_of_boot_loader_updates,_phase_1)

## Initramfs generation and boot display

### Dracut defaults to zstd (43)

Dracut now compresses initramfs images with zstd by default across Fedora variants. Update tools that unpack these images and assume a specific compression format. [Initramfs change](https://fedoraproject.org/wiki/Changes/InitrdZstdDefault)

### mkosi-initrd and kernel-install (44)

The accepted Fedora 44 change packages `mkosi-initrd` for local initrd builds and specifies a `kernel-install` plugin to generate an initrd when installing a kernel RPM. [Initrd builder change](https://fedoraproject.org/wiki/Changes/mkosi-initrd)

### Plymouth framebuffer and boot splash scaling (42)

Plymouth uses `simpledrm` by default, drawing the splash with the EFI framebuffer and choosing a scale based on resolution. To wait for the GPU driver, run `sudo grubby --update-kernel=ALL --args="plymouth.use-simpledrm=0"`, or set `plymouth.force-scale=1` or `plymouth.force-scale=2` on the kernel command line to override scaling on all displays.
