# CLI, configuration, and automation

## Command migrations and target identification

### Debug CLI arguments and scripted commands

(0.32.0) `probe-rs debug` takes the firmware as an optional positional argument and removes `--exe`. It adds `--launch`, `--verify`, and `--preverify`, and accepts debugger commands through `-c` or `--command`.

```sh
probe-rs debug -c 'info reg' firmware.elf
```

### Firmware-optional attachment and RTT scan regions

(0.32.0) `probe-rs attach` can attach without a firmware path. In both `run` and `attach`, replace `--rtt-scan-memory` with `--scan-region`, which accepts an address or a range.

```sh
probe-rs attach --scan-region 0x20000000
```

### RTT input and rtthost migration

(0.32.0) Replace `rtthost` with `probe-rs attach` or `probe-rs run`. Both show an input prompt when RTT down channels are present, with Ctrl+D to cycle through them. `attach` and `dap-server` now include the terminating newline when sending a line to an RTT down channel.

### Chip identification commands

(0.32.0) `probe-rs info` now attempts chip autodetection and prints the chip name, and `probe-rs info --verbose` gives the previous detailed output. Use `probe-rs mi info` to get the chip name as JSON.

### Running non-ELF firmware

(0.32.0) `probe-rs run` now works with non-ELF firmware images.

## Presets and cargo-embed configuration

### Configuration presets

(0.28.0) Define a named set of option values in the probe-rs configuration file. Select it with `--preset my-board`.

### Cargo tool presets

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

## Memory output and profiling

### Binary and hexadecimal memory reads

(0.29.0) The `probe-rs read` command can emit memory contents in binary or hexadecimal format.

### Memory-read console format

(0.32.0) `probe-rs read` supports multiple console output formats and now defaults to `hex-table`.

### Program counter sampling

(0.28.0) `probe-rs profile` can sample the program counter through the ARM DWT program counter sample register (PCSR).

### Call-stack sampling

(0.32.0) Use `probe-rs profile callstack` to sample call stacks and load the resulting profile with `samply` for viewing in Firefox Profiler. The sampler can recover call stacks using DWARF information, including when frame pointers are unavailable.

## Process behavior and terminal output

### Firmware errors and CLI exit status

(0.30.0) Errors reported by firmware can now cause probe-rs to return a failure exit status to the calling script.

### SIGTERM shutdown

(0.30.0) probe-rs now shuts down gracefully when a supervisor or script sends `SIGTERM`.

### Backtrace colors

(0.32.0) CLI and debugger-console backtraces use color when the client supports ANSI styles. Set `PROBE_RS_COLOR` to a false value to disable coloring.

### Shell completion output

(0.30.0) Pass `--manual` to the autocomplete install command to print the completion script to stdout for packaging or custom installation.

### Completion installation for fish

(0.32.0) The shell completion installer now supports fish.

## Building and Linux setup

### Build compatibility

(0.28.0) Building probe-rs from source now requires Rust 2024 edition support. CI now builds binaries on Ubuntu 22.04, which can affect the shared-library versions required to run them.

### Linux setup hints

(0.30.0) probe-rs checks for a udev rule file containing `probe-rs`, a `plugdev` group, and current-user membership in that group. On systemd 258 and newer it also warns if the group's GID is 1000 or higher. Set `PROBE_RS_DISABLE_SETUP_HINTS` to disable these hints.
