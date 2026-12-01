# Peripheral trait migration

The guidance in this reference is from embedded-hal 1.0.0.

## Blocking, async, and nonblocking imports

Blocking traits live directly under their peripheral modules, such as
`embedded_hal::i2c::I2c`, with the old `::blocking` path segment removed.
Use `embedded-hal-async` for native async traits and `embedded-hal-nb`
for nonblocking traits.

## Digital pin receivers and toggling

`InputPin::is_high()` and `is_low()`, and
`StatefulOutputPin::is_set_high()` and `is_set_low()`, take `&mut self`.
Use `StatefulOutputPin::toggle()` in place of the removed
`ToggleableOutputPin` trait.

## PWM duty-cycle control

The old `Pwm` and `PwmPin` traits were removed, and generic drivers can
use `pwm::SetDutyCycle` for duty-cycle control.
Read the limit with `max_duty_cycle()`.

## Removed and relocated peripheral traits

Blocking and async UART byte streams use `embedded-io`, and CAN traits
live in `embedded-can`.

The core HAL removed the following traits:

- ADC `OneShot` and `Channel`.
- `IoPin`.
- `capture::Capture`.
- `qei::Qei`.
- `timer::{Cancel, CountDown, Periodic}`.
- `watchdog::{Disable, Enable, Watchdog}`.

## Async GPIO interrupt waits

A generic async driver can bound its interrupt pin by
`embedded_hal_async::digital::Wait` and use
`irq.wait_for_high().await?` or `irq.wait_for_low().await?` to wait
for the peripheral to signal readiness.

## Reference blanket implementations

The core, async, and nonblocking crates support `?Sized` in their
reference blanket implementations.
For an object-safe trait, a value such as `&mut dyn InputPin<Error = E>`
also satisfies an `InputPin` generic bound.
