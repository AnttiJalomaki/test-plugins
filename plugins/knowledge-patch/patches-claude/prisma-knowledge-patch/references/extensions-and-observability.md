# Client Extensions and observability

## Extension composition and query hooks

### Chain `$on()` before `$extends()` (6.5.0)

`$on()` now returns the client, so you can register listeners and apply extensions in one expression. Register listeners before extending the client.

```ts
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient({ log: [{ emit: 'event', level: 'query' }] })
  .$on('query', (event) => console.log(event.query))
  .$extends({ name: 'app' })
```

### Method conflicts use the last extension (Client Extensions)

If both extensions define the same method, `prisma.$extends(extensionA).$extends(extensionB)` uses the definition from `extensionB`.

### Query hooks run in registration order (Client Extensions)

When chained `query` extensions intercept the same query, the first registered hook runs first. Its call to `query(args)` passes control to the next hook.

### Check client-level methods before calling (Client Extensions)

Client-level methods may be absent on an extended client. Check availability before calling methods such as `$connect()`.

```ts
if (typeof extended.$connect === 'function') {
  await extended.$connect()
}
```

### `Prisma.skip` in query extensions (7.4.0)

Starting in 7.4.1, `Prisma.skip` survives argument cloning when a query passes through a query extension.

## Computed result fields and types

### Infer computed result fields with `Prisma.Result` (Client Extensions)

Pass the extended model delegate, the query arguments, and the operation name to `Prisma.Result` so the result type includes selected computed fields.

```ts
import type { Prisma } from '@prisma/client'

const extended = prisma.$extends({
  result: {
    user: {
      __typename: { needs: {}, compute: () => 'User' },
    },
  },
})

const args = { select: { id: true, __typename: true } } as const
type ExtendedUser = Prisma.Result<typeof extended.user, typeof args, 'findFirstOrThrow'>

const user: ExtendedUser = await extended.user.findFirstOrThrow(args)
```

### Result extensions on related records (7.4.0)

Starting in 7.4.1, result extensions apply to related records returned by nested queries and fluent relation calls.

### Model name in result extensions (7.10.0)

A result-extension `compute` callback receives the typed Prisma model name as its second argument, including when multiple extensions compose the same field.

```ts
const extended = prisma.$extends({
  result: {
    user: {
      modelLabel: {
        compute(_record, modelName) {
          return modelName
        },
      },
    },
  },
})
```

## Read Replicas extension

### Read Replicas extension for Prisma 7 (7.1.0)

Install `@prisma/extension-read-replicas@latest` for Prisma 7. Projects on Prisma 6 should pin `@prisma/extension-read-replicas@0.4.1`.

## Tracing setup, dependencies, and spans

### Tracing setup (6.1.0)

Tracing is generally available. Remove `tracing` from the client generator's `previewFeatures` and install `@opentelemetry/api` if it isn't already a direct dependency. It is now a peer dependency of `@prisma/instrumentation`.

If you only installed `@opentelemetry/instrumentation` for `registerInstrumentations`, import it from `@prisma/instrumentation` and drop the direct dependency on `@opentelemetry/instrumentation`.

```ts
import { PrismaInstrumentation, registerInstrumentations } from '@prisma/instrumentation'
```

### Tracing span changes (6.1.0)

Update span name filters to match `prisma:engine:query`, which replaces `prisma:engine`. Prisma also reports `prisma:engine:response_json_serialization`, and engine spans now respect `suppressTracing()`.

### Filter instrumentation spans (6.5.0)

`PrismaInstrumentation` supports filtering out selected spans. [Instrumentation filter change](https://github.com/prisma/prisma/pull/20113)

### OpenTelemetry instrumentation compatibility (6.17.0)

`@prisma/instrumentation` now supports `@opentelemetry/instrumentation` versions in the range `>=0.52.0 <1`.

### Trace context for remote queries (7.10.0)

For remotely executed queries, including Accelerate queries, `$on('query')` callbacks run in the corresponding `db_query` span. Events from the operation share a trace, errors are recorded as span exceptions, and log events are still emitted when tracing is disabled or the span is unavailable.

## SQL comments and query metrics

### SQL commenter plugins (7.1.0)

Pass plugins to `new PrismaClient({ adapter, comments: [...] })` to append sqlcommenter metadata to generated SQL. `queryTags()` adds tags from the current `withQueryTags` async scope, and `withMergedQueryTags` inherits outer tags and overrides matching keys. With `@prisma/instrumentation` configured, `traceContext()` adds `traceparent` when the active span is sampled.

```ts
import { PrismaPg } from '@prisma/adapter-pg'
import type { SqlCommenterPlugin } from '@prisma/sqlcommenter'
import { queryTags, withMergedQueryTags, withQueryTags } from '@prisma/sqlcommenter-query-tags'
import { traceContext } from '@prisma/sqlcommenter-trace-context'
import { PrismaClient } from './generated/prisma/client'

const operationTags: SqlCommenterPlugin = ({ query }) => ({
  operation: query.action,
  model: query.modelName,
})

const prisma = new PrismaClient({
  adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL! }),
  comments: [queryTags(), traceContext(), operationTags],
})

await withQueryTags({ requestId: 'req-123' }, async () => {
  await withMergedQueryTags({ route: '/users' }, async () => {
    await prisma.user.findMany()
  })
})
```

### Query Insights SQL commenter (7.2.0)

Add the `sqlcommenter-query-insights` plugin to Prisma Client's `comments` list to attach Query Insights metadata to generated SQL. [Plugin source](https://github.com/prisma/prisma/pull/28830)

### Metrics Preview removal (7.0.0-guide)

Prisma 7.0.0 removes the Metrics Preview feature. Use the database driver's metrics where available, or count model queries with a Client Extension using `query.$allModels.$allOperations`.

## Prisma 8 extensions

### Supabase support in Prisma 8 (Product updates)

Use the `@prisma/orm-extension-supabase` extension to run Prisma 8 with a standard Supabase project. [Release notes](https://www.prisma.io/changelog/2026-07-17)

### Searchable field-level encryption in Prisma 8 (Product updates)

The CipherStash integration supports equality, free-text, and range queries over encrypted fields, with identity-based key management. [Integration overview](https://www.prisma.io/blog/search-encrypted-data-with-prisma-next-and-cipherstash)

### Typed PostgreSQL paths in Prisma 8 (Product updates)

Use the `prisma-ltree` extension for typed PostgreSQL `ltree` columns and ancestor or descendant queries. [Extension overview](https://www.prisma.io/blog/prisma-next-ltree-extension)
