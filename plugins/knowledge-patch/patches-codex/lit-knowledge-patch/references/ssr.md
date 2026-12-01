# Server-Side Rendering

## Renderer integration and upgrade requirements

### Migrate custom ElementRenderer implementations

SSR 4.0.0 breaks the `ElementRenderer` interface. Update custom renderers to return thunks using the new interface in place of generator methods that yield output.

### Resolve Node typings in the consuming project

Starting in SSR 4.0.0, `@types/node` is a peer dependency. Use a project version that satisfies SSR's declared peer range.

### Override renderer selection

Pass `elementRenderers` in the options to `render()` to supply custom `ElementRenderer` implementations. Define a static `matchesClass()` on a renderer to select which elements it handles, and include `LitElementRenderer` in the list if other Lit elements should keep using it.

### Configure SSR for individual LitElement subclasses

SSR 4.1.0 adds `LitElementRenderer` configuration for disabling SSR or enabling `connectedCallback()` for specific `LitElement` subclasses.

### Observe which custom elements were rendered

SSR 2.0.0 adds `RenderInfo.customElementRendered`. Pass a callback to `render(view, {customElementRendered: (tagName) => renderedTags.add(tagName)})` to collect the rendered tag names in a set named `renderedTags`.

## Templates and render results

### Define server-only templates

SSR 3.2.0 adds a server-only `html` tag for markup that will only be rendered on the server.

```js
import {html, render} from '@lit-labs/ssr';

const result = render(html`<!doctype html><html><body><main>Hello</main></body></html>`);
```

### Bind attributes on document and table roots

Use SSR 3.2.1 or later for an attribute binding on a server-only `<html>` tag, such as `<html lang=${locale}>`. Use 3.2.2 or later for attribute bindings on top-level table fragments such as `<td class=${cellClass}>`.

### Consume nested and asynchronous render results

SSR 3.0.0 changed `render()` to return a synchronous iterable whose items can include strings, promises, and nested render results. `collectResult()` resolves and joins the output, `collectResultSync()` throws if it encounters a promise, and `RenderResultReadable` adapts the result to a Node readable stream.

```js
import {html} from 'lit';
import {render} from '@lit-labs/ssr';
import {collectResult} from '@lit-labs/ssr/lib/render-result.js';

const markup = await collectResult(render(html`<p>Hello</p>`));
```

### Render non-array iterables in child bindings

SSR 3.1.3 adds support for non-array iterables in child expressions. This includes values returned by Lit’s `map()` directive.

### Keep using Lit 2 with SSR 3.1.9

SSR 3.1.9 widens its `lit` dependency range to include Lit 2 alongside Lit 3.

## Server lifecycle, events, and DOM shims

### Enable connectedCallback during SSR

Starting in SSR 3.3.0, set the global flag before rendering to opt into calling `connectedCallback()` on the server.

```js
globalThis.litSsrCallConnectedCallback = true;
```

### Handle events during SSR

SSR 3.3.0 adds server-side event handling. Starting in 4.1.0, the server-side event path can include `ShadowRoot` and `document`.

### Use Lit’s built-in Node DOM shims

Since Lit 2.6, the Node build provides minimal DOM shims automatically and most SSR setups can drop the separate global shim import. For direct use, `@lit-labs/ssr-dom-shim` exports `HTMLElement`, `CustomElementRegistry`, and `customElements`.

### Use observer APIs in the shimmed DOM

SSR 4.1.0 adds DOM shims for `MutationObserver`, `ResizeObserver`, and `IntersectionObserver`, so server-rendered component code can reference those APIs in the shimmed environment.

### Register each custom element once in the shim

Starting in SSR 3.0.0, the shimmed custom element registry throws on redefinition. Register each tag once per registry.

## Hydration and declarative shadow DOM

### Move hydration imports to the SSR client package

Lit 2.7.1 moved `lit-html/experimental-hydrate.js` and `lit-element/experimental-hydrate-support.js` to `@lit-labs/ssr-client`. Update imports before upgrading to Lit 3, which removes the old modules.

### Upgrade the SSR renderer and hydration code together

When upgrading across Lit 2.7, update `@lit-labs/ssr` and `lit-html` together. The release changes the generated markup for attribute, property, event, and element bindings so SSR avoids inserting comments in raw-text elements such as `<textarea>`.

### Account for ARIA attributes during hydration

Since Lit 2.7, SSR reflects ARIA attributes onto Lit elements with attached `ElementInternals` and removes the reflected attributes during hydration. Server markup can therefore contain ARIA attributes that the hydrated DOM no longer exposes as attributes.

### Apply shadow-root options to declarative roots

SSR 2.3.0 uses a component’s static `shadowRootOptions` when it emits declarative shadow DOM. SSR 3.1.0 adds compatibility with the renamed `shadowrootmode` attribute.

```js
import {LitElement} from 'lit';

class FocusPanel extends LitElement {
  static shadowRootOptions = {...LitElement.shadowRootOptions, delegatesFocus: true};
}
```

### Defer hydration of top-level custom elements

Starting in SSR 2.2.0, pass `{deferHydration: true}` as the second argument to `render()` to emit `defer-hydration` on top-level custom elements, then remove the attribute on the client to let the element hydrate. Use SSR 3.1.4 or later if nested elements without attributes or bindings must also be released when their parent hydrates.

## Module loading and VM environments

### Migrate to the class-based module loader

SSR 2.0.0 replaces the `import-module` API with the `ModuleLoader` class. SSR 2.0.2 adds the `VmModule` interface for its return type.

### Resolve package export maps in the VM loader

SSR 2.3.0 supports package `exports` maps in VM-loaded modules. In 3.1.2, `ModuleLoader` adds `module` to the export conditions it resolves.

### Use the VM context’s supplied globals

The VM context used by `renderModule` gains `URL` and `URLSearchParams` in SSR 2.2.3, and `ModuleLoader` gains a default context with common Node and browser globals in 3.0.0. The 3.0.0 DOM shim drops global `window`, so use `globalThis` for shared globals and guard browser-only code before accessing `window`.

### Use import.meta.url in VM-loaded modules

SSR 4.0.0 removes the VM context ID suffix from `import.meta.url` in VM-loaded modules. Remove any workaround that strips that suffix when upgrading.
