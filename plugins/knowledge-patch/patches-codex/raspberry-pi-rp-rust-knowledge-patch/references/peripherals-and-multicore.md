# Peripherals and Multicore

## Multicore operation

### Core 1 coprocessor startup (0.3.0-rp235x)

The HAL enables core 1's coprocessors when it spawns code on that core.

### Multicore atomics (0.3.0-rp235x)

The HAL sets `EXTEXCLALL` when enabling multicore operation, fixing atomic
operations in that configuration.

## GPIO and programmable I/O

### GPIO pin-group writes (0.3.0-rp235x)

Use `PinGroup::set_u32` to write the output values of a pin group from one
`u32`.

### XIP chip-select pin function (0.3.0-rp235x)

The HAL supports the `XipCS1` GPIO function for the second XIP chip select.

### PIO input pin count (0.3.0-rp235x)

Configure a PIO state machine's input pin count with `in_count`.

## PWM traits

### Generic PWM duty-cycle support (0.12.0-rp2040)

PWM channels now implement `SetDutyCycle` generically over `ChannelId`, so
code parameterized by the channel ID can use the trait.

## Diagnostic formatting

### Stack allocation formatting (0.3.0-rp235x)

`StackAllocation` implements `core::fmt::Debug` and `defmt::Format` for
diagnostic output.

### GPIO debug formatting (0.3.0-rp235x)

GPIO structures implement `core::fmt::Debug` and can be formatted with `{:?}`.
