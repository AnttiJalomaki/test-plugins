# Transport configuration and dependencies

Source batches: `defmt-workspace-changelog-current`, `transports`, and
`2026-10-knurling-rs-defmt-release-notes`.

## RTT blocking mode

Enable the `defmt-rtt` `disable-blocking-mode` feature, available since 0.4.2,
to prevent writes from blocking on a full buffer. `defmt-rtt` 1.1.0 adds the
public `in_blocking_mode` method for checking the mode.

## RTT dropping on contention

`defmt-rtt` 1.3.0 can drop logs under contention to keep interrupt latency low.
Enable this behavior with the opt-in Cargo feature:

```toml
[dependencies]
defmt-rtt = { version = "1.3", features = ["drop-on-contention"] }
```

## RTT on 64-bit targets

`defmt-rtt` 1.2.0 supports 64-bit targets by keeping the RTT layout fields at
32 bits.

## RTT buffer free-space accounting

`defmt-rtt` 1.2.0 fixes free-space accounting when the read cursor is behind
the write cursor (`read < write`), allowing RTT to use buffer space that
earlier versions overlooked.

## RTT panic removal

The `defmt-rtt` update in `2026-10-knurling-rs-defmt-release-notes` removes
a panic path from the RTT transport.

## RTT critical-section dependency

`defmt-rtt` 0.4.2 updates its `critical-section` dependency to 1.2. If a
workspace pins this dependency, allow 1.2 or a later compatible release.

## Critical-section transport synchronization

Supply a target-appropriate `critical-section` implementation when using
`defmt-itm` 0.4.0 or `defmt-semihosting` 0.2.0, which use it for transport
synchronization.

## Semihosting backend dependency

`defmt-semihosting` 0.2.0 switches to the `semihosting` crate. If you patch
the backend in your workspace, apply the patch to `semihosting`.

## Semihosting dependency removal

The `defmt-semihosting` update in `2026-10-knurling-rs-defmt-release-notes`
removes its dependency on `cortex-m`, allowing the logging backend to be
built independently of that crate.
