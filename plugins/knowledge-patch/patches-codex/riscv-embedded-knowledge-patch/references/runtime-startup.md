# Runtime startup

These startup features and hooks belong to `riscv-rt`.

## Entry arguments and supervisor mode

From 0.9.0, an application can receive the startup values of `a0`–`a2`
in its `#[entry]` function. From 0.16.0, machine-mode startup puts the hart
ID in `a0` at the beginning of the runtime.

From 0.10.0, enable `s-mode` on `riscv-rt` to build startup code for
supervisor mode. The caller passes the hart ID to `_mp_hook` as a `usize`,
so custom hooks must accept that parameter.

## Targets with missing CSRs

- From 0.12.0, `single-hart` assumes hart zero and skips reading `mhartid`.
- Version 0.16.0 adds `no-xie-xip` for chips that lack the XIE and XIP CSRs.
- Version 0.17.0 adds `no-mhartid` to load zero into `a0` and `no-xtvec`
  to omit interrupt-related runtime code.

## Pre-RAM initialization hook

Enable `pre-init` and define the `__pre_init` symbol in assembly with
`core::arch::global_asm!` to run a hook before RAM initialization.
The Rust `pre_init` attribute was deprecated in 0.15.0 because Rust code
at this stage is unsound. Its re-export was removed in 0.18.0.

## Early startup assembly contract

From 0.16.0, custom `_mp_hook` and `__pre_init` assembly must preserve the
startup arguments held in `s0`–`s2`, with `a2` saved in `a5` on RVE.
The runtime no longer zeroes general-purpose registers and avoids stack
access before `_start_rust`. Early hooks must operate without a stack
while RAM is uninitialized.

## Rust post-initialization hook

From 0.16.0, enable `post-init` and apply `#[riscv_rt::post_init]` to define
the Rust `__post_init` hook that runs before `main`.

## HAL startup entry point

From 0.16.0, a HAL can define `hal_main` to run its configuration before
calling the application's `main`. The linker aliases `hal_main` to `main`
when the HAL supplies no definition.

## U-Boot entry

From 0.13.0, enable `u-boot` to start the runtime's ELF binary with U-Boot
and use the arguments U-Boot passes.

## Toolchain and macro dependencies

`riscv-rt` requires Rust 1.67 from 0.15.0 and Rust 1.81 from 0.17.0.
Version 0.18.0 switches its macro provider from `riscv-rt-macros` to
`riscv-macros`.
