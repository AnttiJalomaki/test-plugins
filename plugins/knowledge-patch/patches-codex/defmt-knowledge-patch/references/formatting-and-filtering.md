# Formatting and log filtering

Source batches: `defmt-workspace-changelog-current` and
`2026-10-knurling-rs-defmt-release-notes`.

## Format derive helper attributes

`defmt-macros` 1.0.0 adds `#[defmt(crate = path)]` for renamed or re-exported
crates, and 1.1.0 adds explicit bounds through `#[defmt(bound(...))]`.
With `defmt` 1.1.0, `#[defmt(transparent)]` formats a newtype as its inner value,
and `Format` accepts multiple `#[defmt(...)]` attributes.

```rust
use defmt as logfmt;

trait Loggable: logfmt::Format {}

#[derive(logfmt::Format)]
#[defmt(crate = logfmt)]
#[defmt(bound(T: Loggable))]
#[defmt(transparent)]
struct Reading<T>(T);
```

## Additional Format implementations

| `defmt` version | Added `Format` implementations |
| --- | --- |
| 0.3.5 | `core::ptr::NonNull`; function pointers with up to 12 arguments |
| 0.3.9 | `core::panic::PanicInfo` |
| 1.1.0 | `core::fmt::Error`; `core::num::Wrapping<T>` |

### Format for core string errors

With `defmt` 1.2.0, errors from `core::str` implement `defmt::Format`.
For example, log a `Utf8Error` returned by `core::str::from_utf8` with
`defmt::warn!("{}", error)`.

### Format for alloc errors

In `2026-10-knurling-rs-defmt-release-notes`, the new `Format` implementations
let firmware pass supported errors from Rust's `alloc` crate directly to
logging macros, with the `defmt` `alloc` feature enabled.

## Allocation on bare-metal ESP32-S2

`defmt` 1.1.0 supports enabling its `alloc` Cargo feature on bare-metal
ESP32-S2 targets.

## Octal display hint

`defmt` 0.3.9 adds `:o` for octal output, as in
`defmt::info!("{:o}", 0o755u16)`.

## CBOR diagnostic display

`defmt-parser` and `defmt-decoder` 1.0.0 support `:cbor` to render RFC
8949-encoded bytes in diagnostic notation.

```rust
let encoded: &[u8] = &[0x82, 0x01, 0x02];
defmt::info!("{=[u8]:cbor}", encoded);
```

## Matching DisplayHint variants

`defmt-parser` 1.0.0 marks `DisplayHint` as non-exhaustive. Include a wildcard
arm when matching it in downstream code.

## Bitfield range validation

In `2026-10-knurling-rs-defmt-release-notes`, the parser returns an error
for a bare-number bitfield spec such as `{=0}`, which previously caused a
panic. Use an explicit range such as `{=0..1}` to log a single bit.

## Timestamp and bitflags metadata

In `2026-10-knurling-rs-defmt-release-notes`, the timestamp and bitflags
macros mark their metadata with `#[used]` so the compiler emits it into
firmware object files even when Rust code has no direct reference to it.

## Compile-time log filtering

`defmt` 1.0.0 records `DEFMT_LOG` in rustc dependency information so changes
to the filter can trigger recompilation. Starting with `defmt` 1.1.0, Rust
typechecks log statements even when the filter disables them.

### Quieter logging in nested modules

In `defmt` 1.2.0, a nested module's `DEFMT_LOG` directive can set a less verbose
level than its parent. This build enables debug logging in `my_app` and limits
`my_app::noisy` to warnings and errors:

```sh
DEFMT_LOG=my_app=debug,my_app::noisy=warn cargo build
```

## Runtime severity filtering

`defmt` 0.3.9 groups log-message IDs by severity, allowing a runtime filter
to use severity ranges.
