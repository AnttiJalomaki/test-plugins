---
name: systemd-knowledge-patch
description: "systemd"
---

# systemd knowledge patch

## Reference index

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

## Breaking changes and deprecations

### Boot, UKIs, and TPM

- [Explicit boot mounts suppress GPT automounts](references/boot-uki-and-tpm.md#explicit-boot-mounts-suppress-gpt-automounts)
- [Existing PCR lock policies must be recreated](references/boot-uki-and-tpm.md#existing-pcr-lock-policies-must-be-recreated)
- [SystemdOptions EFI variable is deprecated](references/boot-uki-and-tpm.md#systemdoptions-efi-variable-is-deprecated)
- [New TPM2 enrollments have an empty default PCR mask](references/credentials-and-enrollment.md#new-tpm2-enrollments-have-an-empty-default-pcr-mask)
- [Boot-time filesystem check sentinel files are gone](references/compatibility-build-and-administration.md#boot-time-filesystem-check-sentinel-files-are-gone)
- [Systemd-stub requires a newer ukify for UKI builds](references/boot-uki-and-tpm.md#systemd-stub-requires-a-newer-ukify-for-uki-builds)
- [Boot components drop TPM 1.2 support](references/boot-uki-and-tpm.md#boot-components-drop-tpm-12-support)
- [Legacy boot-loader entry directory is scheduled for removal](references/boot-uki-and-tpm.md#legacy-boot-loader-entry-directory-is-scheduled-for-removal)
- [Repart drops the old factory-reset EFI variable](references/images-storage-and-extensions.md#repart-drops-the-old-factory-reset-efi-variable)
- [Volume key measurement uses all suitable PCR banks](references/boot-uki-and-tpm.md#volume-key-measurement-uses-all-suitable-pcr-banks)

### Kernel, builds, and legacy service management

- [Recommended kernel baseline is Linux 5.4](references/compatibility-build-and-administration.md#recommended-kernel-baseline-is-linux-54)
- [Linux 5.4 is the minimum supported kernel](references/compatibility-build-and-administration.md#linux-54-is-the-minimum-supported-kernel)
- [Legacy runlevel controls are gone](references/compatibility-build-and-administration.md#legacy-runlevel-controls-are-gone)
- [Resolved and importd require OpenSSL as their cryptography backend](references/compatibility-build-and-administration.md#resolved-and-importd-require-openssl-as-their-cryptography-backend)
- [System V service script removal is scheduled](references/compatibility-build-and-administration.md#system-v-service-script-removal-is-scheduled)
- [Higher dependency minimums are planned](references/compatibility-build-and-administration.md#higher-dependency-minimums-are-planned)
- [The shipped rc-local service is gone](references/compatibility-build-and-administration.md#the-shipped-rc-local-service-is-gone)
- [Runlevel targets return as a build-time option](references/compatibility-build-and-administration.md#runlevel-targets-return-as-a-build-time-option)
- [Linux 6.6 for full functionality](references/compatibility-build-and-administration.md#linux-66-for-full-functionality)
- [Obsolete Meson options](references/compatibility-build-and-administration.md#obsolete-meson-options)

### Network configuration and containers

- [Networkd separates IPv4 and IPv6 forwarding](references/networking.md#networkd-separates-ipv4-and-ipv6-forwarding)
- [Networkd removes unlisted bridge VLANs](references/networking.md#networkd-removes-unlisted-bridge-vlans)
- [Nspawn always uses cgroup v2](references/containers-and-virtual-machines.md#nspawn-always-uses-cgroup-v2)
- [Networkd and nspawn require nftables for NAT](references/networking.md#networkd-and-nspawn-require-nftables-for-nat)
- [Machined drops a Varlink registration argument](references/containers-and-virtual-machines.md#machined-drops-a-varlink-registration-argument)

### Devices, sessions, and data retention

- [Tmpfiles purge can delete pre-existing data](references/devices-and-administration.md#tmpfiles-purge-can-delete-pre-existing-data)
- [Tmpfiles purge requires an opt-in flag](references/devices-and-administration.md#tmpfiles-purge-requires-an-opt-in-flag)
- [Udev access rules must cover device changes](references/devices-and-administration.md#udev-access-rules-must-cover-device-changes)
- [Terminal devices default to mode 0600](references/devices-and-administration.md#terminal-devices-default-to-mode-0600)
- [Device ownership is restricted to system identities](references/devices-and-administration.md#device-ownership-is-restricted-to-system-identities)
- [System-account PAM sessions can lose their user manager](references/homed-users-and-sessions.md#system-account-pam-sessions-can-lose-their-user-manager)
- [Logind sessions end when their leader exits](references/homed-users-and-sessions.md#logind-sessions-end-when-their-leader-exits)
- [The legacy lock directory is deprecated](references/devices-and-administration.md#the-legacy-lock-directory-is-deprecated)
- [The journal defaults to persistent storage](references/resolution-observability-and-ipc.md#the-journal-defaults-to-persistent-storage)
- [Non-system device owners work again with warnings](references/devices-and-administration.md#non-system-device-owners-work-again-with-warnings)
- [Udev's control socket uses Varlink only](references/devices-and-administration.md#udevs-control-socket-uses-varlink-only)

### Services, updates, and IPC

- [StartAuxiliaryScope D-Bus method](references/units-and-activation.md#startauxiliaryscope-d-bus-method)
- [Automatic nscd cache flushing was dropped](references/resolution-observability-and-ipc.md#automatic-nscd-cache-flushing-was-dropped)
- [The auxiliary scope D-Bus method is gone](references/units-and-activation.md#the-auxiliary-scope-d-bus-method-is-gone)
- [The double-exclamation command prefix is ignored](references/units-and-activation.md#the-double-exclamation-command-prefix-is-ignored)
- [Duplicate image mount options will use the last definition](references/images-storage-and-extensions.md#duplicate-image-mount-options-will-use-the-last-definition)
- [Varlink programs built against v260-rc1 must be rebuilt](references/resolution-observability-and-ipc.md#varlink-programs-built-against-v260-rc1-must-be-rebuilt)
- [Experimental sysupdated D-Bus API is scheduled for removal](references/images-storage-and-extensions.md#experimental-sysupdated-d-bus-api-is-scheduled-for-removal)
- [D-Bus DNS-SD registrations last only as long as the connection](references/resolution-observability-and-ipc.md#d-bus-dns-sd-registrations-last-only-as-long-as-the-connection)
- [Notify-reload services must handle the reload signal at readiness](references/units-and-activation.md#notify-reload-services-must-handle-the-reload-signal-at-readiness)

## Common workflows

### Configure units and resources

- [Optional mount dependencies](references/units-and-activation.md#optional-mount-dependencies)
- [Socket unit hooks can receive descriptors](references/units-and-activation.md#socket-unit-hooks-can-receive-descriptors)
- [Services can reset their restart backoff](references/units-and-activation.md#services-can-reset-their-restart-backoff)
- [Timers can use a stable randomized offset](references/units-and-activation.md#timers-can-use-a-stable-randomized-offset)
- [Slices can queue or reject excess unit starts](references/resource-control-and-sandboxing.md#slices-can-queue-or-reject-excess-unit-starts)
- [Per-unit duration for managed OOM pressure](references/resource-control-and-sandboxing.md#per-unit-duration-for-managed-oom-pressure)

### Configure networking and inspect logs

- [Reloading settings on existing virtual interfaces](references/networking.md#reloading-settings-on-existing-virtual-interfaces)
- [Wait-online can require DNS configuration](references/networking.md#wait-online-can-require-dns-configuration)
- [Per-link DNS over TLS verifies certificates](references/resolution-observability-and-ipc.md#per-link-dns-over-tls-verifies-certificates)
- [Journal forwarding over sockets](references/resolution-observability-and-ipc.md#journal-forwarding-over-sockets)
- [Journal follow can drain pending messages on interrupt](references/resolution-observability-and-ipc.md#journal-follow-can-drain-pending-messages-on-interrupt)

### Prepare images, boot entries, and credentials

- [Versioned image directories](references/images-storage-and-extensions.md#versioned-image-directories)
- [User services and containers can mount DDIs](references/images-storage-and-extensions.md#user-services-and-containers-can-mount-ddis)
- [Automatic device tree selection in UKIs](references/boot-uki-and-tpm.md#automatic-device-tree-selection-in-ukis)
- [A UKI can offer several boot profiles](references/boot-uki-and-tpm.md#a-uki-can-offer-several-boot-profiles)
- [Type 1 boot entries can select a UKI profile](references/boot-uki-and-tpm.md#type-1-boot-entries-can-select-a-uki-profile)
- [Encrypted credentials for user services](references/credentials-and-enrollment.md#encrypted-credentials-for-user-services)
- [Signed PCR and local PCR lock policies together](references/boot-uki-and-tpm.md#signed-pcr-and-local-pcr-lock-policies-together)

### Run and inspect guests

- [Socket-activated SSH for local guests](references/containers-and-virtual-machines.md#socket-activated-ssh-for-local-guests)
- [Machinectl can start images as VMs](references/containers-and-virtual-machines.md#machinectl-can-start-images-as-vms)
- [SSH to a local VM by machine name](references/containers-and-virtual-machines.md#ssh-to-a-local-vm-by-machine-name)
- [Vmspawn boots qcow2 images](references/containers-and-virtual-machines.md#vmspawn-boots-qcow2-images)

### Provision systems and manage updates

- [First-boot provisioning without prompts](references/compatibility-build-and-administration.md#first-boot-provisioning-without-prompts)
- [First boot can provision without any prompts](references/compatibility-build-and-administration.md#first-boot-can-provision-without-any-prompts)
- [Sysupdate can stage downloads and reject expired manifests](references/images-storage-and-extensions.md#sysupdate-can-stage-downloads-and-reject-expired-manifests)
- [Sysupdate renames the periodic host update units](references/images-storage-and-extensions.md#sysupdate-renames-the-periodic-host-update-units)
