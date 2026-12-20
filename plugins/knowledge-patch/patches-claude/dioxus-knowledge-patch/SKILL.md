---
name: dioxus-knowledge-patch
description: Use when building, upgrading, or troubleshooting Dioxus apps in Rust, including framework APIs, CLI and platform builds, assets, Fullstack, and routing.
---

# Dioxus knowledge patch

## References

- [Assets, Styling, RSX, and UI Escape Hatches](references/assets-styling-ui.md)
- [CLI, Platforms, Bundling, and Tooling](references/cli-platforms-bundling.md)
- [Components, Reactivity, Events, and Hooks](references/components-reactivity.md)
- [Ecosystem SDK and Styled Components](references/ecosystem-sdk-components.md)
- [Fullstack, Server Functions, Routing, and WASM-Aware Navigation](references/fullstack-routing.md)
- [Migration Notes and Edge Cases](references/migration-edge-cases.md)
- [Renderers, Testing, Hot-Patching, and Internals](references/renderers-testing-internals.md)

## Breaking changes and deprecations

### Replacement for `dioxus-lib`
Version boundary: Removed in 0.7

Depend on `dioxus` with the `lib` feature and change `dioxus_lib` imports to `dioxus`.

```toml
[dependencies]
dioxus = { version = "0.7", default-features = false, features = ["lib"] }
```

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Scheduler functions leave the prelude
Version boundary: Removed in 0.7.0

Import `schedule_update` and `schedule_update_any` explicitly. Dioxus removed both functions from the prelude.

Source: dioxus-0.7.0.md

### Explicit imports for prelude items
Version boundary: Removed in 0.7

Import `Runtime`, `queue_effect`, and `provide_root_context` explicitly. Code targeting the initial 0.7 release also needs an explicit `use_drop` import.

Source: <https://dioxuslabs.com/learn/0.7/migration/to_07/>

### Read-only signal type
Version boundary: Deprecated in 0.7.0

Replace `ReadOnlySignal<T>` with `ReadSignal<T>` for read-only signal props. `ReadSignal` defaults to unsynchronized storage.

Source: dioxus-0.7.0.md

### TUI renderer deprecation
Version boundary: unversioned, documented as of 2026-12-20

The TUI renderer is deprecated and may be revisited once Blitz is more stable.

Source: dioxus-docsite-0.7-beyond.md

### Other migration rules

- [Upgrading component and event code](references/migration-edge-cases.md#upgrading-component-and-event-code)
- [Updating asset and fullstack APIs](references/migration-edge-cases.md#updating-asset-and-fullstack-apis)
- [Updating dependencies and re-exports](references/migration-edge-cases.md#updating-dependencies-and-re-exports)
- [0.8.0-alpha.0 migration rules](references/migration-edge-cases.md#prerelease-080-alpha0)
- [0.8.0-alpha.1 migration rules](references/migration-edge-cases.md#prerelease-080-alpha1)
- [0.8.0-alpha.2 migration rules](references/migration-edge-cases.md#prerelease-080-alpha2)
- [0.8.0-alpha.3 migration rules](references/migration-edge-cases.md#prerelease-080-alpha3)
- [0.8.0-alpha.4 migration rules](references/migration-edge-cases.md#prerelease-080-alpha4)

## Common workflows

- [Install the CLI and scaffold a project](references/cli-platforms-bundling.md#installing-the-cli-and-scaffolding-projects)
- [Select a target and serve an app](references/cli-platforms-bundling.md#selecting-platform-targets-and-serving-apps)
- [Bundle and sign an app](references/cli-platforms-bundling.md#application-bundles-and-signing)
- [Manage state with signals and stores](references/components-reactivity.md#signals-context-and-memos)
- [Work with reactive store fields and lenses](references/components-reactivity.md#reactive-stores-and-lenses)
- [Set up Fullstack and configure native clients](references/fullstack-routing.md#fullstack-setup-and-native-clients)
- [Define server functions, routes, and middleware](references/fullstack-routing.md#server-functions-axum-routes-and-middleware)
- [Render on the server or generate a static site](references/fullstack-routing.md#server-rendering-hydration-and-static-generation)
- [Configure client routes and links](references/fullstack-routing.md#routes-links-and-navigation)
- [Declare and read bundled assets](references/assets-styling-ui.md#asset-declarations-optimization-and-runtime-access)
- [Configure CSS, Tailwind, and document head elements](references/assets-styling-ui.md#stylesheets-tailwind-and-document-head)
- [Use hot reloading and Rust hot-patching](references/renderers-testing-internals.md#hot-reloading-and-rust-hot-patching)
- [Test components and hooks](references/renderers-testing-internals.md#testing-and-contributing)
- [Install styled components and their theme](references/ecosystem-sdk-components.md#styled-component-setup)
