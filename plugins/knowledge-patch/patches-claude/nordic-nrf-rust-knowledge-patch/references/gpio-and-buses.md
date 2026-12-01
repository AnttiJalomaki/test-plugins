# GPIO and buses

## GPIO startup state and pin selection

Starting in 0.12.0, GPIOs begin in the `Disconnected` state and need an
explicit mode conversion before use. From 0.12.1, `Pin::psel_bits` and
`Pin::from_psel_bits` convert between HAL pins and peripheral pin-select
encodings.

## Bidirectional open-drain GPIO and output drive

Use the `OpenDrainIO` pin state, added in 0.16.0, for an open-drain line the
firmware must also read. GPIO output drive strength is configurable from
0.16.1.

## SPI migration and clock pins

In 0.12.0, replace `Spi::read` with `transfer_split_uneven`. The legacy SPI
peripheral becomes available on all nRF52 chips in 0.13.0, and from 0.16.0
both `Spi` and `Spim` accept an omitted SCK pin.

## PWM output pin ownership

From 0.13.0, pass the pin by value to `Pwm::set_output_pin`. Use
`swap_output_pin` or `clear_output_pin` to change the channel's pin
assignment later.

## TWIM transfer buffers

The 0.11.0 legacy embedded-hal trait path can copy a transmit buffer into
RAM when required for EasyDMA. Starting in 0.12.0, callers must split
oversized transfers themselves.

## TWIM overrun errors

From 0.15.1, TWIM reports overruns separately from target rejection.
Match `DataNack` for target rejection and handle overruns separately.

## Peripheral-side I²C and SPI

The 0.12.0 HAL's TWIS and SPIS modules support the peripheral side of
I²C and SPI.

## USART pin recovery

Starting in 0.12.0, `Usart::free()` returns the owned `Pins` along with the
peripheral, allowing the pins to be reused.
