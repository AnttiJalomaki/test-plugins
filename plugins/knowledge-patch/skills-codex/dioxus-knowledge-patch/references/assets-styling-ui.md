# Assets, Styling, RSX, and UI Escape Hatches

## Declaring, bundling, and reading assets

### Beta asset bundling with `mg!`
Version boundary: Added in 0.5

Use `mg!` from the separate `manganis` crate to mark assets for the CLI to check, bundle, and optimize. The asset API is unstable in 0.5.

Source: <https://dioxuslabs.com/blog/release-050>

### Stable cross-platform assets
Version boundary: Changed in 0.6

Update 0.5 Manganis calls to the 0.6 `asset!` API, for example `rsx! { img { src: asset!("/assets/photo.png") } }`. The CLI also bundles and optimizes assets declared with `asset!` inside dependency crates, so libraries can ship their own images and stylesheets.

Source: <https://dioxuslabs.com/blog/release-060#stabilizing-manganis-asset-system>

### Hashed filenames for bundled images
Version boundary: Changed in 0.6.0

Manganis hashes bundled images and uses the hash in the generated filename, so their URLs can be cached by browsers and CDNs.

Source: dioxus-0.6.0-blog.md

### Manganis asset options
Version boundary: Changed in 0.7

Use `AssetOptions::image()` in place of `ImageAssetOptions::new()`. Manganis now uses a single `AssetOptionsBuilder` for asset variants.

```rust
use manganis::{asset, Asset, AssetOptions, ImageFormat};

const AVIF_ASSET: Asset =
    asset!("/assets/image.png", AssetOptions::image().with_format(ImageFormat::Avif));
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Fixed-path bundled assets
Version boundary: Added in 0.7.0

Place files such as `robots.txt` or `.well-known/` under the project-root `public/` directory to merge them into the bundle as-is. Assets declared with `asset!()` can also use hashless filenames.

Source: <https://dioxuslabs.com/blog/release-070#improved-build-and-bundling>

### Manganis support for passive WebAssembly segments
Version boundary: Changed in 0.7.3

Manganis supports WebAssembly builds that use passive segments.

Source: dioxus-0.7.3.md

### Bundled asset paths
Version boundary: Changed in 0.7.4

`dx bundle` now sets asset paths correctly in the generated bundle.

Source: dioxus-0.7.4.md

### Cargo feature for bundled asset resolution
Version boundary: unversioned, documented as of 2026-03-28

Enable the `asset` feature to use `dioxus::asset_resolver` for cross-platform resolution of assets in Dioxus bundles.

```toml
[dependencies]
dioxus = { version = "0.7.4", default-features = false, features = ["asset"] }
```

Source: <https://docs.rs/dioxus/0.7.4/dioxus/>

### Dioxus 0.7 asset fallback
Version boundary: Removed in 0.8.0-alpha.1

Dioxus removes the compatibility fallback for 0.7 assets.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### Generated assets
Version boundary: Added in 0.8.0-alpha.1

Dioxus can include generated files as assets.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### Keeping unreferenced assets in the bundle
Version boundary: unversioned, documented as of 2026-12-20

The bundler prunes unused `asset!` values, including assets a library exports but the app never references. Mark a `static Asset` with `#[used]` to retain an asset without a direct reference.

```rust
#[used]
static CERTS: Asset = asset!("/assets/keys.cert");
```

Source: dioxus-docsite-0.7-essentials-ui.md

### Bundling a directory of assets
Version boundary: unversioned, documented as of 2026-12-20

Pass the directory to `asset!` and append each file's relative path to the formatted `Asset`, which supplies the hashed directory name.

```rust
let logging_js = format!("{}/logging.js", asset!("/assets/posthog-js"));
```

Source: dioxus-docsite-0.7-essentials-ui.md

### Reading bundled assets at runtime
Version boundary: unversioned, documented as of 2026-12-20

`asset_resolver::read_asset_bytes` fetches the asset over the network on web and reads it from the bundle on native targets. `asset_resolver::asset_path` requires filesystem-backed assets such as those in Windows or macOS bundles and is unavailable for web and Android bundles.

Source: dioxus-docsite-0.7-essentials-ui.md

### Default optimization for bundled assets
Version boundary: unversioned, documented as of 2026-12-20

By default, `asset!` applies light optimizations to CSS, JavaScript, JSON, and images when bundling them.

Source: dioxus-docsite-0.7-tutorial.md

### Desktop custom asset handlers
Version boundary: Added in 0.5

Custom asset handlers can stream bytes directly from Rust to the Desktop webview without going through JavaScript.

Source: <https://dioxuslabs.com/blog/release-050>

## Stylesheets, Tailwind, and the document head

### CSS hot reloading
Version boundary: Added in 0.5

