# Home Manager

Release and source-batch labels give the context of each item. More specific versions and state-version conditions are retained in the text.

- [Activation, profiles, channels, and testing](#activation-profiles-channels-and-testing)
- [User services and Darwin agents](#user-services-and-darwin-agents)
- [Editors, terminals, and development tools](#editors-terminals-and-development-tools)
- [Applications, desktop settings, and state defaults](#applications-desktop-settings-and-state-defaults)

## Activation, profiles, channels, and testing

### Channel upgrades under nix-darwin

For a channel-based nix-darwin installation, update the `home-manager` channel used by your Darwin configuration and activate it with `darwin-rebuild switch`. This example uses the Home Manager branch for Nixpkgs 25.11.

```sh
nix-channel --add https://github.com/nix-community/home-manager/archive/release-25.11.tar.gz home-manager
nix-channel --update
darwin-rebuild switch
```

### Darwin activation and agent startup (source: nixos-26.05-update-2)

Home Manager launchd agents wait for `/nix/store` at startup and Home Manager uses `launchctl bootout --wait` when replacing them. nix-darwin now passes dry-run mode to user activations, and Home Manager exports `TERMINFO_DIRS` for entries installed by its packages.

### Home Manager declarative channels and XDG (nixos-26.05)

Set `nix.assumeXdg = true;` when Nix is configured for XDG paths outside Home Manager. For declarative channels Home Manager also detects `osConfig.nix.settings.use-xdg-base-directories`.

### Home Manager flake auto-upgrade (nixos-26.05)

At `home.stateVersion` 26.05, the auto-upgrade service's pre-switch hooks default to an empty list. Set `services.home-manager.autoUpgrade.preSwitchCommands = [ "nix flake update" ];` if each automatic switch should update the inputs.

### Home Manager login-time activation (nixos-26.05)

Set `home-manager.startAsUserService = true;` to activate at login on systems where home directories become available only after boot, for example through pam_mount.

### Home Manager minimal module loading (nixos-25.11)

Enable `home-manager.minimal` to load only the core modules. Import the additional modules you need from `modulesPath` in your home configuration.

```nix
{ modulesPath, ... }: {
  imports = [ "${modulesPath}/programs/fzf.nix" ];
  programs.fzf.enable = true;
}
```

### Home Manager profile ownership (nixos-25.11)

Custom callers of a generated Home Manager activation script should update the `home-manager` profile themselves. Activation still updates it by default for standalone compatibility, but NixOS and nix-darwin integrations no longer create the separate per-user profile unless `home-manager.enableLegacyProfileManagement` is enabled.

### Home Manager restarts user services on activation (nixos-25.05)

`systemd.user.startServices` now defaults to `true`, so activation restarts services as needed. The value `"legacy"` now fails evaluation. `"suggest"` remains available.

### Home Manager rollback and specialisation (nixos-25.11)

Use `home-manager switch --rollback` to return to the preceding generation without creating a new generation. Use `home-manager switch --specialisation NAME` to activate a named specialisation.

### Home Manager test flake (source: nixos-25.05-update-2)

Home Manager 25.05 moves its test suite out of the root flake. From a Home Manager checkout, target the separate `./tests` flake when running the suite. [Test commands](https://nix-community.github.io/home-manager/contributing/tests.html#sec-tests)

## User services and Darwin agents

### Colima Docker endpoint (source: nixos-26.05-update-2)

At `home.stateVersion` 26.05 or later, `services.colima.profiles` sets `DOCKER_HOST` for the default context.

### Home Manager macOS application copies (nixos-25.11)

On macOS, with `home.stateVersion` at 25.11 or later, `targets.darwin.copyApps.enable` replaces `targets.darwin.linkApps.enable` as the default. Applications from `home.packages` are copied into `~/Applications/Home Manager Apps` for Spotlight indexing.

### Home Manager Syncthing tray option (nixos-25.11)

The Boolean form of `services.syncthing.tray` was removed. Set `services.syncthing.tray.enable = true;` to enable the tray.

### Package-provided Home Manager services (nixos-26.05)

Use `home.services` for package-provided modular services such as `pkgs.<name>.passthru.services.default` to run them as systemd user units. For packages that already ship unit files, add them to `systemd.user.packages`.

### PipeWire client configuration (source: nixos-26.05-update-2)

Use `services.pipewire.enable` for client-side configuration of PipeWire, WirePlumber, and the PulseAudio and JACK compatibility layers. Manage the PipeWire daemon separately.

### Podman machines on Darwin (source: nixos-26.05-update-2)

Home Manager can manage Podman machines on Darwin. Set `services.podman.useDefaultMachine = true;` to use the default machine.

### Rclone agents and serve services (source: nixos-26.05-update-2)

On Darwin, `programs.rclone` can configure launchd agents for config, mount, and serve operations. Use `programs.rclone.remotes.<name>.serve` for per-remote serve services on Linux or Darwin. On platforms without systemd, `programs.rclone.requiresUnit` is read-only and always `null`.

### Syncthing GUI credentials (source: nixos-26.05-update-2)

Move Syncthing GUI credentials from the removed `services.syncthing.passwordFile` option to `services.syncthing.guiCredentials`.

### Wallpaper service rename (source: nixos-26.05-update-2)

Rename `services.swww` to `services.awww`. Home Manager automatically migrates `enable`, `package`, and `extraArgs`.

## Editors, terminals, and development tools

### Coding assistant instructions and MCP integration (source: nixos-26.05-update-2)

Set global instructions through `programs.claude-code.context`, `programs.codex.context`, or `programs.opencode.context`. The old `memory`, `custom-instructions`, and `rules` options migrate automatically. In supported assistant and editor modules, set `enableMcpIntegration = true;` to use the servers from `programs.mcp.servers`.

### Declarative WezTerm configuration (source: nixos-26.05-update-2)

`programs.wezterm.settings` converts a Nix attribute set to Lua and can be combined with `programs.wezterm.extraConfig`. Use `lib.generators.mkLuaInline` for expressions such as `wezterm.font(...)`.

```nix
{ lib, ... }: {
  programs.wezterm = {
    enable = true;
    settings.font = lib.generators.mkLuaInline ''wezterm.font("JetBrains Mono")'';
  };
}
```

### Dedicated VS Code fork modules (source: nixos-26.05-update-2)

Move fork configurations selected through `programs.vscode.package` to `programs.cursor`, `programs.vscodium`, `programs.windsurf`, `programs.kiro`, or `programs.antigravity`. The modules can coexist and `programs.vscode.pname` has been removed.

### Home Manager Git signing format (nixos-25.05)

With `home.stateVersion` at 25.05 or later, `programs.git.signing.format` loses its `"openpgp"` default. For GPG signing, explicitly set `programs.git.signing.format = "openpgp";`.

### Home Manager Neovim initialization (nixos-26.05)

Rename `programs.neovim.extraLuaConfig` to `programs.neovim.initLua`. Home Manager writes generated Lua to `$XDG_CONFIG_HOME/nvim/init.lua`. If you own that file, set `programs.neovim.sideloadInitLua = true;` to load Home Manager's Lua through the wrapper. At `home.stateVersion` 26.05, plugin config defaults to Lua and both `withPython3` and `withRuby` default to `false`.

### Home Manager SSH configuration (nixos-26.05)

Move SSH client configuration to `programs.ssh.settings`. Legacy `programs.ssh.matchBlocks` is deprecated and migrates automatically. The new `sshAuthSock` module supplies `SSH_AUTH_SOCK` shell initialization for agent modules, replacing `services.ssh-agent.enable{Bash,Zsh,Fish,Nushell}Integration`.

### Mergiraf integrations (source: nixos-26.05-update-2)

At `home.stateVersion` 26.05 or later, both `programs.mergiraf.enableGitIntegration` and `programs.mergiraf.enableJujutsuIntegration` default to `false`. Enable each integration you use explicitly.

### Mise global settings (source: nixos-26.05-update-2)

Rename `programs.mise.settings` to `programs.mise.globalConfig.settings`.

### Yazi shell wrapper name (source: nixos-26.05-update-2)

At `home.stateVersion` 26.05 or later, the shell wrapper defaults to `y`. Set `programs.yazi.shellWrapperName = "yy";` to retain the previous command name.

## Applications, desktop settings, and state defaults

### AeroSpace and aria2 settings (source: nixos-26.05-update-2)

Use `programs.aerospace.settings` in place of `programs.aerospace.extraConfig` or `programs.aerospace.userSettings`. Move `programs.aria2.extraConfig` to `programs.aria2.settings`.

### Anki profile sync and scaling (source: nixos-26.05-update-2)

Move `programs.anki.sync.*` to `programs.anki.profiles."User 1".sync.*` and use `keyFile` for the old `passwordFile` setting. `programs.anki.uiScale` now accepts values from `1.0` to `2.0`.

### Eww configuration files (source: nixos-26.05-update-2)

Use `programs.eww.yuckConfig` and `programs.eww.scssConfig` to declare Eww configuration files. `programs.eww.configDir` and `programs.eww.enable{Bash,Zsh,Fish}Integration` have been removed.

### GTK4 theme selection (source: nixos-26.05-update-2)

At `home.stateVersion` 26.05 or later, set `gtk.gtk4.theme = config.gtk.theme;` explicitly if you want GTK4 to use the general GTK theme.

### Home Manager Firefox profiles (nixos-26.05)

Move the removed `programs.firefox.extensions` list to `programs.firefox.profiles.<name>.extensions.packages` and set extension options through the profile's `extensions.settings`. Starting at `home.stateVersion` 26.05, Linux profiles default to `"${config.xdg.configHome}/mozilla/firefox"`.

### Home Manager Hyprland configuration format (nixos-26.05)

At `home.stateVersion` 26.05, `wayland.windowManager.hyprland.configType` defaults to `"lua"`. Set it to `"hyprlang"` to keep generating `$XDG_CONFIG_HOME/hypr/hyprland.conf`.

### Home Manager password-store location (nixos-25.11)

With `home.stateVersion` at 25.11 or later, the module leaves `PASSWORD_STORE_DIR` unset by default, so password-store uses `$HOME/.password-store`. Keep an existing XDG store by setting `programs.password-store.settings.PASSWORD_STORE_DIR = "${config.xdg.dataHome}/password-store";`.

### Home Manager XDG defaults (nixos-26.05)

From `home.stateVersion` 26.05 with XDG enabled, `programs.zsh.dotDir` and `programs.docker-cli.configDir` default to the `zsh` and `docker` subdirectories of `config.xdg.configHome`. For `xdg.userDirs.extraConfig`, use keys such as `DESKTOP` in place of `XDG_DESKTOP_DIR`. The state version also switches `xdg.userDirs.setSessionVariables` to `false`.

### Manual-page viewer selection (source: nixos-26.05-update-2)

Choose at most one of `programs.man.man-db.enable` and `programs.man.mandoc.enable`. On Darwin with `home.stateVersion` at 26.05 or later, `programs.man.package` defaults to `null` and the built-in `man` can read manual pages installed via `home.extraOutputsToInstall`.

### NiriSwitcher options removed (source: nixos-26.05-update-2)

Remove existing definitions under `programs.niriswitcher` when upgrading.

### Thunderbird Exchange and Outlook authentication (source: nixos-26.05-update-2)

Configure Exchange Web Services under `accounts.email.accounts.<name>.ews` with the `outlook.office365.com-ews` account flavor. For the `outlook.office365.com` flavor, Thunderbird defaults both IMAP and SMTP authentication to OAuth2 when the configuration leaves the authentication method unspecified.
