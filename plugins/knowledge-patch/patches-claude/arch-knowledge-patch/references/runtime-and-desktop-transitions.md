# Runtime and Desktop Transitions

## Graphics sessions, drivers, and firmware

### Install the Plasma X11 session explicitly (`2025-h1-platform`)

Plasma 6.4 splits KWin into `kwin-wayland` and `kwin-x11` and installs only the Wayland session by default. Install `plasma-x11-session` when upgrading an X11 setup to keep the X11 login session.

### Switch Pascal and older GPUs to the legacy driver (`2025-q4-interventions`)

Driver 590 drops support for Pascal (GTX 10xx) and older GPUs, which can leave the graphical environment unusable after an upgrade. On affected systems, uninstall the installed `nvidia`, `nvidia-dkms`, or `nvidia-lts` package and install `nvidia-580xx-dkms` from the AUR.

Arch replaces `nvidia` with `nvidia-open`, `nvidia-dkms` with `nvidia-open-dkms`, and `nvidia-lts` with `nvidia-lts-open`. Turing (including the GTX 1650) and newer GPUs switch to the open kernel modules automatically on upgrade.

### Resolve NVIDIA firmware file conflicts during the package split (`2025-h1-platform`)

Starting with `20250613.12fe085f-5`, `linux-firmware` is a metapackage that pulls in the default set of vendor firmware packages. When upgrading from `20250508.788aadc8-2` or earlier, NVIDIA symlink changes can produce `exists in filesystem` errors under `/usr/lib/firmware/nvidia/`. Remove the old package and reinstall it in the full upgrade as root.

```sh
pacman -Rdd linux-firmware
pacman -Syu linux-firmware
```

## Application runtimes and compatibility

### Recreate 32-bit Wine prefixes (`2025-h1-platform`)

The pure WoW64 builds of `wine` and `wine-staging` no longer require `[multilib]`. Recreate existing 32-bit prefixes and reinstall their applications after upgrading.

### Upgrade Discord after updating glibc (`2.41`)

After updating to glibc 2.41 on Arch Linux, upgrade Discord to `0.0.84-1` to fix the red warning that the installation is corrupt. Arch received no reports of text chat failures and recommended Discord Canary, the browser client, or the Flatpak version for audio until users could install the fix.

### Retain required .NET 9 packages during the .NET 10 upgrade (`2025-q4-interventions`)

The 9.0 to 10.0 upgrade can fail with unsatisfied dependencies involving `aspnet-runtime`, `aspnet-targeting-pack`, `dotnet-runtime`, `dotnet-sdk`, `dotnet-source-built-artifacts`, or `dotnet-targeting-pack`. If you still need a 9.0 package, install its `-9.0` variant during the full upgrade, then remove the unversioned package. For example, migrate `aspnet-runtime` as follows.

```sh
pacman -Syu aspnet-runtime-9.0
pacman -Rs aspnet-runtime
```

## Package file conflicts

### Resolve Waydroid bytecode conflicts (`2025-q4-interventions`)

Starting with `1.5.4-3`, Waydroid ships Python bytecode that installs older than `1.5.4-2`, including `aur/waydroid`, could leave unowned. If those files cause `exists in filesystem` errors during the upgrade, retry with a targeted overwrite.

```sh
pacman -Syu --overwrite /usr/lib/waydroid/tools/\*__pycache__/\*
```

### Resolve VirtualBox VNC extension pack file conflicts

When upgrading `virtualbox-ext-vnc` to `7.2.12-2` or later, files left by the old package's install script can conflict because pacman did not track them. Before upgrading, run `VBoxManage extpack uninstall 'VNC'` as root, or remove `virtualbox-ext-vnc` and reinstall it after the upgrade.

You can also allow a one-time overwrite of the VNC extension pack files during the full upgrade.

```sh
pacman -Syu --overwrite '/usr/lib/virtualbox/ExtensionPacks/VNC/*'
```
