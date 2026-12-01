# Boot, UKIs, and TPM Policy

## EFI option migration

### EFI SystemdOptions is deprecated (256-release-notes)

`bootctl systemd-efi-options` now warns when used to read or set the deprecated `SystemdOptions` EFI variable. Use system credentials or configuration extensions for new deployments.

### EFI SystemdOptions is no longer read (258-release-notes)

V258 removes support for the `SystemdOptions` EFI variable. Boot settings still supplied through that variable must move to a supported configuration channel before upgrading.

## Boot entry location and filesystem discovery

### Legacy boot entry directory slated for removal (2026-09-systemd-systemd-release-notes)

V263 is expected to drop `/run/boot-loader-entries/` and its related interfaces. For logind integration such as `systemctl reboot --boot-loader-entry=`, use Boot Loader Specification entries on the ESP or XBOOTLDR partition.

### Explicit boot mounts take precedence over GPT auto-discovery (256)

An `/etc/fstab` mount at or below `/boot` or `/efi`, including `/boot/efi`, suppresses ESP and XBOOTLDR mount unit generation by `systemd-gpt-auto-generator`.

### Automatic XBOOTLDR dissection requires VFAT (259)

The image dissector now requires a VFAT filesystem on XBOOTLDR, as it does for the ESP. An existing XBOOTLDR using another filesystem can be mounted through an explicit `/etc/fstab` entry.

## Filesystem checks and initrd protection

### Boot-time filesystem checks take explicit settings (258)

Replace `/forcefsck` and `/fastboot` with `fsck.mode=force` and `fsck.mode=skip` on the kernel command line or pass the corresponding value in the `fsck.mode` credential. Replace `/forcequotacheck` with `quotacheck.mode=force` or the `quotacheck.mode` credential.

### The initrd protects the system filesystem (256)

The system manager now has a system-wide `ProtectSystem=` setting, enabled by default in the initrd. Initrd scripts that write under `/usr` need a writable location for runtime state.

### Initrd has a separate preset policy (258-release-notes)

Initrd system units use their own presets and default to disabled when no preset rule matches. Image builders should supply explicit initrd presets for units that should be enabled there.

## Root discovery, downloads, and root mount control

### Boot can discover root and usr with the full image dissector (258)

Pass `root=dissect mount.usr=dissect` for discovery that includes Verity metadata, partition versioning, and image policy. Use `systemd.image_filter=` to select partitions by matching labels against per-designator globs when multiple installations share a disk.

### Boot-time downloads can supply the root disk (258)

Add `blockdev` to `rd.systemd.pull=` to attach the downloaded raw image as a loop device, and add `bootorigin` to resolve its URL relative to the network-booted UKI. Initrd pulls default to runtime storage under `/run/`, and `root=` can select an attached partition via `/dev/disk/by-loop-ref/`.

### The initrd can bind-mount an existing directory as root (258-release-notes)

Pass `root=bind:/run/machines/demo` to use that directory as the root filesystem. For example, this can be the destination of a machine tarball imported in the initrd with `rd.systemd.pull=`.

### The initrd can suppress the root mount (258-release-notes)

Pass `root=off` to suppress root mount generation in the fstab and GPT generators when the system is intended to stay in the initrd.

## Boot breakpoints and factory resets

### Boot can stop at an interactive breakpoint (258)

Use `rd.systemd.break=pre-switch-root` for an initrd shell before switching root. The breakpoint names are `pre-udev`, `pre-basic`, `pre-mount`, and `pre-switch-root`, with `systemd.break=` available for the host boot phase.

### Factory resets have a common request mechanism (258)

Use `systemd-factory-reset request` to schedule a reset through `FactoryResetRequest`, or use `factory-reset-now.target` for immediate execution. Reset workflows can use `systemd-tpm2-clear.service` to request TPM clearing on reboot, controlled by the `systemd.tpm2_allow_clear=` kernel parameter.

### Legacy factory-reset EFI variable removed (2026-09-systemd-systemd-release-notes)

Request an initrd factory reset through `FactoryResetRequest`. Repart no longer reads the legacy `FactoryReset` EFI variable there.

## TPM requirements, readiness, and identification

### Boot and stub TPM support requires TPM 2.0 (259)