`dx serve` enables hot reloading by default in development. On Web, Desktop, and Fullstack, it watches CSS files in the asset directory referenced by RSX, including Tailwind CSS generated by the Tailwind watcher.

Source: <https://dioxuslabs.com/blog/release-050>

### Document head components
Version boundary: Added in 0.6

Use components from `dioxus::document` to update the HTML document from RSX. `Link`, `Stylesheet`, and `Style` contribute to `<head>`, where their output is collected and deduplicated during server-side rendering.

```rust
rsx! {
    document::Title { "My app" }
    document::Stylesheet { href: asset!("/assets/main.css") }
}
```

Source: <https://dioxuslabs.com/blog/release-060#document-elements-title---link---stylesheet--and-meta->

### Automatic Tailwind watcher
Version boundary: Added in 0.7.0

Place `tailwind.css` at the project root and `dx` starts the watcher automatically. The CLI autodetects Tailwind v3 or v4.

Source: <https://dioxuslabs.com/blog/release-070#automatic-tailwind>

### Scoped CSS and CSS modules
Version boundary: Added in 0.7.3

Components can use scoped CSS and CSS modules to keep styles local.

Source: dioxus-0.7.3.md

### Tailwind version detection with a custom input
Version boundary: Changed in 0.7.3

The CLI respects `tailwind_input` when detecting whether the project uses Tailwind v3 or v4.

Source: dioxus-0.7.3.md

### Document links with a shared URL
Version boundary: Changed in 0.7.3

Document links may share an `href` if their `rel` values differ.

Source: dioxus-0.7.3.md

### CSS module stylesheets on subsequent SSR requests
Version boundary: Changed in 0.8.0-alpha.1

Server-rendered pages continue to include CSS module stylesheets in the document head after the first request.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### CSS module identifiers
Version boundary: unversioned, documented as of 2026-12-20

`css_module!` exposes scoped class and ID names as snake-case associated constants. For a stylesheet with `.actionButton`, dereferencing `Styles::action_button` injects the stylesheet.

```rust
css_module!(Styles = "/my.module.css", AssetOptions::css_module());
```

Source: 08-ASSETS.md

### SCSS stylesheets
Version boundary: unversioned, documented as of 2026-12-20

Pass a `.scss` file to `asset!` as you would a CSS file. During development, DX recompiles the SCSS on changes and hot-reloads the generated CSS.

```rust
rsx! { document::Stylesheet { href: asset!("/assets/styles.scss") } }
```

Source: dioxus-docsite-0.7-essentials-ui.md

### Marking a stylesheet as preloadable during SSR
Version boundary: unversioned, documented as of 2026-12-20

Use `document::Stylesheet` to mark a stylesheet as preloadable during SSR. A plain RSX `link` can load the stylesheet and leaves it out of SSR preloads.

Source: dioxus-docsite-0.7-essentials-ui.md

### Tailwind output path and Rust source scanning
Version boundary: unversioned, documented as of 2026-12-20

DX writes the generated stylesheet to `assets/tailwind.css` by default, and `tailwind_output` in `Dioxus.toml` changes the destination. With Tailwind v4, add `@source "./src/**/*.{rs,html,css}";` to the input stylesheet to explicitly include Rust source files in the scan.

Source: dioxus-docsite-0.7-essentials-ui.md

### Styles and scripts for development builds
Version boundary: unversioned, documented as of 2026-12-20

Put development-only `style` and `script` entries under `[web.resource.dev]`. The dev server loads these entries with `dx serve` and skips them with `dx serve --release`.

```toml
[web.resource.dev]
script = ["./public/debug.js"]
```

Source: dioxus-docsite-0.7-guides.md

### Tailwind class completion in VS Code
Version boundary: unversioned, documented as of 2026-12-20

For optional completion in RSX, install the Tailwind CSS extension and configure it to scan Rust `class` strings.

```json
{
  "tailwindCSS.experimental.classRegex": ["class: \"(.*)\""],
  "tailwindCSS.includeLanguages": {
    "rust": "html"
  }
}
```

Source: dioxus-docsite-0.7-guides-tools-utilities.md

### Tailwind CLI provisioning
Version boundary: Added in 0.7

`dx` handles downloading and running the Tailwind CLI for its built-in watcher.

Source: <https://dioxuslabs.com/blog/release-070>

## RSX syntax, attributes, and props

### Element attributes on wrapper components
Version boundary: Added in 0.5

Extend an element's attributes on a `Vec<Attribute>` prop, then forward the collected attributes with `..` in RSX.

```rust
#[derive(Props, PartialEq, Clone)]
struct ImageProps {
    #[props(extends = img)]
    attributes: Vec<Attribute>,
}

fn Image(props: ImageProps) -> Element {
    rsx! { img { ..props.attributes } }
}
```

