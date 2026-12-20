# Kernel, Storage, and Hardware

## Kernel interfaces, parameters, and drivers

### io_uring availability and default
Version boundary: Changed in 10.0

`io_uring` is a Technology Preview and `kernel.io_uring_disabled=2` blocks new instances for every process by default. Set it to `1` to permit processes with `CAP_SYS_ADMIN` or membership in the group configured by `kernel.io_uring_group`, or to `0` to permit all processes. Existing instances remain usable.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### io_uring support
Version boundary: Changed in 10.2

The asynchronous I/O interface `io_uring` graduates from Technology Preview to supported status.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### x86 microcode minimum revision parameter
Version boundary: Removed in 10.2

Use `microcode=force_minrev` in place of `microcode.force_minrev=` to set minimum revision enforcement for the x86 runtime microcode loader.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### AF_VSOCK network namespace modes
Version boundary: Added in 10.2

The read-only `net.vsock.ns_mode` reports a namespace's mode. `global` shares CID allocation and connectivity with other global namespaces, and `local` confines both to the namespace. Set `net.vsock.child_ns_mode=local` before creating children to isolate them. The first successful write locks the setting, changes then fail with `EBUSY`, and selecting `global` from a local namespace fails with `EPERM`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Watchdog for fanotify permission events
Version boundary: Added in 10.2

Write a timeout to `/proc/sys/fs/fanotify/watchdog_timeout` to enable the watchdog, which is disabled by default. It records the task name and PID in the system log when a permission event causes a hang.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Per-size shared-memory huge pages
Version boundary: Added in 10.1

`thp_shmem=2M:within_size` selects the `within_size` huge page policy for 2 MiB pages on the kernel’s internal shared-memory mount. The argument accepts individual sizes and ranges, and it can be repeated to set policies for multiple sizes.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Realtime kernel packaging for KVM
Version boundary: Changed in 10.1

The realtime kernel package includes the KVM modules. The separate `kernel-rt-kvm` package is no longer built.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Accelerator drivers through AppStream
Version boundary: Added in 10.1

The `rhel-drivers` installer in AppStream can install partner GPU and AI accelerator stacks such as NVIDIA CUDA and AMD ROCm from the Extensions and Supplementary channels. Kernel drivers are signed and work with Secure Boot, and regular updates use DNF.

```sh
dnf install rhel-drivers
rhel-drivers install --auto-detect
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Kernel images, boot entries, and crash dumps

### Unified kernel images in BLS entries
Version boundary: Added in 10.2

Put the BLS snippet in `/boot/efi/loader/entries` and use `efi` to name the unified kernel image relative to the EFI System Partition. For example:

```text
title RHEL 10.2 UKI
version 6.12.0-197.el10.x86_64
efi /EFI/Linux/kernel-6.12.0-197.el10-UKI.efi
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Removing the virtual-machine UKI package
Version boundary: unversioned, documented as of 2026-12-20

Uninstalling `kernel-uki-virt` while the system runs a conventional kernel can also remove that kernel. To avoid this, the release notes direct administrators to remove the contents of `kernel-uki-virt` manually and prohibit using `dnf`, `yum`, or `rpm` for the removal.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Kernel argument values in the bootloader role
Version boundary: Changed in 10.1

The `bootloader` system role rejects Boolean and null values for kernel arguments. Quote a literal value such as `value: "on"` so YAML passes it as a string.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Kdump to encrypted storage
Version boundary: Added in 10.2

On x86_64, run `kdumpctl setup-crypttab` to opt in to passing the LUKS volume key to the crash kernel so it can write `vmcore` to a LUKS-encrypted volume.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Multipathing, NVMe, and SCSI

### Device-mapper multipath reload and socket activation
Version boundary: Changed in 10.0

`multipathd` still starts at boot, but `multipathd.socket` is disabled by default, so block-device events and multipath commands do not restart a stopped daemon. `systemctl reload multipathd.service` and `multipathd reconfigure` reload only changed devices. Use `multipathd reconfigure all` to reload every device.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### File-based multipathd command socket
Version boundary: Added in 10.1

`multipathd` listens for commands on `/run/multipathd.socket` alongside its abstract socket. Bind-mount the file socket into a container to communicate with the host daemon.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Purging unmapped SCSI devices with multipathd
Version boundary: Added in 10.2

Set `purge_disconnected yes` in the `defaults`, `devices`, or `multipaths` section of `multipath.conf` to have `multipathd` remove disconnected SCSI devices automatically.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### ALUA target-port-group selection
Version boundary: Added in 10.0

