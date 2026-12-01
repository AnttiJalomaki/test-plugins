# SSR and Compiler

## Renderer migrations and compatibility

### Migrate custom ElementRenderer implementations

SSR 4.0.0 breaks the `ElementRenderer` interface. Update custom renderers to return thunks using the new interface in place of generator methods that yield output.

### Consume nested and asynchronous render results

SSR 3.0.0 changed `render()` to return a synchronous iterable whose items can include strings, promises, and nested render results. `collectResult()` resolves and joins the output, `collectResultSync()` throws if it encounters a promise, and `RenderResultReadable` adapts the result to a Node readable stream.

```js
import {html} from 'lit';
import {render} from '@lit-labs/ssr';
import {collectResult} from '@lit-labs/ssr/lib/render-result.js';

const markup = await collectResult(render(html`<p>Hello</p>`));
```

### Resolve Node typings in the consuming project

Starting in SSR 4.0.0, `@types/node` is a peer dependency. Use a project version that satisfies SSR's declared peer range.

### Keep using Lit 2 with SSR 3.1.9

SSR 3.1.9 widens its `lit` dependency range to include Lit 2 alongside Lit 3.

## Server-only templates and child bindings

### Define server-only templates

SSR 3.2.0 adds a server-only `html` tag for markup that will only be rendered on the server.

```js
import {html, render} from '@lit-labs/ssr';

const result = render(html`<!doctype html><html><body><main>Hello</main></body></html>`);
```

### Bind attributes on document and table roots

Use SSR 3.2.1 or later for an attribute binding on a server-only `<html>` tag, such as `<html lang=${locale}>`. Use 3.2.2 or later for attribute bindings on top-level table fragments such as `<td class=${cellClass}>`.

### Render non-array iterables in child bindings

SSR 3.1.3 adds support for non-array iterables in child expressions. This includes values returned by Lit’s `map()` directive.

## Server events and component rendering

### Handle events during SSR

SSR 3.3.0 adds server-side event handling. Starting in 4.1.0, the server-side event path can include `ShadowRoot` and `document`.

### Enable connectedCallback during SSR

Starting in SSR 3.3.0, set the global flag before rendering to opt into calling `connectedCallback()` on the server.

```js
globalThis.litSsrCallConnectedCallback = true;
```

### Configure SSR for individual LitElement subclasses

SSR 4.1.0 adds `LitElementRenderer` configuration for disabling SSR or enabling `connectedCallback()` for specific `LitElement` subclasses.

### Override renderer selection

Pass `elementRenderers` in the options to `render()` to supply custom `ElementRenderer` implementations. Define a static `matchesClass()` on a renderer to select which elements it handles, and include `LitElementRenderer` in the list if other Lit elements should keep using it.

### Observe which custom elements were rendered

SSR 2.0.0 adds `RenderInfo.customElementRendered`. Pass a callback to `render(view, {customElementRendered: (tagName) => renderedTags.add(tagName)})` to collect the rendered tag names in a set named `renderedTags`.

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

## VM loading and DOM shims

### Migrate to the class-based module loader

SSR 2.0.0 replaces the `import-module` API with the `ModuleLoader` class. SSR 2.0.2 adds the `VmModule` interface for its return type.

### Resolve package export maps in the VM loader

SSR 2.3.0 supports package `exports` maps in VM-loaded modules. In 3.1.2, `ModuleLoader` adds `module` to the export conditions it resolves.

### Use import.meta.url in VM-loaded modules

SSR 4.0.0 removes the VM context ID suffix from `import.meta.url` in VM-loaded modules. Remove any workaround that strips that suffix when upgrading.

### Use the VM context’s supplied globals

The VM context used by `renderModule` gains `URL` and `URLSearchParams` in SSR 2.2.3, and `ModuleLoader` gains a default context with common Node and browser globals in 3.0.0. The 3.0.0 DOM shim drops global `window`, so use `globalThis` for shared globals and guard browser-only code before accessing `window`.

### Use Lit’s built-in Node DOM shims

Since Lit 2.6, the Node build provides minimal DOM shims automatically and most SSR setups can drop the separate global shim import. For direct use, `@lit-labs/ssr-dom-shim` exports `HTMLElement`, `CustomElementRegistry`, and `customElements`.

### Register each custom element once in the shim

Starting in SSR 3.0.0, the shimmed custom element registry throws on redefinition. Register each tag once per registry.

### Use observer APIs in the shimmed DOM

SSR 4.1.0 adds DOM shims for `MutationObserver`, `ResizeObserver`, and `IntersectionObserver`, so server-rendered component code can reference those APIs in the shimmed environment.

## Template compilation

### Register the template compiler as a TypeScript pre-transform

Call `compileLitTemplates()` from `@lit-labs/compiler` in the TypeScript transformer's `before` list. JavaScript files can be compiled too when the build runs the transformer over them.

```js
import typescript from '@rollup/plugin-typescript';
import {compileLitTemplates} from '@lit-labs/compiler';

export default {
  input: 'src/index.ts',
  output: {file: 'dist/index.js', format: 'es'},
  plugins: [typescript({transformers: {before: [compileLitTemplates()]}})],
};
```

### Use template tags the compiler can resolve

Use well-formed `html` templates with the tag imported directly from `lit` or `lit-html`. Named imports, aliases such as `import {html as litHtml} from 'lit'`, and namespace access such as `litModule.html` work. Keep dynamic bindings out of `textarea`, `title`, `style`, and `script` to make the template eligible for compilation.

### Check whether a template was compiled

In the emitted JavaScript, the `html` tag call for a compiled template is replaced by a result object with a precompiled template descriptor in `_$litType$` and the evaluated expressions in `values`.

### Preserve values in adjacent attribute and element parts

Use compiler 1.0.1 or later for templates with adjacent attribute and element parts, such as `<div class=${className} ${ref(elementRef)}></div>`. Compiler 1.0.0 could mix up their values during compilation.

### Track TypeScript dependency changes

Compiler 1.1.0 updated its TypeScript dependency to 5.5.0, and 1.1.2 updated it to 5.8.
