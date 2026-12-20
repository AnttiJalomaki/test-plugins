# Activity and Effect Events

## Hidden content and server rendering

### Activity pre-renders hidden content
Version boundary: Added in 19.2

An initially hidden `<Activity mode="hidden">` renders its children at lower priority without mounting their Effects. Pre-rendering can load `lazy` components and only fetches data from Suspense-enabled sources, such as a cached promise read with `use`. Activity does not detect data fetched in Effects.

Source: <https://react.dev/reference/react/Activity>

### Activity controls server markup and hydration
Version boundary: Added in 19.2

The server omits content inside `mode="hidden"` boundaries, and React schedules it to render on the client while the visible page hydrates. Visible Activity boundaries participate in selective hydration and React can prioritize a boundary if the user interacts with it.

Source: <https://react.dev/blog/2025/04/23/react-labs-view-transitions-activity-and-more>

### DOM behavior in hidden Activities
Version boundary: Added in 19.2

A hidden Activity keeps its DOM elements, so a video can keep playing after it is hidden. To pause it on hide, capture the video node in a `useLayoutEffect` and pause it in the returned cleanup. A hidden Activity that renders only text produces no DOM output because there is no element on which to set `display: none`.

Source: <https://react.dev/reference/react/Activity>

### Portals, metadata, and errors in hidden Activities
Version boundary: Changed in 19.3.0

A hidden `<Activity>` now hides the contents of its portals and prevents metadata in its subtree from hoisting. Errors thrown inside it no longer escape to the visible UI.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Activity in Server Components
Version boundary: Added in 19.3.0

Server Components can render `<Activity>`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Effect Events and Strict Mode

### Effect Event scope and identity
Version boundary: unversioned, documented as of 2025-10-01

An Effect Event reads the latest committed values when called and its identity intentionally changes on every render. Call it only from a local Effect, including `useLayoutEffect` and `useInsertionEffect`, or another local Effect Event. Keep it out of dependency arrays and do not pass it to other components or Hooks.

Source: <https://react.dev/reference/react/useEffectEvent>

### Strict Mode Effects during hydration and Fast Refresh
Version boundary: Changed in 19.3.0

In development, Strict Mode invokes Effects twice during hydration and after Fast Refresh. It no longer invokes Effects on children just because they moved.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Transitions and `use()`

### Independent transitions
Version boundary: Changed in 19.3.0

React renders transitions independently, so a slow transition no longer blocks unrelated transitions from rendering.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Development warning for conditional `use()`
Version boundary: Added in 19.3.0

React warns in development when a component appears to have been unblocked because it called `use()` conditionally.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>
