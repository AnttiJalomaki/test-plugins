# Setup, logging, and timeouts

## Global setup

In embedded-test 0.7.0, move global setup from the `setup` macro argument
into a function annotated with `#[embedded_test::setup]`.

```rust
#[embedded_test::setup]
fn setup() {
    rtt_target::rtt_init_log();
}
```

## Logging feature changes

In 0.3.0, the `rtt` feature initialized logging through `rtt-target`.
The 0.4.0 release renamed it to `init-rtt` and added `init-log` to
initialize a logging sink.

In 0.6.0, both features were removed. Configure suite-wide logging with
this macro argument on that release:

```rust
#[embedded_test::tests(setup = rtt_target::rtt_init_log())]
```

## Per-test initialization

Version 0.7.0 lets an individual test override the suite initializer with:

```rust
#[test(init = my_custom_init)]
```

## Suite-wide timeout

Starting in 0.6.0, set the suite's default timeout with:

```rust
#[embedded_test::tests(default_timeout = 10)]
```

The argument takes a `u32`.
