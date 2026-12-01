# Architecture-Specific Platforms

## Hardware and firmware requirements

### Firmware and hardware requirements

*Leap 16.0 (leap-16.0-guide).*

The minimums are POWER10 on ppc64le, Armv8.0-A on arm64, and z14 on s390x. Legacy BIOS still boots Leap 16.0. TPM-backed full-disk encryption requires UEFI.

### Supported POWER and s390x hardware

*SLES 16.0 (sles-16-migration).*

SLES 16 production support starts at POWER10 on `ppc64le` and z15 on `s390x`. POWER9 and z14 can boot the release outside the supported hardware range.

### POWER installer memory

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Allocate at least 2 GB of RAM for a POWER installation on SP6 or SP7, up from 1 GB. Below that threshold, the installer can panic or report `Initramfs unpacking failed: write error`.

### Arm firmware selection

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

On Arm systems whose UEFI firmware supplies both ACPI and a Device Tree, the kernel selects the Device Tree by default. Set `acpi=force` on the kernel command line to select ACPI.

## Arm kernels, memory, and devices

### Arm IOMMU and timer defaults across service packs

*SLES 15 SP6 (sles-15-sp6-release-notes); SLES 15 SP7 (sles-15-sp7-release-notes).*

The SLES 15 SP6 and SP7 release notes conflict about the Arm transition boundary. The SP6 notes say SP5 and earlier used passthrough IOMMU mode and `CONFIG_HZ=100`, and that SP6 changed to translated mode and 250 Hz. The SP7 notes instead say SP6 and earlier used passthrough and 100 Hz, and that SP7 changed to translated mode and 250 Hz. Do not assume the SP6 default from these conflicting descriptions; check the configuration and effective behavior of the installed kernel. Both documents specify `iommu.passthrough=1` to request the previous passthrough behavior. [SP6 Arm notes](https://www.suse.com/releasenotes/x86_64/SUSE-SLES/15-SP6/index.html#jsc-PED-7009) · [SP7 Arm notes](https://www.suse.com/releasenotes/x86_64/SUSE-SLES/15-SP7/index.html#jsc-PED-7009) Timer values are compile-time settings; the notes report 250 Hz for x86-64 and 100 Hz for POWER and s390x.

### Arm memory tagging

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The Arm build of glibc 2.38 enables support for the Armv8.5 Memory Tagging Extension, complementing the kernel support in previous service packs.

### Arm 64 KiB kernel for deployments

*SLES 15 SP6 (sles-15-sp6-release-notes).*

`kernel-64kb` is supported on select Arm platforms and can use existing 4 KiB-block Btrfs filesystems, but KVM on this kernel remains a preview, so use the `default` flavor for supported KVM. After switching page sizes, reinitialize swap, which discards its saved contents.

```sh
swapon --fixpgsz /dev/sdc1
```

### Arm graphics limits

*SLES 15 SP6 (sles-15-sp6-release-notes).*

GH200 needs maintenance builds of `nvidia-open-driver-G06-signed-kmp-default` and `kernel-firmware-nvidia-gspx-G06` at 545.29.02 or newer, and the shipped kernel lacks integrated graphics drivers for Jetson, IGX, and DRIVE. LS1028A and LS1018A lack the DisplayPort PHY driver, so use firmware-provided `efifb` graphics where available.

### Arm GPU driver requirements

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

The preview `etnaviv` and `lima` kernel drivers use companion libraries in `Mesa-dri` for Vivante and Mali Utgard GPUs, respectively. The bootloader must pass a Device Tree that describes the GPU for the driver to load.

### BlueField-2 deployment modes

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Running SP6 directly on a BlueField-2 DPU is a technology preview. When using the DPU as a PCIe SmartNIC in an SP6 host, check the host's ConnectX driver support and get `rshim` from Package Hub.

## Raspberry Pi installation and boot

### Raspberry Pi 4 USB network installer

*Leap 15.6 (leap-15.6).*

If the network install image hangs when booted from USB on a Raspberry Pi 4, add `console=tty` to the kernel boot parameters.

### Btrfs in Raspberry Pi U-Boot

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

The `u-boot-rpiarm64` package includes a preview Btrfs driver. On supported boot media, use `ls` and `load` to access files and `btrsubvol` to list subvolumes.

## POWER installation and device management

### POWER Fibre Channel adapter changes

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Shut down the logical partition before adding or removing Emulex Fibre Channel adapters on POWER9 or Power10. A failed DLPAR removal can cause a crash on a subsequent add.

### POWER installer vTPM workaround

*SLES 15 SP6 (sles-15-sp6-release-notes).*

If GRUB runs out of memory loading the installer ramdisk on a secure-boot LPAR with vTPM, disable vTPM during installation.

### POWER HMC terminal login

*SLES 16.0 (sles-16-release-notes).*

If login through the HMC virtual terminal times out on a POWER LPAR with GNOME, add `plymouth.enable=0` to the kernel command line.

## s390x installation and boot

### Agama installation on s390x

*Leap 16.0 (leap-16.0-guide).*

Set the installer ISO and install URL in the `parmfile`. On z/VM, the switch to dracut also requires defining networking and disks in the `parmfile`, using options such as `ip=` and `rd.zdev=`.

```text
root=live:ftp://install.example.org/install/agama-online.iso
agama.install_url=ftp://install.example.org/install/agama
```

### Selecting an s390x installation disk

*SLES 16.0 (sles-16-release-notes).*

In Agama, open **Storage → Install new system on → storage techs** and select DASD or zFCP. Select the disk and choose **Perform an action → Activate**, then refresh the Storage view if the disk is still missing.

### s390x secure IPL hardware minimums

*SLES 15 SP6 (sles-15-sp6-release-notes).*

For secure boot, NVMe requires LinuxONE III or newer, Fibre Channel SCSI requires z15 or LinuxONE III or newer, and ECKD DASD with CDL requires z16 or LinuxONE 4 or newer. Older systems can IPL those devices in non-secure mode only.

### Secure Boot default on s390x

*SLES 16.0 (sles-16-release-notes).*

Installation sets `SECURE_BOOT=yes` in `/etc/sysconfig/bootloader` on s390x.

### Boot logging on s390x

*SLES 16.0 (sles-16-release-notes).*

SLES 16.0 uses `blog` in place of `plymouth` on s390x.

### snIPL deprecation

*SLES 16.0 (sles-16-release-notes).*

The snIPL package is deprecated. Use `zhmccli` to interact with the HMC Web Services API.

## s390x and cross-platform cryptography

### Protected-key disk encryption on s390x

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Select `paes-xts-plain64` in YaST Partitioner after configuring a Crypto Express adapter in CCA or EP11 mode. EP11 requires CEX7S or newer, and LUKS2 lets you choose an AES data key or an AES cipher key.

### OpenSSL PKCS #11 provider on s390x

*SLES 16.0 (sles-16-release-notes).*

Use `openssl-pkcs11` in place of `openssl-ibmpkcs11`. The replacement provider also supports applications that fork.

### openCryptoki CCA token

*SLES 16.0 (sles-16-release-notes).*

The openCryptoki CCA token is available on x86-64 and ppc64le.

### Secure Execution image inspection

*SLES 16.0 (sles-16-release-notes).*

Use `pvimg info` to inspect Secure Execution image information on s390x. Unencrypted Secure Execution images can serve as generic images.

### CPACF capability inspection

*SLES 16.0 (sles-16-release-notes).*

Use `cpacinfo` from `s390-tools` to check supported CPACF Message Security Assist levels, instructions, and subfunctions.

## Windows subsystem support

### WSL support

*Leap 16.0 (leap-16.0-guide).*

Leap 16.0 drops WSL1 support.
