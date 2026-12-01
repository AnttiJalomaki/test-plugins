# GPIO and pin ownership

## Startup modes and pin-select encodings

Starting in 0.12.0, GPIOs begin in the `Disconnected` state and need an
explicit mode conversion before use. From 0.12.1, `Pin::psel_bits` and
`Pin::from_psel_bits` convert between HAL pins and peripheral pin-select
encodings.

## Bidirectional open-drain GPIO and output drive

Use the `OpenDrainIO` pin state, added in 0.16.0, for an open-drain line
the firmware must also read. GPIO output drive strength is configurable
from 0.16.1.

## QDEC input pin modes

In 0.20.0, QDEC is generic over the modes of its input pins. Code that names
the QDEC pin types explicitly can now express those modes in the type
signature.

## PWM output pin ownership

From 0.13.0, pass the pin by value to `Pwm::set_output_pin`. Use
`swap_output_pin` or `clear_output_pin` to change the channel's pin
assignment later.

## USART pin recovery

Starting in 0.12.0, `Usart::free()` returns the owned `Pins` along with the
peripheral, allowing the pins to be reused.
