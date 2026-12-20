# Virtualization and Cloud

## Guest boot, shutdown, and migration

### IBM Z guest boot order
Version boundary: Added in 10.0

KVM guests on IBM Z can try up to eight boot devices. Set `order` in each device’s `<boot>` element for `virtio-net`, `virtio-blk`, or `virtio-scsi/cdrom`. The same element can set `loadparm` to choose the device’s boot entry.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### VM actions when the host shuts down
Version boundary: Added in 10.1

Use the `auto_shutdown` options in `/etc/libvirt/virtqemud.conf` to control how VMs are handled when the host shuts down, including saving their memory and restoring it on boot. These options cannot be used together with `libvirt-guests.service`. For new deployments the release notes recommend the `auto_shutdown` options.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Direct kernel boot for Secure Boot guests
Version boundary: Added in 10.1

For a VM configured to boot a kernel directly with Secure Boot enabled, specify the shim under the EFI guest's OS configuration, for example `<shim>/var/lib/libvirt/images/BOOTX64.EFI</shim>` inside `<os firmware="efi">`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Live snapshots and migration on 64-bit ARM hosts
Version boundary: Added in 10.1

On `aarch64` hosts, RHEL supports live VM snapshots and live migration with `virtiofs`. Pre-copy, multi-FD, and post-copy migration can all use TLS encryption and XBZRLE compression on these hosts.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### i440fx machine type and live migration
Version boundary: Deprecated in 10

`i440fx` machine types are scheduled for removal in a future major release. `i440fx-rhel10.0` replaces `i440fx-rhel7.6`. Restart a VM using `i440fx-rhel7.6` after live migration to a RHEL 10 host to work around the boot issue.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Live VM dumps
Version boundary: Removed in 10.1

`virsh dump` fails if invoked with `--live`, which is no longer supported.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Guest storage

### qcow2-v2 image compatibility
Version boundary: Deprecated in 10.1

Image Builder can no longer create qcow2-v2 disk images, and support for the format is deprecated. Use `qemu-img amend` to convert existing images to qcow2-v3.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### SCSI passthrough and reservations for guests
Version boundary: Added in 10.1

VMs can use SCSI passthrough to access host devices such as tape drives and SAN LUNs, and they can use SCSI-3 persistent reservations to coordinate shared storage. Both capabilities cover single-path and multipathed virtual disks and require a supported host release and kernel.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### SCSI persistent reservations during VM migration
Version boundary: Added in 10.2

As a Technology Preview, `<reservations managed="no" migration="yes"/>` preserves SCSI-3 persistent reservations across live migration. Migration with this setting fails when the destination runs a previous QEMU version.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Guest networking

### AF_VSOCK network namespace modes
Version boundary: Added in 10.2

The read-only `net.vsock.ns_mode` reports a namespace's mode. `global` shares CID allocation and connectivity with other global namespaces, and `local` confines both to the namespace. Set `net.vsock.child_ns_mode=local` before creating children to isolate them. The first successful write locks the setting, changes then fail with `EBUSY`, and selecting `global` from a local namespace fails with `EPERM`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### DHCP hostnames with libvirt passt
Version boundary: Added in 10.2

For a VM NIC using `passt`, specify either or both optional attributes on the backend, for example `<backend type="passt" hostname="vm1" fqdn="vm1.example.com."/>`. These options integrate with passt's DHCP and DHCPv6 support.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Realtime kernels and guest protection

### Realtime kernel packaging for KVM
Version boundary: Changed in 10.1

The realtime kernel package includes the KVM modules. The separate `kernel-rt-kvm` package is no longer built.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Encryption of libvirt secrets
Version boundary: Added in 10.2

The `virt-secrets-init-encryption` service defaults to systemd credential sealing for libvirt secrets such as vTPM keys. Set a custom encryption key or disable automatic encryption through `/etc/libvirt/secret.conf`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### SEV-SNP on RHEL virtualization hosts
Version boundary: Added in 10.2

As a Technology Preview, RHEL hosts with AMD CPUs can use SEV-SNP to protect guest memory. You must use the `snphost` package to configure it on the host.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Cloud images and repositories

### Public disk image defaults
Version boundary: Changed in 10.0

Public disk images such as AWS and KVM images omit a separate `/boot` partition. RHEL disk images default to `C.UTF-8` and UTC and use predictable interface names because Image Builder dropped `net.ifnames=0`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Cloud image repository selection
Version boundary: Changed in 10.1

Instances launched from eligible marketplace images automatically receive content and updates from the Red Hat CDN. RHUI repositories are disabled by default for these instances.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>
