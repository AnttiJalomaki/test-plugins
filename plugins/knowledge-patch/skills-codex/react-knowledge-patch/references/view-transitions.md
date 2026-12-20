# View Transitions

## Availability and activation

### Canary View Transition activation

*Source batch: `19.2-guide`.*

`<ViewTransition>` and `addTransitionType` are available in React DOM apps using the Canary or Experimental channel. React calls `document.startViewTransition()` for eligible commits from `startTransition`, `useDeferredValue`, or a Suspense reveal. An urgent update alone leaves the boundary inactive, and a `flushSync` during the transition can make React skip the animation.

### Stable View Transitions

*Source batch: `2026-09-react-release-notes`.*

React 19.3.0 makes `<ViewTransition>` and `addTransitionType` available in the stable release. [View Transition support](https://github.com/react/react/pull/31975)

## Boundary placement and shared elements

### View Transition boundary placement

*Source batch: `19.2-guide`.*

Put the boundary above the first DOM node in an inserted or removed subtree to get `enter` or `exit`. For list reorders, preserve stable keys and put the boundaries above the list items’ DOM wrappers so movement can trigger `update`. A boundary outside Suspense treats a reveal as an update, while separate boundaries around the fallback and content give exit and enter. A boundary inside an Activity also gets enter and exit when a Transition shows or hides the Activity.

### Shared element pairing

*Source batch: `19.2-guide`.*

Use the same `name` on boundaries that replace each other in one commit, keeping the name unique among mounted boundaries across the app. A Suspense fallback that separates the two commits or a pair with either side outside the viewport prevents pairing.

## Styling, types, and animation cleanup

### View Transition classes and types

*Source batch: `19.2-guide`.*

The `enter`, `exit`, `update`, `share`, and `default` props accept `"auto"` for browser styling, `"none"` to disable animation, or a class selected with view transition pseudo-elements. They can also map strings registered by `addTransitionType` to those values, with an inner `default` for unmatched types.

```jsx
import { addTransitionType, startTransition, useState, ViewTransition } from "react";

function DetailsToggle() {
  const [shown, setShown] = useState(false);
  return (
    <>
      <button onClick={() => startTransition(() => {
        addTransitionType("details-toggle");
        setShown(value => !value);
      })}>Toggle details</button>
      {shown && (
        <ViewTransition default="none" enter={{ "details-toggle": "slow-fade" }}>
          <p>Details</p>
        </ViewTransition>
      )}
    </>
  );
}
```

```css
::view-transition-new(.slow-fade) {
  animation-duration: 500ms;
}
```

### View Transition event cleanup

*Source batch: `19.2-guide`.*

`onEnter`, `onExit`, `onUpdate`, and `onShare` receive `(instance, types)`. The instance exposes `old`, `new`, `group`, and `imagePair` pseudo-elements for Web Animations, and each event can return cleanup to cancel its animations when the transition ends or is interrupted.

```jsx
<ViewTransition onEnter={instance => {
  const animation = instance.new.animate([{ opacity: 0 }, { opacity: 1 }], 300);
  return () => animation.cancel();
}}>
  <article>Details</article>
</ViewTransition>
```

## Router integration

### View Transition router integration

*Source batch: `19.2-guide`.*

If pending navigation waits on React, release it in `useLayoutEffect` so React can finish navigation and restore scroll within the animation. React skips animations for legacy `popstate` updates, so use the Navigation API to support animated back navigation.
