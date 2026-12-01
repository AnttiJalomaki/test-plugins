# Embedded tests and QEMU

Source batches: `defmt-workspace-changelog-current` and `testing-and-panic`.

## Embedded tests on additional Thumb targets

`defmt-test` 0.5.0 switches to the generic `semihosting` crate so the test
harness can run on non-Cortex-M Thumb targets.

## Forwarding arguments to QEMU

`qemu-run` 0.3.0 accepts `--arg name=value` to pass `-name value` to QEMU.
For example, `--arg cpu=cortex-m3` passes `-cpu cortex-m3`.

## QEMU host log marker

In `qemu-run` 0.3.0, the decoder upgrade moves `(HOST)` to the end of host log
lines. When parsing these lines, look for the marker at the end.
