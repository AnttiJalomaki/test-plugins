# Upgrades and reproducible builds

Source batches: `defmt-workspace-changelog-current` and
`2026-10-knurling-rs-defmt-release-notes`.

## Upgrading to defmt 1.0

`defmt` 0.3.100 re-exports `defmt` 1.0.0 as a compatibility bridge for 0.3
dependencies. `defmt-itm` 0.4.0, `defmt-semihosting` 0.3.0, `panic-probe` 1.0.0,
and `defmt-test` 0.4.0 all switch to `defmt` 1.0.

## Compatible macro versions

`defmt` 0.3.10 pins its `defmt-macros` dependency to prevent incompatible
combinations. The `defmt-macros` 0.4.0 version bump keeps older `defmt`
releases from selecting it as a compatible update.

## Minimum Rust versions

| Package | Rust requirement |
| --- | --- |
| `defmt` 0.3.9 | MSRV set to Rust 1.76 |
| `defmt-parser` | Documented MSRV of Rust 1.76 |
| `defmt-print` 1.1.0 | Requires Rust 1.83 |
| `defmt-decoder` 1.1.0 | Requires Rust 1.83 |
| `qemu-run` 0.3.0 | Requires Rust 1.83 |

## Locked builds from the workspace

The workspace includes a root `Cargo.lock` for reproducible binary builds.
From the workspace root, use `cargo build --locked -p defmt-print` to build
with the recorded dependencies.

## Cortex-M dependency bound

The workspace release in `2026-10-knurling-rs-defmt-release-notes` adds a
`cortex-m` version constraint of `<0.7.8` for builds that resolve the affected
dependency.
