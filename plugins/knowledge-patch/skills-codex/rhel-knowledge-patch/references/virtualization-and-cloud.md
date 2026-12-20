# Virtualization and Cloud

## Cloud network preparation for upgrades

### Cloud networking before a Leapp upgrade (10.0)

`cloud-init` now defaults to NetworkManager. On RHEL 9.6, convert legacy `ifcfg` profiles created by `cloud-init` to keyfiles before upgrading. For an interface named `enp1s0` with the default old connection name, use the following as root.

```sh
nmcli connection modify "System enp1s0" connection.id "cloud-init enp1s0"
nmcli connection migrate /etc/sysconfig/network-scripts/ifcfg-enp1s0
cd /etc/NetworkManager/system-connections
mv "cloud-init enp1s0.nmconnection" cloud-init-enp1s0.nmconnection
nmcli connection reload
```

### Preserving network configuration on ESXi upgrades (10.0)

Before rebooting an ESXi guest during the 9.6 to 10.0 upgrade, remove `disable_vmware_customization` from `/etc/cloud/cloud.cfg`. This works around `cloud-init` falling back to the `None` data source and rewriting the network configuration.

## Guest boot devices, firmware, and kernel images

### Virtual machine boot order on s390x (10.0)

KVM guests can try up to eight `virtio-net`, `virtio-blk`, and `virtio-scsi/cdrom` boot devices. Set device order in the domain XML using `<boot order='2'/>` and use `loadparm` on the same element to select a boot entry.

### Unified Kernel Image for guests (10.0)

`kernel-uki-virt` supplies the supported Unified Kernel Image. A conventional-kernel system can lose its conventional kernel if `kernel-uki-virt` is uninstalled through a package manager in 10.0.

### VM firmware and storage (10.1)

For direct kernel boot of a Secure Boot guest, configure `<shim>/var/lib/libvirt/images/BOOTX64.EFI</shim>` under the guest's `<os firmware="efi">` element. Use an `<iothreads>` element to assign multiple I/O threads to one `virtio-scsi` device, and enable SCSI passthrough as needed. SCSI-3 Persistent Reservations work with single-path and multipathed disks on supported hosts.

## Migration, shutdown, and supported image formats

### Virtualization migration boundaries (10.0)

Support for migrating guests between aarch64 hosts requires matching CPU types and page sizes. RDMA-based VM migration is unsupported. `virt-v2v` removed the `-o rhv-upload`, `-o rhv`, and `-o vdsm` export modes.

### VM migration and shutdown controls (10.1)

For live pre-copy migration, use `virsh migrate --live --available-switchover-bandwidth …` to specify the bandwidth when automatic measurement is unreliable. Multi-FD pre-copy can transition to post-copy, and the `auto_shutdown` options in `/etc/libvirt/virtqemud.conf` can save and restore guests if `libvirt-guests.service` is disabled.

### VM support boundaries (10.1)

`virsh dump --live` now fails, and Image Builder can no longer build qcow2-v2 images. Use `qemu-img amend` to migrate deprecated qcow2-v2 images to qcow2-v3.

### QEMU migration TLS priority (10.1-update-2)

Set `migrate_tls_priority` in `/etc/libvirt/qemu.conf` if the default TLS priority causes live migration compatibility problems.

### SCSI persistent reservations during live migration (Technology Preview) (10.2)

Use `<reservations managed="no" migration="yes"/>` for the guest disk to preserve SCSI-3 Persistent Reservation state during live migration. The destination must use a QEMU version that supports the feature.

## Architecture-specific and confidential virtualization

### ARM KVM boot modes (10.1)

`kvm-arm.mode=protected` enables guests whose state is private from the host and disables host kexec and hibernation. The experimental `kvm-arm.mode=nested` requires VHE and Armv8.4 with FEAT_NV2.

### ARM and s390x virtualization (10.1)

On `aarch64`, RHEL now supports live snapshots, live migration with `virtiofs`, and pre-copy, Multi-FD, and post-copy migration with additional options such as TLS and XBZRLE. On `s390x`, `virtio-mem` supports dynamic guest memory changes and `virsh hypervisor-cpu-models` lists recognized CPU models.

### Confidential virtualization previews (10.1)

TDX and SEV-SNP host enablement are Technology Previews, with `snphost` required for SEV-SNP host configuration. Arm CCA is a guest-only Technology Preview, and `trustee-guest-components` adds a preview of guest attestation and retrieval of confidential resources from a Trustee server.

## Guest secrets, DHCP identity, and Hyper-V features

### Libvirt secrets encryption (10.2)

The `virt-secrets-init-encryption` service encrypts libvirt secrets, including vTPM keys, using systemd credential sealing by default. Set the encryption mode or custom key in `/etc/libvirt/secret.conf`.

### Passt guest hostname and domain (10.2)

Use the optional `hostname` and `fqdn` attributes on the passt backend to set the guest's DHCP identity in libvirt domain XML.

```xml
<backend type="passt" hostname="vm1" fqdn="vm1.example.com."/>
```

### Host-model Hyper-V enlightenments (10.2)

Use `<hyperv mode="host-model"/>` under the libvirt domain's `<features>` element to enable the set of Hyper-V enlightenments supported by the host.
