# Loom testing with critical-section

## Built-in std implementation

Since `1.3.0-critical-section`, with the `std` Cargo feature enabled, the
built-in critical-section implementation uses Loom synchronization when
compiled with `cfg(loom)`.

To run the project's Loom tests with this configuration:

```sh
RUSTFLAGS="--cfg loom" cargo test
```
