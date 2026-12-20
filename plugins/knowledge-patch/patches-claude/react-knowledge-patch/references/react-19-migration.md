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

## Custom renderers

### Custom renderer `prepareUpdate` hook
Version boundary: Removed in 19.0.0

React Reconciler removed the `prepareUpdate` host config hook.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Custom renderer container signatures
Version boundary: Changed in 19.2.0

React Reconciler reordered the positional parameters after the `on*` handlers in both `createContainer` and `createHydrationContainer`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

## Refs, IDs, and `use`

### Cleanup for class and imperative refs
Version boundary: Added in 19

Ref callbacks can return cleanup functions for class component instances and handles exposed by `useImperativeHandle`, as well as for DOM nodes. On unmount, React runs the returned cleanup and skips calling that ref callback with `null`.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Default `useId` prefix
Version boundary: Changed in 19.2

The default `useId` prefix is now `_r_`. It was `:r:` in 19.0.0 and `«r»` in 19.1.0. The updated IDs are valid for `view-transition-name` and XML 1.0 names.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Fragment refs
Version boundary: Added in 19.3.0

Pass a ref to an explicit Fragment with `<Fragment ref={groupRef}>` to work with a group of elements through a single ref.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Development warning for conditional `use()`
Version boundary: Added in 19.3.0

React warns in development when a component appears to have been unblocked because it called `use()` conditionally.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## DOM attributes and integration

### Custom element props on the server and client
Version boundary: Changed in 19

On the server, React emits primitive values such as strings, numbers, and `true` as attributes and omits objects, symbols, functions, and `false`. On the client, React assigns a prop to a property if that property exists on the custom element instance and uses an attribute otherwise.

Source: <https://react.dev/blog/2024/12/05/react-19>

### ARIA 1.3 attribute warnings
Version boundary: Changed in 19.2.0

React DOM no longer warns about the use of ARIA 1.3 attributes.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Trusted Types integration
Version boundary: Changed in 19.3.0

React DOM now enables integration with the browser’s Trusted Types API.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Boolean `credentialless` iframe prop
Version boundary: Added in 19.3.0

React DOM recognizes `credentialless` as a boolean iframe attribute. Set it with `<iframe src="/embed" credentialless />`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### SVG mask type
Version boundary: Added in 19.3.0

React DOM supports the `maskType` prop on SVG elements, as in `<mask maskType="alpha">`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Forms and selects

### Script and template children in selects
Version boundary: Added in 19.1.0

React DOM allows `<script>` and `<template>` elements inside a `<select>`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Number input defaults
Version boundary: Changed in 19.3.0

React now updates `defaultValue` on `<input type="number">` using the same rules as for other input types.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Form submitters
Version boundary: Changed in 19.3.0

Read `event.submitter` in an `onSubmit` handler to identify the submitting control. React also passes the submitter when constructing `FormData` so the control’s name and value can be included.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Automatic form reset events
Version boundary: Changed in 19.3.0

React fires the form’s `onReset` handler when it automatically resets the form.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## DOM events

### Dialog toggle events
Version boundary: Added in 19.1.0

React DOM supports the `beforetoggle` and `toggle` events on `<dialog>` via the `onBeforeToggle` and `onToggle` props.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Source of a toggle event
Version boundary: Added in 19.3.0

React copies the native toggle event’s `source` to the synthetic event. An `onToggle` handler can read it as `event.source`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Fullscreen event props
Version boundary: Added in 19.3.0

React DOM supports `onFullscreenChange` and `onFullscreenError` on elements.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Resize event batching
Version boundary: Changed in 19.3.0

React batches updates triggered by `resize` events until the next frame.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>
