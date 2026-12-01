# Executors and platform support

## Embassy executor compatibility

The executor version changed with these embedded-test releases:

| embedded-test release | Executor version |
| --- | --- |
| 0.3.0 | 0.5.0 |
| 0.5.0 | 0.6.1 |
| 0.6.0 | 0.7.0 |
| 0.7.0 | 0.9 |

Version 0.7.1 added support for `embassy-executor` 0.10.x through the
`embassy-010` feature.

```toml
[dev-dependencies]
embedded-test = { version = "0.7.1", features = ["embassy-010"] }
```

## External executor

Starting in 0.4.0, enable `external-executor` to supply your own Embassy
executor.

## Xtensa semihosting

Version 0.4.0 added the `xtensa-semihosting` feature for Xtensa targets.

## Ariel OS

Version 0.6.1 added Ariel OS support for on-target and host `std` test runs.
