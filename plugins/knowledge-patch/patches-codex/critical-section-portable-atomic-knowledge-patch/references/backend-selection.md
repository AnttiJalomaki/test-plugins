# Backend selection and CAS diagnostics

The guidance in this reference comes from `atomic-backends-and-features`.

## Replacing atomic-polyfill

For a drop-in replacement, enable `portable-atomic`'s `critical-section`
feature and link a critical-section implementation for the target.

```toml
[dependencies]
portable-atomic = { version = "1", features = ["critical-section"] }
```

Libraries should leave backend selection to the application, since the
build rejects `critical-section` in combination with either
`unsafe-assume-single-core` or `unsafe-assume-privileged`, including their
cfg forms.

## Supplying CAS on single-core targets

On Arm, RISC-V, and Xtensa, `unsafe-assume-single-core`
(`portable_atomic_unsafe_assume_single_core`) supplies missing CAS
operations and, with the default `fallback` feature, emulates wider atomics
by masking interrupts.

It requires privileged instructions that can mask the interrupts the
system needs masked and is unsound on multicore systems. MSP430 and AVR
get CAS automatically.

```toml
# .cargo/config.toml for a privileged single-core target
[target.thumbv6m-none-eabi]
rustflags = ["--cfg", "portable_atomic_unsafe_assume_single_core"]
```

## Wider atomics with a privileged multicore fallback

On Arm, RISC-V, and Xtensa targets with atomic CAS,
`unsafe-assume-privileged` (`portable_atomic_unsafe_assume_privileged`)
combines global locks with interrupt masking for wider atomics when
`fallback` is enabled, including on multicore systems.

Both unsafe backends are rejected on targets such as Linux where the
required privileged instructions are unavailable. If both unsafe options
are enabled, `unsafe-assume-single-core` takes precedence.

## Configuring interrupt modes for unsafe backends

On Arm outside M-profile, both unsafe backends mask IRQs by default.
Enable `disable-fiq` (`portable_atomic_disable_fiq`) to mask FIQs as well.

On RISC-V, they use machine-mode instructions by default, so enable
`s-mode` (`portable_atomic_s_mode`) for supervisor-mode firmware.

```toml
# .cargo/config.toml for privileged supervisor-mode firmware with CAS
[target.riscv64imac-unknown-none-elf]
rustflags = ["--cfg", "portable_atomic_unsafe_assume_privileged", "--cfg", "portable_atomic_s_mode"]
```

## Reporting missing CAS earlier

A `no_std` library that requires CAS can enable `require-cas` to fail early
when the application builds for a target without CAS and has yet to select
a backend that provides it.

```toml
[dependencies]
portable-atomic = { version = "1.3", default-features = false, features = ["require-cas"] }
```

Starting with `portable-atomic` 1.8 on Rust 1.78 or later, the crate can also
report missing CAS without this feature, but `require-cas` still rejects
the build earlier.
