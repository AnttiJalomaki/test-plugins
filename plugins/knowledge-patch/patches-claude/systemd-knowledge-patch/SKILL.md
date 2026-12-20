---
name: systemd-knowledge-patch
description: Use when upgrading, configuring, packaging, or troubleshooting systemd v256 and later.
---

# systemd knowledge patch

## References

- [Boot, UKIs, and TPM Policy](references/boot-uki-and-tpm.md)
- [Compatibility, Builds, and Administration](references/compatibility-build-and-administration.md)
- [Containers and Virtual Machines](references/containers-and-virtual-machines.md)
- [Credentials and Enrollment](references/credentials-and-enrollment.md)
- [Devices and Administrative Tools](references/devices-and-administration.md)
- [Homed, Users, and Sessions](references/homed-users-and-sessions.md)
- [Images, Storage, and Extensions](references/images-storage-and-extensions.md)
- [Network Configuration](references/networking.md)
- [Resolution, Observability, and IPC](references/resolution-observability-and-ipc.md)
- [Resource Control and Sandboxing](references/resource-control-and-sandboxing.md)
- [Units and Activation](references/units-and-activation.md)

## Breaking changes

- [Existing PCR lock policies must be recreated](references/boot-uki-and-tpm.md#existing-pcr-lock-policies-must-be-recreated) (Changed in v256)
- [Networkd ignores TTLPropagate](references/networking.md#networkd-ignores-ttlpropagate) (Changed in v256)
- [Tmpfiles purge requires an opt-in flag](references/devices-and-administration.md#tmpfiles-purge-requires-an-opt-in-flag) (Changed in v257)
- [NVMe symlinks without a namespace ID](references/devices-and-administration.md#nvme-symlinks-without-a-namespace-id) (Changed in v257)
- [Automatic nscd cache flushing was dropped](references/homed-users-and-sessions.md#automatic-nscd-cache-flushing-was-dropped) (Removed in v257)
- [Linux 5.4 is the minimum supported kernel](references/compatibility-build-and-administration.md#linux-54-is-the-minimum-supported-kernel) (Changed in v258)
- [Udev access rules must cover device changes](references/devices-and-administration.md#udev-access-rules-must-cover-device-changes) (Changed in v258)
- [Legacy runlevel controls are gone](references/compatibility-build-and-administration.md#legacy-runlevel-controls-are-gone) (Removed in v258)
- [The auxiliary scope D-Bus method is gone](references/units-and-activation.md#the-auxiliary-scope-d-bus-method-is-gone) (Removed in v258)
- [Boot-time filesystem check sentinel files are gone](references/boot-uki-and-tpm.md#boot-time-filesystem-check-sentinel-files-are-gone) (Removed in v258)
- [Systemd-stub requires a newer ukify for UKI builds](references/boot-uki-and-tpm.md#systemd-stub-requires-a-newer-ukify-for-uki-builds) (Changed in v258)
- [Nspawn always uses cgroup v2](references/containers-and-virtual-machines.md#nspawn-always-uses-cgroup-v2) (Removed in v258)
- [Resolved and importd require OpenSSL as their cryptography backend](references/compatibility-build-and-administration.md#resolved-and-importd-require-openssl-as-their-cryptography-backend) (Changed in v258)
- [The double-exclamation command prefix is ignored](references/units-and-activation.md#the-double-exclamation-command-prefix-is-ignored) (Removed in v258)
- [Networkd and nspawn require nftables for NAT](references/networking.md#networkd-and-nspawn-require-nftables-for-nat) (Removed in v259)
- [Boot components drop TPM 1.2 support](references/boot-uki-and-tpm.md#boot-components-drop-tpm-12-support) (Removed in v259)
- [The shipped rc-local service is gone](references/compatibility-build-and-administration.md#the-shipped-rc-local-service-is-gone) (Removed in v260)
- [Getty instances require explicit enabling](references/homed-users-and-sessions.md#getty-instances-require-explicit-enabling) (Changed in v260)
- [Varlink programs built against v260-rc1 must be rebuilt](references/resolution-observability-and-ipc.md#varlink-programs-built-against-v260-rc1-must-be-rebuilt) (Changed in v260-rc2)
- [Incompatible systemd-run options are rejected](references/units-and-activation.md#incompatible-systemd-run-options-are-rejected) (Changed in v261.2, v260.4, v259.8, v258.10)
- [Machined drops a Varlink registration argument](references/containers-and-virtual-machines.md#machined-drops-a-varlink-registration-argument) (Removed in v261.2, v260.4, v259.8, v258.10)
- [Per-link DNS over TLS verifies certificates](references/resolution-observability-and-ipc.md#per-link-dns-over-tls-verifies-certificates) (Changed in v261.2, v260.4, v259.8)
- [D-Bus DNS-SD registrations last only as long as the connection](references/resolution-observability-and-ipc.md#d-bus-dns-sd-registrations-last-only-as-long-as-the-connection) (Changed in v262)
- [Obsolete Meson options](references/compatibility-build-and-administration.md#obsolete-meson-options) (Removed in v262)
- [Notify-reload services must handle the reload signal at readiness](references/units-and-activation.md#notify-reload-services-must-handle-the-reload-signal-at-readiness) (Changed in v262)
- [Repart drops the old factory-reset EFI variable](references/images-storage-and-extensions.md#repart-drops-the-old-factory-reset-efi-variable) (Removed in v262)
- [TPM-sealed credentials are pinned to the TPM storage root key](references/credentials-and-enrollment.md#tpm-sealed-credentials-are-pinned-to-the-tpm-storage-root-key) (Changed in v262)
- [Udev's control socket uses Varlink only](references/devices-and-administration.md#udevs-control-socket-uses-varlink-only) (Removed in v262)
- [Tmpfiles rejects unused argument fields](references/devices-and-administration.md#tmpfiles-rejects-unused-argument-fields) (Changed in v262)
- [NvPCR definitions and signed policy must ship in the UKI](references/boot-uki-and-tpm.md#nvpcr-definitions-and-signed-policy-must-ship-in-the-uki) (Changed in v262)

## Deprecations and scheduled removals

- [Networkd separates IPv4 and IPv6 forwarding](references/networking.md#networkd-separates-ipv4-and-ipv6-forwarding) (Deprecated in v256)
- [SystemdOptions EFI variable is deprecated](references/boot-uki-and-tpm.md#systemdoptions-efi-variable-is-deprecated) (Deprecated in v257)
- [The legacy lock directory is deprecated](references/devices-and-administration.md#the-legacy-lock-directory-is-deprecated) (Deprecated in v258)
- [System V service script removal is scheduled](references/compatibility-build-and-administration.md#system-v-service-script-removal-is-scheduled) (Removed in v260)
- [Non-system device owners work again with warnings](references/devices-and-administration.md#non-system-device-owners-work-again-with-warnings) (Changed in v260)
- [Volume key measurement uses all suitable PCR banks](references/boot-uki-and-tpm.md#volume-key-measurement-uses-all-suitable-pcr-banks) (Deprecated in v262)
- [Networkd neighbor proxies support IPv4 as well as IPv6](references/networking.md#networkd-neighbor-proxies-support-ipv4-as-well-as-ipv6) (Changed in v262)
- [Legacy boot-loader entry directory is scheduled for removal](references/boot-uki-and-tpm.md#legacy-boot-loader-entry-directory-is-scheduled-for-removal) (Removed in v263)
- [Experimental sysupdated D-Bus API is scheduled for removal](references/images-storage-and-extensions.md#experimental-sysupdated-d-bus-api-is-scheduled-for-removal) (Removed in v263)

## Common workflows

### Configure and reload networking

- [Networkd separates IPv4 and IPv6 forwarding](references/networking.md#networkd-separates-ipv4-and-ipv6-forwarding) (Deprecated in v256)
- [Wait-online can require DNS configuration](references/networking.md#wait-online-can-require-dns-configuration) (Added in v258)
- [Networkd can reload files without reconfiguring links](references/networking.md#networkd-can-reload-files-without-reconfiguring-links) (Added in v262)

### Manage services and transient units

- [Optional mount dependencies](references/units-and-activation.md#optional-mount-dependencies) (Added in v256)
- [Services can reset their restart backoff](references/units-and-activation.md#services-can-reset-their-restart-backoff) (Added in v258)
- [Systemd-notify can wait for a child to report readiness](references/units-and-activation.md#systemd-notify-can-wait-for-a-child-to-report-readiness) (Added in v258)
- [Reloads can control credential and extension refresh](references/credentials-and-enrollment.md#reloads-can-control-credential-and-extension-refresh) (Added in v260)
- [Transient trigger names and nonblocking starts](references/units-and-activation.md#transient-trigger-names-and-nonblocking-starts) (Changed in v261.2, v260.4, v259.8, v258.10)

### Build UKIs and maintain TPM unlock

- [A UKI can offer several boot profiles](references/boot-uki-and-tpm.md#a-uki-can-offer-several-boot-profiles) (Added in v257)
- [Systemd-stub requires a newer ukify for UKI builds](references/boot-uki-and-tpm.md#systemd-stub-requires-a-newer-ukify-for-uki-builds) (Changed in v258)
- [Existing PCR lock policies must be recreated](references/boot-uki-and-tpm.md#existing-pcr-lock-policies-must-be-recreated) (Changed in v256)
- [Signed PCR and local PCR lock policies together](references/boot-uki-and-tpm.md#signed-pcr-and-local-pcr-lock-policies-together) (Added in v257)
- [NvPCR definitions and signed policy must ship in the UKI](references/boot-uki-and-tpm.md#nvpcr-definitions-and-signed-policy-must-ship-in-the-uki) (Changed in v262)

### Run containers and virtual machines

- [Socket-activated SSH for local guests](references/containers-and-virtual-machines.md#socket-activated-ssh-for-local-guests) (Added in v256)
- [Machinectl can start images as VMs](references/containers-and-virtual-machines.md#machinectl-can-start-images-as-vms) (Added in v256)
- [Directory trees can back unprivileged containers](references/containers-and-virtual-machines.md#directory-trees-can-back-unprivileged-containers) (Added in v258)

### Manage credentials and home directories

- [Encrypted credentials for user services](references/credentials-and-enrollment.md#encrypted-credentials-for-user-services) (Added in v256)
- [Homed can register an existing home from its user record](references/homed-users-and-sessions.md#homed-can-register-an-existing-home-from-its-user-record) (Added in v258)
- [TPM2 PIN enrollment defaults to Argon2id](references/credentials-and-enrollment.md#tpm2-pin-enrollment-defaults-to-argon2id) (Changed in v262)

### Preview tmpfiles purges and check udev rules

- [Tmpfiles purge can delete pre-existing data](references/devices-and-administration.md#tmpfiles-purge-can-delete-pre-existing-data) (Added in v256)
- [Tmpfiles purge requires an opt-in flag](references/devices-and-administration.md#tmpfiles-purge-requires-an-opt-in-flag) (Changed in v257)
- [Udev test commands are read-only](references/devices-and-administration.md#udev-test-commands-are-read-only) (Changed in v256)

### Read journals and investigate coredumps

- [Journal follow can drain pending messages on interrupt](references/resolution-observability-and-ipc.md#journal-follow-can-drain-pending-messages-on-interrupt) (Added in v258)
- [Host coredump handling can use a container’s debug symbols](references/resolution-observability-and-ipc.md#host-coredump-handling-can-use-a-containers-debug-symbols) (Added in v257)
- [Kernel coredump socket changes deployment and reloads](references/resolution-observability-and-ipc.md#kernel-coredump-socket-changes-deployment-and-reloads) (Added in v262)

### Stage updates and refresh extensions

- [Sysupdate can stage downloads and reject expired manifests](references/images-storage-and-extensions.md#sysupdate-can-stage-downloads-and-reject-expired-manifests) (Changed in v260)
- [Sysupdate sends synchronous completion notifications](references/images-storage-and-extensions.md#sysupdate-sends-synchronous-completion-notifications) (Added in v262)
- [Extensions can declare units to reload or restart](references/images-storage-and-extensions.md#extensions-can-declare-units-to-reload-or-restart) (Added in v262)
