# Compatibility and workspace builds

Source batches: `defmt-workspace-changelog-current` and
`2026-10-knurling-rs-defmt-release-notes`.

## Dependency bridge and macro versions

`defmt` 0.3.100 re-exports `defmt` 1.0.0 as a compatibility bridge for 0.3
dependencies. `defmt-itm` 0.4.0, `defmt-semihosting` 0.3.0, `panic-probe` 1.0.0,
and `defmt-test` 0.4.0 all switch to `defmt` 1.0.

`defmt` 0.3.10 pins its `defmt-macros` dependency to prevent incompatible
combinations. The `defmt-macros` 0.4.0 version bump keeps older `defmt`
releases from selecting it as a compatible update.

## Minimum Rust versions

| Package | Rust requirement |
| --- | --- |
| `defmt` 0.3.9 | Sets its MSRV to Rust 1.76 |
| `defmt-parser` | Documented MSRV is Rust 1.76 |
| `defmt-print` 1.1.0 | Requires Rust 1.83 |
| `defmt-decoder` 1.1.0 | Requires Rust 1.83 |
| `qemu-run` 0.3.0 | Requires Rust 1.83 |

## Reproducible binary builds

The workspace now includes a root `Cargo.lock` for reproducible binary builds.
From the workspace root, use the recorded dependencies:

```sh
cargo build --locked -p defmt-print
```

## Cortex-M dependency bound

The workspace release described in `2026-10-knurling-rs-defmt-release-notes`
adds a `cortex-m` version constraint of `<0.7.8` for builds that resolve the
affected dependency.

## Allocation on ESP32-S2

`defmt` 1.1.0 supports enabling its `alloc` Cargo feature on bare-metal
ESP32-S2 targets.
