# Virtualization, Routing, and Hardware Platforms

## libvirt packages, connections, and authorization

### libvirt package split and nested installation (Ubuntu 25.04)

Drivers and storage backends now ship as separate packages, and `libvirt-daemon-system` pulls in the usual QEMU hypervisor configuration. On a nested host, install `libvirt-daemon-config-network` before the other libvirt packages so the default network can be adjusted to avoid a conflict with the outer host.

### libvirt default connection URI (Ubuntu 25.10)

`qemu:///system` remains Ubuntu's fallback for all users after removal of `/etc/profile.d/libvirt-uri.sh`. Override it with `LIBVIRT_DEFAULT_URI` or set `uri_default` in `/etc/libvirt/libvirt.conf` or `~/.config/libvirt/libvirt.conf`.

### libvirt helper lookup (Ubuntu 25.10)

libvirt 11.6 resolves helper programs through its runtime `PATH`. Set the path in the environment of the libvirt process when it needs to find a custom helper.

### libvirt authorization and secret storage (2026-12-ubuntu-documentation)

Migrate group-based libvirt socket access to polkit using the instructions in the package's `NEWS` file. A systemd oneshot service provisions keys for new encrypted secrets, so plan a separate migration for existing plaintext secrets.

## libvirt devices, networking, snapshots, and migration

### libvirt domain device configuration (Ubuntu 24.10)

libvirt 10.6 supports `dynamicMemslots` on `virtio-mem` devices and the `mtp` driver type for `<filesystem>` devices. It also adds `virDomainGraphicsReload` to reload a guest's graphics configuration.

### libvirt open networks (Ubuntu 25.04)

A network with `<forward mode='open'/>` can omit the host bridge IP by leaving out the `<ip>` element, giving guests a network without host connectivity or libvirt-added firewall rules. Set the bridge's firewalld zone with an attribute such as `<bridge name='virbr20' zone='libvirt'/>`.

### libvirt UEFI internal snapshots (Ubuntu 25.04)

Internal snapshots of QEMU guests with UEFI firmware are supported when the guest's NVRAM is in `qcow2` format.

### libvirt zero-block detection during migration (Ubuntu 25.04)

`virsh migrate --migrate-disks-detect-zeroes vda` enables zero-block detection for disk `vda` during non-shared-storage migration, even if the running guest's disk has zero detection disabled. For example, use `virsh migrate --copy-storage-all --migrate-disks vda --migrate-disks-detect-zeroes vda guest qemu+ssh://destination/system`.

## QEMU devices, migration interfaces, and host compatibility

### QEMU serial port indexing (Ubuntu 24.10)

In QEMU 9.0.2, `-serial none -serial stdio` now leaves the first port absent and attaches standard I/O to the second. Use `-serial stdio` on its own to attach standard I/O to the first port.

### QEMU virtio-blk queue mapping (Ubuntu 24.10)

Set the `iothread-vq-mapping` property on `virtio-blk` to assign queues of the same disk to different I/O threads.

### QEMU 9.2 interface removals (Ubuntu 25.04)

Use `virtio-scsi` in place of the removed `virtio-blk` `scsi` property, and replace the 9pfs `proxy` backend and `virtfs-proxy-helper` with the `local` backend or virtio-fs. Migration loses QMP `blk` and `inc`, monitor `-b` and `-i`, and the `compress` capability, so use block jobs with NBD for disk transfers and multifd for compression.

### QEMU host and machine compatibility (Ubuntu 25.10)

Ubuntu's QEMU 10.1 drops x86 machine types through 2.5 and s390x types through 4.1. Switch affected guests to a supported machine type before moving them to 25.10. QEMU 10 also disallows configuring 64-bit guests on 32-bit hosts.

### QEMU host architecture and MicroBlaze emulation (2026-12-ubuntu-documentation)

QEMU 11 removes `qemu-system` and `qemu-user` builds for armhf and i386, and libvirt drops its QEMU driver on 32-bit architectures. Replace `qemu-system-microblazeel` with `qemu-system-microblaze -M endianness=little`.

## Virtual switches and routing

### OVS and OVN TLS protocol selection (Ubuntu 25.04)

Protocol specifications accept ranges such as `TLSv1.2+` and `TLSv1.2-TLSv1.3`. Both projects now allow explicit configuration of TLS 1.3 and its cipher suites, and deprecate TLS 1.0 and 1.1.

### OVN dynamic routing (Ubuntu 25.04)

`ovn-controller` can exchange routes with a routing daemon, and `dynamic-routing-redistribute` accepts `lb` and `nat` for advertising service locations. Logical router ports without IPv4 addresses can carry IPv4 traffic over IPv6, enabling BGP unnumbered with a suitable routing daemon.

