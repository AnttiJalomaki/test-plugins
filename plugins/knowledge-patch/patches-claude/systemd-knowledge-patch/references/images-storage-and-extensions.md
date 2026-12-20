# Images, Storage, and Extensions

## Image discovery, imports, and mount stacks

### Versioned image directories
Version boundary: Added in v256

`systemd-vpick` selects the newest eligible version by filename from a `.v/` directory. Consumers including `systemd-nspawn`, `systemd-dissect`, `systemd-portabled`, and unit settings such as `RootImage=` can take the directory directly. For example, `RootImage=/var/lib/machines/myapp.raw.v/` selects `myapp_2.0.raw` over `myapp_1.0.raw` when both are eligible.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### User services and containers can mount DDIs
Version boundary: Added in v256

`systemd-dissect` can access Discoverable Disk Images (DDIs) unprivileged, user services can use `RootImage=`, and unprivileged `systemd-nspawn --image=` can boot a suitable DDI. `systemd-mountfsd` requires Verity information for the image or interactive polkit authentication.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Image transfers beyond machine images
Version boundary: Added in v256

`importctl` uses `systemd-importd` to transfer system extension, configuration extension, and portable service images as well as machine images. It exposes `pull-tar`, `pull-raw`, `import-tar`, `import-raw`, `import-fs`, `export-tar`, `export-raw`, `list-transfers`, and `cancel-transfer`.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Images can be downloaded declaratively at boot
Version boundary: Added in v257

`systemd-import-generator` creates image download jobs from the kernel command line or system credentials. It can fetch system or configuration extensions, portable services, nspawn containers, and vmspawn VMs at boot.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### An initrd download can supply the root block device
Version boundary: Added in v258

The `blockdev` flag attaches the downloaded image to a loop device, and `bootorigin` resolves the image URL relative to the network-booted UKI's URL. For example, use `rd.systemd.pull=raw,machine,blockdev,bootorigin:rootdisk:image.raw.xz root=/dev/disk/by-loop-ref/rootdisk.raw-part2` when the root filesystem is on partition 2. Downloads default to runtime storage for `rd.systemd.pull=` and persistent storage for `systemd.pull=`.

Source: systemd-v258-news.md

### The initrd can use the full disk image dissector
Version boundary: Added in v258

Pass `root=dissect mount.usr=dissect` to discover the root and `/usr` filesystems using the full DDI dissector, including version selection, image policy, and discovery of embedded Verity hashes and signatures.

Source: systemd-v258-news.md

### The shipped image import keyring uses a PGP suffix
Version boundary: Changed in v258

The default import keyring moves from `/usr/lib/systemd/import-pubring.gpg` to `/usr/lib/systemd/import-pubring.pgp`. Import tools still read `/etc/systemd/import-pubring.gpg` if it exists.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### The root filesystem can be a bind mount
Version boundary: Added in v258

Pass `root=bind:/run/machines/root` to bind-mount that directory as the root filesystem. The directory can come from an image tarball fetched and unpacked during initrd boot.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Automatic image dissection requires VFAT on XBOOTLDR
Version boundary: Changed in v259

Automatic image dissection now enforces VFAT on XBOOTLDR partitions as it does on the EFI System Partition. An explicit `/etc/fstab` entry can mount a different XBOOTLDR filesystem, a setup the release notes discourage.

Source: systemd-v259-news.md

### Image imports can run in a per-user service
Version boundary: Added in v259

Use `importctl --user` to talk to the per-user `systemd-importd`, which downloads machine images to `~/.local/state/machines/`. Use `importctl --system` to select the system instance.

Source: systemd-v259-news.md

### Duplicate image mount options will use the last definition
Version boundary: Changed in v260

The v259 notes announce that the last definition for a given partition will win when repeated in `RootImageOptions=` or in the mount image parameters of `ExtensionImages=` and `MountImages=`. In v259 the first definition wins.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Importd uses libarchive for tar extraction
Version boundary: Changed in v259

`systemd-importd` extracts tar archives through libarchive, completing the transition to libarchive for both reading and writing tar archives.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Mountfsd can control Verity sharing between images
Version boundary: Added in v259

The `MountImage()` method can explicitly control whether images with the same root hash share a dm-verity volume. It also supports bare filesystem images with separate Verity data files and signatures.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Mount stacks can run imported OCI images
Version boundary: Added in v260

A `.mstack/` directory describes an OverlayFS and bind-mount arrangement for a service or container. `importctl pull-oci` stores OCI images locally as mount stacks, which services can use through `RootMStack=` and nspawn containers through `--mstack=`.

