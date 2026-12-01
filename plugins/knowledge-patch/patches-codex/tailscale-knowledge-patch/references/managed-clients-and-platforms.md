# Managed Clients and Platforms

## Connection and enrollment policies

### MDM hostname override (1.80.0)

Use the `Hostname` system policy in an MDM configuration to override the device hostname supplied by the operating system.

### Always On system policy (1.84.0)

On Windows, macOS, and iOS, use `AlwaysOn.Enabled` for persistent connectivity and `AlwaysOn.OverrideWithReason` to allow disconnects with a reason, replacing the deprecated `ForceEnabled` policy on macOS and iOS. On Windows, Always On connects at user sign-in and works independently of the GUI, including on headless devices.

### Automatic reconnect after disconnect

Use the `ReconnectAfter` system policy to set the maximum time the client stays disconnected after a user disconnects it: on Windows and Android (1.84.0), and on macOS (1.86.0).

### Managed exit-node override (1.88.1)

On Windows and macOS, combine the `ExitNodeID` policy value `auto:any` with `ExitNode.AllowOverride` to let users select a different exit node while keeping exit-node use mandatory.

### Managed exit-node recommendations (changelog, 2026-12-01)

Use the `AllowedSuggestedExitNodes` system policy to limit which exit nodes clients recommend or select automatically on platforms that support system policies. [System policies](https://tailscale.com/kb/1315/mdm-keys)

### AuthKey system policy (1.96.2)

The `AuthKey` system policy applies only while the client is logged out.

### Multiple IDs in the Tailnet system policy (1.98.1)

The `Tailnet` system policy accepts a comma-separated list of tailnet IDs or organization IDs.

### Active Directory DNS registration (1.84.0)

On Windows, use the `EnableDNSRegistration` system policy to control whether the client's tailnet IP addresses are registered in Active Directory DNS.

## macOS setup, controls, and sharing

### macOS minimum version (1.88.1)

The client now requires macOS 12 or later.

### macOS onboarding policy (1.86.0)

Use the `OnboardingFlow` system policy to suppress the onboarding flow after a macOS client installation. It replaces the deprecated `TailscaleOnboardingSeen` policy.

### macOS first-login introduction (1.98.1)

Use the `AppIntroShown` system policy to suppress the welcome modal that appears after the first login on a device.

### macOS authentication browser policy (1.94.1)

Set the `AuthBrowser.macos` system policy to choose the browser that opens automatic authentication URLs.

### macOS Dock icon policy and setting

(1.94.1) Use the `HideDockIcon` system policy to control whether the Dock icon stays visible after all client windows close.

(1.98.1) The **Hide Dock Icon** checkbox is available in Settings while the client is disconnected.

### macOS system proxy policy (1.88.1)

The `UseSystemProxy` setting controls whether the macOS client honors proxy settings from System Settings.

### macOS exit-node advertisement policy (1.88.1)

The `advertiseExitNode` system policy is available on macOS to manage exit-node advertisement.

### Boolean preferences on macOS and iOS (1.88.1)

Version 1.88.2 interprets strings such as `"true"` and `"1"` as Boolean values in `UserDefaults`, including for system policies.

### Standalone macOS system extension commands (1.80.0)

The Standalone macOS client can activate, deactivate, and inspect its system extension from the CLI.

```console
tailscale configure sysext activate
tailscale configure sysext deactivate
tailscale configure sysext status
```

### macOS system extension upgrades (1.92.1)

Version 1.92.3 fixes system extension installation during a macOS client upgrade.

### macOS VPN installation approval (1.82.0)

Version 1.82.5 restores the VPN approval prompt during client installation.

### Standalone macOS client outside the staff group (1.80.0)

The Standalone macOS client works for users outside the `staff` group in v1.80.0.

### macOS preference reset defaults (1.80.0)

Resetting macOS app preferences restores **Use Tailscale Subnets** to On and **Allow Incoming Connections** to Off.

### Removing all accounts on macOS (1.86.0)

Use the macOS client's **Debug** menu to remove all accounts from the client.

### macOS windowed interface

In beta (1.88.1), turn on **Settings > Redesigned macOS Client UI** in the admin console to enable the windowed interface for all macOS clients in the tailnet.

The macOS windowed interface is generally available (1.96.2). Double-click an entry in **Accounts** to switch to that account.

### macOS device and exit-node search (1.98.1)

On macOS Tahoe 26 or later, search for devices and exit nodes from the application's main menu.

### macOS deep links (1.102.2)

The macOS protocol handler supports opening specific devices, exit nodes, and settings panels in the app window.

### Standalone macOS backups (1.96.2)

Time Machine excludes the Standalone macOS client's data directories.

### Taildrive sharing on macOS (1.90.1)

Use the macOS client GUI to share Taildrive directories. The `tailscale drive` command for sharing directories was removed on macOS.

### macOS Taildrive folder picker (1.88.1)

Version 1.88.3 restores the device list under **File Sharing > Choose Shared Folders**.

### Taildrop from the macOS Share menu (1.92.1)

macOS v1.92.2 restores sending files via Taildrop from the system Share menu.

### Custom kubeconfig paths on macOS (1.102.2)

When `$KUBECONFIG` points to a file in a nonstandard directory, `tailscale configure kubeconfig` checks the file's permissions before refusing to write.

### Client rollout and macOS upgrades (1.86.0)

The v1.86.0 rollout halted on macOS on July 25 and on the remaining platforms on July 28. Versions 1.86.1 and 1.86.3 were internal releases, and v1.86.2 fixes a macOS state-file read failure that could require device re-approval.

### macOS firewall compatibility (1.88.1)

Version 1.88.4 fixes intermittent client connectivity disruptions while the macOS firewall's **Block all incoming connections** setting is enabled.

## Apple mobile and TV clients

### Auth keys on iOS and tvOS (1.80.0)

Use auth keys on iOS or tvOS to connect to a custom coordination server. Apple TV also supports auth-key enrollment in a tailnet.

### VPN configuration at startup (1.84.0)

On macOS, iOS, and tvOS, the client recreates or reactivates its VPN configuration as needed at startup.

### VPN On Demand controls (1.102.2)

On macOS and iOS, the connection toggle is disabled while VPN On Demand controls the active interface. Domain-matching On Demand rules are now evaluated in the correct order.

### Exit-node selection on macOS and iOS (1.90.1)

Version 1.90.1 restores exit-node selection through the Shortcuts app and preserves the user's automatic or recommended exit-node selection across app use.

### Exit-node controls on macOS and iOS (1.102.2)

On macOS and iOS, Shortcuts shows exit-node names as subtitles and can filter the list by those names. The iOS status widget can toggle the active exit node inline.

### iOS exit-node hosting (1.98.1)

An iOS device can serve as an exit node for other devices on the tailnet.

### Apple TV remote management (1.102.2)

On tvOS, use the Tailscale web client to manage the device remotely.

### Apple TV login and coordination server settings (1.102.2)

Fast user switching on tvOS requires an approved VPN configuration and a login profile. Changes to a custom coordination server in Settings take effect without restarting tvOS.

## Android and mobile subnet routing

### Android subnet routing (1.80.0)

Configure an Android device as a subnet router from the app's Settings menu.

### Mobile subnet-routing controls (1.84.0)

Version 1.84.1 adds an iOS setting to toggle subnet routing and fixes a regression that made subnet routing default to off on iOS and Android.

### Android split tunneling (1.84.0)

On Android, excluding apps through split tunneling no longer disconnects the client.

### Android release availability (1.82.0)

The delayed v1.82.0 Android client shipped as v1.82.1, an Android-only release. Versions 1.82.2 and 1.82.3 were internal-only, and v1.82.4 was Android-only and resolves a crash that could affect devices running versions earlier than Android 13.

### Android TV device search (1.82.0)

Starting with v1.82.1, device search is available on Android TV running Android 13 or later.

### Android connectivity with Headscale (1.92.1)

Android v1.92.2 fixes a connectivity issue when using Headscale as the control server.

### Android VPN routing (1.102.2)

Android creates a single CGNAT route when no other interface uses CGNAT. TCP connections stay open when a netmap update changes VPN routes.

## Windows installation and connectivity

### Windows Group Policy installation (1.80.0)

Windows v1.80.0 fixes client installation through Group Policy Software Installation (GPSI).

### Windows GUI startup (1.84.0)

The installer starts the GUI for all signed-in users, including when Group Policy or MDM installs the client while users are already signed in. Version 1.84.0 also restores automatic GUI startup after updates.

### Windows signing certificate rotation (1.84.0)

The Windows v1.84.2 signing certificate has a new serial number and retains the previous subject and issuer. Certificate allowlists keyed to the old serial number need an entry for the new serial number.

### Proxy auto-detection on older Windows releases (1.86.0)

The client supports PAC proxy detection on Windows 10 version 1607 and earlier, including on networks where a proxy is required.

### Windows 10 32-bit service stability (1.82.0)

Version 1.82.5 fixes a client service panic on 32-bit Windows 10.

### Windows installer upgrades (changelog, 2026-12-01)

Windows upgrades work when the user's home directory name contains a space.

### Windows installer security (2026-11-tailscale-release-notes)

The v1.104.5 Windows `.exe` installer fixes an install-time privilege escalation issue. Existing installations require no reinstallation. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)

