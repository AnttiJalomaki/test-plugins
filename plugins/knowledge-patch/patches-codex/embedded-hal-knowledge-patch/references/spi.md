# SPI transactions and completion

The guidance in this reference is from embedded-hal 1.0.0.

## Device transactions and shared buses

A driver that selects its peripheral with chip select can take a `SpiDevice`,
whose `transaction()` holds the bus and keeps chip select asserted across
a slice of operations.
`embedded-hal-bus` supplies `spi::ExclusiveDevice` for a dedicated bus
and mutex-backed adapters for sharing a bus.

```rust
use embedded_hal::spi::{Operation, SpiDevice};

fn read_register<S: SpiDevice<u8>>(
    device: &mut S,
    command: u8,
    turnaround_ns: u32,
    data: &mut [u8],
) -> Result<(), S::Error> {
    device.transaction(&mut [
        Operation::Write(&[command]),
        Operation::DelayNs(turnaround_ns),
        Operation::Read(data),
    ])
}
```

## Raw bus completion

A `SpiBus` operation can return before the hardware finishes clocking out data.
Call `flush()` to wait for completion before deasserting a manually
controlled chip-select pin.

## Transaction delays

SPI transaction delays in the blocking and async crates use
`Operation::DelayNs(u32)`.
For delay providers, see [Errors, delays, and Rust](errors-delays-and-rust.md).
