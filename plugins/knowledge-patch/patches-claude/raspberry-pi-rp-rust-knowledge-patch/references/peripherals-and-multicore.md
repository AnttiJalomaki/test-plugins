# Peripheral APIs, multicore operation, and GPIO pads

## Core 1 coprocessor startup

`rp235x-hal` 0.3.0 enables core 1's coprocessors when it spawns code on that
core (`0.3.0-rp235x`).

## Multicore atomic operations

`rp235x-hal` 0.3.0 sets `EXTEXCLALL` when enabling multicore operation, fixing
atomic operations in that configuration (`0.3.0-rp235x`).

## GPIO pin-group writes

In `rp235x-hal` 0.3.0, use `PinGroup::set_u32` to write the output values of
a pin group from one `u32` (`0.3.0-rp235x`).

## Stack allocation and GPIO diagnostics

In `rp235x-hal` 0.3.0, `StackAllocation` implements `core::fmt::Debug` and
`defmt::Format` for diagnostic output. GPIO structures implement
`core::fmt::Debug` and can be formatted with `{:?}` (`0.3.0-rp235x`).

## Second XIP chip-select function

`rp235x-hal` 0.3.0 supports the `XipCS1` GPIO function for the second XIP
chip select (`0.3.0-rp235x`).

## PIO input pin count

In `rp235x-hal` 0.3.0, configure a PIO state machine's input pin count with
`in_count` (`0.3.0-rp235x`).

## PWM channels parameterized by channel ID

In `rp2040-hal` 0.12.0, PWM channels implement `SetDutyCycle` generically over
`ChannelId`, so code parameterized by the channel ID can use the trait
(`0.12.0-rp2040`).

## GPIO pad security mapping

On QFN-60 parts, A4 inherits the A3 fix that makes `GPIO_NSMASK` control the
intended PADS registers (erratum 3; `rp2350-a4`).

## Bank 0 input leakage

A4 inherits the A3 fix for increased leakage current when a Bank 0 pad has
its input enabled. Review any external circuit added to work around that
leakage (erratum 9; `rp2350-a4`).
