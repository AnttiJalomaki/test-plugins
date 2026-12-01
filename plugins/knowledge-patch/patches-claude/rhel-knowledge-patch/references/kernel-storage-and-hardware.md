# Kernel, Storage, and Hardware

## Configure kernel features, memory, and boot

### Runtime EFI pstore activation (10.0)

On a UEFI system with no pstore backend registered, run `echo N > /sys/module/efi_pstore/parameters/pstore_disable` to register EFI pstore without a reboot.

### Waived kernel features (10.0)

Waived kernel features are disabled by default. The `rh_waived` kernel boot parameter opts in to their use.

### io_uring availability, controls, and support (10.0; 10.2)

**10.0:** `io_uring` is a Technology Preview and defaults to `kernel.io_uring_disabled=2`, which prevents creation of new rings. `sysctl -w kernel.io_uring_disabled=0` allows all processes to create rings. Setting it to `1` permits `CAP_SYS_ADMIN` or membership in the group configured by `kernel.io_uring_group`, which defaults to `-1`.

**10.2:** RHEL 10.2 supports the `io_uring` interface, which was a Technology Preview in 10.0.

### Shared-memory huge pages (10.1)

Use `transparent_hugepage_shmem=` to set the allocation policy of the internal shmem mount, and `thp_shmem=` to set a per-size default. For example, `thp_shmem=2M:within_size` applies that policy to 2 MiB pages.

### Kernel mitigation options (10.1)

`indirect_target_selection=on` and `tsa=on` are defaults on affected CPUs. `indirect_target_selection=vmexit` selects guest/host isolation and requires current microcode for the IBPB fix, while `tsa=user` or `tsa=vm` narrows mitigation to that transition.

### ARM KVM boot modes (10.1)

`kvm-arm.mode=protected` enables guests whose state is private from the host and disables host kexec and hibernation. The experimental `kvm-arm.mode=nested` requires VHE and Armv8.4 with FEAT_NV2.

### Real-time kernel packaging and entropy defaults (10.1)

The real-time kernel includes KVM modules directly, so the separate `kernel-rt-kvm` package is removed. `rng-tools` disables the jitter entropy source by default, and hosts without hardware entropy can enable it in `/etc/sysconfig/rngd`.

### Secure Boot shim trust (10.1)

The signed `aarch64` shim now uses the UEFI CA 2023 signing chain. Check firmware trust for that CA when deploying on ARM with Secure Boot enabled.

### Microcode boot option migration (10.2)

Replace the removed x86 argument `microcode.force_minrev=` with the `force_minrev` option of `microcode=` to control minimum microcode revision enforcement.

### Unified kernel images in BLS (10.2)

Put the BLS snippet under `/boot/efi/loader/entries/` and use the `efi` key to point to a unified kernel image on the EFI System Partition, for example `efi /EFI/Linux/kernel-6.12.0-197.el10-UKI.efi`.

### GPU and accelerator driver installation (10.1)

Install the AppStream `rhel-drivers` package and run `rhel-drivers install --auto-detect` to install matching driver stacks from the RHEL extensions and supplementary channels. The kernel drivers are signed for Secure Boot and receive updates through DNF.

## Capture crash dumps

### Crash-dump loading and log extraction (10.0)

Use the `kexec_file_load` syscall in place of the removed `kexec_load` on all architectures. To extract the kernel log from a vmcore on kernels 5.10 and later, use `makedumpfile --dump-dmesg vmcore dmesg.txt` in place of `crash --log`.

### Kdump to encrypted storage (10.2)

On x86_64, run `kdumpctl setup-crypttab` to pass the LUKS volume key to the crash kernel so it can write `vmcore` to encrypted storage.

## Configure multipath storage

### Device-mapper multipath reload and socket activation (10.0)

`multipathd` still starts at boot, but `multipathd.socket` is disabled by default, so block-device events and client commands may leave a stopped daemon stopped. A normal reload now updates only changed devices. Use `multipathd reconfigure all` to reload every device.

### Multipath target-port-group selection (10.0)

`detect_pgpolicy` defaults to `yes` and selects `group_by_prio` for ALUA or sysfs prioritizers, overriding a configured grouping policy. Enable `detect_pgpolicy_use_tpg` to select `group_by_tpg` for eligible paths, or set `detect_pgpolicy no` to honor the configured policy. `group_by_tpg` requires every path to use the `alua` or `sysfs` prioritizer.

```conf
defaults {
    detect_pgpolicy yes
    detect_pgpolicy_use_tpg yes
}
```

### Removed multipath settings (10.0)

Remove `multipath_dir`, `config_dir`, `bindings_file`, `wwids_file`, `prkeys_file`, `getuid_callout`, and `disable_changed_wwids` from migrated `multipath.conf` files. Older `default_*` settings for selector, path grouping, UID, features and path checking are also unrecognized.

