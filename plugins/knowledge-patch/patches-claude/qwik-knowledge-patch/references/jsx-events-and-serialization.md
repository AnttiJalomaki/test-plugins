# JSX, Events, and Serialization

Source batches: `core-changelog`, `router-changelog`, `v1.8-1.13`.

## Event listeners and diagnostics

### Capture and passive listeners (v2 beta.32)

Pair `capture:eventname` or `passive:eventname` with a matching JSX handler, including `document:on*$` and `window:on*$` handlers. For example, `<div capture:click onClick$={handleClick} />` listens in the capture phase and `<div passive:touchmove onTouchMove$={handleMove} />` registers a passive listener.

### Optimizer diagnostic suppression (v2 beta.32)

Use `// @qwik-disable-next-line preventdefault-passive-check` above the line with that diagnostic to suppress it locally.

### JSX custom event casing (v2 beta.12–20)

JSX listeners lowercase the event name and preserve internal hyphens. A leading `-` after `on` preserves the rest of the name as written, so `on-MyEvent$` listens for `MyEvent`. Use kebab case in the separate `preventdefault:*` and `stoppropagation:*` attributes.

### View transition event (v1.13)

A `qviewTransition` custom event fires when a view transition starts.

## Loader events and runtime containers

### Loader compatibility and runtime containers (v2 beta.20)

Serve both loader versions on pages that mix v1 and v2 containers. The v2 loader dispatches `qinit`, `qidle`, and `qvisible` for containers added at runtime. A component’s `qinit` and `qidle` handlers can run again after a rerender.

## Attributes and prop types

### Deferred attributes (v2 beta.9–14)

JSX attributes accept promises, for example `<div title={Promise.resolve('Ready')} />`. SSR can also backpatch signal-driven attributes during in-order streaming.

### JSX prop types (v2)

Use `PropsOf` for element or component props when migrating from older HTML-specific exports, for example `type ButtonProps = PropsOf<'button'>`. `HTMLElementAttrs` and `SVGProps` were exported again in alpha.10.

## Serialization and request locale

### Serialization extensions (v2)

`useSerializer$` and `createSerializer$` create signals for values requiring custom serialization. Objects marked with `NoSerializeSymbol` are omitted, and a `SerializerSymbol` hook can return a serializable object literal for an object. `SerializationWeakRef` wraps values that can be omitted from serialized state, and Qwik supports serializing `Temporal` values starting in beta.32.

### Locale context across awaits (v2 beta.12)

`withLocale()` retains the request’s locale across asynchronous work on servers with `AsyncLocalStorage`.

## MDX rendering

### MDX component overrides (v1.12.1)

Pass a `components` map when rendering imported MDX to replace the components it renders.

```tsx
<Content components={{ MyComponent }} />
```

### MDX layouts (v1.10)

Qwik City applies the layout component exported as `default` from an MDX file when it renders that file.
