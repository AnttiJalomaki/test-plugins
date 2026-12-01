# Migration, JSX, and DOM APIs

## Migration and package resolution

### APIs removed in Solid 2

Source batch: `2026-11-solid-js-release-notes`.

Solid 2 removes `createResource`, `batch`, `startTransition`, `on`, `produce`, `createComputed`, and `createMutable`. Update imports and call sites when migrating from 1.x.

### Solid 2 scaffolding and the Solid 1 npm tag

Run `npm create solid@latest` to scaffold a Solid 2 project. Use `npm install solid-js@v1-latest` to stay on the Solid 1 release line.

### Removal of the package browser field

Solid 1.9.0.

Solid removed the legacy `browser` field from its package metadata. Bundlers that rely on that field may need an upgrade to resolve the client build through package export conditions.

### Client-only exports on the server

Solid 1.9.0.

The server build of `solid-js/web` now exports client-only helpers, so shared modules can import them during an SSR build. Calling those helpers on the server throws.

### The solid package export condition

Library authors can expose JSX source to Solid-aware resolvers through the `solid` export condition. Place it ahead of the browser or default build so the consumer's compiler can compile the source for its render target.

```json
{
  "exports": {
    ".": {
      "solid": "./src/index.jsx",
      "default": "./dist/index.js"
    }
  }
}
```

## JSX validation, control flow, and types

### Build-time JSX validation

Solid 1.9.0.

Solid's JSX compiler detects more invalid HTML nesting at build time, including an anchor nested anywhere inside another anchor. Browsers restructure that markup when they parse it.

### Narrowed accessors in non-keyed control flow

In Solid 1.7, non-keyed `<Show>` and `<Match>` callbacks receive a narrowed accessor. It throws if called after the condition becomes falsy, so deferred callbacks that can outlive the branch should read the original signal.

```tsx
<Show when={user()}>
  {presentUser => <span>{presentUser().name}</span>}
</Show>
```

### Callable children in TypeScript

Solid 1.7 moved callable children out of `JSX.Element`. Call an accessor in JSX with `{count()}` and give render props an explicit function type such as `children: (item: Item) => JSX.Element`.

### Types for namespaced JSX bindings

Augment `solid-js`'s JSX namespace to type custom `use:`, `prop:`, `attr:`, and `on:` bindings.

```ts
import "solid-js";

declare module "solid-js" {
  namespace JSX {
    interface Directives { highlight: boolean }
    interface ExplicitProperties { items: string[] }
    interface ExplicitAttributes { theme: string }
    interface CustomEvents { "item-select": CustomEvent<string> }
  }
}
```

## DOM bindings and spread behavior

### Customized built-in elements

Solid 1.9.0.

Solid applies its custom-element handling to built-in tags with an `is` attribute. For example, render a registered customized button with `<button is="fancy-button">Save</button>`.

### Boolean attributes with `bool:`

Solid 1.9.0.

Use `bool:` to force boolean attribute semantics. A truthy value sets the attribute to the empty string, and a falsy value removes it.

```tsx
<my-element bool:enable={isEnabled()} />
```

### Attribute and property prefixes in spreads

Solid 1.7 supports `attr:` and `prop:` keys in JSX spreads on DOM elements.

```tsx
<my-element {...{ "attr:theme": "dark", "prop:items": items() }} />
```

### Reactive spread precedence on DOM elements

Solid 1.6 merges native JSX props in order, including when a spread source changes shape or is replaced. An earlier binding can take effect again when the later spread drops its key.

```tsx
const [attrs, setAttrs] = createSignal<{ title?: string }>({ title: "Override" });
const element = <div title="Default" {...attrs()} />;
setAttrs({}); // The title returns to "Default".
```

### Spreads on platforms without Proxy

Solid 1.6 can spread stable plain props objects on platforms without `Proxy`. Stores and spreads whose source object can be replaced, such as `{...getProps()}`, still require `Proxy`.

### Initial select state

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

A static `<select value="b">` sets the live value and selects the matching option. When a reactive `multiple` starts true, it restores the options marked as selected, and later toggles preserve live selection as with the DOM attribute.

### Primitive and object class values

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Dynamic numbers in `class` stringify on both server and client, and standalone booleans in class arrays are ignored. When an object-valued binding re-evaluates, it can pick up changes to the same object.

### Inherited spread and style properties

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Client-side JSX spreads and style objects use own properties, matching SSR. This also applies to `children` and `ref` supplied through a spread.

