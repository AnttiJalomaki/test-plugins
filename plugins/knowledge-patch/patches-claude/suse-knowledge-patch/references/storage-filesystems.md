# Storage and Filesystems

## Transactional and immutable systems

### Transactional Server package management

*Leap 15.6 (leap-15.6).*

The installer’s Transactional Server role requires at least 12 GB and mounts the Btrfs root read-only. Use `transactional-update` for package changes and reboot to activate the new snapshot. RPMs whose `%post` scripts write to `/var` or `/srv` are incompatible with this role.

```sh
transactional-update up
transactional-update pkg in PACKAGE
transactional-update pkg rm PACKAGE
```

### Transactional Server rollback

*Leap 15.6 (leap-15.6).*

Boot into the snapshot you want to keep and run `transactional-update rollback` to make it the default, or pass the target snapshot ID to `transactional-update rollback`.

### Transactional Server automatic updates and reboots

*Leap 15.6 (leap-15.6).*

The role updates and reboots daily by default between 03:30 and 05:00. Disable both actions with `systemctl disable --now transactional-update.timer rebootmgr.service`.

### Immutable Mode in the standard installer

*Leap 16.1 (2026-11-suse-linux-opensuse-release-notes).*

Boot the regular Leap 16.1 installation image and select **Immutable Mode** in Agama 24 for a read-only root filesystem with snapshot-based `transactional-update` updates. Immutable Mode replaces standalone Leap Micro and shares Leap's release lifecycle and maintenance updates.

### Transactional update availability

*SLES 16.0 (sles-16-migration).*

Use SLE Micro for hosts that require transactional updates. SLES 16 requires standard package updates.

## Mount semantics and filesystem support

### Read-only mounts with the new mount API

*Leap 16.0 (leap-16.0-guide).*

An initial `mount -o ro` can make the underlying filesystem read-only and prevent later read-write mounts of that filesystem. With Leap 16.0's `util-linux`, scope the first mount's read-only flag to the VFS layer.

```sh
mount -o ro=vfs /dev/sdb1 /mnt/readonly
```

### Filesystem mounts with `lklfuse`

*Leap 16.0 (leap-16.0-guide).*

The `lklfuse` technology preview supports one device per mount and is built without Btrfs support.

### Filesystem support gate

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Drivers can refuse to mount filesystems using unsupported features, especially for read-write mounts. The module parameter `allow_unsupported=1` in `/etc/modprobe.d`, or a value of `1` in `/sys/module/MODULE/parameters/allow_unsupported`, bypasses the gate and puts the system outside vendor support.

### Removed file systems and quota format

*SLES 16.0 (sles-16-migration).*

Move ReiserFS, HFS Plus, and UFS volumes to a supported file system such as Btrfs, XFS, or ext4 before upgrading. Replace quota v1 where it is still in use.

### OCFS2 support removal

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 dropped OCFS2 from its supported filesystem list.

### EROFS module availability

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 removed `erofs` from the kernel module blacklist, so the module can load without a blacklist override.

## Filesystem configuration and encryption

### Empty Btrfs compression value

*SLES 15 SP6 (sles-15-sp6-release-notes).*

An empty Btrfs file compression value resets the default. Use `none` or `no` to disable compression explicitly.

### XFS log stripe-unit alignment

*SLES 16.0 (16.0-rev-2026-08-04).*

XFS log stripe-unit alignment changed. Review explicit log stripe-unit settings in filesystem creation scripts carried forward from earlier releases.

### Software RAID5 with 64 KiB pages

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The stripe size follows the kernel page size by default. On systems with a page size above 4 KiB, set `stripe_size` in 4 KiB multiples up to the page size.

```sh
echo 16384 > /sys/block/md1/md/stripe_size
```

### LUKS2 in YaST

*SLES 15 SP6 (sles-15-sp6-release-notes).*

YaST Partitioner now fully supports LUKS2 for encrypted volumes. [AutoYaST partitioning](https://documentation.suse.com/sles/15-SP6/single-html/SLES-autoyast/#CreateProfile-Partitioning)

## Storage management plug-ins

### libstoragemgmt plug-ins

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Libstoragemgmt 1.9.8 folds the former NetApp plug-in subpackage into the main package and removes the NetApp ONTAP and NexentaStor nstor plug-ins. Review storage automation that names any of those plug-ins.
