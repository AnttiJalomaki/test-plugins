# CLI commands and configuration

## Command migrations and defaults

### Reset and hardfault catch defaults

(0.28.0) `probe-rs run` and `probe-rs attach` now catch resets and hardfaults by default. Use `--no-catch-reset` or `--no-catch-hardfault` to disable each catch. The old `--catch-reset` and `--catch-hardfault` flags are accepted and have no effect.

### Firmware-optional attachment and RTT scan regions

(0.32.0) `probe-rs attach` can attach without a firmware path. In both `run` and `attach`, replace `--rtt-scan-memory` with `--scan-region`, which accepts an address or a range.

```sh
probe-rs attach --scan-region 0x20000000
```

### Running non-ELF firmware

(0.32.0) `probe-rs run` now works with non-ELF firmware images.

### Memory-read output formats

(0.29.0) The `probe-rs read` command can emit memory contents in binary or hexadecimal format.

(0.32.0) `probe-rs read` supports multiple console output formats and now defaults to `hex-table`.

### Chip identification commands

(0.32.0) `probe-rs info` now attempts chip autodetection and prints the chip name, and `probe-rs info --verbose` gives the previous detailed output. Use `probe-rs mi info` to get the chip name as JSON.

## Presets and cargo-embed configuration

### Configuration presets for probe-rs and Cargo tools

(0.28.0) Define a named set of option values in the probe-rs configuration file. Select it with `--preset my-board`.

(0.31.0) Use `cargo flash --preset my-board` or `cargo embed --preset my-board` to load a named preset from the probe-rs configuration file. Without an explicit selection, preset lookup falls back to `default` if it is defined.

### cargo-embed configuration path

(0.32.0) Set `PROBE_RS_EMBED_CONFIG_FILE` to point cargo-embed at a specific configuration file.

```sh
PROBE_RS_EMBED_CONFIG_FILE=config/board.toml cargo embed
```

### cargo-embed profiles

(0.30.0) The positional profile argument appears as `CONFIG_PROFILE` in help, and status output displays the selected configuration profile as `Profile`.

### Halt after reset with cargo-embed

(0.30.0) `cargo embed` now honors the halt-after-reset setting when flashing is enabled.

### Preverification in cargo-embed

(0.31.0) Set `preverify = true` in the flashing configuration to check existing flash contents before programming. `cargo embed` now honors this setting.

### Disabled cores with cargo-embed

(probe-rs-changelog-current) Starting in 0.28.0, `cargo embed` tolerates disabled cores.

## Output, scripts, and shell setup

### Target output redirection

(0.28.0) `probe-rs run` and `probe-rs attach` accept `--target-output-file` for a file or named pipe. For example, `probe-rs run --target-output-file target.log firmware.elf` writes target output to `target.log`.

### Firmware errors and CLI exit status

(0.30.0) Errors reported by firmware can now cause probe-rs to return a failure exit status to the calling script.

### SIGTERM shutdown

(0.30.0) probe-rs now shuts down gracefully when a supervisor or script sends `SIGTERM`.

### Shell completion installation and output

(0.30.0) Pass `--manual` to the autocomplete install command to print the completion script to stdout for packaging or custom installation.

(0.32.0) The shell completion installer now supports fish.

### Linux setup hints

(0.30.0) probe-rs checks for a udev rule file containing `probe-rs`, a `plugdev` group, and current-user membership in that group. On systemd 258 and newer it also warns if the group's GID is 1000 or higher. Set `PROBE_RS_DISABLE_SETUP_HINTS` to disable these hints.
