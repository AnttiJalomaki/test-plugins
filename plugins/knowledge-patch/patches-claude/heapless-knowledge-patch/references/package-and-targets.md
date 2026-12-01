# Package features and target support

## Resolve dependencies after the yanked release

The 0.9.0 release was yanked. Cargo normally skips 0.9.0 when resolving a
new dependency. Use a later 0.9.x release for new resolutions.

## Configure defmt

Replace Cargo's `defmt-03` feature with `defmt` (since 0.9.0).
The crate uses defmt 1.0.1.

## Configure nightly documentation builds

Replace `doc_auto_cfg` with `doc_cfg` for nightly documentation builds
(since 0.9.0).

## Account for target support

Pool implementations are available on 64-bit architectures, and
`stable_deref_trait` is now a target-dependent dependency (since 0.9.0).
The crate builds on `thumbv6m-none-eabi` with `portable-atomic` disabled.
