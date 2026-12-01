# SPI and I2C transactions

## SPI device transactions

With embedded-hal 1.0.0, a driver that selects its peripheral with chip select
can take a `SpiDevice`. Its `transaction()` holds the bus and keeps chip select
asserted across a slice of operations.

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

SPI transaction delays in the blocking and async crates use
`Operation::DelayNs(u32)`.

## Raw SPI bus completion

In embedded-hal 1.0.0, a `SpiBus` operation can return before the hardware
finishes clocking out data. Call `flush()` to wait for completion before
deasserting a manually controlled chip-select pin.

## I2C transaction defaults and buffer slices

In embedded-hal 1.0.0, the blocking and async `I2c` traits consolidate the old
separate traits around `transaction()`. This supplies defaults for `read()`,
`write()`, and `write_read()`. Use buffer slices in place of the removed
iterator-based methods.

```rust
use embedded_hal::i2c::{I2c, Operation};

fn read_register<I: I2c>(
    bus: &mut I,
    address: u8,
    register: u8,
    data: &mut [u8],
) -> Result<(), I::Error> {
    bus.transaction(address, &mut [Operation::Write(&[register]), Operation::Read(data)])
}
```