### OVN switch links and ACLs (Ubuntu 25.04)

Set a logical switch port's type to `switch` to link two logical switches directly. Set the ACL option `persist-established` to let established connections bypass ACL matching.

### FRRouting BFD and EVPN (2026-12-ubuntu-documentation)

FRRouting 10.7 adds BFD authentication with keychains. It includes the IPv6 VTEP and BGP graceful restart support for EVPN introduced in 10.6. [FRRouting release notes](https://frrouting.org/release/10.7.0/)

## Raspberry Pi provisioning and boot

### Raspberry Pi desktop provisioning (Ubuntu 25.04)

Raspberry Pi desktop images switch to `gnome-initial-setup` and support cloud-init for initial users, package installation, and customization. Use `raspi-utils` in place of the legacy `libraspberry-bin` utilities.

### Raspberry Pi Desktop seed (Ubuntu 25.10)

New Raspberry Pi Desktop images use `desktop-minimal`, so applications such as LibreOffice and Thunderbird are absent by default. Upgrades retain the full `ubuntu-desktop` metapackage and its applications.

### Raspberry Pi Desktop swap provisioning (Ubuntu 25.10)

cloud-init creates the desktop swapfile. Set the desired size in `user-data` on the boot partition before first boot.

### Raspberry Pi boot asset testing (Ubuntu 25.10)

The new boot layout tests updated boot assets before marking them known good. On a Pi 4, run `sudo rpi-eeprom-update` to check that the firmware is dated 2022-11-25 or later. To update older firmware, run `sudo rpi-eeprom-update -a` from Ubuntu 24.04 or later and reboot.

### Raspberry Pi first-boot Wi-Fi (2026-12-ubuntu-documentation)

On Raspberry Pi server images affected by the first-boot `wlan0` issue, run `sudo netplan apply` after boot to activate Wi-Fi. Use another connection for cloud-init tasks that need network access on the first boot. [First-boot issue](https://launchpad.net/bug/2170885)

## RISC-V platforms

### RISC-V hardware baseline (Ubuntu 25.10)

The Ubuntu 25.10 RISC-V kernel requires the RVA23S64 ISA profile. Boards with RVA20 cores can continue to use Ubuntu 24.04 LTS.

### RISC-V installation images (2026-12-ubuntu-documentation)

Ubuntu 26.10 adds support for SpacemiT K3 and SiFive BigSky, with Ubuntu Desktop and Xubuntu Minimal images for K3 and QEMU. On the Ubuntu RISC-V desktop image, install App Center if needed with `sudo snap install snap-store`. [SpacemiT K3 installation guide](https://ubuntu.com/hardware/docs/boards/how-to/ubuntu_supported/spacemit-k3/)

### SpacemiT K3 peripheral limitations (2026-12-ubuntu-documentation)

On SpacemiT K3 boards, the second PCIe slot is unusable. Audio over DisplayPort and HDMI and GPU, VPU, and G2D acceleration are unavailable.

## IBM Z and s390x security and recovery

### s390x Secure Execution images (Ubuntu 25.04)

`s390-tools` 2.37 adds `pvimg info` to inspect encrypted and unencrypted Secure Execution images. This release adds extended attestation and retrievable secrets for Secure Execution guests.

### s390x LUKS2 key conversion (Ubuntu 25.10)

`s390-tools` 2.38 supports converting LUKS2 volumes from AES keys to retrievable protected AES (PAES) keys.

### s390x PKCS #11 key management (Ubuntu 25.10)

`opencryptoki` 3.25 supports importing and exporting secure key objects with EP11 tokens and adds `p11kmip` for transferring PKCS #11 keys to and from a KMIP server. CCA tokens gain basic AES-GCM support.

### IBM Z protected key management (2026-12-ubuntu-documentation)

Use the new `zpckey` utility to manage Ultravisor retrievable secrets through the local `zpc` provider. Ubuntu 26.10 adds the provider-capable `libzpc2` package. [Utility reference](https://launchpad.net/bugs/2160140)

### s390x kdump-tools upgrade error (Ubuntu 25.10)

If the upgrade from 25.04 on s390x reports an error processing `kdump-tools`, complete the upgrade and reboot the machine manually. [Upgrade issue](https://launchpad.net/bugs/2126934)

## ROCm installation and ABI compatibility

### ROCm install and ABI changes (2026-12-ubuntu-documentation)

Install the full ROCm 10 stack with `sudo apt install rocm` or the development libraries and headers with `sudo apt install rocm-dev`. Use the packaged `clang-rocm`, `lld-rocm`, and `hipcc-rocm` toolchain, rebuild applications using AMD SMI for `libamd_smi.so.27`, and replace any uses of the removed `rocsparse_indextype_u16` type.
