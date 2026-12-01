# Dependencies and target configuration

The guidance in this reference is attributed to 0.9.0.

## Resolve dependencies after the yank

Cargo normally skips 0.9.0 when resolving a new dependency.
Use a later 0.9.x release for new resolutions.

## Update the defmt feature

Replace Cargo's `defmt-03` feature with `defmt`.
The crate uses defmt 1.0.1.

## Update the nightly documentation feature

Replace `doc_auto_cfg` with `doc_cfg` for nightly documentation builds.

## Account for target support

Pool implementations are available on 64-bit architectures, and
`stable_deref_trait` is now a target-dependent dependency.
The crate builds on `thumbv6m-none-eabi` with `portable-atomic` disabled.