### Windows Modern Standby connectivity (2026-11-tailscale-release-notes)

Version 1.104.6 restores connectivity after resuming from Modern Standby on Windows devices with both Always On and Unattended mode disabled. [Client release notes](https://tailscale.com/changelog/#2026-11-10-client)

## Linux, BSD, and appliance clients

### Linux desktop tray (1.88.1)

Enable the Linux desktop tray app to switch accounts and select an exit node from the system tray.

### Linux tray autostart (1.96.2)

Create a freedesktop autostart entry to launch the tray app at desktop session startup.

```console
tailscale configure systray --enable-startup=freedesktop
```

### Taildrive without `su` (1.88.1)

Linux and other Unix-like hosts can share folders through Taildrive even if `su` is missing.

### Linux startup with iptables (1.90.1)

Version 1.90.2 fixes an iptables regression that prevented startup on Linux architectures other than amd64 and arm64.

### Startup without router configuration (1.90.1)

Version 1.90.3 restores `tailscaled` startup in environments without a router configuration on Linux, FreeBSD, and OpenBSD.

### Linux startup on MIPS (1.96.2)

Version 1.96.4 fixes a startup crash on MIPS devices running Linux.

### First connection on OpenBSD (1.88.1)

Version 1.88.3 restores client startup on OpenBSD when running `tailscale up` for the first time or reauthenticating a node.

### OpenWrt updates with apk (1.96.2)

Tailscale supports updates on OpenWrt 25.12.0 and later when the system uses the `apk` package manager.

### QNAP package availability (1.88.1)

QNAP builds resumed with v1.88.1. At release, the update was available for manual installation from the packages site, with QNAP App Center distribution to follow.

### Synology ARM packages (1.102.2)

For some Synology NAS models, ARMv7 binaries using software floating point replace the older ARMv5 binaries.
