# Core operations and interrupts

These items concern `cortex-m` 0.7.8 and derive from source batch
`0.7.8-cortex-m`.

## Enter unprivileged mode on the process stack

`enter_unprivileged` switches execution to unprivileged mode using the
Process Stack Pointer (`PSP`).

## Access interrupt target state registers

The `NVIC` peripheral now exposes the `ITNS` interrupt target state
registers.

## Supply delays to drivers

The crate now provides delays for drivers that use `embedded-hal` 1.0.

## Account for the minimum cycle count

`asm::delay(n)` now consumes at least `n` CPU cycles, including on
dual-issue Cortex-M7 cores. On other cores, the same argument will likely
take about twice as many cycles as before.

## Read the active exception on word-only ICSR models

`SCB::vect_active()` now avoids the byte read that could fault on models
that require ICSR to be read as a word.
