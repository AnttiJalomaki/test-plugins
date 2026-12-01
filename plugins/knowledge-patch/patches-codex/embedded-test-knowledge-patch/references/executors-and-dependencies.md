# Executors and dependencies

Source batch: `on-target-harness-and-runner`.

## Embassy executor compatibility

The executor version changed as follows:

| embedded-test release | Executor version |
| --- | --- |
| 0.3.0 | 0.5.0 |
| 0.5.0 | 0.6.1 |
| 0.6.0 | 0.7.0 |
| 0.7.0 | 0.9 |

Version 0.7.1 added support for `embassy-executor` 0.10.x through
the `embassy-010` feature:

```toml
[dev-dependencies]
embedded-test = { version = "0.7.1", features = ["embassy-010"] }
```

## External executor

Starting in 0.4.0, enable `external-executor` to supply your own
Embassy executor.

## Panic handler and defmt

Version 0.4.0 added the built-in handler through the default-enabled
`panic-handler` feature.

The `defmt` dependency moved from 0.3.8 to 1 in 0.6.1, and 0.6.2
dropped `defmt::Display2Format` from the panic-handler guidance.

## Dependency feature defaults

Version 0.6.2 updated `serde-json-core` to 0.6 and stopped enabling
the default features of `heapless` and `serde-json-core`.
