# Matching and Parameters

## Router state and subscriptions

### Removed match state fields

Router state no longer exposes `pendingMatches` or `cachedMatches`. Remove reads of these fields from `useRouterState` selectors when upgrading.

### Atom reads in subscription observers

*Source batch: `2026-09-tanstack-react-router-release-notes`.*

React Router 1.170.41 uses TanStack Store 0.11.2, which removes extra subscription notifications caused by changes to unrelated atoms read inside a subscription observer.

## Route ranking and path normalization

### Consistent route matching precedence

Overlapping routes follow the same segment priority across browsers. At a given segment, precedence goes from static text to required parameters (`$id`), optional parameters (`{-$id}`), and wildcards (`$`). For example, `/users/123` selects `/users/$id` over `/users/{-$id}` or `/users/$` when all three routes are defined.

### Optional segment depth limit

Keep optional parameters that callers may omit within the first 32 segments of the full route path. Beyond that depth, the matcher requires the segment to be present.

### Parameter matching priority

Set `params.priority` on a route to break ties between otherwise equally ranked path candidates. Segment precedence still applies.

### Percent-encoded path characters

Path normalization preserves percent encoding for URL-unsafe characters such as braces and ASCII control characters. An incoming URL such as `/%7B%7Btemplate%7D%7D` can now match without triggering a 307 redirect loop.

## Parameter parsing and types

### Rejecting candidates in `params.parse`

Returning `false` from `params.parse` is an experimental way to skip a candidate during incoming path matching, while throwing surfaces the error on the selected match. Typed links to a route template still resolve that exact route and use `params.stringify` to generate the URL.

```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/items/$id')({
  params: {
    parse: ({ id }) => (/^\d+$/.test(id) ? { id: Number(id) } : false),
    stringify: ({ id }) => ({ id: String(id) }),
  },
})
```

### Discriminated unions in path params

`params.parse` can infer a discriminated union as its result while retaining validation of the route's parameter keys.
