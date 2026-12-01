# Harness discovery and linking

## ELF test discovery

In embedded-test 0.7.0, `probe-rs` discovers test cases directly from the
ELF file. Use a runner with ELF discovery when upgrading from a release
that retrieved the test list from the target over semihosting.

## Linker script packaging

The 0.4.0 linker script preserves harness symbols such as
`EMBEDDED_TEST_VERSION`.

In 0.7.0, the script moved to the `embedded-test-linker-script` crate,
so projects can keep `embedded-test` in `[dev-dependencies]`.

## Unit tests and helper functions

Version 0.7.0 added unit-test support and allows plain helper functions
inside `#[embedded_test::tests]` modules. The release removed the
`#[cfg(test)]` attribute from the test module.

## Linker configuration for std builds

Starting in embedded-test 0.7.3, `std` builds can omit the harness linker
script from their linker configuration.

Source batch: `2026-10-probe-rs-embedded-test-release-notes`.

## std linker compatibility

In 0.7.3, the `std` feature supports macOS and toolchains that use linkers
such as MSVC.
