# GPIO construction, routing, and event handling

## Pin ownership and availability

### GPIO pin ownership

_esp-hal 0.23.0._

Take pins through the peripheral singletons for safe construction, or use unsafe `AnyPin::steal(pin_number)` when the caller can guarantee exclusive access. `PeripheralInput` and `PeripheralOutput` are sealed, so use HAL-provided implementations.

### Removed GPIO singletons

_esp-hal 1.0.0._

Update pin assignments that use removed GPIOs on ESP32 (6–11 and 24), ESP32-C2 and ESP32-C3 (11–17), ESP32-C6 (24–26 and 28–30), ESP32-H2 (6–7 and 15–21), or ESP32-S2 and ESP32-S3 (26–32). The `gpio::NUM_PINS` constant was also removed.

### GPIO availability and bidirectional signals

_esp-hal 1.1.0._

GPIO singletons can be acquired through safe code, but check the documented reservations for your chip or module before using those pins. Pass a GPIO pin directly for bidirectional signals such as I2C and half-duplex SPI because `gpio::Output` no longer satisfies those signal bounds.

### Dedicated GPIO

_esp-hal 1.1.0._

The HAL now provides a dedicated GPIO implementation.

## Configuration and peripheral routing

### GPIO configuration and Flex

_esp-hal 1.0.0._

Pass configuration structs to GPIO constructors and migrate from `OutputOpenDrain` to a configured output. Replace old `Flex` setters with configuration and the `set_input_enable`, `set_output_enable`, or `enable_output` controls, and update code that relied on `Flex` implementing `Pin`, `RtcPin`, or `RtcPinWithResistors`.

```rust
use esp_hal::gpio::{Level, Output, OutputConfig};
use esp_hal::peripherals::GPIO4;

fn configure_output(pin: GPIO4<'_>) -> Output<'_> {
    Output::new(pin, Level::Low, OutputConfig::default())
}
```

### Pin routing and driver lifetime

_esp-hal 1.0.0._

SPI, UART, and I2C disconnect a previously assigned pin when a `with_<pin>` call replaces it, and disconnect their pins on drop. For direct GPIO interconnect routing, use `PeripheralInput::connect_input_to_peripheral` and the `PeripheralOutput` methods `connect_peripheral_to_output` and `disconnect_from_peripheral_output`.

## Event waits and interrupt status

### GPIO event waits

_esp-hal 0.23.0._

Use `Input::wait_for` or `Flex::wait_for` for event waits. Dropping a wait future stops its interrupt listener, and user-bound GPIO interrupt handlers can coexist with async pins.

### GPIO interrupt status

_esp-hal 1.0.0._

The HAL leaves GPIO interrupt status bits set by default, so clear the relevant status in a custom GPIO handler. `Input::is_interrupt_set` can observe the pending status and `Input::unlisten` can be called within the handler.