### Multipath socket access from containers (10.1)

Bind-mount `/run/multipathd.socket` into a container to access the host multipath daemon. The daemon also continues to listen on its abstract socket.

### Unmapped multipath devices (10.2)

Set `purge_disconnected yes` in the `defaults`, `devices`, or `multipaths` section of `multipath.conf` to have `multipathd` remove disconnected SCSI devices when a LUN is unmapped.

### Native NVMe multipathing (10.0)

Native NVMe multipathing is always enabled and `nvme_core.multipath` was removed. Migrate NVMe over RDMA or Fibre Channel from DM Multipath to native multipathing before an upgrade.

## Manage NVMe devices and encrypted storage transports

### NVMe self-encrypting drive automation (10.0)

Use `nvme sed discover /dev/nvme0n1` to inspect Opal support. The `initialize`, `lock`, `unlock`, `password`, and `revert` subcommands automate device operations, and `revert -e` erases the drive.

### NVMe device quirks (10.2)

Use the kernel argument `nvme.quirks=7710:2267:bogus_nid,^identify_cns` to override quirks by vendor and product ID. Separate device entries with hyphens and quirk names with commas, and prefix a quirk with `^` to disable it.

### NVMe namespace names after reboot (10.1-update-2)

The updated 10.1 kernel restores synchronous NVMe namespace scanning. This fixes the reassignment of `/dev/nvmeXnY` names across reboots that was introduced by asynchronous namespace scanning.

### NFS and NVMe transport encryption (10.0)

NFS over TLS is fully supported. General-purpose kernel TLS and NVMe/TCP encryption with TLS pre-shared keys are Technology Previews. NVMe/TCP boot via the NVMe Boot Firmware Table (NBFT) is also a Technology Preview on select server platforms.

### NVMe/TCP TLS key compatibility (Technology Preview) (10.2)

The TLS PSK derivation change affects keys imported with `nvme-cli` before 2.16 or `libnvme` before 1.16. Use `--compat` when importing a PSK for an older target, or re-provision the PSK if the target has upgraded and still rejects it.

## Manage LVM, VDO, RAID, and snapshots

### VDO control and reporting interfaces (10.0)

The in-kernel `dm-vdo` driver replaces `kmod-kvdo`. For target statistics and configuration, use `dmsetup message <name> 0 stats`, `dmsetup status <name>`, or `dmsetup table <name>` in place of VDO-specific sysfs files.

### Periodic RAID consistency checks (10.0)

`raid-check.service` is enabled and scheduled by default after boot.

### LVM RAID recovery (10.1)

`lvconvert --repair /dev/VG/LV` can reintegrate temporarily missing RAID4, RAID5, or RAID6 devices after they reappear, even when the number lost exceeded the array's redundancy. Unmount the filesystem and deactivate the volume before repairing it.

### LVM persistent reservations (10.2)

Manage persistent reservations at volume-group scope with `lvmpersist(8)` when multiple hosts use shared block storage.

### Bootable snapshots and snapshot-set inspection (10.0; 10.2)

**10.0:** The `snapm` package provides system-state snapshots and integrates with Boom Boot Manager to boot or roll back to those snapshots.

**10.2:** Snapshot Manager 0.7 adds `snapm snapset mount`, `umount`, `exec`, and `shell` to mount snapshot sets and run commands or shells inside them.

## Migrate and check filesystems

### XFS V4 format removal (10.0)

RHEL 10 cannot mount XFS V4 filesystems. Migrate by backing up the files, creating an XFS V5 filesystem, and restoring the files.

### Online XFS checking and shrinking (10.0)

`xfs_scrub` can check mounted metadata as a Technology Preview, with repair still offline. Preview shrinking via `xfs_growfs` is limited to unused space in the final allocation group. Mounting XFS with blocks larger than the system page size is a separate Technology Preview.

### XFS format defaults and compatibility (10.0-update-2)

New XFS filesystems with metadata CRCs (`crc=1`) enable `nrext64` by default, and RHEL 9.8 can mount filesystems with `metadir`. Update third-party metadata readers to handle `nrext64`, `parent`, and `metadir`.

### XFS zoned format support (10.0-update-2)

Avoid creating XFS filesystems with `zoned` for RHEL deployments. The kernel configuration lacks the realtime subvolume support this format requires, so these filesystems might fail to mount.

### GFS2 support boundary (10.0)

The Resilient Storage Add-On, including GFS2, is unsupported on RHEL 10 hosts. The `gfs2` system role on a RHEL 10 control node can still configure GFS2 and associated Pacemaker resources on a RHEL 9 cluster.

### SMB reparse points (10.0)

The CIFS client creates native SMB symlinks by default. Use `reparse=nfs` or `reparse=wsl` as a mount option to create special files through the corresponding reparse-point format.
