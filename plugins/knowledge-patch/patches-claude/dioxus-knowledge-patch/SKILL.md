---
name: dioxus-knowledge-patch
description: Load when building, upgrading, or troubleshooting Rust applications with Dioxus. Covers release-specific APIs, CLI behavior, and development workflows.
---

# Dioxus knowledge patch

## Reference index

- [Assets, Styling, RSX, and UI Escape Hatches](references/assets-styling-ui.md)
- [CLI, Platforms, Bundling, and Tooling](references/cli-platforms-bundling.md)
- [Components, Reactivity, Events, and Hooks](references/components-reactivity.md)
- [Ecosystem SDK and Styled Components](references/ecosystem-sdk-components.md)
- [Fullstack, Server Functions, Routing, and WASM-Aware Navigation](references/fullstack-routing.md)
- [Migration Notes and Edge Cases](references/migration-edge-cases.md)
- [Renderers, Testing, Hot-Patching, and Internals](references/renderers-testing-internals.md)

## Breaking changes and deprecations

- 0.5 · [Replacing Fermi atoms](references/components-reactivity.md#replacing-fermi-atoms)
- 0.5.0 · [Runtime calls and owned elements](references/components-reactivity.md#runtime-calls-and-owned-elements)
- 0.7 · [Replacement for `dioxus-lib`](references/migration-edge-cases.md#replacement-for-dioxus-lib) · [Explicit imports for prelude items](references/migration-edge-cases.md#explicit-imports-for-prelude-items) · [Default form submission](references/components-reactivity.md#default-form-submission) · [Manganis asset options](references/assets-styling-ui.md#manganis-asset-options) · [Dioxus server-function error type](references/fullstack-routing.md#dioxus-server-function-error-type) · [JSON server-function arguments](references/fullstack-routing.md#json-server-function-arguments)
- 0.7.0 · [Read-only signal type](references/components-reactivity.md#read-only-signal-type) · [Scheduler functions leave the prelude](references/migration-edge-cases.md#scheduler-functions-leave-the-prelude) · [Asynchronous desktop window creation](references/cli-platforms-bundling.md#asynchronous-desktop-window-creation) · [Default prevention in asynchronous handlers](references/components-reactivity.md#default-prevention-in-asynchronous-handlers)
- Renderer status · [TUI renderer deprecation](references/renderers-testing-internals.md#tui-renderer-deprecation) · [LiveView support status](references/renderers-testing-internals.md#liveview-support-status)

### Prerelease changes

- 0.8.0-alpha.0 · [Installing the CLI from source](references/cli-platforms-bundling.md#installing-the-cli-from-source) · [Rust edition](references/migration-edge-cases.md#rust-edition) · [Rust hot-patching default](references/renderers-testing-internals.md#rust-hot-patching-default) · [Non-exhaustive component props](references/components-reactivity.md#non-exhaustive-component-props) · [Visibility in store derives](references/components-reactivity.md#visibility-in-store-derives) · [Custom linker on Windows](references/cli-platforms-bundling.md#custom-linker-on-windows)
- 0.8.0-alpha.1 · [Installing the CLI without `--locked`](references/cli-platforms-bundling.md#installing-the-cli-without---locked) · [Dioxus 0.7 asset fallback](references/assets-styling-ui.md#dioxus-07-asset-fallback)
- 0.8.0-alpha.2 · [RSX builders and HTML element names](references/assets-styling-ui.md#rsx-builders-and-html-element-names) · [Comment markers in rendered HTML](references/fullstack-routing.md#comment-markers-in-rendered-html) · [Linux desktop editing menu items](references/cli-platforms-bundling.md#linux-desktop-editing-menu-items)
- 0.8.0-alpha.3 · [Named keyboard keys](references/components-reactivity.md#named-keyboard-keys) · [Attribute mutations in custom renderers](references/renderers-testing-internals.md#attribute-mutations-in-custom-renderers) · [Linux desktop libxdo dependency](references/cli-platforms-bundling.md#linux-desktop-libxdo-dependency) · [Using components from the 0.8 branch](references/ecosystem-sdk-components.md#using-components-from-the-08-branch)
- 0.8.0-alpha.4 · [Renderer-independent `dioxus-core` crate](references/migration-edge-cases.md#renderer-independent-dioxus-core-crate) · [VirtualDOM crate and import names](references/migration-edge-cases.md#virtualdom-crate-and-import-names) · [Const vector and CLI wire-format crate names](references/migration-edge-cases.md#const-vector-and-cli-wire-format-crate-names) · [Removal of `dioxus-base-types`](references/migration-edge-cases.md#removal-of-dioxus-base-types) · [Router dependency and streaming feature](references/migration-edge-cases.md#router-dependency-and-streaming-feature) · [Timer crate and imports](references/ecosystem-sdk-components.md#timer-crate-and-imports)

## Common workflows

- [Install the CLI and scaffold a project](references/cli-platforms-bundling.md#cli-installation-and-project-templates) · [Serve a project](references/cli-platforms-bundling.md#serving-and-development-configuration)
- [Share state with signals and context](references/components-reactivity.md#signals-and-context) · [Use stores and lenses](references/components-reactivity.md#stores-and-lenses)
- [Declare assets](references/assets-styling-ui.md#asset-declaration-and-migration) · [Work with CSS and Tailwind](references/assets-styling-ui.md#css-tailwind-and-reloads)
- [Build for fullstack and native clients](references/fullstack-routing.md#fullstack-builds-and-native-clients) · [Define server functions and Axum routes](references/fullstack-routing.md#server-functions-axum-routes-and-extractors) · [Configure routing](references/fullstack-routing.md#router-setup-and-route-matching)
- [Generate a static site](references/fullstack-routing.md#static-site-generation) · [Deploy a web build](references/cli-platforms-bundling.md#web-deployment) · [Bundle and distribute an app](references/cli-platforms-bundling.md#distribution-and-bundle-settings)
- [Install styled components](references/ecosystem-sdk-components.md#component-installation-and-registry) · [Use the SDK](references/ecosystem-sdk-components.md#sdk-crates-and-platform-services)
- [Use hot reloading and Rust hot-patching](references/renderers-testing-internals.md#rsx-hot-reloading-and-rust-hot-patching) · [Compare RSX in tests](references/renderers-testing-internals.md#comparing-rsx-in-component-tests) · [Test hooks through a VirtualDom](references/renderers-testing-internals.md#driving-hook-tests-through-a-virtualdom)
