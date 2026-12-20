# Virtualization, Routing, and Hardware Platforms

## Virtual machine hosts and guests

### QEMU serial port indexing
Version boundary: Changed in Ubuntu 24.10 with QEMU 9.0.2

In a sequence of `-serial` options, a leading `-serial none` now suppresses the first serial port and the next `-serial` configures the second port. Remove the leading `-serial none` from invocations that depended on it being ignored.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### libvirt package layout and nested installation
Version boundary: Changed in Ubuntu 25.04 with libvirt 10.10.0

Drivers and storage backends now ship as separate binary packages, and the system-wide configuration ships with the daemon. `libvirt-daemon-system` still installs the typical QEMU hypervisor components. On affected nested installations, install `libvirt-daemon-config-network` first so the installer can adjust the default network to avoid conflicting with the first-level host.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### libvirt open networks
Version boundary: Changed in Ubuntu 25.04 with libvirt 10.10.0

A network with `<forward mode='open'/>` can omit the host bridge IP, which leaves guests and host unreachable from one another over that network without adding host firewall rules. Open networks can also set the firewalld zone through the `zone` attribute of `<bridge>`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Internal snapshots for UEFI guests
Version boundary: Added in Ubuntu 25.04 with libvirt 10.10.0

Libvirt can take internal snapshots of QEMU guests using UEFI if the guest's NVRAM is in qcow2 format.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Removed QEMU interfaces
Version boundary: Removed in Ubuntu 25.04

Use `virtio-scsi` for SCSI passthrough after the removal of the `virtio-blk` device's `scsi` property. The migration commands drop the block migration options `blk` and `inc` in QMP and `-b` and `-i` in the human monitor, while `multifd` can provide compression after removal of the `compress` migration capability. For 9p shares using the removed `proxy` backend and `virtfs-proxy-helper`, use the `local` backend or migrate to `virtio-fs`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### libvirt default URI overrides
Version boundary: Changed in Ubuntu 25.10

Ubuntu removes `/etc/profile.d/libvirt-uri.sh` and uses `qemu:///system` as a fallback for both privileged and non-privileged users. Override the fallback with `LIBVIRT_DEFAULT_URI` or `uri_default` in `/etc/libvirt/libvirt.conf` or, for non-privileged users, `~/.config/libvirt/libvirt.conf`.

```sh
LIBVIRT_DEFAULT_URI=qemu:///session virsh list
```

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### libvirt QEMU guest administration
Version boundary: Added in Ubuntu 25.10 with libvirt 11.6.0

Libvirt supports TDX as a `<launchSecurity/>` type, NVMe disks, and multiple I/O threads for `virtio-scsi` controllers. Guest shutdown at host shutdown is opt-in, and libvirt now resolves helper programs from `$PATH` at runtime.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### QEMU machine types and 32-bit hosts
Version boundary: Changed in Ubuntu 25.10 with QEMU 10.1.0

QEMU removes x86 machine types through 2.5 (through Ubuntu 16.04) and s390x types through 4.1 (through Ubuntu 19.10), so guests on those types need a newer machine type before moving to 25.10. QEMU has disabled configuration of 64-bit guests on 32-bit hosts since 10.0.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### libvirt socket access
Version boundary: Changed in Ubuntu 26.10 with libvirt 12.6.0

Ubuntu drops group-based socket access and uses polkit. The package’s `d/NEWS` documents the migration.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### libvirt secrets at rest
Version boundary: Changed in Ubuntu 26.10 with libvirt 12.6.0

Libvirt encrypts new secrets, with a one-shot systemd service provisioning the encryption keys. Existing unencrypted secrets stay accessible and unencrypted after the upgrade.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### QEMU hosts and MicroBlaze emulation
Version boundary: Changed in Ubuntu 26.10 with QEMU 11.0

QEMU drops armhf and i386 host builds, removing the `qemu-system` and `qemu-user` packages on 32-bit hosts. Libvirt also drops its QEMU driver on 32-bit architectures. Replace `qemu-system-microblazeel` with `qemu-system-microblaze -M endianness=little`. Every `qemu-system-ARCH` now depends on `ipxe-qemu` and `seabios`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Virtual switching and routing

