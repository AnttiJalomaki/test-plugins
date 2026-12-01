# Images, Storage, and Extensions

## Image mount option precedence

### Duplicate image mount options will change precedence (259)

V259 announces that v260 will use the last definition for a partition repeated in `RootImageOptions=` or in the mount options of `ExtensionImages=` and `MountImages=`. V259 uses the first definition, so remove duplicates from units that need the same behavior on both releases.

## Versioned paths and hidden images

### Versioned paths can select the newest file or image (256)

A `.v/` directory holds versioned names such as `app_1.conf` and `app_2.conf`. Run `systemd-vpick --suffix=.conf app.v/` to resolve the newest matching file. Unit settings such as `RootImage=` and `ExtensionImages=` and programs such as `systemd-nspawn` can accept a versioned directory directly.

### Hidden machine images default to read-only (259)

Machined exposes disk images with names beginning with a dot as read-only by default. Keep writes in a separate writable copy when using a hidden image as a download cache.

## Disk dissection, Verity metadata, copying, and sizes

### Disk dissection discovers Verity metadata (258-release-notes)

When no Verity hash or signature is supplied, the DDI dissector looks for it in the image. For an explicit `/usr` Verity configuration, `systemd-dissect` accepts `--usr-hash=` and `--usr-hash-sig=`.

### Userspace Verity verification is configurable (256-release-notes)

Set `systemd.allow_userspace_verity=` on the kernel command line or `SYSTEMD_ALLOW_USERSPACE_VERITY=` in the environment to control verification against `/etc/verity.d/` keys when activating disk images.

### Image inspection reports sizes (258.10-261.2)

From v259.8 in this batch, `systemd-dissect` includes the image size in JSON output. In v260.4 and v261.2, systemd-repart reports the actual block device size in the Varlink `currentSizeBytes` field.

### Dissect copy destination symlinks (258.10-261.2)

`systemd-dissect --copy-to=` no longer follows directory symlinks when copying into an image.

## Mount stacks and OCI image pulls

### Mount stacks and OCI images (260)

An MStack describes an OverlayFS and bind-mount layout in a `.mstack/` directory. `importctl pull-oci` stores an OCI image as an MStack, which can be used via `RootMStack=/srv/example.mstack` in a unit's `[Service]` section or `systemd-nspawn --mstack=/srv/example.mstack`. Use `systemd-mstack` to work with the layout interactively.

### OCI registry and synchronization behavior (258.10-261.2)

In v260.4 and v261.2, OCI pulls honor the sync setting and verify manifest digests after redirects. A reference with an explicit registry stays with that registry if the pull fails.

## Image transfers and boot-time pulls

### Image transfers cover extensions and portable services (256-release-notes)

`importctl` exposes the import daemon's pull, import, and export operations for system-extension, configuration-extension, and portable-service images as well as machine images. Use `importctl list-transfers` and `importctl cancel-transfer ID` to manage active transfers.

### Image pulls can be declared at boot (257-release-notes)

`systemd-import-generator` turns kernel command-line and system credential settings into image download jobs for system or configuration extensions, portable services, nspawn containers, and vmspawn VMs.

## Download verification keyrings

### The shipped image-import keyring has a new name (258-release-notes)

Package the default import keyring at `/usr/lib/systemd/import-pubring.pgp`. Existing local keys at `/etc/systemd/import-pubring.gpg` are still read.

### OpenPGP verification combines keyrings (2026-09-systemd-systemd-release-notes)

By default, verification of downloaded resources trusts the combined vendor keyring in `/usr/` and local keyring in `/etc/`. Set `SYSTEMD_OPENPGP_KEYRING` explicitly to restrict trust to a chosen keyring. A signature can carry its signing subkey when that subkey is certified by a trusted primary key.

## Repart sizing, configuration generation, and Varlink queries

### Repart emits matching mount and unlock configuration (256-release-notes)

Use `--generate-fstab=` and `--generate-crypttab=` with output paths to write files matching the partitions created by `systemd-repart`.

### Repart can size a layout without a target device (259)

Run `systemd-repart -` to determine the minimum block device size required by the partition definitions.

### Repart exposes a Varlink interface (259-release-notes)

Clients can now invoke `systemd-repart` operations over Varlink for programmatic disk provisioning.

