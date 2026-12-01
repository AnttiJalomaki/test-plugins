# Debugger console and inspection

## Launching and controlling the debugger

### Debug CLI arguments and scripted commands

(0.32.0) `probe-rs debug` takes the firmware as an optional positional argument and removes `--exe`. It adds `--launch`, `--verify`, and `--preverify`, and accepts debugger commands through `-c` or `--command`.

```sh
probe-rs debug -c 'info reg' firmware.elf
```

### Debugger console commands

(0.28.0) `probe-rs debug` now uses the DAP console commands. Use `bt` for a short backtrace and `bt yaml` for YAML output. The console also supports `info break`, `info reg`, and `clear`.

(0.30.0) Use `step` in the debugger console to execute one instruction or `reset` to reset the target.

### Debugger configuration

(0.28.0) Set `verifyBeforeFlashing` to check existing flash contents before programming or `verifyAfterFlashing` to verify the result. Debugger configurations can also control reset and hardfault catches.

### Debugger restart on non-ARM targets

(0.28.0) Restarting a debug session can now reflash non-ARM targets.

### Console source breakpoints

(0.32.0) The debugger console accepts source breakpoint locations in `file:line[:column]` format, such as `main.rs:42:5`.

### Backtrace colors

(0.32.0) CLI and debugger-console backtraces use color when the client supports ANSI styles. Set `PROBE_RS_COLOR` to a false value to disable coloring.

## Registers, variables, and disassembly

### Register defaults, reads, and writes

(0.27.0) The debugger uses the device's access setting as the default for registers and fields when the device specifies one.

(0.27.0) The debugger aligns reads of registers and fields and keeps them within the register's bounds.

(0.32.0) Write core registers through the DAP Registers scope, or use `wreg <name> <value>` in the debugger console to write a core or peripheral register. The `info reg` command now lists unreadable registers with their errors.

### 64-bit C variables

(0.27.0) The debugger can inspect signed and unsigned 64-bit C integers and `double` variables.

### Debugger inspection without full type or symbol information

(0.28.0) If debug information is missing, the debugger shows the nearest symbol as the function name. It also exposes a slice's data pointer as an array so its elements can be inspected.

### DAP watches for static variables

(0.31.0) DAP watch expressions now resolve static variables on demand and update their values between steps.

### ARMv8-M banked stack pointers

(0.31.0) The debugger exposes banked stack pointer registers on ARMv8-M targets with and without TrustZone.

### Disassembly addresses, symbols, and endianness

(0.26.0) Disassembly now uses the endianness of the input file, allowing targets with a different byte order from the host to be decoded correctly.

(0.32.0) Use `x/8i $lr` in the debugger console to disassemble eight instructions starting at the address in the link register. Disassembly also works without debug symbols.

## Lockup and breakpoint behavior

### ARM lockup handling

(probe-rs-changelog-current) In 0.32.0, the debugger keeps the session open when it detects an ARM core lockup.

### Hardware breakpoints after reset

(probe-rs-changelog-current) In 0.32.0, setting a hardware breakpoint after a chip reset re-enables the breakpoint unit when needed so the breakpoint can take effect.
