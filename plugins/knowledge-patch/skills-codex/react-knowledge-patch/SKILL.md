---
name: react-knowledge-patch
description: "React"
---

# React Knowledge Patch

## Reference index

- [React Server Components Security](references/security.md)
- [React 19 Migration and Compatibility](references/react-19-migration.md)
- [Server Rendering and Cache Lifetimes](references/server-rendering.md)
- [Activity and Effect Events](references/activity-and-effects.md)
- [View Transitions](references/view-transitions.md)
- [Compiler and Hooks Lint](references/compiler-and-lint.md)
- [Tooling and Platforms](references/tooling-and-platforms.md)

## Breaking changes and deprecations

- [Unbundled Webpack entry points](references/tooling-and-platforms.md#unbundled-webpack-entry-points)
- [HTML comment containers](references/react-19-migration.md#html-comment-containers) and [custom renderer `prepareUpdate` hook](references/react-19-migration.md#custom-renderer-prepareupdate-hook)
- [Production `act` export](references/react-19-migration.md#production-act-export)
- [Legacy static Node stream renderer](references/server-rendering.md#legacy-static-node-stream-renderer)
- [Bower releases](references/tooling-and-platforms.md#bower-releases) and [CommonJS add-on entry point](references/tooling-and-platforms.md#commonjs-add-on-entry-point)
- [Compatibility with compiled `React.__spread` calls](references/react-19-migration.md#compatibility-with-compiled-react__spread-calls) and [plain objects as children](references/react-19-migration.md#plain-objects-as-children)
- [Migration from the original JSX tools](references/tooling-and-platforms.md#migration-from-the-original-jsx-tools)

## Common workflows

- Check the [Server Components advisory and affected deployments](references/security.md#advisory-and-affected-deployments) and [upgrade affected packages](references/security.md#upgrade-affected-packages).
- Check changes to [refs and IDs](references/react-19-migration.md#refs-and-ids), [DOM compatibility](references/react-19-migration.md#dom-compatibility), and [forms and DOM events](references/react-19-migration.md#forms-and-dom-events).
- Find [prerendering and streaming APIs](references/server-rendering.md#rendering-apis-and-streams), [hydration behavior](references/server-rendering.md#suspense-and-hydration), and [Server Components and Server Actions guidance](references/server-rendering.md#server-components-and-server-actions).
- Work with [hidden Activity content](references/activity-and-effects.md#hidden-content-and-server-rendering) and [Effect Events](references/activity-and-effects.md#effect-events-and-strict-mode).
- Check [stable View Transition APIs](references/view-transitions.md#stable-apis) alongside [Canary and Experimental guidance](references/view-transitions.md#canary-and-experimental-guidance).
- [Configure the Hooks ESLint plugin](references/compiler-and-lint.md#configure-the-hooks-eslint-plugin) and [adopt or upgrade React Compiler](references/compiler-and-lint.md#adopt-and-upgrade-react-compiler).
