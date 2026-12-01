# Storage and Filesystems

## Mount semantics and filesystem support

### Read-only mounts with the new mount API

Leap 16.0 (`leap-16.0-guide`).

An initial `mount -o ro` can make the underlying filesystem read-only and prevent later read-write mounts of that filesystem. With Leap 16.0's `util-linux`, scope the first mount's read-only flag to the VFS layer.

```sh
mount -o ro=vfs /dev/sdb1 /mnt/readonly
```

### Temporary files across reboots

Leap 16.0 (`leap-16.0-guide`).

`/tmp` uses `tmpfs` and loses its contents at reboot. Use a persistent location for state that a job needs after restarting.

### Empty Btrfs compression value

SLES 15 SP6 (`sles-15-sp6-release-notes`).

An empty Btrfs file compression value resets the default. Use `none` or `no` to disable compression explicitly.

### Filesystem support gate

SLES 15 SP6 (`sles-15-sp6-release-notes`).

Drivers can refuse to mount filesystems using unsupported features, especially for read-write mounts. The module parameter `allow_unsupported=1` in `/etc/modprobe.d`, or a value of `1` in `/sys/module/MODULE/parameters/allow_unsupported`, bypasses the gate and puts the system outside vendor support.

### Filesystem mounts with `lklfuse`

Leap 16.0 (`leap-16.0-guide`).

The `lklfuse` technology preview supports one device per mount and is built without Btrfs support.

### EROFS module availability

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 removed `erofs` from the kernel module blacklist, so the module can load without a blacklist override.

### XFS log stripe-unit alignment

SLES 16.0 (`16.0-rev-2026-08-04`).

XFS log stripe-unit alignment changed. Review explicit log stripe-unit settings in filesystem creation scripts carried forward from earlier releases.

### OCFS2 support removal

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 dropped OCFS2 from its supported filesystem list.

### Removed file systems and quota format

SLES 16 migration (`sles-16-migration`).

Move ReiserFS, HFS Plus, and UFS volumes to a supported file system such as Btrfs, XFS, or ext4 before upgrading. Replace quota v1 where it is still in use.

## Provisioning, encryption, and block devices

### Reusing LVM during installation

SLES 15 SP6 (`sles-15-sp6-release-notes`).

YaST's default storage proposal no longer tries to reuse existing LVM configurations. Select reuse explicitly when the volume groups need to be preserved. [YaST storage proposal](https://documentation.suse.com/sles/15-SP6/single-html/SLES-deployment/#yast-installer-reuse-lvm)

### LUKS2 in YaST

SLES 15 SP6 (`sles-15-sp6-release-notes`).

YaST Partitioner now fully supports LUKS2 for encrypted volumes. [AutoYaST partitioning](https://documentation.suse.com/sles/15-SP6/single-html/SLES-autoyast/#CreateProfile-Partitioning)

### Obsolete SCSI block queue setting

SLES 15 SP6 (`sles-15-sp6-release-notes-current`).

Remove `scsi_mod.use_blk_mq` from inherited kernel command lines and modprobe configuration. SLES 15 SP4 removed the option, so the kernel always uses multiqueue block I/O and logs an unknown-parameter warning if it still sees the setting.

### Software RAID5 with 64 KiB pages

SLES 15 SP6 (`sles-15-sp6-release-notes`).

The stripe size follows the kernel page size by default. On systems with a page size above 4 KiB, set `stripe_size` in 4 KiB multiples up to the page size.

```sh
echo 16384 > /sys/block/md1/md/stripe_size
```

## Storage automation and clients

### libstoragemgmt plug-ins

SLES 15 SP6 (`sles-15-sp6-release-notes`).

Libstoragemgmt 1.9.8 folds the former NetApp plug-in subpackage into the main package and removes the NetApp ONTAP and NexentaStor nstor plug-ins. Review storage automation that names any of those plug-ins.

### Ceph client packages in Legacy

SLES 15 SP7 (`sles-15-sp7-release-notes`).

Enable the Legacy Module to keep using `ceph-common`, `libcephfs-devel`, `python3-ceph-common`, `python3-rbd`, or `python3-rgw` on SP7.