```ini
[Service]
RootMStack=/var/lib/machines/example.mstack
```

Source: systemd-v260-news.md

### Mountfsd adds per-call directory and image options
Version boundary: Changed in v260

The mountfsd Varlink call `MakeDirectory()` accepts `mode` to set the new directory's permissions. `MountImage()` accepts `mountOptions` for individual partitions and `relaxExtensionReleaseChecks` to control extension release checks, and returns `singleFileSystem` to identify a raw filesystem image without a GPT envelope.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Explicit OCI registries disable registry fallback
Version boundary: Changed in v261.2, v260.4

An OCI image reference that names a registry explicitly no longer falls back to the default registry.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>

### OpenPGP keyrings are combined by default
Version boundary: Changed in v262

Downloaded-resource verification combines the vendor keyring in `/usr/` with the local keyring in `/etc/`. Set `SYSTEMD_OPENPGP_KEYRING` explicitly if a deployment relies on trusting only the local keyring. Verification also accepts signing subkeys embedded in signatures when a trusted primary key certifies them.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Partitions, filesystems, and Verity

### Quota activation per filesystem
Version boundary: Changed in v256

Systemd runs `quotacheck` and `quotaon` for ext4 and XFS through per-filesystem template services. This allows filesystems with quotas enabled to be brought online at runtime.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Conditional supplemental partitions
Version boundary: Added in v257

With `SupplementFor=`, `systemd-repart` allocates the supplemental partition only if the existing partition it supplements cannot be adjusted to meet the defined constraints. For example, XBOOTLDR can be allocated when an existing ESP is too small.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Repart derives the default Verity hash partition size
Version boundary: Changed in v257

`systemd-repart` derives the default size of a Verity hash partition from `SizeMaxBytes=` on the data partition it protects.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Factory reset requests can include a TPM reset
Version boundary: Added in v258

`systemd-factory-reset request` schedules a reset for the next boot. `factory-reset-now.target` initiates an immediate reset, and `systemd.tpm2_allow_clear=` controls whether `systemd-tpm2-clear.service` can request a TPM clear at the next reboot.

Source: systemd-v258-news.md

### Filesystem metadata can enforce mount and partition constraints
Version boundary: Added in v258

Add `x-systemd.validatefs` to an fstab mount to pull in `systemd-validatefs@.service`. It checks constraints stored in the mounted filesystem's root directory attributes, such as the mount path or GPT partition type, and reboots immediately on a mismatch. Repart writes these attributes by default for recognized partitions via `AddValidateFS=`, and the validation depends on protecting them with dm-verity or dm-crypt with dm-integrity.

Source: systemd-v258-news.md

### Repart can mark a partition as an empty update slot
Version boundary: Added in v258

Set `Format=empty` in a repart partition definition to leave the slot empty, set its label to `_empty` for sysupdate, and set the GPT `NoAuto` flag.

Source: systemd-v258-news.md

### Repart enforces minimum EFI boot partition sizes
Version boundary: Changed in v258

`systemd-repart` now enforces a minimum of 100M for ESP and XBOOTLDR partitions on drives with 512-byte sectors and 260M on drives with 4K sectors.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Repart gives LUKS volumes distinct labels
Version boundary: Changed in v259

`systemd-repart` now prefixes its default LUKS volume label with `luks-` to avoid collisions between LUKS and filesystem symlinks under `/dev/disk/by-label/`. Set `VolumeLabel=data` in the repart partition definition to use the exact LUKS label `data`.

Source: systemd-v259-news.md

### Repart can calculate the minimum disk size
Version boundary: Added in v259

Run `systemd-repart -` with the desired partition definitions available. The positional `-` makes it calculate the minimum block device size needed for those partitions and exit.

Source: systemd-v259-news.md

### Repart can defer empty or factory-reset partitions
Version boundary: Added in v259

An installer can pass `--defer-partitions-empty=yes` to defer all partitions configured with `Format=empty`, and `--defer-partitions-factory-reset=yes` to defer all partitions configured with `FactoryReset=yes`. This lets the installer leave those partitions for first boot.

Source: systemd-v259-news.md

### Repart can disable copy-on-write for a subvolume
Version boundary: Added in v259

Append `:nodatacow` to an entry, for example `Subvolumes=/var/lib/example:nodatacow`, to create that subvolume with data copy-on-write disabled.

Source: systemd-v259-news.md

### Repart can set LUKS keys and TPM PCRs per partition
Version boundary: Added in v259

