---
name: react-knowledge-patch
description: Use for React version-specific migrations, React Server Components security upgrades, rendering and hydration, Activity and Effects, View Transitions, and Compiler and Hooks lint configuration.
---

# React Knowledge Patch

## Reference index

- [React 19 Migration and Compatibility](references/react-19-migration.md)
- [React Server Components Security](references/security.md)
- [Server Rendering and Cache Lifetimes](references/server-rendering.md)
- [Activity and Effect Events](references/activity-and-effects.md)
- [View Transitions](references/view-transitions.md)
- [Compiler and Hooks Lint](references/compiler-and-lint.md)
- [Tooling and Platforms](references/tooling-and-platforms.md)
- [Legacy React Compatibility](references/legacy-react.md)

## Breaking changes and deprecations

- [HTML comment containers](references/react-19-migration.md#html-comment-containers) and [production `act` export](references/react-19-migration.md#production-act-export)
- [Custom renderer `prepareUpdate` hook](references/react-19-migration.md#custom-renderer-prepareupdate-hook) and [container signatures](references/react-19-migration.md#custom-renderer-container-signatures)
- [Legacy static Node stream renderer](references/server-rendering.md#legacy-static-node-stream-renderer) and [unbundled Webpack entry points](references/server-rendering.md#unbundled-webpack-entry-points)
- [Legacy React removals and deprecations](references/legacy-react.md#removals-and-deprecations)

## Common workflows

- Check [affected Server Components deployments](references/security.md#affected-server-components-deployments) and find [upgrade instructions by integration](references/security.md#upgrades-by-integration).
- [Prerender and stream HTML](references/server-rendering.md#prerendering-and-streaming), check [Suspense and hydration behavior](references/server-rendering.md#suspense-and-hydration), and [cancel work when the render cache expires](references/server-rendering.md#cancel-work-when-the-render-cache-expires).
- [Render an exported context object directly](references/server-rendering.md#render-an-exported-context-object-directly).
- Check [hidden Activity behavior](references/activity-and-effects.md#hidden-activities) and [Effect Event scope and identity](references/activity-and-effects.md#effect-event-scope-and-identity).
- Check [View Transition availability and activation](references/view-transitions.md#availability-and-activation) and [place and animate boundaries](references/view-transitions.md#boundaries-and-animation).
- [Configure Hooks ESLint](references/compiler-and-lint.md#hooks-eslint-configuration) and check [compiler upgrade guidance](references/compiler-and-lint.md#compiler-upgrades-and-configuration).
