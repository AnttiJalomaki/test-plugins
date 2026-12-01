# Storage, kernel, and hardware

## Filesystem and storage migration

### Resilient Storage and GFS2 (RHEL 10 adoption)

RHEL 10 removes the Resilient Storage Add-On, including GFS2 support. Migrate data off GFS2 before upgrading and update provisioning that obtained `sbd` from the Resilient Storage or High Availability repository to use AppStream.

### XFS version and size requirements (RHEL 10 adoption)

Back up data on XFS v4 while it is still mountable, create an XFS v5 filesystem, and restore the data, since RHEL 10 removes v4 mounting support. `mkfs.xfs` requires at least 300 MB, so use ext4 for smaller filesystems.

### VDO administration (RHEL 10 adoption)

The in-kernel `dm-vdo` driver replaces `kmod-kvdo`, and `log_level` is the only VDO-specific sysfs setting that remains. Replace sysfs readers with `dmsetup message vdo0 0 stats`, `dmsetup status vdo0`, or `dmsetup table vdo0` as appropriate.

### Native NVMe multipathing (RHEL 10 adoption)

RHEL 10 removes `nvme_core.multipath` and always enables native NVMe multipath. Migrate NVMe over RDMA or Fibre Channel away from DM Multipath before upgrading.

## Encryption, key handling, and snapshots

### Strict Clevis TPM2 configuration (RHEL 10.2)

`clevis-pin-tpm2` validates the JSON field names at encryption time and rejects unknown fields. Check existing provisioning templates for typos such as `pcrs_ids` and use `pcr_ids`.

### Attestation-gated LUKS unlocking (RHEL 10.2)

Install `clevis-pin-trustee` and bind a volume with `clevis luks bind -d /dev/vdb trustee "$TRUSTEE_JSON"` using the Trustee Key Broker Service configuration as JSON. The pin includes the `60clevis-pin-trustee` dracut module for unlocking a root volume during early boot.

### LUKS2 volume keys in crypttab (RHEL 9.8)

Use `link-volume-key=` in the options field of `/etc/crypttab` to have `systemd-cryptsetup` link the LUKS2 volume key to a specified kernel keyring at activation. Services such as `kdump` can reuse the linked key.

### Cryptsetup token-aware re-encryption (RHEL 9.8)

`cryptsetup reencrypt` in cryptsetup 2.8 accepts LUKS2 tokens, allowing in-place re-encryption of existing token-bound devices. The release also supports inline integrity on NVMe for authenticated encryption and standalone `integritysetup` devices.

### Stratis encrypted-pool keys (RHEL 10.2)

`stratisd` holds encrypted-pool volume keys in its process keyring for automatic pool extension and removes them when the daemon exits or the pool stops or is destroyed. If a V2 encrypted pool lacks its key in the process keyring, `stratis-cli` flags it in the pool listing.

### Snapshot-set operations (RHEL 10.2)

`snapm 0.7.0` adds `snapset mount`, `umount`, `exec`, and `shell` for working with an entire snapshot set. System-role requests for snapshots can set `bootable` to create a directly bootable snapshot set on supported systems.

## Multipath devices, NVMe, and adapter firmware

### Automatic multipath device removal (RHEL 10.2)

Set `purge_disconnected yes` in the `defaults`, `devices`, or `multipaths` section of `multipath.conf` to have `multipathd` remove disconnected SCSI devices after a LUN is unmapped.

### NVMe/TLS PSK import compatibility (RHEL 10.2)

The NVMe/TLS Technology Preview changes PSK derivation to the standard format, affecting keys handled by `nvme-cli` before 2.16 or `libnvme` before 1.16. Use `--compat` when importing keys for an older target and re-provision the PSKs if a target upgrade requires the new format.

### NVMe quirk overrides (RHEL 10.2)

Use `nvme.quirks=` with four-digit hexadecimal vendor and product IDs and comma-separated quirk names. Separate device entries with a hyphen and prefix a quirk with `^` to disable it, as in `nvme.quirks=7710:2267:bogus_nid,^identify_cns-9900:7711:broken_msi`.

### QLE2772C and QLE2872C firmware updates (RHEL 9.8)

Verify the MPI firmware state through `/sys/class/scsi_host/hostXX/mpi_fw_state` before flashing these Fibre Channel adapters. If the interface is absent, use out-of-box `qla2xxx` version 10.02.13.00 or later before retrying.

## Crash dumps and recovery

### LUKS-encrypted crash dumps (RHEL 10.2)

On x86_64, run `kdumpctl setup-crypttab` to arrange for the crash kernel to reuse the LUKS volume key when saving `vmcore` to encrypted storage.

### kdump boot constraints (RHEL 9.8)

`kdump` cannot start on AArch64 with Secure Boot enabled. It also fails on Azure confidential VMs with UKI enabled through `kernel-uki-virt` and `kernel-modules-core`.

### ReaR recovery outputs (RHEL 10 adoption)

For IBM Z, replace `OUTPUT=IPL` with `OUTPUT=RAMDISK` in `/etc/rear/local.conf` and expect `kernel-$RAMDISK_SUFFIX` and `initramfs-$RAMDISK_SUFFIX.img`. The default ISO label changes to `REAR-ISO`, and automation that needs the former label can set `ISO_VOLID=RELAXRECOVER`.

## Kernel configuration and diagnostics

### CPU mitigation and microcode parameters (RHEL 10.2)

On affected x86 systems, `tsa=` defaults to `on`, with `user` for user-to-kernel transitions and `vm` for guest-to-host transitions, while `vmscape=` defaults to `ibpb` and is disabled by `mitigations=off`. Replace `microcode.force_minrev=` with the `force_minrev` option under `microcode=`.

### Scheduler tuning after EEVDF (RHEL 10 adoption)

Use `sched_base_slice` in place of `sched_min_granularity` with the same unit. Remove `sched_wakeup_granularity` from tuning because EEVDF no longer uses it.

### Kernel module ELF section addresses (RHEL 10 adoption)

With `klp-build` and the changed module build process, kernel module sections such as `.text` can have nonzero ELF `sh_addr` values. Update debuggers or in-house symbol resolvers that assumed zero-based module sections.

### Kernel live-patch reporting (RHEL 9.8)

`kpatch` lists CVEs covered by live patches for the running base kernel. Use that list when assessing a host whose on-disk kernel version predates the fixes.

### Cgroup controller discovery (RHEL 9.8)

Set `cgroup_v1_proc=true` on the kernel command line to include cgroup v2 controllers in `/proc/cgroups` for older software that looks there to discover controllers.

### PowerPC BPF trampoline support (RHEL 9.8)

RHEL 9.8 on `ppc64le` supports BPF trampolines and `STRUCT_OPS` features such as `sched_ext`.

### Asynchronous I/O through io_uring (RHEL 9.8)

RHEL 9.8 adds the `io_uring` interface for applications submitting batches of asynchronous I/O operations.

### AF_VSOCK namespaces (RHEL 10.2)

The read-only `net.vsock.ns_mode` is set at namespace creation, with `global` sharing CIDs and connectivity among global namespaces and `local` restricting both to the current namespace. Write `local` to `net.vsock.child_ns_mode` to isolate future children, keeping in mind that the first write locks the setting and local namespaces can create only local children.

### Unified kernel images in BLS (RHEL 10.2)

Put the BLS snippet under `/boot/efi/loader/entries` and use `efi` with the path to the UKI relative to the EFI System Partition.

```text
title RHEL 10.2 unified kernel
version 6.12.0-197.el10.x86_64
efi /EFI/Linux/kernel-6.12.0-197.el10-UKI.efi
```
