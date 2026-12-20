# Boot, UKIs, and TPM Policy

## Boot entries and EFI variables

### Explicit boot mounts suppress GPT automounts
Version boundary: Changed in v256

An `/etc/fstab` mount at or below `/boot/` or `/efi/` suppresses ESP and XBOOTLDR mount unit generation by `systemd-gpt-auto-generator`. An explicit `/boot/efi` mount therefore prevents a competing generated mount.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### SMBIOS kernel arguments for Type 1 boot entries
Version boundary: Added in v256

`systemd-boot` accepts additional kernel arguments via the SMBIOS Type 11 string `io.systemd.boot.kernel-cmdline-extra`, including for Type 1 Boot Loader Specification entries. `systemd-stub` already supported this mechanism.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### SystemdOptions EFI variable is deprecated
Version boundary: Deprecated in v257

`bootctl systemd-efi-options` now warns about the deprecation. The release points to credentials and configuration extensions as alternatives.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Bootctl can control EFI variable writes explicitly
Version boundary: Changed in v258

Replace `--no-variables` with `--variables=no`. Use `--variables=yes` to force EFI variable updates where bootctl would automatically suppress them, such as a chroot. Bootctl also enables `--graceful` automatically in chroots.

Source: systemd-v258-news.md

### Type 1 boot entries can load network-hosted UKIs
Version boundary: Added in v258

Systemd-boot accepts `uki /EFI/Linux/example.efi` for a local UKI and `uki-url https://boot.example.org/example.efi` for a remote UKI in a Type 1 entry. For a network-booted UKI, the stub records the source URL in the `LoaderDeviceURL` EFI variable.

Source: systemd-v258-news.md

### Systemd-boot accepts a log level
Version boundary: Added in v259

Set the `log-level` key in `loader.conf`, for example `log-level debug`, or supply it through the SMBIOS Type 11 field `io.systemd.boot.loglevel=`.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Preferred boot entries respect boot counting
Version boundary: Added in v260

Use the `LoaderEntryPreferred` setting to select an entry while honoring boot assessment. It skips entries with zero tries left.

Source: systemd-v260-news.md

### Boot menu timeout via SMBIOS
Version boundary: Added in v260

Systemd-boot accepts the menu timeout through a Type 11 SMBIOS string, for example `io.systemd.boot.timeout=5`.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### EFI boot option descriptions can identify the disk
Version boundary: Added in v260

Run `bootctl --efi-boot-option-description-with-device=yes install` to include disk information in the EFI boot option description. This helps distinguish installations on separate disks.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Read-only boot entries skip boot counting
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

Systemd-boot skips boot counting for entries marked read-only.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Legacy boot-loader entry directory is scheduled for removal
Version boundary: Removed in v263

The v262 notes announce plans to remove `/run/boot-loader-entries/` and its related interfaces in v263. This is the compatibility path for `systemctl reboot --boot-loader-entry=` entries stored outside the ESP or XBOOTLDR.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Read-only boot random seeds are skipped
Version boundary: Changed in v262

When the backing volume or `/loader/random-seed` is marked read-only, systemd-boot neither rotates the seed nor credits it to the kernel entropy pool. This can disable random-seed handling in replicated images.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Bootctl discovers UKIs to link
Version boundary: Added in v262

Run `bootctl link-auto` to discover and link the UKI and related resources in `/usr/lib/systemd/uki/` and similar directories under `/run/` and `/var/`. Enable `systemd-sysupdate-notify-bootctl.socket` to run discovery after a completed sysupdate.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Kexec can reuse the running kernel command line
Version boundary: Added in v262

`systemctl kexec --kernel-cmdline-reuse` appends the running kernel command line after the boot loader entry's arguments. Repeatable `--kernel-cmdline=` additions come last. For byte-identical duplicates the last argument wins. Both options are rejected once a kexec kernel is already loaded.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Kernel-install controls generated boot entry names
Version boundary: Added in v262

Set `entry_name_format=` in `install.conf` or pass `KERNEL_INSTALL_ENTRY_NAME_FORMAT` to kernel-install. Plugins receive the resolved `KERNEL_INSTALL_ENTRY_NAME`, which is the base name for generated UKIs and loader entry snippets.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## UKI construction and profiles

### Automatic device tree selection in UKIs
Version boundary: Added in v257

A UKI can embed multiple `.dtbauto` sections. The stub matches their `compatible` strings against the firmware device tree when present, or uses hardware IDs derived from SMBIOS and looked up in `.hwids` to find a fallback `compatible` string when the firmware device tree is absent.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### A UKI can offer several boot profiles
Version boundary: Added in v257

`.profile` PE sections group profile-specific sections such as `.cmdline` or `.initrd` alongside shared sections, so one UKI can offer several boot menu entries. `ukify --extend` imports a UKI to extend, and `--measure-base=` supports measuring multi-profile UKIs.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Systemd-stub requires a newer ukify for UKI builds
Version boundary: Changed in v258

