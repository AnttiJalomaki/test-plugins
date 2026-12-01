# Harness and test configuration

Source batch: `on-target-harness-and-runner`.

## ELF test discovery

In 0.7.0, `probe-rs` discovers test cases directly from the ELF file.
Use a runner with ELF discovery when upgrading from a release that retrieved
the test list from the target over semihosting.

## Linker script packaging

The 0.4.0 linker script preserves harness symbols such as
`EMBEDDED_TEST_VERSION`. In 0.7.0, the script moved to the
`embedded-test-linker-script` crate, so projects can keep `embedded-test`
in `[dev-dependencies]`.

For `std` linker configuration and compatibility, see
[platforms and tooling](platforms-and-tooling.md).

## Global setup and logging

In 0.3.0, the `rtt` feature initialized logging through `rtt-target`.
The 0.4.0 release renamed it to `init-rtt` and added `init-log` to
initialize a logging sink.

In 0.6.0, both features were removed. Configure suite-wide logging with
this attribute on that release:

```rust
#[embedded_test::tests(setup = rtt_target::rtt_init_log())]
```

In 0.7.0, move global setup from the `setup` macro argument into a
function annotated with `#[embedded_test::setup]`:

```rust
#[embedded_test::setup]
fn setup() {
    rtt_target::rtt_init_log();
}
```

## Suite-wide timeout

Starting in 0.6.0, set the suite's default timeout with
`#[embedded_test::tests(default_timeout = 10)]`. The argument takes a `u32`.

## Per-test initialization

Version 0.7.0 lets an individual test override the suite initializer with
`#[test(init = my_custom_init)]`.

## Unit tests and helpers

Version 0.7.0 added unit-test support and allows plain helper functions
inside `#[embedded_test::tests]` modules. The release removed the
`#[cfg(test)]` attribute from the test module.