For TPM2-bound disk encryption, `TPM2PCRs=` in a repart partition definition selects the PCRs to bind to. `KeyFile=` specifies a binary LUKS key file.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Partition table rereads preserve unchanged partitions
Version boundary: Changed in v259

When rereading a partition table, udevd and repart now apply additions, removals, and growth individually. The kernel's existing partition objects stay in place for partitions that are unchanged on disk.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Repart needs a newer mkfs.xfs to populate XFS
Version boundary: Changed in v260

When populating an XFS filesystem from a directory, `systemd-repart` now relies on the `mkfs.xfs` support added in xfsprogs 6.17.0. It always uses that interface for directory population and has dropped the old protofile method.

Source: systemd-v260-news.md

### Repart can add integrity protection to LUKS volumes
Version boundary: Added in v260

`Integrity=` and `IntegrityAlgorithm=` configure dm-integrity for LUKS volumes created by `systemd-repart`. Image dissection policies can now constrain filesystem types and require integrity protection for encrypted volumes with `encryptedwithintegrity`.

Source: systemd-v260-news.md

### Repart copies partitions without trailing padding
Version boundary: Changed in v261.2

`systemd-repart --copy-from=` respects the grain size when copying partitions and skips trailing padding.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>

### Repart dry runs skip file generation
Version boundary: Changed in v261.2, v260.4, v259.8

`systemd-repart` skips file generation during dry runs.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>

### Repart expands specifiers in symlink targets
Version boundary: Changed in v262

`MakeSymlinks=` now expands `%` specifiers on the target side as well as on the source side.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Repart drops the old factory-reset EFI variable
Version boundary: Removed in v262

Use `FactoryResetRequest` to request an initrd factory reset. `systemd-repart` no longer honors the legacy `FactoryReset` EFI variable there.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Discoverable disk images can verify encrypted partitions
Version boundary: Added in v262

A data partition can combine `Encrypt=` with `Verity=data` in systemd-repart and systemd-dissect. Repart creates LUKS2 ciphertext first and builds the dm-verity metadata over that ciphertext, so verification is the outer layer.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Repart clamps image timestamps for reproducible builds
Version boundary: Added in v262

When populating an image, `systemd-repart` clamps copied timestamps to `SOURCE_DATE_EPOCH` and passes a validated value to mkfs and mtools. Byte-for-byte reproducibility may still need `--offline=yes` and suitable filesystem tools.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Device-mapper clone devices can be declared at boot
Version boundary: Added in v262

Entries in `/etc/clonetab` generate `systemd-clonesetup@.service` units pulled in by `clonesetup.target` to create and remove dm-clone devices. Entries may set `region-size=` to control hydration granularity.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Repart can stream changes to candidate devices
Version boundary: Added in v262

Set `subscribe` in `io.systemd.Repart.ListCandidateDevices()` to receive the initial list, a ready marker, and then live device additions and removals. Replies and errors can include `currentSizeBytes`, `minimalSizeBytes`, and `needFreeBytes` where applicable.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Extensions and portable services

### Writable system extensions
Version boundary: Added in v256

`systemd-sysext --mutable=` can enable writable system extensions. The writable overlay upper directory is stored under `/var/lib/extensions.mutable/` in persistent mode.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Portable services can mix copying and linking
Version boundary: Added in v256

With `portablectl --copy=mixed`, systemd links OS-owned resources such as portable profiles and copies image-owned resources such as the unit files and images.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Reloading a service reloads its configuration extensions
Version boundary: Changed in v258

When `systemctl reload example.service` reloads the service configuration, systemd also reloads the service's confext images.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### System extension compatibility also checks ID_LIKE
Version boundary: Changed in v258

`systemd-sysext` and portable services with system extensions now consider the underlying image’s `ID_LIKE=` from `os-release` as well as its `ID=` when checking system extension compatibility.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### System and configuration extensions have merge settings
Version boundary: Added in v259

Set default mutability or DDI image policy in `/etc/systemd/systemd-sysext.conf` or `/etc/systemd/systemd-confext.conf`. Pass extra OverlayFS mount options through `SYSTEMD_SYSEXT_OVERLAYFS_MOUNT_OPTIONS` or `SYSTEMD_CONFEXT_OVERLAYFS_MOUNT_OPTIONS`, respectively.

Source: systemd-v259-news.md

### Portable services can run under the user manager
Version boundary: Added in v260

On sufficiently recent kernels, unprivileged users can use the user instance of `systemd-portabled` to run portable services. `portablectl --user` and `portablectl --system` explicitly select the corresponding instance.

