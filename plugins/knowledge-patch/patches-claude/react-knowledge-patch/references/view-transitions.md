# View Transitions

## Availability and activation

### Stable View Transition APIs
Version boundary: Added in 19.3.0

`<ViewTransition>` and `addTransitionType` are available in the stable `react` package.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### React coordinates View Transition activation
Version boundary: unversioned, documented as of 2025-10-01

`<ViewTransition>` is DOM-only and available in React’s Canary and Experimental channels. Activation requires a Transition, a Suspense reveal, or a deferred update from `useDeferredValue`. Let React call `document.startViewTransition()` itself because it can interrupt a transition started outside React. An intervening `flushSync` makes React skip the animation.

Source: <https://react.dev/reference/react/ViewTransition>

## Boundaries and animation

### View Transition boundary placement
Version boundary: unversioned, documented as of 2025-10-01

Place `<ViewTransition>` before the first DOM node in an inserted or removed subtree to activate `enter` or `exit`. For keyed list reorders, put each item’s boundary outside its DOM wrapper so its move can trigger `update`. A boundary can also activate `update` when an immediate sibling changes its size or position.

Wrapping `<Suspense>` in one View Transition treats the fallback-to-content swap as an `update`. Wrapping the fallback and content separately gives them `exit` and `enter` animations. A View Transition inside an Activity can animate its reveal as `enter` and its hide as `exit`, with the Activity preserving child state.

Source: <https://react.dev/reference/react/ViewTransition>

### View Transition classes and types
Version boundary: unversioned, documented as of 2025-10-01

Set `enter`, `exit`, `update`, `share`, or `default` to a View Transition class, `"auto"` for the browser animation, or `"none"` to opt out. `default="none"` disables triggers without an explicit override. A prop can also map transition types to those values, with an optional `default` key for unmatched types. Use selectors such as `::view-transition-new(.quick-fade)` to style a class.

```jsx
import { addTransitionType, startTransition, useState, ViewTransition } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  function increment() {
    startTransition(() => {
      addTransitionType('quick')
      setCount(current => current + 1)
    })
  }
  return (
    <ViewTransition default="none" update={{ quick: 'quick-fade', default: 'auto' }}>
      <button onClick={increment}>{count}</button>
    </ViewTransition>
  )
}
```

Source: <https://react.dev/reference/react/ViewTransition>

### Shared element pairing
Version boundary: unversioned, documented as of 2025-10-01

Use the same `name` on boundaries in the outgoing and incoming trees of the same Transition, with at most one boundary of that name mounted at a time across the app. A successful `share` can pair deeply nested boundaries and takes precedence over `enter` and `exit`. An intervening Suspense fallback or either side lying outside the viewport prevents pairing.

Source: <https://react.dev/reference/react/ViewTransition>

### View Transition event cleanup
Version boundary: unversioned, documented as of 2025-10-01

`onEnter`, `onExit`, `onUpdate`, and `onShare` receive `(instance, types)`. Use the instance’s `old`, `new`, `group`, or `imagePair` pseudo-element with the Web Animations API. Only one event fires per boundary per Transition, and the callback should return cleanup so its animation can be cancelled if interrupted.

```jsx
<ViewTransition onEnter={instance => {
  const animation = instance.new.animate([{ opacity: 0 }, { opacity: 1 }], 150)
  return () => animation.cancel()
}}>
  <p>New content</p>
</ViewTransition>
```

Source: <https://react.dev/reference/react/ViewTransition>

## Navigation

### Router integration with View Transitions
Version boundary: unversioned, documented as of 2025-10-01

React waits for pending navigation so scroll restoration can occur within the animation. If the navigation is blocked on React, the router must unblock it in `useLayoutEffect` because `useEffect` would deadlock. React skips animations for Transitions started from legacy `popstate`, so use the Navigation API to animate back navigation.

Source: <https://react.dev/reference/react/ViewTransition>

## Transition scheduling

### Independent transitions
Version boundary: Changed in 19.3.0

React renders transitions independently, so a slow transition no longer blocks unrelated transitions from rendering.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>
