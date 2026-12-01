# Search Parameters

## Validation and adapter types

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

## Search middleware

### Search middleware on descendant links

A route's `search.middlewares` transforms generated link URLs for that route and its descendants. These middleware functions also run during navigation, after search validation.

### Search middleware types

The search middleware context uses the output type of `validateSearch`, including fields that the validator supplies by default.

### Search retention and stripping

A downstream `stripSearchParams` can remove values carried forward by `retainSearchParams`. With a default of `page: 1` and a current value of `page: 3`, omitting `page` lets retention keep `3` even if validation adds the default, and explicitly navigating with `page: 1` lets stripping remove the field from the URL.
