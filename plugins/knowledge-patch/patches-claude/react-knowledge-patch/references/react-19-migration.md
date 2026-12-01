# React 19 Migration and Compatibility

## Integration and upgrade requirements

### Missing `FormData` entries in Server Actions

Source: `react-19.0.0-versions-part-001`.

React 19.0.6, 19.1.7, and 19.2.6 can drop entries from `FormData` received by a Server Action. The fixes are in 19.0.7, 19.1.8, and 19.2.7, respectively. [19.0 fix](https://github.com/facebook/react/pull/36568) · [19.1 fix](https://github.com/facebook/react/pull/36567) · [19.2 fix](https://github.com/facebook/react/pull/36566)

### Unbundled Webpack entry points became private

Source: `react-19.0.0-versions-part-001`.

React 19.1.3 and 19.2.2 remove the `react-server-dom-webpack/*.unbundled` imports and move their implementation to the private `react-server-dom-unbundled` package. Use the supported entry point for your bundler and runtime when updating an integration. [Entry point change](https://github.com/facebook/react/pull/35290)

### HTML comment containers removed

Source: `react-19.0.0-versions-part-001`.

React DOM 19.1 removes support for using an HTML comment as a container. If an integration mounts at a comment marker, give it an element container at that location. [Container change](https://github.com/facebook/react/pull/32250)

### Render containers with React-owned text

Source: `19.2`.

React DOM warns if you use a React-owned node containing text as a render container. Use a dedicated empty element for the container.

### `act` removed from production exports

Source: `react-19.0.0-versions-part-001`.

React 19.1 removes the `act` export from production builds. Use a development build of React for test code that imports `act`. [Export change](https://github.com/facebook/react/pull/32200)

### Custom renderer container signatures

Source: `react-19.0.0-versions-part-001`.

React 19.2 reorders the positional parameters after the `on*` callbacks in `react-reconciler`'s `createContainer` and `createHydrationContainer`. Check the argument order at both call sites when upgrading a custom renderer. [Container signature](https://github.com/facebook/react/blob/v19.2.0/packages/react-reconciler/src/ReactFiberReconciler.js#L255-L261) · [Hydration container signature](https://github.com/facebook/react/blob/v19.2.0/packages/react-reconciler/src/ReactFiberReconciler.js#L305-L312)

## Refs and hydration

### Cleanup for class and imperative refs

Source: `19`.

Callback refs to class component instances and handles exposed by `useImperativeHandle` can return a cleanup function that React runs on unmount.

### Fragment refs and availability

Source: `react-conf-2025`.

In React Canary, pass a ref to an explicit Fragment (`<Fragment ref={groupRef}>…</Fragment>`) to interact with the DOM nodes it wraps. [Fragment refs](https://react.dev/reference/react/Fragment#fragmentinstance)

Source: `2026-09-react-release-notes`.

React 19.3.0 makes `ref` on an explicit `<Fragment>` available in the stable release. [Fragment ref support](https://github.com/react/react/pull/32465)

### Third-party tags during hydration

Source: `19`.

React skips unexpected tags in `<head>` and `<body>` during hydration. If a separate mismatch forces a full-document re-render, React preserves stylesheets inserted by third-party scripts and browser extensions.

### Suspense content visibility during hydration

Source: `19.2.0`.

When a dehydrated `<Suspense>` boundary suspends again, React hides its server-rendered content and shows it again once the boundary resolves.

## DOM props, inputs, and events

### Custom element props on the server and client

Source: `19.0.0`.

Server rendering emits strings, numbers, and `true` as attributes and omits `false` and values such as objects, symbols, and functions. Client rendering assigns a prop to the custom element's property if it exists and otherwise uses an attribute.

### Default `useId` prefix

Source: `19.2`.

The default prefix changes from `:r:` in 19.0 and `«r»` in 19.1 to `_r_` in 19.2. The new IDs are valid `view-transition-name` values and XML 1.0 names.

### Additional children in `<select>`

Source: `react-19.0.0-versions-part-001`.

React DOM 19.0 allows `<hr>` inside `<select>` for visual separators. React DOM 19.1 also allows `<script>` and `<template>` children. [Separator support](https://github.com/facebook/react/pull/27632) · [Script and template support](https://github.com/facebook/react/pull/31837)

### Number input defaults

Source: `2026-09-react-release-notes`.

React now updates `defaultValue` on `<input type="number">` the same way it does for other input types. [Number input defaults](https://github.com/react/react/pull/36980)

### Source of a toggle event

Source: `2026-09-react-release-notes`.

Read `event.source` in `onToggle` to get the element that triggered the toggle when the browser supplies one. [Toggle event source](https://github.com/react/react/pull/37389)

### Form submitters

Source: `2026-09-react-release-notes`.

Read `event.submitter` in an `onSubmit` handler to identify the control that submitted the form. When React constructs `FormData` for an Action, it uses the submitter so a named submit button contributes its value. [Submit event](https://github.com/react/react/pull/35590) · [FormData construction](https://github.com/react/react/pull/29028)

### Automatic form reset events

Source: `2026-09-react-release-notes`.

A form's `onReset` handler now runs when React automatically resets the form after a successful Action. [Automatic reset event](https://github.com/react/react/pull/35176)

### Boolean `credentialless` iframe prop

Source: `2026-09-react-release-notes`.

Use `<iframe src={url} credentialless />` to emit the boolean `credentialless` attribute. The JSX prop is lowercase. [Iframe attribute support](https://github.com/react/react/pull/36148)

### SVG mask type

Source: `2026-09-react-release-notes`.

React DOM accepts `maskType` as an SVG prop, for example `<mask id="cutout" maskType="alpha">…</mask>`. [Mask type support](https://github.com/react/react/pull/35921)

### Fullscreen event props

Source: `2026-09-react-release-notes`.

Listen for fullscreen changes and failures on React DOM elements with `onFullscreenChange` and `onFullscreenError`. [Fullscreen events](https://github.com/react/react/pull/34621)

### Resize event batching

Source: `2026-09-react-release-notes`.

React batches updates from `resize` events until the next frame. Read the updated DOM after React commits the update. [Resize event batching](https://github.com/react/react/pull/35117)

## Legacy package and element migrations

### React DOM package migration

Source: `react-19.0.0-versions-part-002`.

The 0.14 split moves `render`, `unmountComponentAtNode`, and `findDOMNode` to `react-dom` and the string renderers to `react-dom/server`; React 15 removes the top-level `React` aliases. The 0.14.2 `react-dom` package declares `react` as a peer dependency. [Alias removal](https://github.com/facebook/react/pull/5832)

### CommonJS add-on imports

Source: `react-19.0.0-versions-part-002`.

React 15 removes the CommonJS `react/addons` entry point. Use individual `react-addons-*` packages such as `react-addons-test-utils`, and replace `React.addons.batchedUpdates` with `ReactDOM.unstable_batchedUpdates` when migrating legacy batching code. [Entry point removal](https://github.com/facebook/react/pull/6285)

### Migrating from `cloneWithProps`

Source: `react-19.0.0-versions-part-002`.

React 0.14 deprecates `cloneWithProps` and React 15 removes it. Pass merged `className` and `style` explicitly to `React.cloneElement` when you need to preserve the original values, and account for React 15 resolving overrides such as `{ size: undefined }` from the component's `defaultProps`. [Add-on removal](https://github.com/facebook/react/pull/6016) · [Default prop resolution](https://github.com/facebook/react/pull/5997)

### Keyed groups of children

Source: `react-19.0.0-versions-part-002`.

React 0.14 stops accepting plain objects directly as children. Use an array for a list or use `react-addons-create-fragment` to turn a legacy object of named child groups into a keyed array. [Fragment add-on](https://reactjs.org/docs/create-fragment.html)

```jsx
const createFragment = require("react-addons-create-fragment")
const children = createFragment({ left: <Left />, right: <Right /> })
```

### Legacy component factories

Source: `react-19.0.0-versions-part-002`.

React 0.12 moves default prop resolution to element creation, and direct calls to component classes stop working in 0.13. Use JSX or create elements explicitly with `React.createElement(Widget, props)`; for a reusable factory in those versions, call `React.createFactory(Widget)(props)`.

### Returning null from function components

Source: `react-19.0.0-versions-part-002`.

React 0.14 introduced stateless function components with an element return value. React 15 also allows those functions to return `null`. [Null return support](https://github.com/facebook/react/pull/5884)

### Prototype properties in the update add-on

Source: `react-19.0.0-versions-part-002`.

In React 0.12 the legacy `React.addons.update` changes its copy behavior. Store values that need to survive an update as own properties, since inherited properties no longer update correctly.

## Legacy DOM, refs, state, and events

### Shadow roots as render containers

Source: `react-19.0.0-versions-part-002`.

React DOM 15.0.2 restores support for passing a shadow root as the container to `ReactDOM.render(element, shadowRoot)`. [Shadow root support](https://github.com/facebook/react/pull/6462)

### DOM output in React 15

Source: `react-19.0.0-versions-part-002`.

React DOM 15 replaces implicit text wrapper spans with text nodes and comment delimiters, and represents `null` with a comment in place of a `<noscript>` element. Update CSS selectors that depended on those elements, and note that client-rendered roots carry `data-reactroot` while server-rendered markup still contains `data-reactid`. [Root attributes](https://github.com/facebook/react/pull/5205) · [Text nodes](https://github.com/facebook/react/pull/5753) · [Null rendering](https://github.com/facebook/react/pull/5451)

### Null DOM attributes

Source: `react-19.0.0-versions-part-002`.

React DOM 15 defaults to setting DOM attributes and removes an attribute when its value is set to `null`, as in `<a href={null}>Read more</a>`. [Attribute removal](https://github.com/facebook/react/pull/1510)

### Null input values

Source: `react-19.0.0-versions-part-002`.

React DOM 15 warns on `<input value={null}>`, which 0.14 ignored. Pass `value=""` to clear a controlled input or omit `value` to render an uncontrolled input. [Input warning](https://github.com/facebook/react/pull/5048)

### DOM refs and legacy test helpers

Source: `react-19.0.0-versions-part-002`.

Starting in 0.14, a ref on a built-in tag already holds the DOM node, and `TestUtils.findAllInRenderedTree` and related helpers require a user-defined component at the root of their search. React 15 removes the legacy DOM ref properties such as `this.refs.div.props` and the component instance method `getDOMNode()`. [DOM ref property removal](https://github.com/facebook/react/pull/5495) · [Instance method removal](https://github.com/facebook/react/pull/5570)

### Legacy class lifecycle state and refs

Source: `react-19.0.0-versions-part-002`.

React 0.13 batches lifecycle `setState` calls, including the first update on first mount, so use the updater form for state-dependent updates, such as `this.setState(state => ({ count: state.count + 1 }))`. A component's ref becomes available after its `componentDidMount` runs, so a parent callback invoked during that method can run before the ref is set.

### CSS transition group timeouts

Source: `react-19.0.0-versions-part-002`.

The CSS add-on was renamed from `TransitionGroup` to `CSSTransitionGroup` in 0.9, with `TransitionGroup` becoming the general animation add-on. In 0.14, configure durations in milliseconds explicitly, for example `<CSSTransitionGroup transitionName="fade" transitionEnterTimeout={500} transitionLeave={false}>`, because the CSS add-on no longer listens for transition events.

### Wheel delta sign

Source: `react-19.0.0-versions-part-002`.

In React 0.9, mouse wheel events stop negating `deltaY`. Review direction checks when upgrading code that depends on the sign from earlier releases.
