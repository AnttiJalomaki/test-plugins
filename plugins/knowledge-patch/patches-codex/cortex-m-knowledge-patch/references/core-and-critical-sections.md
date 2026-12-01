# Core APIs and critical sections

The guidance in this reference is attributed to batch `0.7.8-cortex-m`.

## Toolchain requirement

`cortex-m` uses the Rust 2024 edition and requires Rust 1.85 or newer.

## Deprecated inline assembly feature

Remove `inline-asm` from Cargo feature lists. It has no effect in 0.7.8 and
is slated for removal in a future major release.

## Link a critical-section implementation for `singleton!`

The final binary must supply a `critical-section` implementation for
`singleton!` to link. A missing implementation can produce an undefined
`_critical_section_1_0_acquire` symbol.

Enable `critical-section-single-core` on privileged single-core targets,
or choose a suitable implementation for your target, typically from its HAL,
with cross-core locking on multicore chips.

```toml
[dependencies]
cortex-m = { version = "0.7.8", features = ["critical-section-single-core"] }
```

## Enter unprivileged execution

`enter_unprivileged` switches execution to unprivileged mode using the
Process Stack Pointer (`PSP`).

## Access interrupt target state registers

The `NVIC` peripheral now exposes the `ITNS` interrupt target state registers.

## Delay support for drivers

The crate now provides delays for drivers that use `embedded-hal` 1.0.

## Minimum delay cycle count

`asm::delay(n)` now consumes at least `n` CPU cycles, including on dual-issue
Cortex-M7 cores. On other cores, the same argument will likely take about
twice as many cycles as before.

## Read the active exception

`SCB::vect_active()` now avoids the byte read that could fault on models that
require ICSR to be read as a word.