Source: systemd-v260-news.md

### Portable services pin their attached image
Version boundary: Changed in v260

`systemd-portabled` now generates a policy and pins the image for a portable service. Changing its image requires reattaching it.

Source: systemd-v260-news.md

### Unchanged extensions skip remounting on refresh
Version boundary: Changed in v260

`systemd-sysext refresh` and `systemd-confext refresh` now try to skip the unmount and mount when no images were added, removed, or changed. Pass `--always-refresh=yes` to force the remount.

Source: systemd-v260-news.md

### Forced portable image inspection preserves unit metadata
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`portablectl inspect --force` retains unit metadata in its output.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Extension status JSON always reports an array
Version boundary: Changed in v262

In `systemd-sysext status --json=` and `systemd-confext status --json=`, the `extensions` field is always an array. An unmerged hierarchy now returns `[]` in JSON and appears as `-` in the table.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Extensions can declare units to reload or restart
Version boundary: Added in v262

An extension's `extension-release` file may list units under `EXTENSION_RESTART_UNITS=` or `EXTENSION_RELOAD_OR_RESTART_UNITS=` for systemd-sysext to act on when applying the extension.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## System updates

### Experimental system update service
Version boundary: Added in v257

`systemd-sysupdated` exposes an experimental D-Bus API for unprivileged update clients. Use `updatectl` to control the service from the command line.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Sysupdate transfer and feature files
Version boundary: Changed in v257

Use the `.transfer` suffix for sysupdate transfer definitions. Existing `.conf` files are still supported. New `.feature` files can group transfers so the group can be enabled or disabled together.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Explicit base directory for sysupdate sources
Version boundary: Added in v257

With `PathRelativeTo=explicit` in a transfer source, `systemd-sysupdate --transfer-source=/srv/images` resolves the source path relative to `/srv/images`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Sysupdate can stage downloads and reject expired manifests
Version boundary: Changed in v260

Run `systemd-sysupdate acquire` to download separately from installation or update. Sysupdate now refuses a `SHA256SUMS` manifest that lists a `BEST-BEFORE-` filename suffixed with a date in the past.

Source: systemd-v260-news.md

### Experimental sysupdated D-Bus API is scheduled for removal
Version boundary: Removed in v263

The v262 notes announce removal of the experimental `systemd-sysupdated` D-Bus API in v263. The plan is for clients, including `updatectl`, to talk directly to `systemd-sysupdate` over Varlink.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate renames the periodic host update units
Version boundary: Changed in v262

The periodic host update units are now `systemd-sysupdate-update.service` and `systemd-sysupdate-update.timer`, with compatibility symlinks for the old names.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### The experimental sysupdate binary returns to libexecdir
Version boundary: Changed in v262

The experimental `systemd-sysupdate` binary moved back to `libexecdir`, which is the most compatible path for callers.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate feature metadata changed shape
Version boundary: Changed in v262

Consumers of `systemd-sysupdate features` or the experimental `systemd-sysupdated` D-Bus `DescribeFeature()` method must read `id` in place of `name` and parse `documentation` as an array of strings.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate can remove files no longer matched by a transfer
Version boundary: Added in v262

`systemd-sysupdate` keeps a persistent record of the files it installed. Running `systemd-sysupdate cleanup` removes previously installed files when no current match pattern covers them.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate sends synchronous completion notifications
Version boundary: Added in v262

Services can receive completed-update notifications through a Varlink entrypoint socket bound under `/run/systemd/sysupdate/notify/`. Enable `systemd-sysupdate-notify-pcrlock.socket` to redo the pcrlock policy after an update, or `systemd-sysupdate-notify-sysext.socket` to refresh system extensions.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate has a backend Varlink API
Version boundary: Added in v262

The backend's Varlink API can list features and components or targets and check for newer versions. `systemd-sysupdate@.service` provides Varlink activation.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate component metadata and backend commands
Version boundary: Added in v262

A `*.component` file can enable or disable a component and supply a description and documentation links. The backend now accepts `enable-component`, `disable-component`, `enable-feature`, and `disable-feature` directly, and `update --component-all` updates all installed components.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Sysupdate can suggest components and features conditionally
Version boundary: Added in v262

Components and features can be suggested under conditions such as machine tags, architecture, and virtualization. `systemd-sysupdate enable-component --component-suggested` enables the suggested components. Enable `systemd-sysupdate-auto-enable.service` to enable suggested components and features before each unattended update run.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
