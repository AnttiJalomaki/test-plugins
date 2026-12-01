# Activity and Effect Events

## Activity visibility and hydration

### Activity pre-rendering and hydration

*Source batch: `19.2-guide`.*

An initially hidden `<Activity>` can pre-render lazy components and warm Suspense-enabled data on the client. Fetches started in Effects wait until the boundary becomes visible. Server HTML omits the children of hidden boundaries, and even an always-visible `<Activity>` lets React hydrate its children separately and prioritize them when a user interacts.

### Hidden Activity DOM behavior

*Source batch: `19.2-guide`.*

A hidden Activity that renders only bare text produces no DOM output. Retained DOM elements such as `<video>` can keep playing after they are hidden, so use a layout Effect cleanup when playback needs to stop as the UI hides.

```jsx
import { useLayoutEffect, useRef } from "react";

function Video({ src }) {
  const ref = useRef(null);
  useLayoutEffect(() => {
    const video = ref.current;
    return () => video.pause();
  }, []);
  return <video ref={ref} controls src={src} />;
}
```

### Hidden Activity boundaries

*Source batch: `2026-09-react-release-notes`.*

Hiding an `<Activity>` now hides its portals, prevents metadata hoisting from its subtree, and keeps render errors inside the hidden boundary from reaching the visible UI. React 19.3 also adds Activity support to the Server Components renderer. [Portals](https://github.com/react/react/pull/35091) · [Metadata](https://github.com/react/react/pull/34983) · [Errors](https://github.com/react/react/pull/35074) · [Server Components](https://github.com/react/react/pull/34697)

## Effect Events and Effect lifetimes

### Effect Event identity

*Source batch: `19.2-guide`.*

`useEffectEvent` returns a new function identity on every render, so omit it from dependency arrays. Keep calls local to the defining component or custom Hook, inside `useEffect`, `useLayoutEffect`, `useInsertionEffect`, or another Effect Event. An Effect can register a listener that calls the event later and reads the latest committed values.

### Strict Mode Effects during hydration and Fast Refresh

*Source batch: `2026-09-react-release-notes`.*

Strict Mode replays Effects in development during hydration and after Fast Refresh. Moving an already-mounted child by itself now preserves its Effects. [Hydration](https://github.com/react/react/pull/35961) · [Fast Refresh](https://github.com/react/react/pull/35962) · [Moved children](https://github.com/react/react/pull/36948)

## Transition scheduling and suspended reads

### Independent transitions

*Source batch: `2026-09-react-release-notes`.*

Unrelated transitions render independently. If one transition suspends, another can commit while the first is still pending. [Transition scheduling](https://github.com/react/react/pull/37290)

### Conditional `use()` warning

*Source batch: `2026-09-react-release-notes`.*

React warns in development when a suspended component appears to unblock by skipping a conditional `use()` call. Keep the read on any branch where rendering needs to wait for that value. [Conditional use warning](https://github.com/react/react/pull/37104)
