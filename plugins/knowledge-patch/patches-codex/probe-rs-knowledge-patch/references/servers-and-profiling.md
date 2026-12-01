# Remote probes, debug servers, and profiling

## Remote probe connections

### Remote probes

(0.28.0) probe-rs now has a client and server for debugging through a probe connected to another machine.

### Remote flashing with cargo-flash

(0.31.0) Build `cargo-flash` with the `remote` feature to flash through a remote probe-rs server. Pass the server address with `--host` and the authentication token with `--token`.

### Unix sockets for remote probes

(0.32.0) The probe-rs `remote` and `serve` commands can communicate over Unix sockets.

## DAP transport and clients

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

## GDB server workflows

### GDB server and flash layout visualizer

(0.28.0) The GDB server and the `FlashLayout` visualizer moved from the library to the CLI. Start the server with `probe-rs gdb`.

### Launching GDB

(0.28.0) `probe-rs gdb --gdb gdb-multiarch` starts the GDB client directly from the server command.

### GDB firmware loading and flash addresses

(0.30.0) Run `load` in GDB to program firmware through the probe-rs GDB server.

(0.32.0) The GDB server now advertises absolute flash addresses, so GDB `load` works when flash begins above address zero. Flash regions with the same address and different block sizes are deduplicated.

### RISC-V floating-point registers in GDB

(0.30.0) The GDB server exposes RISC-V FPU registers and advertises the floating-point register width (`flen`), allowing GDB to load binaries built with floating-point support.

### Xtensa debugging with GDB

(0.32.0) The probe-rs GDB server now supports Xtensa targets. Xtensa stack unwinding works when unwind information is available.

### Disabled cores during debugging and profiling

(0.32.0) The GDB server skips disabled cores when halting and reporting stop reasons, and returns `EIO` for access to such a core while the session continues. `probe-rs profile --reset` also skips disabled cores.

## Sampling and data tracing

### Program counter sampling

(0.28.0) `probe-rs profile` can sample the program counter through the ARM DWT program counter sample register (PCSR).

### Call-stack sampling

(0.32.0) Use `probe-rs profile callstack` to sample call stacks and load the resulting profile with `samply` for viewing in Firefox Profiler. The sampler can recover call stacks using DWARF information, including when frame pointers are unavailable.

### DWT access matching

(0.31.0) Access matching for DWT data tracing uses word size.
