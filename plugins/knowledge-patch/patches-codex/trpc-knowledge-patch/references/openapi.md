# OpenAPI

Release-note attribution: `2026-11-trpc-server-release-notes`; individual release versions are stated with the affected behavior.

## Document generation

### Static OpenAPI generation

Generate an OpenAPI JSON document from any tRPC application router (`appRouter`). (Since 11.13.2.)

The alpha `@trpc/openapi` package statically analyzes an exported TypeScript router type to emit OpenAPI 3.1 and infers return types when `.output()` is omitted. It carries Zod `.describe()` text and JSDoc on routers and procedures into the spec. [Generation options](https://trpc.io/docs/openapi#generate-the-spec)

```sh
pnpm add @trpc/openapi
pnpm exec trpc-openapi ./src/server/router.ts -e AppRouter -o openapi.json
```

```ts
import { generateOpenAPIDocument } from '@trpc/openapi';

const doc = generateOpenAPIDocument('./src/server/router.ts', {
  exportName: 'AppRouter',
  title: 'My API',
  version: '1.0.0',
});
```

### OpenAPI server URLs (since 11.18.0)

The OpenAPI generator can now include a server URL in the generated document's `servers` list, so OpenAPI clients can use it as the base URL for requests. [#7411](https://github.com/trpc/trpc/pull/7411)

### OpenAPI document types (since 11.16.0)

The generator now uses the official OpenAPI document types with local patches, giving TypeScript consumers more complete document typings.

## Schema generation

### Recursive OpenAPI schemas (since 11.16.0)

`@trpc/openapi@11.16.0-alpha` removes the previous type-depth limit of 20 and improves support for cyclic types in both inferred TypeScript types and Zod schemas.

### Lazy Zod schemas (since 11.16.0)

The OpenAPI generator now supports `z.lazy()` through its Standard Schema fallback.

### Symbol properties in generated OpenAPI (since 11.16.0)

Generated documents omit symbol properties, including keys such as `__@asyncIterator@5456`.

### Schema descriptions from dependencies (since 11.16.0)

The generator can now use JSDoc on types declared in `node_modules` to populate OpenAPI schema descriptions.

### OpenAPI tuple schemas

The OpenAPI generator preserves optional tuple elements starting in 11.29.7 and describes tuple rest elements as repeated items starting in 11.29.8. [#8141](https://github.com/trpc/trpc/pull/8141) [#8152](https://github.com/trpc/trpc/pull/8152)

### Omittable OpenAPI inputs and properties

As of 11.31.5, generated OpenAPI documents allow omission of procedure inputs that accept `undefined` and object properties whose types include `undefined`. As of 11.32.1, procedure inputs that accept `void` can be omitted too. [#8205](https://github.com/trpc/trpc/pull/8205) [#8208](https://github.com/trpc/trpc/pull/8208) [#8219](https://github.com/trpc/trpc/pull/8219)

## Generated clients and transformers

### Procedure mapping in the OpenAPI spec

Queries map to `GET /procedure.path`, mutations to `POST /procedure.path`, and subscriptions are omitted. For a custom client generator, encode GET input as a single `input` query parameter containing JSON and use the server's transformer for input and output when configured. [Client generation](https://trpc.io/docs/openapi#generate-a-client-from-the-spec) [Other generators](https://trpc.io/docs/openapi#using-a-different-generator-or-language)

### Generated Hey API client setup

After generating the SDK with `pnpm exec openapi-ts -i openapi.json -o ./generated`, call `configureTRPCHeyApiClient` for tRPC request serialization, response parsing, and error deserialization even with plain JSON. Queries take `{ query: { input } }` and mutations take `{ body }`. [Runtime setup](https://trpc.io/docs/openapi#without-a-transformer)

```ts
import { configureTRPCHeyApiClient } from '@trpc/openapi/heyapi';
import { client } from './generated/client.gen';
import { Sdk } from './generated/sdk.gen';

configureTRPCHeyApiClient(client, { baseUrl: 'http://localhost:3000/trpc' });
const sdk = new Sdk({ client });
const result = await sdk.greeting({ query: { input: { name: 'World' } } });
```

### Transformer-aware generated types

Pass the server's transformer in the runtime options, for example `configureTRPCHeyApiClient(client, { baseUrl, transformer: superjson })`. For native types such as `Date` in the generated SDK, configure the TypeScript plugin's `~resolvers` with `createTRPCHeyApiTypeResolvers()`. [Transformer setup](https://trpc.io/docs/openapi#with-a-transformer-superjson-devalue-etc)

```ts
import { createClient } from '@hey-api/openapi-ts';
import { createTRPCHeyApiTypeResolvers } from '@trpc/openapi/heyapi';

await createClient({
  input: './openapi.json',
  output: './generated',
  plugins: [
    { name: '@hey-api/typescript', '~resolvers': createTRPCHeyApiTypeResolvers() },
    { name: '@hey-api/sdk', operations: { strategy: 'single' } },
  ],
});
```
