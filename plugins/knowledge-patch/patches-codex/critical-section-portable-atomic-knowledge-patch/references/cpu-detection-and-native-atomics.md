# CPU detection and native atomics

## Native 128-bit atomics

Source: `atomic-backends-and-features`.

Native 128-bit atomics require these compiler versions:

| Architectures | Rust requirement |
| --- | --- |
| x86_64, AArch64, riscv64 | 1.59 or later |
| Arm64EC, s390x | 1.84 or later |
| powerpc64 | 1.95 or later |

Other architectures and older compilers use the fallback implementation
when available.

On x86_64, the crate checks for `CMPXCHG16B` at run time when it is
unavailable at compile time and uses the fallback if neither path
provides it.

## Controlling runtime CPU-feature dispatch

Source: `atomic-backends-and-features`.

Set `portable_atomic_no_outline_atomics` to disable runtime CPU-feature
dispatch or `portable_atomic_outline_atomics` to enable it on supported
targets where it defaults to off.

The disabling cfg takes precedence when both are set, works in `no_std`
builds, and is independent of LLVM's AArch64 `outline-atomics` target
feature.

```toml
# .cargo/config.toml
[build]
rustflags = ["--cfg", "portable_atomic_no_outline_atomics"]
```

## RISC-V Zacas detection by default

Since `1.11.0-portable-atomic`, support for the RISC-V Zacas
compare-and-swap extension is stable in `portable-atomic`. On Linux and
Android, the crate detects Zacas at run time by default.

## AArch64 runtime detection on FreeBSD

Since `1.11.0-portable-atomic`, on AArch64 FreeBSD the crate can detect
`FEAT_LRCPC3` and `FEAT_LSE128` at run time and use the corresponding
atomic instructions when available.

## PowerPC64 runtime detection on AIX

In `1.11.0-portable-atomic`, on PowerPC64 AIX the crate can detect hardware
quadword (128-bit) atomics at run time. Detection is experimental and
disabled by default.
