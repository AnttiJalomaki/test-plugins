# Compatibility, Lifecycle, and Support

## Release dates, errata, and kernel builds

### RHEL 10 kernel builds at general availability
Version boundary: Changed in 10.1

RHEL 10.1 shipped with kernel `6.12.0-124.8.1.el10_1`, following `6.12.0-55.9.1.el10_0` in RHEL 10.0.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

### RHEL 10.2 kernel and erratum at general availability
Version boundary: Changed in 10.2

RHEL 10.2 became generally available on 2026-05-19 with kernel `6.12.0-211.7.1.el10_2`. The `redhat-release` erratum `RHBA-2026:18131` is dated the same day.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

### RHEL 9.8 kernel and erratum at general availability
Version boundary: Changed in 9.8

RHEL 9.8 became generally available on 2026-05-19 with kernel `5.14.0-687.5.1.el9_8`. The `redhat-release` erratum `RHBA-2026:18586` is dated the same day.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

### RHEL 10.3 kernel and erratum at general availability
Version boundary: Changed in 10.3

RHEL 10.3 became generally available on 2026-11-10 with kernel `6.12.0-264.9.1.el10_3`. The `redhat-release` erratum `RHBA-2026:97036` is dated the same day.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

### RHEL 9.9 kernel and erratum at general availability
Version boundary: Changed in 9.9

RHEL 9.9 became generally available on 2026-11-10 with kernel `5.14.0-741.14.1.el9_9`. The `redhat-release` erratum `RHBA-2026:97422` is dated the same day.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

## Satellite channel cloning and Extended Update Support

### Errata dates for Satellite channel cloning
Version boundary: unversioned, documented as of 2026-12-20

The `redhat-release` errata date can help when cloning a minor-version channel with `spacewalk-clone-by-date` or the Satellite web UI to include all errata before the next minor release. The RHEL 10.1 `redhat-release` erratum (`RHBA-2025:19954`) is dated 2025-11-10, and the general availability date is 2025-11-11.

Source: <https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates>

### EUS repository release selection
Version boundary: unversioned, documented as of 2026-05-20

For Extended Update Support, pin DNF's `releasever` by putting the required minor version, such as `10.2`, in `/etc/dnf/vars/releasever`. Disable the standard repositories and enable the EUS repositories with `dnf config-manager --set-disabled` and `--set-enabled`, respectively.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Registration and subscriptions

### Feature selection during registration
Version boundary: Added in 10.0

Use `rhc connect --enable-feature` and `--disable-feature` to select registration features. Content, analytics, and remote management are enabled by default, their dependencies are enforced, and `--format json` reports feature enablement.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>
