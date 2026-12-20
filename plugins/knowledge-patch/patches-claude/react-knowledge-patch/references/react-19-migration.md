# React 19 Migration and Compatibility

## Render containers and testing

### HTML comment containers
Version boundary: Removed in 19.1.0

React DOM dropped support for HTML comment nodes such as `<!-- -->` as render containers.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Production `act` export
Version boundary: Removed in 19.1.0

Production builds of `react` omit the `act` export.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### React-owned nodes with text as render containers
Version boundary: Changed in 19.2.0

React DOM now warns when you use a React-owned DOM node that contains text as a render container.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

## Refs, hydration, and markup

### Cleanup for class and imperative refs
Version boundary: Added in 19

Ref callbacks can return cleanup functions for class component instances and handles exposed by `useImperativeHandle`, as well as for DOM nodes. On unmount, React runs the returned cleanup and skips calling that ref callback with `null`.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Fragment refs
Version boundary: Added in 19.3.0

Pass a ref to an explicit Fragment with `<Fragment ref={groupRef}>` to work with a group of elements through a single ref.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Third-party tags during hydration
Version boundary: Changed in 19

React skips unexpected tags in `<head>` and `<body>` during hydration. If an unrelated mismatch forces a full-document client render, React preserves stylesheets inserted by third-party scripts or browser extensions.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Custom element props on the server and client
Version boundary: Changed in 19

On the server, React emits primitive values such as strings, numbers, and `true` as attributes and omits objects, symbols, functions, and `false`. On the client, React assigns a prop to a property if that property exists on the custom element instance and uses an attribute otherwise.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Default `useId` prefix
Version boundary: Changed in 19.2

The default `useId` prefix is now `_r_`. It was `:r:` in 19.0.0 and `«r»` in 19.1.0. The updated IDs are valid for `view-transition-name` and XML 1.0 names.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### ARIA 1.3 attribute warnings
Version boundary: Changed in 19.2.0

React DOM no longer warns about the use of ARIA 1.3 attributes.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Trusted Types integration
Version boundary: Changed in 19.3.0

React DOM now enables integration with the browser’s Trusted Types API.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Script and template children in selects
Version boundary: Added in 19.1.0

React DOM allows `<script>` and `<template>` elements inside a `<select>`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Boolean `credentialless` iframe prop
Version boundary: Added in 19.3.0

React DOM recognizes `credentialless` as a boolean iframe attribute. Set it with `<iframe src="/embed" credentialless />`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### SVG mask type
Version boundary: Added in 19.3.0

React DOM supports the `maskType` prop on SVG elements, as in `<mask maskType="alpha">`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## DOM events and forms

### Source of a toggle event
Version boundary: Added in 19.3.0

React copies the native toggle event’s `source` to the synthetic event. An `onToggle` handler can read it as `event.source`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Dialog toggle events
Version boundary: Added in 19.1.0

React DOM supports the `beforetoggle` and `toggle` events on `<dialog>` via the `onBeforeToggle` and `onToggle` props.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Number input defaults
Version boundary: Changed in 19.3.0

React now updates `defaultValue` on `<input type="number">` using the same rules as for other input types.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Fullscreen event props
Version boundary: Added in 19.3.0

React DOM supports `onFullscreenChange` and `onFullscreenError` on elements.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Form submitters
Version boundary: Changed in 19.3.0

Read `event.submitter` in an `onSubmit` handler to identify the submitting control. React also passes the submitter when constructing `FormData` so the control’s name and value can be included.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Automatic form reset events
Version boundary: Changed in 19.3.0

React fires the form’s `onReset` handler when it automatically resets the form.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Resize event batching
Version boundary: Changed in 19.3.0

React batches updates triggered by `resize` events until the next frame.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Older React DOM and component compatibility

### Compatibility with compiled `React.__spread` calls
Version boundary: Deprecated in 15.0.1

React restores `React.__spread` for code generated by tools that emitted calls to the previously undocumented helper. The restored API is officially deprecated.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### CommonJS add-on entry point
Version boundary: Removed in 15.0.0

Replace CommonJS imports from `react/addons` with individual `react-addons-*` packages, such as `require('react-addons-css-transition-group')`. The removal applies only to CommonJS builds.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Plain objects as children
Version boundary: Removed in 0.14.0

Use arrays in place of plain objects as children. The `createFragment` add-on can help migrate object-keyed groups and now returns an array.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Prop validation runs at element creation
Version boundary: Changed in 15.2.0

React validates props only when it creates an element. Mounting an existing element no longer triggers another validation pass.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Shadow roots as render containers
Version boundary: Changed in 15.0.2

React DOM restores support for rendering into a shadow root, so a `ShadowRoot` can again be passed as the container to `ReactDOM.render`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Text and empty output in the DOM
Version boundary: Changed in 15.0.0

React DOM renders text directly as text nodes with comment delimiters, so CSS that targeted React’s generated `<span>` wrappers may need explicit spans. Rendering `null` now produces a comment in place of a `<noscript>` element, which may change which elements match `:nth-child()`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Empty output from function components
Version boundary: Added in 15.0.0

Function components can return `null` to render nothing. React 0.14 introduced function components but disallowed returning `null` from them.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Fallback props when cloning elements
Version boundary: Changed in 15.0.0

Passing an explicit `undefined` override to `React.cloneElement` now uses the component’s corresponding `defaultProps` value, matching `React.createElement`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### DOM attribute removal on null
Version boundary: Changed in 15.0.0

React DOM defaults to writing attributes. Setting a prop such as `href={null}` explicitly removes the attribute instead of attempting to reset the DOM property to its browser default.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Shallow render output and mounted instance
Version boundary: Changed in 15.0.0

The shallow renderer’s `render()` now returns the rendered output directly. Use `getMountedInstance()` to retrieve the mounted instance.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### TestUtils traversal roots
Version boundary: Changed in 0.14.0

Pass a custom component instance to `TestUtils.findAllInRenderedTree` and its related helpers. They no longer accept built-in DOM components, whose refs now resolve directly to DOM nodes.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### CSS transition durations
Version boundary: Changed in 0.14.0

`CSSTransitionGroup` stops listening for transition events. Specify durations with timeout props, such as `transitionEnterTimeout={500}`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Lifecycle state updates are batched
Version boundary: Changed in 0.13.0

React batches every `setState` call made in a lifecycle method, including the first call during the initial mount. That call previously updated state synchronously.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Calling composite components without JSX
Version boundary: Changed in 0.12.0

Code that previously called a composite component as a function must wrap it in `React.createFactory` first. JSX handles this automatically.

```js
var Heading = React.createClass({
  render: function () {
    return React.DOM.h1(null, this.props.title);
  }
});
var makeHeading = React.createFactory(Heading);
var element = makeHeading({ title: 'Hello' });
```

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### State callbacks and bound event handlers
Version boundary: Added in 0.4.0

`setState` takes an optional callback as its second argument. If an event handler binds only the state argument, the event would be passed as the callback, so explicitly bind the callback slot too, as in `this.setState.bind(this, nextState, function () {})`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>
