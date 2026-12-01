# Interrupts, synchronization, and chip runtimes

## Interrupt availability and binding

### Interrupt API availability

HAL 0.23.0.

Import interrupt items from `esp_hal::interrupt` and use UART interrupt methods in blocking mode. I2C gains an interrupt API, and ESP32 and ESP32-S2 SPI masters gain more `SpiInterrupt` variants plus `enable_listen`, `interrupts`, and `clear_interrupts`.

### Runtime interrupt handlers

HAL 1.0.0.

Use an interrupt priority value in `#[handler]` in place of a string, and remove the `TrapFrame` parameter from RISC-V handlers. Use `InterruptHandler::new_not_nested` on RISC-V when nesting must be disabled and wrap ISR callbacks in `IsrCallback` where required.

### Interrupt API changes

HAL 1.0.0.

`interrupt::RESERVED_INTERRUPTS` is now `&[u32]` and `interrupt::current_runlevel` is public under `unstable`. Remove uses of `peripherals::Interrupts` and update code that compares or hashes `InterruptHandler`.

### Interrupt binding and run levels

HAL 1.1.0.

Replace the `bind_interrupt` and `enable` pair with the safe, infallible `bind_handler`. The `interrupt` module, `Priority`, and peripheral-specific `enable_*_interrupt` and `disable_*_interrupt_on_all_cores` methods are stable, and the module exposes `RunLevel` and `ElevatedRunLevel`.

### Direct interrupts

HAL 1.1.0.

On RISC-V, pass a `DirectBindableCpuInterrupt` to `enable_direct` and remove error handling for that call. ESP32, ESP32-S2, and ESP32-S3 no longer expose `enable_direct`.

### Removed interrupt APIs

HAL 1.1.0.

Remove uses of `interrupt::map`, `interrupt::RESERVED_INTERRUPTS`, `Priority::None`, and `InterruptHandler::new_not_nested`.

## Interrupt status, software requests, and debugger waits

### Interrupt status and software requests

HAL 1.1.0.

Use `InterruptStatus::current()` in place of `interrupt::status`. A request raised with `SoftwareInterrupt::raise()` takes effect before the call returns.

### Software interrupt construction

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Replace `SoftwareInterruptControl` with the matching `FROM_CPU_INTRn` peripheral singleton when constructing a `SoftwareInterrupt`.

### Waiting for interrupts with a debugger

HAL 1.1.0.

Use `esp_hal::interrupt::wait_for_interrupt` to execute `wfi` on RISC-V or `waiti 0` on Xtensa when doing so would allow the debugger to keep reading memory.

## Critical sections and synchronization

### Embassy mutex

HAL 0.23.0.

Use `esp_hal::sync::RawMutex` in place of `esp_hal::sync::Lock` and as the raw mutex type for `embassy-sync` primitives.

### Critical-section and scheduler configuration

HAL 1.0.0.

The HAL's critical-section implementation is gated by the `critical-section-impl` Cargo feature and can be disabled with `ESP_HAL_CONFIG_CRITICAL_SECTION_IMPL=false` when another crate supplies it. With `esp-wifi/builtin-scheduler`, `SoftwareInterruptControl::software_interrupt2` is unavailable.

### Maximum-priority locking on RISC-V

Source: esp-hal-core-changelog-current.

On RISC-V, use 0.23.1 or later if code relies on `PriorityLock` with `Priority::max()`. The lock was ineffective at that priority in 0.23.0.

## Stack guards and vector table monitoring

### Stack guard configuration

HAL 1.0.0.

`ESP_HAL_CONFIG_STACK_GUARD_MONITORING` enables a watchpoint on the main stack guard by default. Set the offset with the stable `ESP_HAL_CONFIG_STACK_GUARD_OFFSET`, use `start_app_core_with_stack_guard_offset` to supply a second-core offset, and enable `unstable` to change `ESP_HAL_CONFIG_STACK_GUARD_VALUE`.

### RISC-V vector table protection

HAL 1.0.0.

Replace the removed flip-link configuration with `ESP_HAL_CONFIG_WRITE_VEC_TABLE_MONITORING` to detect unintended writes to the RISC-V vector table. Monitoring is disabled by default.

```sh
ESP_HAL_CONFIG_WRITE_VEC_TABLE_MONITORING=true cargo build
```

## Runtime toolchain and startup

### Runtime toolchain requirements

Source: chip-runtimes.

`esp-hal-riscv-rt` 0.10 and `esp-hal-xtensa-rt` 0.18 require Rust 1.84. The runtimes move to edition 2024 in RISC-V 0.11 with Rust 1.86 and Xtensa 0.19 with Rust 1.85, then raise their minimum to Rust 1.88 in RISC-V 0.13 and Xtensa 0.20.

### RISC-V startup stack check

Source: chip-runtimes.

Remove `fix-sp` from the features of `esp-hal-riscv-rt` 0.10 and later. The runtime now checks the stack pointer unconditionally during startup.

### RISC-V early initialization macro

Source: chip-runtimes.

Remove uses of the `pre_init` attribute when upgrading to `esp-hal-riscv-rt` 0.13, which removes the macro.

### Formatting saved runtime state

Source: chip-runtimes.

Enable the runtime's `defmt` feature to use `defmt::Format` with RISC-V `TrapFrame` from `esp-hal-riscv-rt` 0.13 or Xtensa `Context` from `esp-hal-xtensa-rt` 0.21. That integration uses `defmt` 1.1 from RISC-V 0.15 and Xtensa 0.23.

## RISC-V trap handlers

Source: chip-runtimes.

Enable `clic-48` on `esp-hal-riscv-rt` 0.14 or later to generate additional trap handlers for the Core-Local Interrupt Controller.

```toml
[dependencies]
esp-hal-riscv-rt = { version = "0.14", features = ["clic-48"] }
```

## Xtensa features and handler state

### Xtensa chip feature removal

Source: chip-runtimes.

When upgrading a direct `esp-hal-xtensa-rt` dependency to 0.20, remove `esp32`, `esp32s2`, and `esp32s3` from that dependency's feature list.

### Constant Xtensa interrupt masks

Source: chip-runtimes.

`CpuInterruptLevel::mask` is a const function in `esp-hal-xtensa-rt` 0.22, so interrupt masks can be computed in const initializers.

### Xtensa handler processor status

Source: chip-runtimes.

Starting with `esp-hal-xtensa-rt` 0.23, exception and interrupt handlers set the processor status `PS.UM` bit on entry.