Systemd-boot and systemd-stub drop TPM 1.2 support. Use TPM 2.0 for measurements performed by those components.

### TPM readiness target (256-release-notes)

Use `tpm2.target` as a synchronization point for units that need the TPM. The TPM generator pulls in the target when firmware has initialized a TPM and Linux has yet to load its driver.

### TPM checks moved to systemd-analyze (257-release-notes)

Use `systemd-analyze has-tpm2` in availability checks that used `systemd-creds has-tpm2`. If the TPM has a PIN set, `systemd-tpm2-setup` skips automatic Storage Root Key provisioning.

### TPM device identification (260-release-notes)

Run `systemd-analyze identify-tpm2` to inspect the TPM's vendor and model information. Udev's `tpm2_id` builtin extracts that information during device probing so the device can be matched against hardware database entries.

## PCR-lock upgrades, PINs, defaults, and strict policies

### PCR-lock policies require regeneration on upgrade (256)

V256 changes the TPM NV index access policy. Run `systemd-pcrlock remove-policy` and then `systemd-pcrlock make-policy` to replace the old policy. The UKI stub can pass `/loader/credentials/pcrlock.<entry-token>.cred` from the boot partition to the initrd for root unlock.

### PCR-lock recovery PIN handling (256-release-notes)

Set `systemd-pcrlock --recovery-pin=show make-policy` to display the generated recovery PIN. Use `--recovery-pin=query` to supply a PIN interactively or `--recovery-pin=hide` to keep the generated PIN hidden.

### PCR lock excludes PCR 12 from its default policy (259)

The default `systemd-pcrlock` policy now omits PCR 12 because the policy can itself be delivered as a UKI credential measured into that PCR.

### PCR lock can require every requested PCR (2026-09-systemd-systemd-release-notes)

Use `systemd-pcrlock predict --strict=yes` or `systemd-pcrlock make-policy --strict=yes` to fail when any requested PCR cannot be included.

## NvPCR initialization, measurements, and event logs

### TPM measurements can use NvPCRs (259)

NvPCRs are TPM 2.0 extend indexes initialized by `systemd-tpm2-setup.service` in the initrd with a host-specific anchor, so they are available from initrd userspace onward. Use `systemd-analyze nvpcrs` to list their names and values. `systemd-pcrextend` can extend them, and `systemd-pcrproduct.service` measures the firmware-reported product ID into `hardware`.

### NvPCR initialization is measured into PCR 9 (259-release-notes)

PCR 9 records NvPCR initialization and a final separator measurement. The Meson `tpm2-nvpcr-base` option selects the base TPM NV index handle at build time.

### PCR lock includes NvPCRs in CEL output (259-release-notes)

`systemd-pcrlock` now generates CEL event log data for NvPCRs, so consumers of those logs can account for their measurements.

### NvPCR availability at boot (258.10-261.2)

In v259.8 and v260.4, `systemd-pcrnvdone` runs in the initrd. V260.4 and v261.2 skip NvPCR operations if TPM NV storage is exhausted, and v261.2 initializes NvPCRs when they are first extended.

### NvPCR initialization requires signed initrd policy (2026-09-systemd-systemd-release-notes)

Ship every `/usr/lib/nvpcr/*.nvpcr` definition in the UKI and build it with `ukify --sign-initrd-pcrs` to embed a signed PCR policy for the `initrd` phase with that policy reference. The initial extend must take place in the initrd, so runtime lazy initialization can fail. Existing NvPCRs are upgraded automatically and their old anchor secrets are removed.

### Verity measurements have an NvPCR (260)

Verity setup and disk image dissection can measure loaded dm-verity images into the TPM NvPCR named `verity`. Control veritysetup's measurement with the `tpm2-measure-nvpcr=` option in `/etc/veritytab`.

## UKI tooling compatibility and payloads

### Ukify must support the new stub format (258)

When building a UKI with the v258 stub, use ukify v257.9, v258, or later. Older ukify builds cannot use the new stub.

### UKIs can carry early microcode (256)

Put CPU microcode in the UKI's `.ucode` PE section to have systemd-stub prepend it to the initrds passed to the kernel.

### EFI add-ons can supply microcode and initrds (257-release-notes)

