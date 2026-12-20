---
name: react-knowledge-patch
description: Version-specific React migration, rendering, security, and tooling guidance.
---

# React Knowledge Patch

Load this skill when upgrading React or checking how a React API behaves in a specific release.

## Reference files

- [Activity and Effect Events](references/activity-and-effects.md)
- [Compiler and Hooks Lint](references/compiler-and-lint.md)
- [React 19 Migration and Compatibility](references/react-19-migration.md)
- [React Server Components Security](references/security.md)
- [Server Rendering and Cache Lifetimes](references/server-rendering.md)
- [Tooling and Platforms](references/tooling-and-platforms.md)
- [View Transitions](references/view-transitions.md)

## Breaking changes and deprecations

- [HTML comment containers and the production `act` export](references/react-19-migration.md#render-containers-and-testing)
- [Custom renderer hooks and container signatures](references/tooling-and-platforms.md#custom-renderers-and-profiling)
- [Legacy static Node stream renderer](references/server-rendering.md#legacy-static-node-stream-renderer)
- [Unbundled Webpack entry points](references/server-rendering.md#unbundled-webpack-entry-points)
- [Older React DOM and component compatibility](references/react-19-migration.md#older-react-dom-and-component-compatibility)
- [Legacy JSX tools and package distribution](references/tooling-and-platforms.md#legacy-jsx-tools-and-package-distribution)

## Common workflows

- [Upgrade a React Server Components integration](references/security.md#upgrades-by-integration)
- [Stream HTML or resume a partial prerender](references/server-rendering.md#streaming-and-prerendering)
- [Manage resources and response headers](references/server-rendering.md#resources-and-response-headers)
- [Cancel work when the render cache expires](references/server-rendering.md#cancel-work-when-the-render-cache-expires)
- [Render and hydrate content with Activity](references/activity-and-effects.md#activity-and-hydration)
- [Use Effect Events](references/activity-and-effects.md#effect-event-scope-and-identity)
- [Check View Transition availability and activation](references/view-transitions.md#availability-and-activation)
- [Configure React Hooks lint](references/compiler-and-lint.md#hooks-lint-configuration)
- [Set up or upgrade React Compiler](references/compiler-and-lint.md#compiler-setup-and-upgrades)
