# Virtualization, Containers, and High Availability

## Container images, runtimes, and clients

### Default container registries

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The default registry configuration drops Docker Hub and the openSUSE Registry. Add the registries you use to `/etc/containers/registries.conf`.

### RPM database in SLE 15 containers

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

The `suse/sle15` image switched its RPM database from Berkeley DB to NDB in SP3. Image scanners, diff tools, and builders that inspect the image with the host's `rpm` need an NDB-capable host, such as SLE 15 SP2 or newer.

### STIG base container image

*SLES 15 SP7 (sles-15-sp7-release-notes).*

A STIG-compliant SLE Base Container Image is available from the DoD Iron Bank repository.

### Docker 24 package option

*SLES 15 SP7 (sles-15-sp7-release-notes).*

The default `docker` package moves from 24 to 27 at SP7 GA. Install `docker-stable` when a deployment needs the separately packaged 24 series.

### Python Podman client transition

*Leap 15.6 (leap-15.6).*

The `python-podman` RPM now ships the `containers/podman-py` client. Check scripts written for the previous `containers/python-podman` client when upgrading.

### Kiwi KubeVirt container disk images

*SLES 16.0 (16.0-rev-2026-08-04); SLES 16.0 (sles-16-release-notes).*

Kiwi can build images in the KubeVirt `containerdisk` format.

Set the OEM image's `format` attribute to choose the disk format and OCI transport. Kiwi puts the disk image at `/disk` inside the resulting container image.

```text
format="oci:qcow2:docker://registry.example.com/kubevirt-disk:latest"
```

## Virtualization networking and device attachment

### libvirt networking alongside Docker

*Leap 16.0 (leap-16.0-guide).*

If guests lose network access while Docker runs, set the libvirt network backend in `/etc/libvirt/network.conf` and assign the default bridge to the `libvirt` firewalld zone.

```ini
firewall_backend = "iptables"
```

```sh
firewall-cmd --add-interface=virbr0 --zone=libvirt --permanent
firewall-cmd --reload
systemctl restart libvirtd
```

### SR-IOV attachments in Cockpit

*SLES 16.0 (sles-16-release-notes).*

An SR-IOV virtual function attached to a guest via Cockpit's direct-attachment mode can fail to obtain an IPv4 address. Configure the virtual function as a `hostdev` device.

### Open vSwitch Python package name

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Update package dependencies that name `python3-ovs` to `python3-openvswitch`.

## Hypervisors, management, and guest conversion

### Xen host and guest support

*Leap 16.0 (leap-16.0-guide).*

KVM replaces the Xen hypervisor. Existing Xen guests can boot using HVM or PVH after migrating away from Xen PV.

### KVM guests inside a PowerVM LPAR

*Leap 16.0 (leap-16.0-guide).*

With PowerVM firmware 1060.10, a KVM-enabled LPAR can host guests managed with standard tools such as `virsh`. This type of LPAR uses dedicated cores.

### Modular libvirt daemons

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Libvirt 10.0 defaults to modular daemons. To return to the monolithic setup, disable the individual daemons and enable `libvirtd`.

### QEMU 8.2 guest device and migration support

*SLES 15 SP6 (sles-15-sp6-release-notes).*

QEMU 8.2 adds virtio sound, the `hv-balloon` dynamic memory device for Hyper-V guests, UFS emulation, and GraniteRapids and SapphireRapids CPU models. VFIO live migration graduates from experimental status, and `dump-guest-memory` supports the standard kdump format.

### libguestfs 1.52 interface changes

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Tar APIs accept LZMA and Zstandard, and `guestfish --key` accepts LVM mapper paths and an `all:` selector to try a key on every device. `virt-customize` adds `--chown` and `--tar-in`, and `virt-dib` is removed.

### Parallel disk copies with virt-v2v

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Virt-v2v 2.7.7 accepts `--parallel=N` to copy multiple guest disks concurrently during conversion.

```sh
virt-v2v -i disk guest.qcow2 -o local -os /var/lib/libvirt/images --parallel=2
```

### KubeVirt support window

*SLES 15 SP6 (sles-15-sp6-release-notes).*

KubeVirt has L3 support on the two most recent available versions during the product lifecycle. LTSS and Extended Support exclude KubeVirt.

### Sanlock removal

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 removes `sanlock`. Check virtual machine locking configurations for that dependency before upgrading.

## Guest boot firmware and CPU requirements

### UEFI KVM guest startup

*SLES 16.0 (16.0-rev-2026-08-04).*

UEFI guests can fail to start under KVM on SLES 16.0.

### x86-64 CPU baseline in QEMU

*SLES 16.0 (sles-16-release-notes).*

SLES 16.0 guests require x86-64-v2 or newer and may crash during boot if QEMU exposes an older CPU model. Use `-cpu host` on a host that meets the baseline.

### OVMF boot images

*Leap 16.0 (leap-16.0-guide).*

OVMF images ship with iSCSI boot disabled. The 2 MB OVMF image is scheduled for removal in Leap 16.1.

### SEV guest firmware and ISO installation

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Use the unified `ovmf-x86_64-sev.bin` image for a measured variable store because the split `ovmf-x86_64-sev-{code,vars}.bin` images are deprecated. For SEV guest installs use `virt-install --location`, a disk image, or PXE because `--cdrom` ISO installs fail in that environment.

### Split SEV firmware removal

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 removes `ovmf-x86_64-sev-code.bin` and `ovmf-x86_64-sev-vars.bin`. Update guest definitions and image build scripts that pin either path to use `ovmf-x86_64-sev.bin`.

## Confidential guests

### Confidential KVM guests

*Leap 16.0 (leap-16.0-guide).*

The kernel includes TDX support, with QEMU and libvirt integration still pending in the release notes. The shipped stack supports SEV-SNP on third-generation EPYC (Milan) or newer with SEV-SNP enabled in firmware.

### TDX virtualization

*SLES 16.0 (16.0-rev-2026-08-04).*

The SLES 16.0 virtualization stack includes libvirt and QEMU integration for TDX confidential guests.

### Confidential Computing Module

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The x86-64 Confidential Computing Module provides tools to deploy confidential guests with remote attestation. It is disabled by default and available as an unsupported technology preview.

### SEV-SNP host tools

*SLES 16.0 (sles-16-release-notes).*

The `snphost` package is available in SLES 16.0 for managing SEV-SNP hosts.

## High Availability and SAP central services

### High Availability stack migration

*SLES 16.0 (sles-16-migration).*

SLE HA 16 ships Pacemaker 3 and Corosync 3 and packages fence agents individually, so provision each agent the cluster uses. Migrate shared volumes to read-write GFS2, which is available only with SLE HA.

### ENSA shared-filesystem HA

*SLES 16.0 (sles-16-release-notes).*

The filesystem-based high-availability solution for ENSA1 and ENSA2 central services is outside SLES 16.0 support. [ENSA support details](https://www.suse.com/releasenotes/x86_64/SLE-SAP/15-SP7/index.html#jsc-PED-11566)
