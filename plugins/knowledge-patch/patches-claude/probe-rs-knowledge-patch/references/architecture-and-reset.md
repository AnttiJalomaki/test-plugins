# Architecture access, reset, and attachment

## ARM memory and debug-port behavior

### ARM block transfer recovery

(0.26.0) The ARM debug interface now clears sticky error bits after a failed block transfer so later transfers can succeed.

### DPv0 reset support

(0.28.0) DPv0 targets can now be reset. Their reset sequence clears errors through the Ctrl register.

### ARM memory reads and DPv3 target definitions

(0.32.0) ADI memory reads use the default memory trait implementation so unaligned reads stay within the requested address range. On DPv3, a legacy AP index of 0 in a target definition is accepted as APv2 base address `0x0`.

### APv2 target selected on a DPv1 connection

(probe-rs-changelog-current) Selecting a target that uses APv2 addresses, such as the RP2350, returns an error when the connected target only supports DPv1.

### Unresponsive debug ports

(probe-rs-changelog-current) A debug-port read with a disconnected or unpowered target now reports `no target responded`. The error points to the connection, target power, or wiring.

## ARM core reset, lockup, and breakpoints

### ARMv7 debugger reattachment

(0.26.0) The debugger can now reattach to an ARMv7 target after detaching when the firmware spends most of its time in sleep mode.

### Attachment to blank Cortex-M targets

(0.30.0) A single-step that puts the core into lockup now avoids a false timeout. This allows attachment to affected Cortex-M targets with blank flash.

### ARM lockup handling

(probe-rs-changelog-current) In 0.32.0, the debugger keeps the session open when it detects an ARM core lockup.

### Hardware breakpoints after reset

(probe-rs-changelog-current) In 0.32.0, setting a hardware breakpoint after a chip reset re-enables the breakpoint unit when needed so the breakpoint can take effect.

### ARMv7A operations halt the core

(0.29.0) probe-rs ensures the ARMv7A core is halted before operations that inject instructions. ARMv7A debug sequences can use the access helpers to halt the core and read or write main memory.

### ARMv7A reset status

(0.30.0) After `reset()` on an ARMv7A core, probe-rs now reports the core as `Running`.

### ARMv7A reset-and-halt

(0.31.0) ARMv7A reset-and-halt uses reset vector catch and warns if the core fails to halt.

## ARM registers, byte order, and tracing

### ARMv7A and ARMv7R CPSR writes

(0.29.0) probe-rs can now write back the Current Program Status Register (`CPSR`) on ARMv7A and ARMv7R cores.

### ARMv7A and ARMv7R big-endian support

(0.30.0) probe-rs adds initial big-endian support for ARMv7A and ARMv7R. Set `big_endian: true` in a flash algorithm definition when the algorithm needs a big-endian header.

### DWT access matching

(0.31.0) Access matching for DWT data tracing uses word size.

## RISC-V harts, debug modules, and autodetection

### RV64 and RISC-V Debug Specification 1.0

(0.32.0) Declare a 64-bit RISC-V core in target YAML with `type: riscv64`. probe-rs also supports RISC-V Debug Specification 1.0 and adds initial support for attaching to the RP235x RISC-V cores.

### RISC-V attachment with disabled harts

(0.31.0) probe-rs can attach to enabled RISC-V harts when other harts on the target are disabled.

### RISC-V halt and EBREAK

(probe-rs-changelog-current) `RiscvCommunicationInterface::halt` re-enables ebreak-in-debug even when all cores are already halted.

### RISC-V program buffers on strict debug modules

(probe-rs-changelog-current) Program-buffer execution works on debug modules that check `aarsize` on postexec-only abstract commands. probe-rs sets `aarsize` to match XLEN for those commands.

### Autodetection on SWD connections

(0.32.0) During chip autodetection, RISC-V and Xtensa detection errors are treated as a miss for that architecture. This lets detection proceed on SWD connections, including those using a probe that also supports JTAG.
