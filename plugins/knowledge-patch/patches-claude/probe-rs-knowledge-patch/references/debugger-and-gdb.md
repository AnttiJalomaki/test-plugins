# Debugger console, DAP, and GDB

## Reset catches and flashing configuration

### Reset and hardfault catch defaults

(0.28.0) `probe-rs run` and `probe-rs attach` now catch resets and hardfaults by default. Use `--no-catch-reset` or `--no-catch-hardfault` to disable each catch. The old `--catch-reset` and `--catch-hardfault` flags are accepted and have no effect.

### Debugger configuration

(0.28.0) Set `verifyBeforeFlashing` to check existing flash contents before programming or `verifyAfterFlashing` to verify the result. Debugger configurations can also control reset and hardfault catches.

### Debugger restart on non-ARM targets

(0.28.0) Restarting a debug session can now reflash non-ARM targets.

## Console commands, disassembly, and breakpoints

### Debug console commands

(0.28.0) `probe-rs debug` now uses the DAP console commands. Use `bt` for a short backtrace and `bt yaml` for YAML output. The console also supports `info break`, `info reg`, and `clear`.

### Debugger console commands

(0.30.0) Use `step` in the debugger console to execute one instruction or `reset` to reset the target.

### Debugger register access

(0.32.0) Write core registers through the DAP Registers scope, or use `wreg <name> <value>` in the debugger console to write a core or peripheral register. The `info reg` command now lists unreadable registers with their errors.

### Register-relative disassembly

(0.32.0) Use `x/8i $lr` in the debugger console to disassemble eight instructions starting at the address in the link register. Disassembly also works without debug symbols.

### Console source breakpoints

(0.32.0) The debugger console accepts source breakpoint locations in `file:line[:column]` format, such as `main.rs:42:5`.

### Disassembly endianness

(0.26.0) Disassembly now uses the endianness of the input file, allowing targets with a different byte order from the host to be decoded correctly.

## Registers, variables, and incomplete debug information

### Device-level register access settings

(0.27.0) The debugger uses the device's access setting as the default for registers and fields when the device specifies one.

### Register and field reads

(0.27.0) The debugger aligns reads of registers and fields and keeps them within the register's bounds.

### 64-bit C variables

(0.27.0) The debugger can inspect signed and unsigned 64-bit C integers and `double` variables.

### Debugger inspection without full type or symbol information

(0.28.0) If debug information is missing, the debugger shows the nearest symbol as the function name. It also exposes a slice's data pointer as an array so its elements can be inspected.

### ARMv8-M banked stack pointers

(0.31.0) The debugger exposes banked stack pointer registers on ARMv8-M targets with and without TrustZone.

### DAP watches for static variables

(0.31.0) DAP watch expressions now resolve static variables on demand and update their values between steps.

## DAP transport and session behavior

### DAP transport default

(0.32.0) `probe-rs dap-server` communicates over stdin and stdout by default, which allows a DAP client to launch it as a child process. Pass `--port <port>` for TCP.

### Remote DAP and source paths

(0.32.0) The VS Code client can connect to a DAP server on a different host. The server emits DWARF source paths verbatim in stack frames, breakpoints, and disassembly, so client-side source lookup receives the paths recorded in the firmware.

### DAP requests before launch or attach

(0.30.0) After `initialize`, the DAP server ignores other requests until it receives `launch` or `attach`, keeping the session open.

### DAP reset and register behavior

(0.32.0) The DAP server clears the RTT control block before reset, including when `haltAfterReset` is `false`. SVD registers without an `<access>` tag are now readable in the debugger.

### Stack-trace RPC response

(0.32.0) Update clients of the `stack_trace` RPC to decode a structured response. The call previously returned a plain string.

## GDB server placement, launch, and loading

### GDB server and flash layout visualizer

(0.28.0) The GDB server and the `FlashLayout` visualizer moved from the library to the CLI. Start the server with `probe-rs gdb`.

### Launching GDB

(0.28.0) `probe-rs gdb --gdb gdb-multiarch` starts the GDB client directly from the server command.

### GDB firmware loading

(0.30.0) Run `load` in GDB to program firmware through the probe-rs GDB server.

### GDB loads with nonzero flash bases

(0.32.0) The GDB server now advertises absolute flash addresses, so GDB `load` works when flash begins above address zero. Flash regions with the same address and different block sizes are deduplicated.

## GDB architectures and disabled cores

### RISC-V floating-point registers in GDB

(0.30.0) The GDB server exposes RISC-V FPU registers and advertises the floating-point register width (`flen`), allowing GDB to load binaries built with floating-point support.

### Xtensa debugging with GDB

(0.32.0) The probe-rs GDB server now supports Xtensa targets. Xtensa stack unwinding works when unwind information is available.

### Disabled cores during debugging and profiling

(0.32.0) The GDB server skips disabled cores when halting and reporting stop reasons, and returns `EIO` for access to such a core while the session continues. `probe-rs profile --reset` also skips disabled cores.
