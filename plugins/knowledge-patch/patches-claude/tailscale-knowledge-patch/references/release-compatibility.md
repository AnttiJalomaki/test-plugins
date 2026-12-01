# Release Compatibility and Upgrade Boundaries

## Public releases and test builds

### Stable release (1.88.1)

Version 1.88.0 was internal-only. Version 1.88.1 is the first public release in the 1.88 line.


### Stable release (1.90.1)

Version 1.90.0 was a release candidate for testing. Version 1.90.1 starts the stable 1.90 line.


### Stable release (1.92.1)

Version 1.92.1 starts the stable 1.92 line. Version 1.92.0 was a release candidate intended for testing.


### Stable release (1.94.1)

Version 1.94.1 starts the stable 1.94 line. Version 1.94.0 was a release candidate intended for testing.


### Stable release (1.96.2)

Version 1.96.2 starts the stable 1.96 line. Versions 1.96.0 and 1.96.1 were release candidates for testing.


### Client release availability (2026-10-tailscale-release-notes)

Version 1.104.3 was internal-only. Version 1.104.4 ships the Tailscale SSH Unix socket forwarding permissions and session memory fixes (TS-2026-014 and TS-2026-015), and the Serve TCP forwarding to Unix sockets and HTTP/2 capabilities fixes (TS-2026-016 and TS-2026-017). [Client release notes](https://tailscale.com/changelog/#2026-10-28-client)


## Rollout interruptions, withdrawals, and wake connectivity

### Client rollout and macOS upgrades (1.86.0)

The v1.86.0 rollout halted on macOS on July 25 and on the remaining platforms on July 28. Versions 1.86.1 and 1.86.3 were internal releases, and v1.86.2 fixes a macOS state-file read failure that could require device re-approval.


### Stable release and Linux MagicDNS withdrawal (1.98.1)

Version 1.98.0 was a release candidate for testing. The Linux v1.98.1 release was withdrawn over a MagicDNS regression, and v1.98.2 restores tailnet hostname resolution after a network change. Windows clients were unaffected by the regression.


### Release candidates and wake-from-sleep connectivity (1.98.1)

Versions 1.98.6 and 1.98.7 were release candidates for testing. Version 1.98.8 fixes connectivity disruptions when the operating system wakes from sleep.


## Platform requirements and package availability

### macOS minimum version (1.88.1)

The client now requires macOS 12 or later.


### Android release availability (1.82.0)

The delayed v1.82.0 Android client shipped as v1.82.1, an Android-only release. Versions 1.82.2 and 1.82.3 were internal-only, and v1.82.4 was Android-only and resolves a crash that could affect devices running versions earlier than Android 13.


### QNAP package availability (1.88.1)

QNAP builds resumed with v1.88.1. At release, the update was available for manual installation from the packages site, with QNAP App Center distribution to follow.


### Synology ARM packages (1.102.2)

For some Synology NAS models, ARMv7 binaries using software floating point replace the older ARMv5 binaries.


### OpenWrt updates with apk (1.96.2)

Tailscale supports updates on OpenWrt 25.12.0 and later when the system uses the `apk` package manager.


## Selecting release-candidate builds

### macOS release-candidate channel (1.94.1)

Select the release-candidate channel in **About > Release Channel** to install and automatically update to release-candidate builds.


### Release-candidate CLI track (1.96.2)

Use the `release-candidate` track to check for or install release-candidate builds from the CLI.

```console
tailscale version --track=release-candidate
tailscale update --track=release-candidate
```