### Repart candidate-device queries can subscribe to changes (2026-09-systemd-systemd-release-notes)

Set `subscribe` to `true` in `io.systemd.Repart.ListCandidateDevices()` to get the initial list, a ready marker, and live add or remove events. Replies and errors can include sizing fields such as `minimalSizeBytes` and `needFreeBytes`.

## Partition layout, fallbacks, and empty slots

### Repart can allocate a fallback partition conditionally (257)

Use `SupplementFor=` in a repart definition to allocate a partition only when an existing partition cannot be adjusted to meet its own constraints. For example, configure XBOOTLDR as a supplement for an existing ESP that is too small.

### Repart sizes Verity hash partitions from the data limit (257)

The default size of a Verity hash partition is now derived from the protected data partition's `SizeMaxBytes=`.

### Repart can mark partitions as empty update slots (258-release-notes)

Set `Format=empty` in a repart partition definition to leave it unformatted, set the GPT label to `_empty`, and set the `NoAuto` flag. Sysupdate recognizes the label as an empty slot.

### Repart enforces boot partition minimum sizes (258-release-notes)

New ESP and XBOOTLDR partitions require at least 100 MiB on drives with 512-byte sectors or 260 MiB on drives with 4 KiB sectors.

### Repart can defer empty and factory-reset partitions (259)

Installers can pass `--defer-partitions-empty=yes` or `--defer-partitions-factory-reset=yes` to omit partitions marked `Format=empty` or `FactoryReset=yes`, respectively. Run repart without the deferral at first boot to create those partitions.

## Btrfs, XFS, copies, timestamps, and symlinks

### Repart can select the default Btrfs subvolume (256-release-notes)

Set `DefaultSubvolume=` in the partition's `repart.d` definition to select the default subvolume of a newly formatted Btrfs filesystem.

### Repart can create Btrfs subvolumes with data CoW disabled (259)

Set `Subvolumes=/var/lib/work:nodatacow` in a Btrfs partition definition to create that subvolume with data copy-on-write disabled.

### Populating XFS requires xfsprogs 6.17 (260)

When populating a new XFS filesystem from a directory, `systemd-repart` now relies on the directory input supported by `mkfs.xfs` since xfsprogs 6.17.0. The protofile fallback was removed.

### Repart can initialize partitions from character devices (257-release-notes)

Use `CopyBlocks=/dev/urandom` in a partition definition to fill a new partition from a character device.

### Repart copy and dry-run behavior (258.10-261.2)

In v261.2, `systemd-repart --copy-from=` respects the grain size and omits trailing padding. In v259.8, v260.4, and v261.2, dry runs skip writing generated files.

### Repart observes SOURCE_DATE_EPOCH (2026-09-systemd-systemd-release-notes)

When populating images, repart clamps copied timestamps to `$SOURCE_DATE_EPOCH` and passes the validated value to filesystem tools. Byte-for-byte reproduction may also require `--offline=yes` and suitable filesystem tooling.

### Repart expands specifiers in symlink targets (2026-09-systemd-systemd-release-notes)

`MakeSymlinks=` now expands `%` specifiers in the target as well as the symlink name. Check partition definitions that expect a literal specifier in the target.

## Partition encryption, integrity, and Verity layering

### Repart gives LUKS volumes distinct labels (259)

Repart prefixes default LUKS superblock labels with `luks-` to avoid `/dev/disk/by-label/` collisions with the filesystem inside the volume. Set `VolumeLabel=data-crypt` in the partition definition to choose the LUKS label explicitly.

### Repart can configure encryption per partition (259)

Set `TPM2PCRs=11` in a `repart.d` definition to select a PCR for that partition's TPM2-bound encryption. Set `KeyFile=/run/keys/data.key` to supply a binary LUKS key file for the partition.

### Encrypted partitions can require integrity protection (260)

Set `Integrity=` and `IntegrityAlgorithm=` in a repart partition definition to configure dm-integrity for a LUKS volume. Image dissection policies can require it with `encryptedwithintegrity` and can also restrict filesystem types.

### Repart can apply Verity to an encrypted data partition (2026-09-systemd-systemd-release-notes)

Set both `Encrypt=` and `Verity=data` for the same data partition. Repart builds dm-verity over the LUKS2 ciphertext, and systemd-dissect can open images with that layering.