Building a UKI with `systemd-stub` v258 requires `ukify` v257.9 or later. The compatibility break comes from a change to embedding `.sbat` sections larger than 512 bytes.

Source: systemd-v258-news.md

### A UKI can carry UEFI firmware for a confidential VM
Version boundary: Added in v258

Embed UEFI firmware in a UKI's `.efifw` PE section for bring-your-own-firmware setups. At boot, systemd-stub matches the image to the VM using CHIDs and applies it and reboots if the firmware version differs.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### The stub loads global extensions from the ESP
Version boundary: Added in v258

Place global system extensions in `/loader/extensions/*.sysext.raw` on the EFI System Partition and global configuration extensions in `/loader/extensions/*.confext.raw` there. Systemd-stub loads both types from that directory.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Type 1 boot entries can select a UKI profile
Version boundary: Added in v259

Set the `profile` field alongside `uki` in a Boot Loader Specification Type 1 entry to select a profile from a multi-profile UKI.

```text
title Example
uki /EFI/Linux/example.efi
profile 1
```

Source: systemd-v259-news.md

### Ukify uses shipped hardware IDs for device tree selection
Version boundary: Added in v260

Systemd ships hardware ID definitions under `/usr/lib/systemd/boot/hwids/<efi-arch>/`, initially including arm64 Snapdragon devices. Ukify automatically uses these definitions when present at UKI build time so the stub can select the appropriate DTB during boot.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Ukify JSON inspection includes every profile
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`ukify inspect` includes all UKI sections and profiles in its JSON output.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Ukify JSON represents repeated sections as arrays
Version boundary: Changed in v262

Scripts consuming `ukify inspect --json=` must handle repeated PE sections as arrays and look for per-profile sections under the `_profiles` array.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Initrd and root filesystem

### Manager-wide filesystem protection in the initrd
Version boundary: Added in v256

The system manager's `ProtectSystem=` applies to the whole system and defaults to enabled in the initrd. Initrd code can encounter a read-only `/usr`, which affects dracut 101 and older when they write hooks under `/lib/dracut/hooks/`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### The initrd has its own preset policy
Version boundary: Added in v258

System units in the initrd now have separate enablement presets and default to disabled when no preset matches. Host system units retain their default-enabled policy.

Source: systemd-v258-news.md

### An initrd download can supply the root block device
Version boundary: Added in v258

The `blockdev` flag attaches the downloaded image to a loop device, and `bootorigin` resolves the image URL relative to the network-booted UKI's URL. For example, use `rd.systemd.pull=raw,machine,blockdev,bootorigin:rootdisk:image.raw.xz root=/dev/disk/by-loop-ref/rootdisk.raw-part2` when the root filesystem is on partition 2. Downloads default to runtime storage for `rd.systemd.pull=` and persistent storage for `systemd.pull=`.

Source: systemd-v258-news.md

### The initrd can use the full disk image dissector
Version boundary: Added in v258

Pass `root=dissect mount.usr=dissect` to discover the root and `/usr` filesystems using the full DDI dissector, including version selection, image policy, and discovery of embedded Verity hashes and signatures.

Source: systemd-v258-news.md

### Kernel arguments can pause boot at an interactive shell
Version boundary: Added in v258

Pass `rd.systemd.break=pre-mount` for an interactive shell before mounts in the initrd. Use `systemd.break=` for the host boot phase. The defined breakpoint names are `pre-udev`, `pre-basic`, `pre-mount`, and `pre-switch-root`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### The root filesystem can be a bind mount
Version boundary: Added in v258

Pass `root=bind:/run/machines/root` to bind-mount that directory as the root filesystem. The directory can come from an image tarball fetched and unpacked during initrd boot.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

## TPM, Secure Boot, and signed policies

### Existing PCR lock policies must be recreated
Version boundary: Changed in v256

The experimental `systemd-pcrlock` changes its TPM NV index access policy, invalidating older policies stored in NV indexes. Remove them with `systemd-pcrlock remove-policy` and recreate them with `systemd-pcrlock make-policy`. The policy is also saved as the unencrypted boot credential `/loader/credentials/pcrlock.<entry-token>.cred` on XBOOTLDR or the ESP for `systemd-stub` to pass to the initrd. `--entry-token=` controls the token in the filename.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### UEFI Secure Boot database enrollment from bootctl
Version boundary: Added in v257

With `--secure-boot-auto-enroll=yes`, `bootctl` can install Secure Boot databases for systemd-boot to enroll when the machine boots in UEFI Setup Mode. The databases use EFI Signature List format, and `bootctl` can convert a supplied DER certificate when needed.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Signed PCR and local PCR lock policies together
Version boundary: Added in v257

`systemd-cryptenroll` and `systemd-cryptsetup` can combine a signed PCR policy with a local `systemd-pcrlock` policy for disk unlock. This lets unlock depend on both the OS vendor’s signed policy and the measurements managed locally.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### TPM setup skips automatic SRK creation on PIN-protected TPMs
Version boundary: Changed in v257

