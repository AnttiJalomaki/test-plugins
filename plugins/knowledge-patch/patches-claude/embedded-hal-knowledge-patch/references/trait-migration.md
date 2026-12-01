# Trait migration and peripheral APIs

## Blocking, async, and nonblocking imports

In embedded-hal 1.0.0, blocking traits live directly under their peripheral
modules, such as `embedded_hal::i2c::I2c`, with the old `::blocking` path segment
removed. Use `embedded-hal-async` for native async traits and `embedded-hal-nb`
for nonblocking traits.

## Digital pin receivers and toggling

In embedded-hal 1.0.0, `InputPin::is_high()` and `is_low()`, and
`StatefulOutputPin::is_set_high()` and `is_set_low()`, take `&mut self`.
Use `StatefulOutputPin::toggle()` in place of the removed `ToggleableOutputPin`
trait.

## Async GPIO interrupt waits

The embedded-hal 1.0.0 guidance uses `embedded_hal_async::digital::Wait` as an
interrupt-pin bound for a generic async driver. The driver can use
`irq.wait_for_high().await?` or `irq.wait_for_low().await?` to wait for the
peripheral to signal readiness.

## Infallible nanosecond delays

In the embedded-hal 1.0.0 blocking and async delay APIs, providers implement
`delay::DelayNs` with an infallible `delay_ns(u32)` method that supplies defaults
for `delay_us()` and `delay_ms()`. SPI transaction delays in both crates use
`Operation::DelayNs(u32)`.

## PWM duty-cycle control

In embedded-hal 1.0.0, the old `Pwm` and `PwmPin` traits were removed.
Generic drivers can use `pwm::SetDutyCycle` for duty-cycle control.
Read the limit with `max_duty_cycle()`.

## Removed and relocated peripheral traits

The embedded-hal 1.0.0 migration uses `embedded-io` for blocking and async UART
byte streams. CAN traits live in `embedded-can`.

The core HAL removed:

- ADC `OneShot` and `Channel`.
- `IoPin`.
- `capture::Capture`.
- `qei::Qei`.
- `timer::{Cancel, CountDown, Periodic}`.
- `watchdog::{Disable, Enable, Watchdog}`.

## Portable error classification

In embedded-hal 1.0.0, HALs can keep their own `Debug` error types and implement
the peripheral's `Error::kind()` so generic drivers can handle common failures
through `ErrorKind`. Map failures outside the defined categories to `Other`,
the only digital error kind in 1.0.

## Reference blanket implementations

The embedded-hal 1.0.0 core, async, and nonblocking crates support `?Sized` in
their reference blanket implementations. For an object-safe trait, a value such
as `&mut dyn InputPin<Error = E>` also satisfies an `InputPin` generic bound.

## Stable Rust requirements

For embedded-hal 1.0.0, the core `embedded-hal` crate requires Rust 1.60.0 or
newer. `embedded-hal-async` uses native async trait methods and requires Rust 1.75
or newer on stable.