### Integrity setup supports additional keyed algorithms (259-release-notes)

Systemd's dm-integrity setup now supports HMAC-SHA256, PHMAC-SHA256, and PHMAC-SHA512.

## Filesystem validation and runtime quotas

### Filesystems can carry constraints on how they are mounted (258)

Repart writes validation attributes for recognized partitions by default, with `AddValidateFS=no` as an opt-out. Add `x-systemd.validatefs` to an fstab entry to request validation of constraints such as the mount path and GPT partition type, with an immediate reboot on mismatch.

### Filesystem quotas can be initialized at runtime (256-release-notes)

Systemd starts `quotacheck` and `quotaon` through per-filesystem template units. Quota-enabled ext4 and XFS filesystems can therefore be brought online after boot.

## Unprivileged mounts and mount broker APIs

### Unprivileged image mounts use broker services (256)

A suitable DDI can be opened by unprivileged `systemd-dissect`, `systemd-nspawn --image=`, or `RootImage=` in a user unit. The mount broker requires Verity information or interactive Polkit authorization, and `systemd-nsresourced` can allocate a transient 64K UID/GID range for a client user namespace.

### Mountfsd can control Verity sharing between images (259)

The `MountImage()` call can explicitly control sharing of dm-verity volumes between images with the same root hash. It also accepts bare filesystem images with separate Verity data files and signatures.

### Mount broker Varlink parameters (260-release-notes)

Pass `mode` to mountfsd's `MakeDirectory()` to set the permissions of the new directory. `MountImage()` accepts `mountOptions` for per-partition mount options and `relaxExtensionReleaseChecks` to control extension-release validation, and returns `singleFileSystem` to identify a bare filesystem image without a GPT envelope.

## Partition table updates, clones, and installation

### Partition table rereads preserve unmodified partitions (259)

Udev and repart now update individual kernel partition entries when adding, deleting, or growing partitions. Entries for unchanged partitions stay in place, reducing disruption when other partitions on the disk are in use.

### Boot can assemble dm-clone devices (2026-09-systemd-systemd-release-notes)

Define clones in `/etc/clonetab` to generate `systemd-clonesetup@.service` units pulled in by `clonesetup.target`. Use `region-size=` to set hydration granularity.

### Installers can drive OS installation over Varlink (2026-09-systemd-systemd-release-notes)

The socket-activated `io.systemd.SysInstall` API can enumerate candidate block devices with fit and sizing details and run installations with progress notifications, credentials, and locale, keymap, or time zone settings.

## Extension overlays and compatibility

### System-extension overlays can be writable (256)

`systemd-sysext` can store a writable overlay upper directory under `/var/lib/extensions.mutable/`. Use `--mutable=ephemeral` for a tmpfs upper layer that is discarded when extensions are reattached.

### Extension tools have persistent configuration (259)

Set mutability or disk image policy in `/etc/systemd/systemd-sysext.conf` and `/etc/systemd/systemd-confext.conf`. Supply extra overlayfs mount options through `SYSTEMD_SYSEXT_OVERLAYFS_MOUNT_OPTIONS` or `SYSTEMD_CONFEXT_OVERLAYFS_MOUNT_OPTIONS`, respectively.

### System extensions consider related OS IDs (258-release-notes)

System-extension compatibility checks now account for `ID_LIKE=` in addition to `ID=`, including when portable services apply extensions.

## Extension refresh, status, and service restarts

### Extension refresh skips unchanged images (260)

`systemd-sysext refresh` and `systemd-confext refresh` now skip remounting when the images have not changed. Pass `--always-refresh=yes` to force the unmount and mount.

### Extension status uses arrays for every hierarchy (2026-09-systemd-systemd-release-notes)

The `extensions` field from `systemd-sysext status --json=` and `systemd-confext status --json=` is always an array. An unmerged hierarchy returns `[]`.

### System extensions can request service restarts (2026-09-systemd-systemd-release-notes)

Set `EXTENSION_RESTART_UNITS=` or `EXTENSION_RELOAD_OR_RESTART_UNITS=` in the image's `extension-release` metadata to name units to restart or reload when the extension is applied.

## Portable attachments, cleanup, and inspection

### Portable attachments can copy image-owned resources (256-release-notes)