### OVS and OVN TLS protocol settings
Version boundary: Changed in Ubuntu 25.04 with OVS 3.5.0 and OVN 25.03.0

Protocol settings now accept ranges such as `TLSv1.2+` and `TLSv1.2-TLSv1.3`. You can explicitly configure `TLSv1.3` and its cipher suites, and TLS 1.0 and 1.1 are deprecated for removal in the next release.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### OVN dynamic routing
Version boundary: Added in OVN 25.03.0 in Ubuntu 25.04

`ovn-controller` can exchange routes with a routing protocol daemon, and `dynamic-routing-redistribute` controls which routes are redistributed, with `lb` and `nat` options for resource location. OVN can route IPv4 traffic over IPv6 and create logical router ports without an IPv4 address, enabling BGP unnumbered peering with a suitable routing daemon.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### FRRouting authentication and EVPN
Version boundary: Added in FRRouting 10.6.0 and 10.7.0

FRRouting 10.7.0 adds BFD authentication with keychains. FRRouting 10.6.0 adds BGP graceful restart for EVPN and support for IPv6 VTEPs with BGP EVPN.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## RISC-V platforms

### RISC-V hardware baseline
Version boundary: Changed in Ubuntu 25.10

The `linux-riscv` kernel requires the RVA23S64 ISA profile, so systems below that baseline cannot run Ubuntu 25.10. Ubuntu 24.04 LTS continues to support boards with RVA20 cores.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### RISC-V platforms and images
Version boundary: Added in Ubuntu 26.10

Ubuntu supports the RVA23 SpacemiT K3 Pico-ITX and CoM260 kit and the SiFive BigSky platform. Ubuntu Desktop and Xubuntu Minimal RISC-V images support K3 and QEMU. K3’s second PCIe slot, DisplayPort and HDMI audio, graphics and video acceleration, and power balancing are unsupported in the initial release. The RISC-V desktop image currently omits App Center. Users should be able to install it with `sudo snap install snap-store`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Raspberry Pi firmware and first boot

### Raspberry Pi boot partition and firmware
Version boundary: Changed in Ubuntu 25.10

The new boot partition layout tests newly written boot assets before committing them as known good, and it requires Raspberry Pi 4 boot firmware dated 2022-11-25 or later. Run `sudo rpi-eeprom-update` to check the date, and if it is older, run `sudo rpi-eeprom-update -a` from Ubuntu 24.04 or later and reboot.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Raspberry Pi Server first-boot Wi-Fi
Version boundary: unversioned, documented as of 2026-12-20

On the Server image, `wlan0` may fail to activate on the first boot, causing cloud-init tasks that require it to fail. You can run `sudo netplan apply` after boot to bring up the interface.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## IBM Z key management

### IBM Z secure key administration
Version boundary: Added in Ubuntu 25.10 with s390-tools 2.38 and opencryptoki 3.25

On s390x, s390-tools supports converting LUKS2 volumes from AES keys to retrievable PAES keys. Opencryptoki supports importing and exporting secure key objects with EP11 tokens and adds `p11kmip` to transfer PKCS #11 keys to and from a KMIP server.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### IBM Z protected key tooling
Version boundary: Added in Ubuntu 26.10

`zpckey` manages Ultravisor retrievable secrets through the local `zpc` provider, and `libzpc2` adds provider support. OpenCryptoki adds ML-DSA and ML-KEM on the Soft and EP11 tokens, and ML-DSA on the CCA token.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## WSL

### WSL image downloads
Version boundary: Changed in Ubuntu 25.04

WSL images are now published at <https://cdimage.ubuntu.com/ubuntu-wsl/>.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Ubuntu Pro for WSL on ARM64
Version boundary: Added in Ubuntu 26.10

The Ubuntu Pro for WSL app is published for ARM64 as well as AMD64.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>