Systemd-stub now loads `.ucode` and `.initrd` sections from PE add-on files, allowing these payloads to be supplied alongside the UKI.

### The UKI stub loads global extensions from the ESP (258-release-notes)

Place global system and configuration extensions in the ESP's `/loader/extensions/` directory, using names ending in `.sysext.raw` and `.confext.raw` respectively.

## UKI profiles and inspection

### One UKI can expose multiple boot profiles (257)

Use `.profile` sections to group profile-specific UKI sections such as `.cmdline` or `.initrd` around a shared kernel. Systemd-boot can expose the profiles as separate menu entries, and ukify can extend an existing UKI with `--extend`.

### Type 1 boot entries can select a UKI profile (259)

Use `profile` with `uki` in a Type 1 entry to select a profile from a multi-profile UKI.

```text
title Recovery
uki /EFI/Linux/example.efi
profile 1
```

### Complete UKI inspection output (258.10-261.2)

Ukify's JSON output from `inspect` includes all UKI sections and profiles. Consumers inspecting a multi-profile image can use that output to see each profile's sections.

### UKI inspection changes its JSON structure (2026-09-systemd-systemd-release-notes)

With `ukify inspect --json=`, parse repeated PE sections as arrays and look for per-profile sections in the `_profiles` array.

## Hardware-selected device trees and firmware

### A UKI can select a device tree for the current hardware (257)

Put multiple device trees in `.dtbauto` sections. The stub matches their `compatible` strings against the firmware device tree, or uses SMBIOS-derived hardware IDs and the `.hwids` section to find a fallback match.

### Ukify picks up hardware IDs at build time (260)

Ukify automatically reads hardware ID definitions from `/usr/lib/systemd/boot/hwids/<efi-arch>/` when present. This lets a single UKI select the appropriate device tree on supported hardware.

### A UKI can carry matched UEFI firmware (258-release-notes)

Embed a firmware image in a UKI's `.efifw` PE section and associate it with the VM's Computer Hardware IDs. If a matching image differs from the running firmware version, the stub applies the update and reboots.

## Network UKIs and SMBIOS boot entries

### Boot entries can fetch UKIs over the network (258)

Systemd-boot accepts `uki` for a local UKI and `uki-url` for a remote UKI in Type 1 entries. When systemd-stub uses a network-provided UKI, it sets the `LoaderDeviceURL` EFI variable for userspace to locate related images.

```text
title Recovery
uki-url https://boot.example.org/recovery.efi
```

### Type 1 boot entries accept extra SMBIOS kernel arguments (256-release-notes)

Systemd-boot can append kernel arguments from the SMBIOS type 11 string `io.systemd.boot.kernel-cmdline-extra=`. This also works for Type 1 Boot Loader Specification entries. For example, supply `io.systemd.boot.kernel-cmdline-extra=console=ttyS0` as an SMBIOS string.

### A VM can supply boot entries through SMBIOS (258-release-notes)

Pass a Type 11 SMBIOS string with `--smbios11=` to add an entry to the guest's systemd-boot menu for that launch.

```bash
systemd-vmspawn --image=guest.raw \
  --smbios11=$'io.systemd.boot.entries-extra:recovery.conf=title Recovery\nuki-url https://boot.example.org/recovery.efi'
```

## Secure Boot enrollment

### Secure Boot enrollment can include dbx (256-release-notes)

Automatic Secure Boot enrollment supports the `dbx` revocation database alongside `db`, `KEK`, and `PK`. Systemd-boot also supports firmware Custom and Audit modes for enrollment.

### Bootctl can stage Secure Boot enrollment (257)

With `--secure-boot-auto-enroll=yes`, `bootctl` stages EFI signature lists for systemd-boot to enroll when the firmware boots in Setup Mode. It can convert a DER certificate into the required signature list.

### Secure Boot enrollment has a configurable timeout (259)

Set `secure-boot-enroll-timeout-sec 10` in `loader.conf` to choose a ten-second timeout for Secure Boot key enrollment.

## Secure Boot and PCR policy signing

### Secure Boot signing can use provider-held certificates (257-release-notes)