Use `portablectl attach --copy=mixed IMAGE` to copy resources owned by the portable image, including its unit files, while symlinking OS-owned resources such as portable profiles.

### Portable detachment can remove service data (256-release-notes)

Use `portablectl detach --clean IMAGE` to clear the service's cache, logs, state, runtime data, and file-descriptor store as part of detachment.

### Portable services can run under the user manager (260)

Use `portablectl --user` to talk to the per-user portabled service on a kernel that supports unprivileged portable attachments. Use `portablectl --system` to select the system daemon.

### Portable attachments pin their images (260)

Portabled generates an image policy and pins the image at attachment. Reattach the service to switch the image.

### Portable attachment detection and inspection (258.10-261.2)

Portable services recognize attachments that consist solely of drop-ins, and `portablectl inspect --force` retains unit metadata. In v260.4 and v261.2, `--force` also applies to directory extensions and portabled enforces pool limits on portable images.

## Sysupdate command and API compatibility

### Sysupdate has a D-Bus service and command-line client (257)

`systemd-sysupdated` provides an experimental D-Bus API for unprivileged update clients. Use `updatectl` to communicate with the service.

### Sysupdate command and API migration (2026-09-systemd-systemd-release-notes)

Invoke `systemd-sysupdate` from `libexecdir`. Its periodic units are now `systemd-sysupdate-update.service` and `.timer`, with aliases for the old names. V263 is expected to remove the experimental `systemd-sysupdated` D-Bus API, and v262 offers direct Varlink queries for features, components, targets, and newer versions.

### Sysupdate feature descriptions change their JSON fields (2026-09-systemd-systemd-release-notes)

Parse `id` and an array of `documentation` strings in `systemd-sysupdate features` and `DescribeFeature()` output. Older versions used `name` for the identifier.

## Optional update transfers, components, and features

### Sysupdate can group optional transfers (257)

Name transfer definitions `*.transfer` and use `*.feature` files to group transfers that can be enabled or disabled together. Existing `*.conf` transfer definitions still load.

### Sysupdate can enable components and features conditionally (2026-09-systemd-systemd-release-notes)

Use `*.component` metadata to control component enablement and describe the component, and use `systemd-sysupdate enable-component --component-suggested` to enable components that match suggestion conditions. `systemd-sysupdate-auto-enable.service` applies component and feature suggestions before unattended runs. Use `systemd-sysupdate update --component-all` to update all installed components.

## Update sources, path patterns, and cleanup

### Sysupdate can resolve source paths against a supplied directory (257)

A transfer source configured with `PathRelativeTo=explicit` takes its base directory from `--transfer-source=`. For example, run `systemd-sysupdate --transfer-source=/mnt/update-media update` to resolve those sources against mounted update media.

### Sysupdate path patterns (258.10-261.2)

Sysupdate match patterns can place a slash immediately after a field, for example `@v/` in a versioned path. Sysupdate uses the standard systemd version comparison when ordering versions.

### Sysupdate cleanup tracks installed files (2026-09-systemd-systemd-release-notes)

`systemd-sysupdate cleanup` removes files tracked in its installed-file database when the current definitions no longer match their paths. Check the effect of retiring or changing a match pattern before running cleanup.

## Offline update inspection, downloads, and manifests

### Sysupdate can inspect locally installed versions offline (257-release-notes)

Run `systemd-sysupdate --offline list` to inspect installed versions without fetching remote transfer data.

### Update downloads can run separately (260)

Run `systemd-sysupdate acquire` to download an update ahead of the separate installation or update step.

### Update manifests can expire (260)

Sysupdate rejects a `SHA256SUMS` manifest if it lists a `BEST-BEFORE-` filename suffixed with a date in the past.

### Sysupdate marks partially downloaded partitions (260-release-notes)

Sysupdate can mark a partition as partially downloaded so that an incomplete slot can be distinguished from a completed download.

## Update completion hooks

### Sysupdate calls completion hooks over Varlink (2026-09-systemd-systemd-release-notes)

Sysupdate synchronously notifies entrypoints in `/run/systemd/sysupdate/notify/` after an update. Enable the corresponding `systemd-sysupdate-notify-bootctl.socket`, `systemd-sysupdate-notify-pcrlock.socket`, or `systemd-sysupdate-notify-sysext.socket` to link boot resources, regenerate PCR lock policy, or refresh system extensions.
