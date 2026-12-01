# Search, Matching, Parameters, and Route Errors

## Router state and subscriptions

### Removed match state fields

Router state no longer exposes `pendingMatches` or `cachedMatches`. Remove reads of these fields from `useRouterState` selectors when upgrading.

### Atom reads in subscription observers

Source batch: `2026-09-tanstack-react-router-release-notes`.

React Router 1.170.41 uses TanStack Store 0.11.2, which removes extra subscription notifications caused by changes to unrelated atoms read inside a subscription observer.

## Route matching and path parameter types

### Consistent route matching precedence

Overlapping routes follow the same segment priority across browsers. At a given segment, precedence goes from static text to required parameters (`$id`), optional parameters (`{-$id}`), and wildcards (`$`). For example, `/users/123` selects `/users/$id` over `/users/{-$id}` or `/users/$` when all three routes are defined.

### Optional segment depth limit

Keep optional parameters that callers may omit within the first 32 segments of the full route path. Beyond that depth, the matcher requires the segment to be present.

### Parameter matching priority

Set `params.priority` on a route to break ties between otherwise equally ranked path candidates. Segment precedence still applies.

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

## Search validation and schema adapters

### Search validation errors

When `validateSearch` throws, the router calls the route's `onError` with `error.routerCode` set to `'VALIDATE_SEARCH'` and renders the route's `errorComponent`.

### Zod search defaults and fallbacks

With Zod v3, pass the schema through `zodValidator` so navigation uses the schema's input type and route reads use its output type. Pair `fallback()` with `.default()` to recover from malformed values while keeping the field typed and optional in navigation.

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { fallback, zodValidator } from '@tanstack/zod-adapter'
import { z } from 'zod'

export const Route = createFileRoute('/products')({
  validateSearch: zodValidator(
    z.object({ page: fallback(z.number(), 1).default(1) }),
  ),
})
```

With Zod v4, pass the schema directly to `validateSearch`. Its `.catch()` preserves input inference.

### Zod adapter type overrides

The adapter's object form can change which schema type the router exposes. In `zodValidator({ schema, input: 'output', output: 'input' })`, navigation uses the schema's output type and route reads use its input type.

### Effect Schema validators

Wrap an Effect schema with `Schema.standardSchemaV1` to expose its input and output types to `validateSearch`.

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { Schema } from 'effect'

export const Route = createFileRoute('/products')({
  validateSearch: Schema.standardSchemaV1(
    Schema.Struct({ filter: Schema.optional(Schema.String) }),
  ),
})
```

## Search middleware and generated URLs

### Search middleware on descendant links

A route's `search.middlewares` transforms generated link URLs for that route and its descendants. These middleware functions also run during navigation, after search validation.

### Search middleware types

The search middleware context uses the output type of `validateSearch`, including fields that the validator supplies by default.

### Search retention and stripping

A downstream `stripSearchParams` can remove values carried forward by `retainSearchParams`. With a default of `page: 1` and a current value of `page: 3`, omitting `page` lets retention keep `3` even if validation adds the default, and explicitly navigating with `page: 1` lets stripping remove the field from the URL.

## Render and loading errors

### Component-thrown not-found errors

Throwing `notFound()` during render reaches the route's `notFoundComponent` without an explicit `routeId`.

### Primitive `beforeLoad` errors

Error handling preserves primitive values thrown by `beforeLoad`, so handlers can receive a string or another primitive as the error value.
