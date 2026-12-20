# Assets, Styling, RSX, and UI Escape Hatches

## Bundled assets and runtime access

### Manganis asset discovery

(0.5)

The separate beta `manganis` crate provides `mg!` to mark assets for the CLI to discover, bundle, and optimize.

### Bundled assets in apps and dependencies

(0.6)

Migrate `mg!` references to `asset!`, for example `img { src: asset!("/assets/logo.png") }`. Assets registered by a dependency ship with the application on web and native targets, and the bundler hashes image filenames and processes CSS for minification and deduplication.

### Computed and hashless assets

(0.7.0)

Asset paths can use macros such as `asset!(concat!("/assets/", "logo.png"))`, and newer Rust toolchains support source-relative paths. Assets can also be emitted without a hash suffix when the filename must stay stable.

### Retaining unreferenced assets

DX can omit a file when the app never uses its `Asset`, including when a library exports the asset. Mark a static declaration `#[used]` to retain a file that the app loads indirectly.

```rust
#[used]
static NOTICE: Asset = asset!("/assets/notice.txt");
```

### Bundling asset directories

Pass a directory to `asset!` to bundle its contents. Append each file name to the returned `Asset`'s display path, which includes the directory's bundle hash.

```rust
let player_js = format!("{}/player.js", asset!("/assets/player"));
```

### Asset resolver feature and runtime reads

(0.7.3-update-2)

Enable the `asset` Cargo feature to use `dioxus::asset_resolver` for resolving bundled asset paths across platforms.

Use `dioxus::asset_resolver::read_asset_bytes` to fetch a bundled asset on the web or read it from a native bundle, including Android. `asset_path` gives you a filesystem path on targets that bundle assets as ordinary files, such as Windows and macOS.

### Manganis assets in WebAssembly builds

(0.7.3-update-2)

Manganis supports bundling assets from WebAssembly modules that use passive data segments.

### Generated assets

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