Use `systemd-sbsign` to sign PE binaries, with OpenSSL engine or provider support and PIN caching for PKCS#11. To load the X.509 certificate via an OpenSSL provider, use `--certificate-provider=` in ukify or `--certificate-source=` in `bootctl`, `systemd-keyutil`, `systemd-measure`, `systemd-repart`, or `systemd-sbsign`.

### UKI PCR policies can be signed offline (258-release-notes)

Generate the unsigned policy digest with `systemd-measure policy-digest` or ukify's `--policy-digest`. After signing externally, use ukify's `--pcrsig=` and `--join-pcrsig=` support to incorporate the prepared PCR signature data into the UKI.

### Secure Boot PE signatures can be produced offline (258-release-notes)

Use `systemd-sbsign --prepare-offline-signing` to prepare data for an external signer. Supply the prepared data and its signature through `--signed-data=` and `--signed-data-signature=` when assembling the signed binary.

### Signed PCR policies can require a policy reference (2026-09-systemd-systemd-release-notes)

Use `systemd-measure --policyref=` when signing and `--tpm2-public-key-policyref=` in `systemd-cryptenroll` or `systemd-repart` to require the matching reference during unlock. This lets a signature be scoped to an initrd-only policy.

## Bootloader installation, resource linking, and entry names

### Bootable image templates can skip ESP seed provisioning (257)

Use `bootctl --random-seed=no install` to skip creating a random seed on the ESP of an image intended for multiple instances.

### Bootctl can force EFI variable updates in a chroot (258)

Use `bootctl --variables=no` where scripts previously used `--no-variables`. In a chroot bootctl now implies `--graceful`, and `--variables=yes` explicitly enables EFI variable updates there.

### Bootloader installation over Varlink (260-release-notes)

Call `Install()` on bootctl's Varlink interface to install or upgrade systemd-boot.

### EFI boot labels can identify their disks (260-release-notes)

Run `bootctl --efi-boot-option-description-with-device=yes install` to include disk information in the firmware boot option description. This helps distinguish installations on separate drives.

### Bootctl can discover UKIs to link (2026-09-systemd-systemd-release-notes)

Run `bootctl link-auto` to link UKIs and resources discovered in `/usr/lib/systemd/uki/` and the corresponding locations under `/run/` and `/var/`.

### Kernel-install can set the boot entry basename (2026-09-systemd-systemd-release-notes)

Set `entry_name_format=` in `install.conf` or supply `$KERNEL_INSTALL_ENTRY_NAME_FORMAT`. Plugins receive the resolved `$KERNEL_INSTALL_ENTRY_NAME`, which becomes the basename of generated UKIs and loader entry files.

## Boot menu policy, recovery, and read-only files

### Systemd-boot accepts a log level (259)

Set `log-level debug` in `loader.conf` or supply the SMBIOS Type 11 string `io.systemd.boot.loglevel=debug` to adjust systemd-boot verbosity.

### Firmware can supply the boot menu timeout (260)

Pass a type 11 SMBIOS string such as `io.systemd.boot.timeout=5` to configure the systemd-boot menu timeout.

### Boot preference can honor boot assessment (260)

Use `LoaderEntryPreferred` for a preferred systemd-boot entry that is skipped when its tries-left counter reaches zero.

### Firmware failures can select a recovery boot entry (258-release-notes)

Use `bootctl set-sysfail recovery.conf` to set the `LoaderSysFail` EFI variable. Systemd-boot selects that entry when the firmware reports a system failure, such as a failed firmware update.

### Read-only EFI files (258.10-261.2)

Systemd-boot skips boot counting for entries marked read-only. V261.2 also skips random seed handling when the seed file is marked read-only and skips initialization of a read-only secret mixin file.

## Kexec arguments and soft reboot detection

### Kexec can reuse the current kernel arguments (2026-09-systemd-systemd-release-notes)

`systemctl kexec --kernel-cmdline-reuse` appends the running kernel command line after arguments from the boot loader entry, followed by any repeated `--kernel-cmdline=` additions. Byte-identical duplicates keep their last occurrence, and the switches are rejected if a kexec kernel is already loaded.

### Generators can identify a soft reboot (257-release-notes)

Read `SYSTEMD_SOFT_REBOOTS_COUNT` in a generator to determine how many soft reboots have occurred since the kernel started.
