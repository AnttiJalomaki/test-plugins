# Atomic API compatibility

## Unstable floating-point atomics

In `1.11.0-portable-atomic`, `AtomicF16` and `AtomicF128` provide atomic
operations for Rust's unstable `f16` and `f128` types. The atomic types are
gated behind unstable cfgs.

## Newer APIs on older compilers

Source: `atomic-backends-and-features`.

Rust 1.34 builds using `portable-atomic` can use newer APIs such as
`from_ptr` and the `AtomicPtr` bitwise fetch operations.

The crate also accepts CAS failure orderings stronger than the success
ordering on that compiler.
