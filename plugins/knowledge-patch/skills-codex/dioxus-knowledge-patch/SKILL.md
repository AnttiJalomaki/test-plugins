---
name: dioxus-knowledge-patch
description: "Dioxus"
---

# Dioxus knowledge patch

## Reference index

- [Assets, Styling, RSX, and UI Escape Hatches](references/assets-styling-ui.md)
- [CLI, Platforms, Bundling, and Tooling](references/cli-platforms-bundling.md)
- [Components, Reactivity, Events, and Hooks](references/components-reactivity.md)
- [Ecosystem SDK and Styled Components](references/ecosystem-sdk-components.md)
- [Fullstack, Server Functions, Routing, and Navigation](references/fullstack-routing.md)
- [Migration Notes and Edge Cases](references/migration-edge-cases.md)
- [Renderers, Testing, Hot-Patching, and Internals](references/renderers-testing-internals.md)

## Breaking changes and deprecations

- **0.5** · [Replacing Fermi atoms](references/components-reactivity.md#replacing-fermi-atoms). **0.5.0** · [Runtime calls and owned elements](references/components-reactivity.md#runtime-calls-and-owned-elements).
- **0.6** · [Stable cross-platform assets](references/assets-styling-ui.md#stable-cross-platform-assets), [Fallible components and event handlers](references/components-reactivity.md#fallible-components-and-event-handlers), and [Synchronous default prevention](references/components-reactivity.md#synchronous-default-prevention).
- **0.7.0** · [Read-only signal type](references/components-reactivity.md#read-only-signal-type), [Scheduler functions leave the prelude](references/migration-edge-cases.md#scheduler-functions-leave-the-prelude), and [Default prevention in asynchronous handlers](references/components-reactivity.md#default-prevention-in-asynchronous-handlers).
- **0.7** · [Replacement for `dioxus-lib`](references/migration-edge-cases.md#replacement-for-dioxus-lib), [Explicit imports for prelude items](references/migration-edge-cases.md#explicit-imports-for-prelude-items), [Default form submission](references/components-reactivity.md#default-form-submission), and [JSON server-function arguments](references/fullstack-routing.md#json-server-function-arguments).
- **0.8.0-alpha.0** · [Non-exhaustive component props](references/components-reactivity.md#non-exhaustive-component-props) and [Custom linker on Windows](references/cli-platforms-bundling.md#custom-linker-on-windows). **0.8.0-alpha.1** · [Dioxus 0.7 asset fallback](references/assets-styling-ui.md#dioxus-07-asset-fallback).
- **0.8.0-alpha.2** · [RSX builders and HTML element names](references/assets-styling-ui.md#rsx-builders-and-html-element-names). **0.8.0-alpha.3** · [Named keyboard keys](references/components-reactivity.md#named-keyboard-keys) and [Linux desktop libxdo dependency](references/cli-platforms-bundling.md#linux-desktop-libxdo-dependency).
- **0.8.0-alpha.4** · [VirtualDOM crate and import names](references/migration-edge-cases.md#virtualdom-crate-and-import-names), [Removal of `dioxus-base-types`](references/migration-edge-cases.md#removal-of-dioxus-base-types), and [Router dependency and streaming feature](references/fullstack-routing.md#router-dependency-and-streaming-feature).
- [TUI renderer deprecation](references/renderers-testing-internals.md#tui-renderer-deprecation) and [LiveView support status](references/renderers-testing-internals.md#liveview-support-status).

## Common workflows

- [Creating and configuring projects](references/cli-platforms-bundling.md#creating-and-configuring-projects), [Serving, logging, and debugging](references/cli-platforms-bundling.md#serving-logging-and-debugging), and [Packaging and signing desktop apps](references/cli-platforms-bundling.md#packaging-and-signing-desktop-apps).
- [Runtime, hooks, and context](references/components-reactivity.md#runtime-hooks-and-context), [Signals and reactive reads](references/components-reactivity.md#signals-and-reactive-reads), and [Stores and lenses](references/components-reactivity.md#stores-and-lenses).
- [Declaring, bundling, and reading assets](references/assets-styling-ui.md#declaring-bundling-and-reading-assets), [Stylesheets, Tailwind, and the document head](references/assets-styling-ui.md#stylesheets-tailwind-and-the-document-head), and [RSX syntax, attributes, and props](references/assets-styling-ui.md#rsx-syntax-attributes-and-props).
- [Serving, building, and configuring clients](references/fullstack-routing.md#serving-building-and-configuring-clients), [Registering endpoints and handling requests](references/fullstack-routing.md#registering-endpoints-and-handling-requests), and [Defining and matching routes](references/fullstack-routing.md#defining-and-matching-routes).
- [Installing and updating styled components](references/ecosystem-sdk-components.md#installing-and-updating-styled-components) and [Testing apps and contributing to Dioxus](references/renderers-testing-internals.md#testing-apps-and-contributing-to-dioxus).
