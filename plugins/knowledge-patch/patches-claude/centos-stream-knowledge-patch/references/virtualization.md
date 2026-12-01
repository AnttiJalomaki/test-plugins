# Virtualization

## Guest compatibility and conversion

### Libvirt i440fx machine type

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Before moving a guest that uses `pc-i440fx-rhel7.6` to a RHEL 10 host, inspect it with `virsh dumpxml VM` and use `virsh edit VM` to select `pc-i440fx-rhel10.0` where the type is available. The old type cannot boot on RHEL 10, and the i440fx family is deprecated.

### Legacy virtualization conversion and migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 drops `virt-p2v` and `virt-v2v` conversion from RHEL 5 Xen, and removes `virt-v2v -o rhv-upload`, `-o rhv`, and `-o vdsm`. Use a supported transport for VM moves because RDMA migration is unsupported.

### Cockpit VM graphics defaults

*RHEL 9.8.*

VMs created in Cockpit now use VNC graphics by default. Existing setup scripts that expect Cockpit to add a SPICE device need to configure that device explicitly.

## Guest identity, secrets, and processor features

### Libvirt passt guest identity

*RHEL 10.2.*

Set either or both optional attributes on the `passt` network backend to provision guest identity through DHCP or DHCPv6.

```xml
<backend type='passt' hostname='vm1' fqdn='vm1.example.com.'/>
```

### Libvirt secret encryption

*RHEL 10.2.*

The `virt-secrets-init-encryption` service encrypts libvirt secrets, including vTPM keys, through systemd credential sealing by default. Use `/etc/libvirt/secret.conf` to supply a custom key or change the automatic encryption setting.

### Automatic Hyper-V enlightenments

*RHEL 9.8.*

Use `<hyperv mode='host-model'/>` inside the domain's `<features>` element to enable the Hyper-V enlightenments available on the host.

## Live migration and shared SCSI storage

### Switching live migration from precopy to postcopy

*RHEL 9.8.*

A live migration can start with `multifd` precopy and switch to postcopy without restarting the migration. Parallel channels apply during precopy only.

### SCSI devices and reservations in guests

*RHEL 9.8.*

On supported host kernels, VMs can use SCSI passthrough and SCSI-3 persistent reservations with both single-path and multipathed disks. This allows guest clusters to coordinate access to shared SAN LUNs.

### SCSI reservation live migration

*RHEL 10.2.*

The Technology Preview preserves SCSI-3 persistent reservations across live migration when the disk's `reservations` element has `managed="no"` and `migration="yes"`. Migration fails if the destination uses an older QEMU.
