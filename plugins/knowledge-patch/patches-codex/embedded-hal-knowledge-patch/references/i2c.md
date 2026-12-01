# I2C transactions and buffers

The guidance in this reference is from embedded-hal 1.0.0.

## Transaction defaults

The blocking and async `I2c` traits consolidate the old separate traits
around `transaction()`, which supplies the defaults for `read()`, `write()`,
and `write_read()`.
Use buffer slices in place of the removed iterator-based methods.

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

For reference-counted I2C devices, see [Bus adapters](bus-adapters.md).
