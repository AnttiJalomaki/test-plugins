# Interrupts, locking, and chip runtimes

## Binding and configuring handlers

### Interrupt API availability

_esp-hal 0.23.0._

Import interrupt items from `esp_hal::interrupt` and use UART interrupt methods in blocking mode. I2C gains an interrupt API, and ESP32 and ESP32-S2 SPI masters gain more `SpiInterrupt` variants plus `enable_listen`, `interrupts`, and `clear_interrupts`.

### Runtime interrupt handlers

_esp-hal 1.0.0._

Use an interrupt priority value in `#[handler]` in place of a string, and remove the `TrapFrame` parameter from RISC-V handlers. Use `InterruptHandler::new_not_nested` on RISC-V when nesting must be disabled and wrap ISR callbacks in `IsrCallback` where required.

### Interrupt API changes

_esp-hal 1.0.0._

`interrupt::RESERVED_INTERRUPTS` is now `&[u32]` and `interrupt::current_runlevel` is public under `unstable`. Remove uses of `peripherals::Interrupts` and update code that compares or hashes `InterruptHandler`.

### Interrupt binding and run levels

_esp-hal 1.1.0._

Replace the `bind_interrupt` and `enable` pair with the safe, infallible `bind_handler`. The `interrupt` module, `Priority`, and peripheral-specific `enable_*_interrupt` and `disable_*_interrupt_on_all_cores` methods are stable, and the module exposes `RunLevel` and `ElevatedRunLevel`.

### Direct interrupts

_esp-hal 1.1.0._

On RISC-V, pass a `DirectBindableCpuInterrupt` to `enable_direct` and remove error handling for that call. ESP32, ESP32-S2, and ESP32-S3 no longer expose `enable_direct`.

### Removed interrupt APIs

_esp-hal 1.1.0._

Remove uses of `interrupt::map`, `interrupt::RESERVED_INTERRUPTS`, `Priority::None`, and `InterruptHandler::new_not_nested`.

### Interrupt status and software requests

_esp-hal 1.1.0._

Use `InterruptStatus::current()` in place of `interrupt::status`. A request raised with `SoftwareInterrupt::raise()` takes effect before the call returns.

### Software interrupt construction

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

Replace `SoftwareInterruptControl` with the matching `FROM_CPU_INTRn` peripheral singleton when constructing a `SoftwareInterrupt`.

### Waiting for interrupts with a debugger

_esp-hal 1.1.0._

Use `esp_hal::interrupt::wait_for_interrupt` to execute `wfi` on RISC-V or `waiti 0` on Xtensa when doing so would allow the debugger to keep reading memory.

## Critical sections and locks

### Embassy mutex

_esp-hal 0.23.0._

Use `esp_hal::sync::RawMutex` in place of `esp_hal::sync::Lock` and as the raw mutex type for `embassy-sync` primitives.

### Critical-section and scheduler configuration

_esp-hal 1.0.0._

The HAL's critical-section implementation is gated by the `critical-section-impl` Cargo feature and can be disabled with `ESP_HAL_CONFIG_CRITICAL_SECTION_IMPL=false` when another crate supplies it. With `esp-wifi/builtin-scheduler`, `SoftwareInterruptControl::software_interrupt2` is unavailable.

### Maximum-priority locking on RISC-V

_esp-hal-core-changelog-current._

On RISC-V, use 0.23.1 or later if code relies on `PriorityLock` with `Priority::max()`. The lock was ineffective at that priority in 0.23.0.

## Stack checks and vector-table protection

### Stack guard configuration

_esp-hal 1.0.0._

`ESP_HAL_CONFIG_STACK_GUARD_MONITORING` enables a watchpoint on the main stack guard by default. Set the offset with the stable `ESP_HAL_CONFIG_STACK_GUARD_OFFSET`, use `start_app_core_with_stack_guard_offset` to supply a second-core offset, and enable `unstable` to change `ESP_HAL_CONFIG_STACK_GUARD_VALUE`.

### RISC-V vector table protection

_esp-hal 1.0.0._

Replace the removed flip-link configuration with `ESP_HAL_CONFIG_WRITE_VEC_TABLE_MONITORING` to detect unintended writes to the RISC-V vector table. Monitoring is disabled by default.

```sh
ESP_HAL_CONFIG_WRITE_VEC_TABLE_MONITORING=true cargo build
```

### Chip revision and startup constraints

_esp-hal 1.1.0._

Set the minimum supported silicon revision with `ESP_HAL_CONFIG_MIN_CHIP_REVISION`. If you supply a custom boot path, ensure the initial stack pointer is in range before calling `esp_hal::init`, which now checks it.

### RISC-V startup stack check

_chip-runtimes._

Remove `fix-sp` from the features of `esp-hal-riscv-rt` 0.10 and later. The runtime now checks the stack pointer unconditionally during startup.

## Runtime dependencies and handler state

### Runtime toolchain requirements

_chip-runtimes._

`esp-hal-riscv-rt` 0.10 and `esp-hal-xtensa-rt` 0.18 require Rust 1.84. The runtimes move to edition 2024 in RISC-V 0.11 with Rust 1.86 and Xtensa 0.19 with Rust 1.85, then raise their minimum to Rust 1.88 in RISC-V 0.13 and Xtensa 0.20.

### Xtensa chip feature removal

_chip-runtimes._

When upgrading a direct `esp-hal-xtensa-rt` dependency to 0.20, remove `esp32`, `esp32s2`, and `esp32s3` from that dependency's feature list.

### RISC-V early initialization macro

_chip-runtimes._

Remove uses of the `pre_init` attribute when upgrading to `esp-hal-riscv-rt` 0.13, which removes the macro.

### Additional RISC-V trap handlers

_chip-runtimes._

Enable `clic-48` on `esp-hal-riscv-rt` 0.14 or later to generate additional trap handlers for the Core-Local Interrupt Controller.

```toml
[dependencies]
esp-hal-riscv-rt = { version = "0.14", features = ["clic-48"] }
```

### Formatting saved runtime state

_chip-runtimes._

Enable the runtime's `defmt` feature to use `defmt::Format` with RISC-V `TrapFrame` from `esp-hal-riscv-rt` 0.13 or Xtensa `Context` from `esp-hal-xtensa-rt` 0.21. That integration uses `defmt` 1.1 from RISC-V 0.15 and Xtensa 0.23.

### Constant Xtensa interrupt masks

_chip-runtimes._

`CpuInterruptLevel::mask` is a const function in `esp-hal-xtensa-rt` 0.22, so interrupt masks can be computed in const initializers.

### Xtensa handler processor status

_chip-runtimes._

Starting with `esp-hal-xtensa-rt` 0.23, exception and interrupt handlers set the processor status `PS.UM` bit on entry.
