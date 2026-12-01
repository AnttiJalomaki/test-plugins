# RTT and semihosting transports

Source batches: `defmt-workspace-changelog-current`, `transports`, and
`2026-10-knurling-rs-defmt-release-notes`.
Changes described below as release-note updates come from the last batch.

## RTT on 64-bit targets

`defmt-rtt` 1.2.0 supports 64-bit targets by keeping the RTT layout fields
at 32 bits.

## RTT buffer free-space accounting

`defmt-rtt` 1.2.0 fixes free-space accounting when the read cursor is behind
the write cursor (`read < write`), allowing RTT to use buffer space that
earlier versions overlooked.

## RTT blocking mode

Enable the `defmt-rtt` `disable-blocking-mode` feature, available since 0.4.2,
to prevent writes from blocking on a full buffer. `defmt-rtt` 1.1.0 adds
the public `in_blocking_mode` method for checking the mode.

## Drop logs under RTT contention

`defmt-rtt` 1.3.0 can drop logs under contention to keep interrupt latency low.
Enable this behavior with the opt-in Cargo feature:

```toml
[dependencies]
defmt-rtt = { version = "1.3", features = ["drop-on-contention"] }
```

## RTT panic removal

The release-note `defmt-rtt` update removes a panic path from the RTT transport.

## RTT critical-section dependency

`defmt-rtt` 0.4.2 updates its `critical-section` dependency to 1.2. If a
workspace pins this dependency, allow 1.2 or a later compatible release.

## Transport synchronization

Supply a target-appropriate `critical-section` implementation when using
`defmt-itm` 0.4.0 or `defmt-semihosting` 0.2.0, which use it for transport
synchronization.

## Semihosting backend dependency

`defmt-semihosting` 0.2.0 switches to the `semihosting` crate. If you patch
the backend in your workspace, apply the patch to `semihosting`.

## Semihosting independence from Cortex-M

The release-note `defmt-semihosting` update removes its dependency on
`cortex-m`, allowing the logging backend to be built independently of that
crate.
