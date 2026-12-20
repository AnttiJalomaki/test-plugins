---
name: react-knowledge-patch
description: "React"
---

# React Knowledge Patch

Load this skill when migrating React code, configuring React tooling, or checking when a behavior changed.

## References

- [React 19 Migration and Compatibility](references/react-19-migration.md). Render containers, custom renderers, refs, forms, and DOM compatibility.
- [React Server Components Security](references/security.md). Affected deployments and upgrades by framework or integration.
- [Server Rendering and Cache Lifetimes](references/server-rendering.md). Prerendering, streaming, hydration, resource loading, and Server Components.
- [Activity and Effect Events](references/activity-and-effects.md). Hidden Activity boundaries, Effect Events, and Strict Mode.
- [View Transitions](references/view-transitions.md). Release availability, boundary placement, animations, and router integration.
- [Compiler and Hooks Lint](references/compiler-and-lint.md). Hooks ESLint presets, compiler setup, and version pins.
- [Tooling and Platforms](references/tooling-and-platforms.md). Chrome DevTools, Bun, and React Native.
- [Legacy React Compatibility](references/legacy-compatibility.md). Earlier React APIs, packages, renderers, and JSX tools.

## Breaking changes and deprecations

- [Legacy static Node stream renderer](references/server-rendering.md#legacy-static-node-stream-renderer) and [HTML comment containers](references/react-19-migration.md#html-comment-containers)
- [Production `act` export](references/react-19-migration.md#production-act-export)
- [Custom renderer `prepareUpdate` hook](references/react-19-migration.md#custom-renderer-prepareupdate-hook) and [Custom renderer container signatures](references/react-19-migration.md#custom-renderer-container-signatures)
- [Unbundled Webpack entry points](references/server-rendering.md#unbundled-webpack-entry-points)
- [React Hooks ESLint preset for legacy config](references/compiler-and-lint.md#react-hooks-eslint-preset-for-legacy-config)
- [Legacy removals and deprecations](references/legacy-compatibility.md#removals-and-deprecations)

## Common workflows

- [Upgrade a React Server Components deployment](references/security.md#framework-and-integration-upgrades)
- [Generate a static HTML stream](references/server-rendering.md#static-html-streams-wait-for-data) or [resume a partial prerender](references/server-rendering.md#resume-a-partial-prerender)
- [Render a client context provider in a Server Component](references/server-rendering.md#client-context-providers-in-server-components) and [use the exported context object directly](references/server-rendering.md#render-an-exported-context-object-directly)
- [Work with hidden Activity boundaries](references/activity-and-effects.md#hidden-activity-boundaries) and [check Effect Event scope and identity](references/activity-and-effects.md#effect-event-scope-and-identity)
- [Check View Transition availability](references/view-transitions.md#stable-view-transition-apis), then [place boundaries](references/view-transitions.md#view-transition-boundary-placement) and [configure classes and types](references/view-transitions.md#view-transition-classes-and-types)
- [Configure Hooks ESLint](references/compiler-and-lint.md#hooks-eslint-configuration) and [set up or upgrade React Compiler](references/compiler-and-lint.md#compiler-behavior-setup-and-upgrades)
