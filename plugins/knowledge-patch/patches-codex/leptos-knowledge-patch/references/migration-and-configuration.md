# Migration and Configuration

## Custom render and attribute conversions

For Leptos 0.7.0, implement `IntoRender` for custom values used as view children
and `IntoAttributeValue` for custom HTML attribute values. Migrate existing
`IntoView` and `IntoAttribute` implementations for those uses to the corresponding
new traits.

## Configuration construction

For Leptos 0.8.0, replace `LeptosOptions::default()` and `ConfFile::default()`
with explicit construction or load the options with
`get_configuration(None)?.leptos_options`.

## Configuration string fields

In Leptos 0.7.0, the former `String` fields in `LeptosOptions` now use `Arc<str>`.
Pass `field.as_ref()` to APIs that need a `&str`.

## Independent crate patch versions

Starting in 0.8.6, Leptos workspace crates receive patch releases independently.
Choose the published version of each crate when pinning dependencies.

## Hashed stylesheets

For Leptos 0.7.0, switch from `<Stylesheet>` to `<HashedStylesheet>` when using
`cargo-leptos` stylesheet hashing so the link points to the hashed file.

## Stylesheet file paths

Starting in 0.8.18, use `LeptosOptions::css_file_path()` to resolve the generated
stylesheet's path on disk.

## Development component erasure

The `cargo-leptos` release paired with Leptos 0.8.0 enables
`--cfg=erase_components` for development by default. With Trunk, set the flag
explicitly for development builds.

## Hot reloading on stable Rust

View hot reloading works on the stable toolchain starting in 0.8.4.

## Automatic live-reload protocol

The `auto` live-reload protocol option is available again in 0.9.0-beta. It selects
the WebSocket protocol to match the page's HTTP or HTTPS scheme.

## Source locations in release builds

Starting in 0.7.1, opt in to reactive source locations in release builds with
`--cfg locations`.

```sh
RUSTFLAGS="--cfg locations" cargo build --release
```
