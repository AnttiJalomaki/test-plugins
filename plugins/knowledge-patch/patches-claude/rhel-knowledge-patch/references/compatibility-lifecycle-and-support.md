# Compatibility, Lifecycle, and Support

## Plan in-place upgrades

### In-place upgrade entry point and Power Systems minimum (10.0; 10.0-update-2)

The supported Leapp path to RHEL 10.0 starts at RHEL 9.6 on x86-64-v3, ARMv8.0-A, POWER10 or later on little-endian `ppc64le`, and z14. For a RHEL 8 system, perform two major-version upgrades with RHEL 9 as the intermediate release.

### Leapp upgrade to 10.1 (10.1)

The supported in-place upgrade starts at RHEL 9.7 and requires the 4 KiB page-size kernel on `aarch64` and z15 or LinuxONE III or later on `s390x`. Leapp blocks upgrades using the deprecated `network-legacy` dracut module, and the LiveMode upgrade path is a Technology Preview.

### In-place upgrade from RHEL 9.8 (10.2)

Leapp supports the 9.8 to 10.2 path on x86-64-v3, ARMv8.0-A, POWER10 or later, and IBM z15 or LinuxONE III or later. Use the `analysis`, `remediate`, and `upgrade` Ansible roles to automate the upgrade phases across multiple hosts.

### Leapp on pay-as-you-go cloud instances (10.1-update-2)

The 9.7 to 10.1 upgrade supports pay-as-you-go instances using RHUI on AWS, Azure, and Google Cloud. Leapp migrates SSSD configuration and temporarily disables DNF’s `localpkg_gpgcheck` to install its bundled dependency metapackages.

## Register hosts and select content

### Registration commands and feature selection (10.0)

`subscription-manager status` now reports registration status only. The `attach`, `auto-attach`, `remove`, `import`, `redeem`, `addons`, `role`, `usage`, `service-level`, and `syspurpose addons` subcommands were removed. With `rhc connect`, content access, analytics, and remote management default on. Use `--enable-feature` and `--disable-feature` to select features, and `--format json` to inspect their enablement.

### EUS repository version selection (10.2)

Set `/etc/dnf/vars/releasever` to the EUS minor release, such as `10.2`, so DNF resolves the correct repository paths. Disable the standard repositories and enable the corresponding EUS repositories.

### DNF entitlement clock skew (10.1)

`subscription-manager` reports a clock difference greater than two seconds on DNF stdout and logs it to `/var/log/rhsm/rhsm.log` at `DEBUG`. Differences greater than 15 minutes are logged at `WARNING`.

### Cloud image registration (10.1)

Eligible marketplace images automatically receive content and updates from the RHEL CDN, with RHUI repositories disabled by default.

## Clone channels and identify release baselines

### Satellite channel cloning by date (release-lifecycle)

When cloning a minor-release channel in Satellite with `spacewalk-clone-by-date` or the web UI, use the next minor release’s `redhat-release` erratum date as the cutoff and include errata dated before it. For a RHEL 10.0 clone, the cutoff is 2025-11-10 (RHBA-2025:19954), one day before RHEL 10.1 became generally available.

### RHEL 10.2 and 9.8 release baselines (rhel-release-dates-current)

Both reached general availability on 2026-05-19, the date of their respective `redhat-release` errata (RHBA-2026:18131 for 10.2 and RHBA-2026:18586 for 9.8). The original kernels were `6.12.0-211.7.1.el10_2` for 10.2 and `5.14.0-687.5.1.el9_8` for 9.8.

### RHEL 10.1 and 9.7 release baselines (rhel-release-dates-current)

RHEL 10.1 shipped with kernel `6.12.0-124.8.1.el10_1`, and RHEL 9.7 shipped with `5.14.0-611.5.1.el9_7`. The RHEL 9.7 `redhat-release` erratum (RHBA-2025:20949) was dated 2025-11-11.

### RHEL 10.0 and 9.6 release baselines (rhel-release-dates-current)

RHEL 10.0 shipped with kernel `6.12.0-55.9.1.el10_0`, and RHEL 9.6 shipped with `5.14.0-570.12.1.el9_6`. Their `redhat-release` errata (RHBA-2025:6295 for 10.0 and RHBA-2025:6965 for 9.6) were dated 2025-05-13, one week before general availability.

### RHEL 8.10 release erratum (rhel-release-dates-current)

The RHEL 8.10 `redhat-release` erratum (RHBA-2024:3135) was dated 2024-05-22.