Source: <https://dioxuslabs.com/blog/release-050>

### Conditional attribute merging
Version boundary: Added in 0.5

RSX joins repeated class values with a space. For example, `rsx! { div { class: "card", class: if enabled { "active" } } }` adds `active` only when `enabled` is true.

Source: <https://dioxuslabs.com/blog/release-050>

### Signals in RSX attribute shorthand
Version boundary: Added in 0.5.0

An element attribute can use a signal directly in shorthand form.

```rust
let class = use_signal(|| String::from("card"));
rsx! { div { class } }
```

Source: <https://dioxuslabs.com/blog/release-050#shorthand-attributes>

### Keys in RSX with multiple root nodes
Version boundary: Added in 0.7.2

RSX now warns about keys on root nodes after the first because those keys have no effect. Place the key on the first root node of the repeated RSX.

```rust
rsx! {
    for id in 0..3 {
        div { key: "{id}", "Item {id}" }
        p { "Details" }
    }
}
```

Source: dioxus-0.7.2.md

### Borrowed RSX attribute values
Version boundary: Added in 0.7.6

A blanket `IntoAttributeValue` implementation for references lets you borrow an attribute value in RSX.

```rust
let label = String::from("Save");
rsx! { button { title: &label, "Save" } }
```

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### Global `inert` attribute
Version boundary: Added in 0.7.6

RSX supports the global HTML attribute `inert`. Use `rsx! { div { inert: true, "Inactive content" } }` to make the element and its contents non-interactive.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.6>

### RSX builders and HTML element names
Version boundary: Changed in 0.8.0-alpha.2

`rsx!` expands to a const builder API that you can call directly. HTML elements are trait-based, and `dioxus::html::define_elements!` defines your own elements. Element builders are ordinary Rust items outside the old `dioxus_elements` namespace, so qualify names that collide with local items. For a crate with a `main` function, use `rsx! { html::main {} }`.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.2>

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

### CSS properties as RSX attributes
Version boundary: unversioned, documented as of 2026-12-20

Set individual inline CSS properties with snake-case RSX attributes, as in `rsx! { div { font_size: "18px", background_color: "blue" } }`. Their values can be Rust expressions.

Source: dioxus-docsite-0.7-essentials-ui.md

### Precedence of spread attributes
Version boundary: unversioned, documented as of 2026-12-20

When an element spreads multiple attribute lists, later lists take precedence for duplicate ordinary attributes. For example, in `rsx! { button { ..base, ..overrides, "Save" } }`, an `id` in `overrides` takes precedence over an `id` in `base`.

Source: dioxus-docsite-0.7-essentials-ui.md

### Building and spreading component props
Version boundary: unversioned, documented as of 2026-12-20

Build props outside RSX with the builder generated by `#[derive(Props)]`. Pass the result with `..props` and place explicit field overrides before the spread.

```rust
let props = CardProps::builder().title("Default".to_string()).build();
rsx! { Card { title: "Chapter 1".to_string(), ..props } }
```

Source: dioxus-docsite-0.7-essentials-ui.md

### Required optional props
Version boundary: unversioned, documented as of 2026-12-20

A prop of type `Option<T>` defaults to `None` when omitted. Annotate it with `#[props(!optional)]` to require callers to supply the prop, as in `#[props(!optional)] label: Option<String>`.

Source: dioxus-docsite-0.7-essentials-ui.md

### Web Components in RSX
Version boundary: unversioned, documented as of 2026-12-20

RSX renders a dashed tag as an untyped Web Component. Quote each attribute name, as in `rsx! { my-web-component { "name": "Ada", "age": 37 } }`.

Source: dioxus-docsite-0.7-essentials-ui.md

## Browser APIs and web templates

### Typed values from JavaScript evaluation
Version boundary: Changed in 0.6

Choose the Rust type when receiving a value from an evaluation, for example `let message = eval.recv::<String>().await?;`.

Source: <https://dioxuslabs.com/blog/release-060#smaller-changes>

### Fonts in development templates
Version boundary: Changed in 0.8.0-alpha.1

Development templates avoid Google Fonts.

Source: <https://github.com/DioxusLabs/dioxus/releases/tag/v0.8.0-alpha.1>

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

### Custom web index template
Version boundary: unversioned, documented as of 2026-12-20

A custom web `index.html` must include `<div id="main"></div>` as the app mount point. Hot reload still works with a custom template.

Source: dioxus-docsite-0.7-guides-platforms.md

### Regenerating the web index on rebuild
Version boundary: unversioned, documented as of 2026-12-20

Set `reload_html = true` under `[web.watcher]` to regenerate `index.html` every time the application rebuilds.

Source: dioxus-docsite-0.7-guides-tools-utilities.md