When the TPM has a PIN set, `systemd-tpm2-setup` skips automatic creation of the Storage Root Key.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Factory reset requests can include a TPM reset
Version boundary: Added in v258

`systemd-factory-reset request` schedules a reset for the next boot. `factory-reset-now.target` initiates an immediate reset, and `systemd.tpm2_allow_clear=` controls whether `systemd-tpm2-clear.service` can request a TPM clear at the next reboot.

Source: systemd-v258-news.md

### Boot components drop TPM 1.2 support
Version boundary: Removed in v259

`systemd-boot` and `systemd-stub` support only TPM 2.0 for their TPM operations.

Source: systemd-v259-news.md

### PCR lock omits PCR 12 by default
Version boundary: Changed in v259

`systemd-pcrlock` excludes PCR 12 from its default policy because the policy can itself be passed into a UKI as a credential measured into PCR 12.

Source: systemd-v259-news.md

### Secure Boot key enrollment has a configurable timeout
Version boundary: Added in v259

Set `secure-boot-enroll-timeout-sec` in systemd-boot's `loader.conf` to control the enrollment timeout, for example `secure-boot-enroll-timeout-sec 10`.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### TPM2 vendor and model identification
Version boundary: Added in v260

Run `systemd-analyze identify-tpm2` to see the TPM's vendor and model information. Udev's new `tpm2_id` builtin extracts that information when probing TPM2 devices and uses it to look up device-specific hwdb data such as quirks.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### TPM-sealed credentials are pinned to the TPM storage root key
Version boundary: Changed in v262

New TPM-sealed credentials are tied to the TPM's storage root key and can be used when the owner hierarchy has a PIN. Older systemd versions cannot read credentials created this way. v262 continues to accept previously created credentials.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### TPM PCR bank preference includes SHA-384 and SHA-512
Version boundary: Changed in v262

The selection order is SHA-256, SHA-384, SHA-512, then SHA-1. SHA-384 and SHA-512 are considered only when SHA-256 is unavailable.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Pcrlock can require every requested PCR
Version boundary: Added in v262

Use `systemd-pcrlock predict --strict=yes` or `systemd-pcrlock make-policy --strict=yes` to fail if any requested PCR cannot be included.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Signed TPM policies can be scoped by a policy reference
Version boundary: Added in v262

`systemd-measure --policyref=` scopes a signed PCR policy to an opaque reference. Use the same reference with `--tpm2-public-key-policyref=` in `systemd-cryptenroll` or `systemd-repart` to require it at unlock. For an initrd-only policy, ukify provides `--sign-initrd-pcrs`.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## PCR measurements and NvPCRs

### TPM-backed NvPCRs support userspace measurements
Version boundary: Added in v259

NvPCRs require a per-system secret anchor and are initialized by `systemd-tpm2-setup.service` in the initrd, so they are available only from userspace. Run `systemd-analyze nvpcrs` to list their names and values.

Source: systemd-v259-news.md

### Product identity is measured into the hardware NvPCR
Version boundary: Added in v259

`systemd-pcrproduct.service` measures the product ID reported by SMBIOS or Device Tree into the `hardware` NvPCR.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Cryptsetup can measure the LUKS keyslot into an NvPCR
Version boundary: Added in v259

The `tpm2-measure-keyslot-nvpcr=` option takes the name of the NvPCR that receives information about the LUKS keyslot used. `systemd-gpt-auto-generator` uses the `cryptsetup` NvPCR for this.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Verity image loads can be measured into an NvPCR
Version boundary: Added in v260

`systemd-veritysetup` and Discoverable Disk Image dissection measure dm-verity images into the `verity` TPM NvPCR when the images are loaded. For `systemd-veritysetup`, control this with `tpm2-measure-nvpcr=` in `/etc/veritytab`.

Source: systemd-v260-news.md

### PCR measurement completion runs in the initrd
Version boundary: Changed in v260.4, v259.8

`systemd-pcrnvdone` now runs in the initrd.

Source: <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>

### NvPCRs are skipped when TPM NV space runs out
Version boundary: Changed in v261.2, v260.4

TPM setup and PCR extension skip the NvPCR when the TPM runs out of nonvolatile storage.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>

### Volume key measurement uses all suitable PCR banks
Version boundary: Deprecated in v262

The `tpm2-measure-bank=` option in `crypttab` has no effect. `systemd-pcrextend` now selects all suitable TPM2 PCR banks for volume key measurements, so a volume can no longer restrict the selection.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### NvPCR definitions and signed policy must ship in the UKI
Version boundary: Changed in v262

The initial NvPCR extend is now restricted to the initrd. Ship all `/usr/lib/nvpcr/*.nvpcr` definitions in the UKI and use ukify's `--sign-initrd-pcrs` to embed the signed policy for the initrd boot phase with policy reference `initrd`. NvPCRs missing definition or initialization there cannot be initialized lazily by `systemd-pcrextend` after boot. Existing NvPCRs are upgraded automatically and their old stored anchor secret is removed.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