### Dynamic SVG tags

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

`Dynamic` resolves ambiguous tags such as `a` and `title` against their insertion parent. They are SVG elements inside SVG content and HTML elements inside `foreignObject`.

## Event listeners and event types

### Listener objects for non-delegated events

Solid 1.9.0.

With `on:`, pass an object that defines `handleEvent` and listener options such as `once`, `passive`, or `capture`. Use `capture: true` in place of the deprecated `oncapture:` directive.

```tsx
<button on:click={{
  handleEvent(event) {
    console.log(event.type);
  },
  capture: true,
  once: true,
}}>
  Save
</button>
```

### Input and focus event targets

Solid 1.7 narrows `event.target` to the input, textarea, or select element for `onInput`, `onChange`, `onBlur`, `onFocus`, `onFocusIn`, and `onFocusOut` handlers attached to those elements.

### Event listener objects and bound tuples

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Delegated events can dispatch to an `EventListenerObject` through its `handleEvent` method. Non-delegated events leave bound handler tuples intact so the same tuple can be reused.

## DOM bindings during hydration

### Form edits made before hydration

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Hydratable compiled bindings such as `value` and `checked` preserve user edits during the initial DOM claim.

### Detached JSX during hydration

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Eagerly created JSX with no server-rendered counterpart, such as a subtree held behind an initially false `<Show>`, initializes its dynamic children as a client render. The subtree is ready when it is revealed.

## Custom renderers and template frontends

### Combining DOM and custom renderers

Solid 1.4's Babel transform supports `generate: "dynamic"` and an ordered `renderers` list. Assign tag names to each renderer to keep the optimized DOM transform for HTML and SVG alongside a custom runtime.

```js
import { HTMLElements, SVGElements } from "solid-js/web";

const solidConfig = {
  moduleName: "solid-js/web",
  generate: "dynamic",
  renderers: [
    { name: "dom", moduleName: "solid-js/web", elements: [...HTMLElements, ...SVGElements] },
    { name: "universal", moduleName: "solid-three", elements: [] },
  ],
};
```

### Hyperscript JSX runtime

Solid 1.4 supports the automatic JSX transform with `solid-js/h`. Wrap reactive expressions in functions with this runtime. Calls to `h(...)` return factories that Solid's `render` evaluates automatically, so call the factory yourself when inserting its element directly into the DOM.

```json
{
  "compilerOptions": { "jsx": "react-jsx", "jsxImportSource": "solid-js/h" }
}
```

### Spreads in tagged HTML templates

Solid 1.2's `solid-js/html` tag accepts spreads on elements and components with `...${props}`.

```js
import html from "solid-js/html";

const view = html`<div ...${{ id: "details" }}>Details</div>`;
```

### Experimental TSRX frontend

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Set `syntax` to `"auto"` to select TSRX for `.tsrx` files, or choose `"jsx"` or `"tsrx"` explicitly. Babel needs the optional `@tsrx/core` peer dependency for TSRX, and the native compiler enables its `tsrx` Cargo feature by default.

```json
{
  "plugins": [["@solidjs/babel-plugin", { "syntax": "auto" }]]
}
```

TSRX supports `@if`/`@else`, `@for`/`@empty`, `@switch`/`@case`, `@try`/`@catch`/`@pending`, and `@{}` statement containers. RC.6 supports statement containers in expression positions in the native compiler.

### TSRX lazy bindings

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Solid rejects authored `&{}` and `&[]` lazy destructuring in both frontends. Keyed loops and catch clauses can still generate deferred bindings, and an indexed loop with no explicit key uses Solid’s non-keyed callback shape.

### Scoped styles in TSRX

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Both frontends support compile-time style scoping, CSS sidecar output, style class maps, and style refs.

### TSRX type checking in editors

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

The native compiler exposes a typecheck projection with exact authored-to-generated ranges, style metadata, and embedded CSS and script regions. The projection can recover common incomplete edits while compilation still requires valid source.

### Naming renderer-owned effects

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Custom renderers can pass a trailing `RendererEffectOptions` object such as `{ name: "chart labels" }` to `effect`, `insert`, or `spread` for dev attribution. A name supplied to `spread` applies to child insertion and its internal ref and prop effects.

## Development reloads

### Refreshing document-shell modules

> **Prerelease (`solidjs-solid-releases-current`):** This guidance may change before stable release.

Editing a module that renders `<html>`, `<head>`, or `<body>` triggers a full page reload and a fresh server render through the `@refresh reload` path.