The asset pipeline can bundle generated files alongside checked-in assets. [Generated asset support](https://github.com/DioxusLabs/dioxus/pull/5490)

### Manganis on 32-bit Android

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

Manganis supports 32-bit Android targets in its JNI callback for asset handling. [32-bit Android asset support](https://github.com/DioxusLabs/dioxus/pull/5641)

### Asset paths in application bundles

(0.7.4)

`dx bundle` now sets asset paths correctly in generated application packages, fixing runtime asset lookups in bundles affected by the earlier path handling.

## Static public files

### Fixed-path public files

(0.7.0)

Put files such as `robots.txt` or `.well-known/security.txt` in the project-root `public/` directory. They are copied into the bundle as-is at the same relative URLs.

### Static files from a custom directory

Set `application.asset_dir` in `Dioxus.toml` to choose the directory DX copies into the build output.

```toml
[application]
asset_dir = "site-files"
```

## CSS, document head, and Tailwind

### Document head components

(0.6)

Render `dioxus::document` components such as `Title`, `Meta`, `Link`, and `Stylesheet` from the component that needs them. For example, `Stylesheet { href: asset!("/assets/main.css") }` adds the stylesheet to the document head, where fullstack SSR collects and deduplicates links.

### Document links with a shared URL

(0.7.3)

`document::Link` can render multiple links with the same `href` when their `rel` values differ. For example, the same URL can appear in both a preload link and a stylesheet link.

### Scoped CSS and CSS modules

(0.7.3)

Use scoped CSS or CSS modules to keep component styles from colliding with styles elsewhere in the app.

### CSS module selectors in RSX

Use `css_module!` to generate scoped class and ID constants, with CSS names converted to snake_case Rust identifiers. Dereferencing a selector value adds the stylesheet to the document.

```rust
use dioxus::prelude::*;
use manganis::{AssetOptions, css_module};

css_module!(Styles = "/my.module.css", AssetOptions::css_module());

fn Header() -> Element {
    rsx! { header { class: &*Styles::header, "Account" } }
}
```

### CSS module stylesheets on repeated SSR requests

> **Prerelease (`0.8.0-alpha.1`):** This guidance may change before stable release.

SSR includes CSS module stylesheets in the document head on subsequent requests as well as the first. [SSR stylesheet handling](https://github.com/DioxusLabs/dioxus/pull/5707)

### SCSS stylesheets

Pass `asset!("/assets/theme.scss")` as the `href` of `document::Stylesheet`. DX compiles it to CSS and recompiles it on edits during `dx serve`.

### CSS hot reloading

(0.5)

The CLI watches CSS files in the asset directory when they are referenced in RSX. On web, desktop, and fullstack, this also reloads the generated stylesheet when a Tailwind watcher rewrites it.

### Automatic Tailwind builds and output

(0.7.0)

Place `tailwind.css` at the project root and run `dx serve`. The CLI detects Tailwind v3 or v4 and starts its watcher automatically.

(0.7.3)

The CLI uses the file selected by `tailwind_input` to detect whether the project uses Tailwind v3 or v4.

DX writes the generated stylesheet to `assets/tailwind.css` by default. Include that file in the document head, using the configured path if you set `tailwind_output` in `Dioxus.toml`.

```rust
rsx! { document::Stylesheet { href: asset!("/assets/tailwind.css") } }
```

### Tailwind v4 with a separate watcher

In a project-root `input.css`, point Tailwind at the Rust source files so it picks up classes from RSX. Run the Tailwind CLI alongside `dx serve`.

```css
@import "tailwindcss";
@source "./src/**/*.{rs,html,css}";
```

```sh
npx @tailwindcss/cli -i ./input.css -o ./assets/tailwind.css --watch
```

### Tailwind completion in Rust

Map Rust to HTML in the Tailwind CSS editor extension and configure its class regex to recognize RSX `class` strings.

```json
{
  "tailwindCSS.experimental.classRegex": ["class: \"(.*)\""],
  "tailwindCSS.includeLanguages": {
    "rust": "html"
  }
}
```

### Styles and scripts for development builds

The `style` and `script` lists under `[web.resource]` include stylesheets and scripts in the web page. Use the same keys under `[web.resource.dev]` to include files during `dx serve` and omit them during `dx serve --release`.

```toml
[web.resource]
style = ["/site.css"]

[web.resource.dev]
script = ["/dev-tools.js"]
```

## RSX attributes and children

### RSX element builders and name resolution

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.2 moves HTML element builders out of `dioxus_elements` into ordinary Rust name resolution. Qualify an element when its name collides with an item in scope, as with `html::main` in a crate with a `main` function. [RSX element builders](https://github.com/DioxusLabs/dioxus/pull/5554)

```rust
use dioxus::{html, prelude::*};

fn app() -> Element {
    rsx! { html::main { "Home" } }
}
```

`rsx!` expands to a const builder API that you can call directly, and `dioxus::html::define_elements!` defines elements for the trait-based API. Alpha.3 adds `html` and the element exports needed by RSX to `dioxus_native::prelude`. [Const builders](https://github.com/DioxusLabs/dioxus/pull/5554) · [Native prelude exports](https://github.com/DioxusLabs/dioxus/pull/5927)

### Text children and hydration

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

Alpha.2 removes comment-node placeholders and markers from rendered and hydrated output, so children of `textarea` render correctly as text. Update DOM code or tests that expect those marker nodes. [Markerless rendering](https://github.com/DioxusLabs/dioxus/pull/5554)

### Native boolean attributes and namespaces

> **Prerelease (`2026-10-dioxus-release-notes-alpha`):** This guidance may change before stable release.

HTML attributes default to the empty namespace in alpha.2. Dioxus Native removes false boolean attributes such as `disabled: false`, so checking for attribute presence gives the expected result. [Attribute namespaces](https://github.com/DioxusLabs/dioxus/pull/5851) · [Native boolean attributes](https://github.com/DioxusLabs/dioxus/pull/5913)

### Forwarding element attributes

(0.5)

Use a `Vec<Attribute>` prop with `#[props(extends = img)]` to accept calls such as `Image { src: "/logo.png", alt: "Logo" }`. Spread the collected attributes into the target element with `..`.

```rust
#[derive(Props, Clone, PartialEq)]
struct ImageProps {
    #[props(extends = img)]
    attributes: Vec<Attribute>,
}

fn Image(props: ImageProps) -> Element {
    rsx! { img { ..props.attributes } }
}
```

### Building attribute lists with `attributes!`

The `dioxus_attributes::attributes!` macro builds a `Vec<Attribute>` from element syntax, including event handlers and quoted custom attributes, for spreading onto another RSX element.

```rust
use dioxus::prelude::*;
use dioxus_attributes::attributes;

fn Example() -> Element {
    let attrs = attributes!(button {
        class: "primary",
        "data-action": "save",
        onclick: |_| println!("clicked"),
    });
    rsx! { button { ..attrs, "Save" } }
}
```

### Attribute shorthand

(0.5)

RSX accepts bare identifiers for same-name element attributes and component props. For example, `img { class, id, src }` uses the values of those three variables.

### Signals as RSX attribute values

(0.5.0)

RSX can take a signal directly as an element attribute value, including in attribute shorthand.

```rust
use dioxus::prelude::*;

fn Card() -> Element {
    let class = use_signal(|| String::from("card"));
    rsx! { div { class, "Content" } }
}
```

### Borrowed RSX attribute values

(0.7.6)

The blanket `IntoAttributeValue` implementation for references lets you pass a borrowed value directly to an element attribute. [Reference conversion](https://github.com/DioxusLabs/dioxus/pull/5447)

```rust
let tab_index = 0_i64;
rsx! { div { tabindex: &tab_index, "Settings" } }
```

### Conditional class merging

(0.5)

Repeated `class` attributes are joined with spaces. In `div { class: "card", class: if selected { "selected" } }`, the second class is included only when `selected` is true.

### Attribute spread precedence

RSX merges spread attribute lists in order. In `button { ..defaults, ..overrides, "Save" }`, values from `overrides` win when the same attribute appears in both lists.

### Inline CSS properties

Use snake_case element attributes for individual CSS properties. For example, `div { background_color: "navy", font_size: "1rem", "Details" }` sets two inline styles.

### Global `inert` attribute

(0.7.6)

Set `inert: true` on an element to prevent interaction with it and its descendants, including keyboard focus. [Global HTML attribute](https://github.com/DioxusLabs/dioxus/pull/5476)

```rust
rsx! { section { inert: true, button { "Continue" } } }
```

### Keys in RSX fragments

(0.7.2)

Put a multi-node fragment's `key` on its first node. Keys on later nodes are ignored and now produce a warning.

```rust
rsx! {
    for id in [1, 2] {
        p { key: "{id}", "Item {id}" }
        p { "Details" }
    }
}
```

### Optional RSX child expressions

A braced child expression can yield `Option<T>` when `T` implements `IntoDynNode`. `None` renders a placeholder.

```rust
rsx! { div { {show_hint.then(|| rsx! { p { "Press Enter" } })} } }
```

### Web components in RSX

Use the dashed tag name directly for a registered web component and quote every attribute name, as in `user-badge { "user-id": 42 }`. Quoted attribute names also work for custom attributes on standard elements.

## JavaScript evaluation and bundling

### JavaScript return values from `eval`

Await `document::eval` itself to get the JavaScript function body's return value. Use `dioxus.send(value)` inside the script to emit intermediate messages.

```rust
let title = document::eval("return document.title;").await;
```

### Typed JavaScript messages

(0.6)

On the handle returned by `document::eval`, use `eval.recv::<T>().await` to receive and deserialize the next JavaScript message as `T`.

### Sending messages to evaluated JavaScript

On desktop and web, send a value from Rust with `Eval::send`. Inside the script, `await dioxus.recv()` reads that value.

```rust
let eval = document::eval("document.title = await dioxus.recv(); return document.title;");
eval.send("Settings").unwrap();
eval.await.unwrap();
```

### JavaScript module detection

(0.7.7)

DX now detects the module format of JavaScript snippets and bundles only ES modules (ESM). CommonJS, UMD, and plain scripts keep their original format. [Release notes](https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.7)