For ALUA or sysfs prioritizers, `detect_pgpolicy` defaults to `yes` and selects `group_by_prio`. Enable `detect_pgpolicy_use_tpg` to group by ALUA target port group, which keeps membership stable when priorities change. All paths on a `group_by_tpg` device need the `alua` or `sysfs` priority function.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Native NVMe multipathing
Version boundary: Changed in 10.0

Native NVMe multipath is permanently enabled, and `nvme_core.multipath` was removed. DM Multipath is no longer supported for NVMe over RDMA or Fibre Channel.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### NBFT configuration for NVMe/TCP boot
Version boundary: Changed in 10.1

`nm-initrd-generator` reads the NVMe Boot Firmware Table and creates the required connections during early boot, replacing the `95nvmf` dracut module for that setup. NVMe/TCP boot using NBFT is a Technology Preview on select server platforms.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### NVMe device quirks on the kernel command line
Version boundary: Added in 10.2

Use `nvme.quirks=` to augment the built-in quirks by four-digit hexadecimal vendor and product ID. Separate quirks with commas and devices with hyphens, and prefix a quirk with `^` to disable it.

```text
nvme.quirks=7710:2267:bogus_nid,^identify_cns-9900:7711:broken_msi
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### NVMe/TCP TLS key imports
Version boundary: Changed in 10.2

NVMe/TLS remains a Technology Preview, but standard PSK derivation changes what `gen-tls-key` and `check-tls-key` accept compared with `nvme-cli` before 2.16 and `libnvme` before 1.16. Use `--compat` when importing a PSK for an existing out-of-spec target and reprovision the PSKs if connections still fail with that flag after upgrading the target.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## VDO, LVM, and RAID

### VDO statistics and control
Version boundary: Changed in 10.0

The in-kernel `dm-vdo` driver replaces `kmod-kvdo`. VDO-specific sysfs settings were removed apart from the module’s `log_level`. Use `dmsetup message stats`, `dmsetup status`, or `dmsetup table` for statistics and configuration reporting.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### LVM RAID repair after missing devices return
Version boundary: Changed in 10.1

`lvconvert --repair /dev/VG/LV` can reintegrate temporarily missing devices into RAID4, RAID5, or RAID6 once they reappear, even if the outage exceeded the RAID level's fault tolerance. Unmount the filesystem and deactivate the LV before repair.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Automatic RAID consistency checks
Version boundary: Changed in 10.0

`raid-check.service` is enabled by default and runs RAID consistency checks at scheduled intervals after boot.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Persistent reservations on LVM volume groups
Version boundary: Added in 10.2

LVM can manage persistent reservations at the volume-group level to control access to shared block storage. See the shipped `lvmpersist(8)` man page.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## XFS maintenance and compatibility

### XFS V4 mounts
Version boundary: Removed in 10.0

RHEL 10 cannot mount XFS filesystems with the V4 on-disk format. To migrate the data, back it up on the old filesystem, create a V5 filesystem with `mkfs.xfs`, and restore the backup.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### XFS extent counters and on-disk compatibility
Version boundary: Changed in 10.0

New filesystems default to `nrext64` for larger extent counters, which requires the `mkfs.xfs -m crc=1` format. Third-party metadata parsers must handle the layouts introduced by `nrext64`, `parent`, and `metadir`. RHEL 9.8 and later can mount and read newer formats such as `metadir`. The `zoned` feature requires kernel options that are disabled in RHEL, so it is unavailable in supported environments.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Online XFS checking and shrinking
Version boundary: Added in 10.0

`xfs_scrub` can check mounted XFS metadata as a Technology Preview, with online repair disabled. Limited shrinking via `xfs_growfs` is also a Technology Preview. The requested size must be within the last allocation group, and the range removed must contain neither data nor metadata.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### XFS blocks larger than the system page
Version boundary: Added in 10.1

Mounting XFS filesystems with blocks larger than the system page is a Technology Preview. For example, an XFS filesystem with 16 KiB blocks can be mounted on an x86-64 system with 4 KiB pages.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## System snapshots

### RPM database location for system snapshots
Version boundary: Changed in 10.0

The RPM database moved from `/var/lib/rpm` to `/usr/lib/sysimage/rpm`. A system snapshot that includes `/usr` now includes the RPM database for rollback.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Snapshot Manager mount and comparison commands
Version boundary: Added in 10.2

With `snapm` 0.7.0, use the `snapset mount` and `snapset umount` subcommands to mount or unmount entire snapshot sets, or `snapset exec` and `snapset shell` to run a command or shell in one. The difference engine can compare snapshot sets with each other or with the running system and emit formats such as `json`, `diff`, and `tree`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>
