# Client generation and driver adapters

## Connection setup and removed client options

### Client connection options

(7.0.0)

`PrismaClient` now requires `adapter` for direct connections or `accelerateUrl` for Accelerate. Migrate calls that pass `datasources` or `datasourceUrl`, and pass an existing Accelerate URL directly to the new option.

```ts
import { PrismaClient } from './generated/prisma/client'
import { withAccelerate } from '@prisma/extension-accelerate'

const prisma = new PrismaClient({
  accelerateUrl: process.env.DATABASE_URL!,
}).$extends(withAccelerate())
```

### Driver adapter export names

(7.0.0)

Update imports from `PrismaBetterSQLite3` to `PrismaBetterSqlite3`, `PrismaD1HTTP` to `PrismaD1Http`, `PrismaLibSQL` to `PrismaLibSql`, and `PrismaNeonHTTP` to `PrismaNeonHttp`.

### Removed client engines and React Native runtime

(7.0.0)

Remove `engineType = "library"` and `engineType = "binary"` from generator blocks when upgrading to the Rust-free client. The `runtime = "react-native"` target was also removed.

### Custom output with the legacy generator

(7.0.0)

Install `@prisma/client-runtime-utils` if you keep `prisma-client-js` with a custom `output` path.

### Legacy edge client import

(7.0.0)

With `prisma-client-js`, switch edge-runtime imports from `/wasm` to `/edge`. The latter now targets edge runtimes such as Cloudflare Workers and Vercel Edge.

## Generating and building the client

### TypeScript client output, module format, and availability

(6.6.0; Early Access)

The `prisma-client` generator requires an explicit `output` path and emits TypeScript you build with your application. Set `moduleFormat` to `"esm"` or `"cjs"` to match your app.

```prisma
// prisma/schema.prisma
generator client {
  provider     = "prisma-client"
  output       = "../src/generated/prisma"
  moduleFormat = "esm"
}
```

```ts
// src/index.ts
import { PrismaClient } from './generated/prisma/client'
```

(6.7.0; Preview)

The `prisma-client` generator now emits the generated library across multiple files by default. [Generated files and type imports](https://www.prisma.io/docs/orm/prisma-schema/overview/generators#output-splitting-and-importing-types)

(6.12.0)

The `prisma-client` generator moves from Early Access to Preview. Set `generatedFileExtension = "ts"` to emit `.ts` files and `importFileExtension = "ts"` to include `.ts` in their generated import specifiers.

(6.16.0)

The `prisma-client` generator is ready for production and emits ESM-compatible code by default.

### Module format inference with Node.js TypeScript modes

(7.10.0)

With TypeScript's `module` set to `"node16"` or `"nodenext"`, the `prisma-client` generator infers `moduleFormat` from the nearest `package.json` `type` and defaults to CommonJS when `type` is absent.

### Query compiler build selection

(7.3.0)

Set `compilerBuild` in the `prisma-client` generator block in `schema.prisma`. The default, `"fast"`, favors query speed, while `"small"` uses a smaller compiler build.

```prisma
generator client {
  provider      = "prisma-client"
  output        = "../src/generated/prisma"
  compilerBuild = "small"
}
```

### Query plan cache size

(7.8.0)

Set `queryPlanCacheMaxSize` on the `PrismaClient` constructor to cap the query plan cache. Set it to `0` to disable the cache or omit it to keep the default size.

```ts
const prisma = new PrismaClient({ adapter, queryPlanCacheMaxSize: 0 })
```

### Deno support moves to `prisma-client` (Preview)

(6.8.0)

The `deno` Preview flag was removed from `prisma-client-js`. For Deno projects, switch to the `prisma-client` generator and set `runtime = "deno"`.

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
  runtime  = "deno"
}
```

### `prisma-client` runtime names changed

(6.15.0)

In your generator block, replace `node` with `nodejs`, `deno-deploy` with `deno`, and `vercel` with `vercel-edge`. Supported values are `nodejs`, `deno`, `bun`, `workerd` (alias `cloudflare`), `vercel-edge` (alias `edge-light`), and `react-native`.

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
  runtime  = "vercel-edge"
}
```

### Client generation on Bun without Node.js

(6.6.0)

Bun-only environments can run `prisma generate` without installing Node.js.

### TypeScript-sensitive `Bytes` mapping

(6.18.0)

Prisma Client now adapts the generated `Uint8Array` type for schema `Bytes` fields to the TypeScript version.

### Group-by payload type exports

(7.6.0)

The `prisma-client` generator exports model-specific group-by payload types such as `GetUserGroupByPayload` for a `User` model. Regenerate the client after upgrading to use these types.

### Generated input types reject primitives

(7.9.0)

The generated `XOR` helper rejects primitive inputs such as `data: 5` at TypeScript compile time, matching runtime validation.

### Standalone buffers for `Bytes` results

(7.10.0)

A deserialized `Bytes` value's `.buffer` owns its storage for both regular and raw query results.

### Next.js cached components

(7.6.0)

Prisma Client now defers reading the current time, fixing Next.js dynamic-usage errors in cached components.

### Update referential actions in generator metadata

(6.3.0)

The DMMF exposed by `@prisma/generator-helper` now includes the `onUpdate` referential action on relation fields, so custom generators can read it from the model metadata.

## Rust-free client and integration support

### Rust-free setup and supported databases

(6.7.0; Early Access)

Enable both `queryCompiler` and `driverAdapters` in the client generator to replace the Rust query engine. Generate the client and pass a driver adapter for your database to its constructor.

```prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["queryCompiler", "driverAdapters"]
  output          = "../generated/prisma"
}
```

(6.9.0)

The Rust-free Prisma Client moves from Early Access to Preview for PostgreSQL and SQLite.

(6.10.0; Preview)

The Rust-free Query Compiler now supports SQL Server through the new `@prisma/adapter-mssql` driver adapter and PlanetScale through `@prisma/adapter-planetscale`.

(6.11.0)

The Rust-free Prisma ORM Preview now supports MySQL, MariaDB, Neon, and CockroachDB. [Rust-free setup](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/no-rust-engine)

(6.16.0)

Replace the `queryCompiler` and `driverAdapters` Preview flags with `engineType = "client"` in the generator block to opt into the Rust-free client.

```prisma
generator client {
  provider   = "prisma-client"
  output     = "../src/generated/prisma"
  engineType = "client"
}
```

### Rust-free support for Prisma Postgres and Accelerate

(6.16.0)

Set `engineType = "client"` to use the Rust-free client with Prisma Postgres or Prisma Accelerate, including connection pooling and caching. Support for these integrations is available ahead of general availability.

## Constructing adapters

### Driver adapters accept driver options

(6.6.0)

Pass the driver's connection options directly to the adapter constructor. For LibSQL, pass the resulting adapter to `new PrismaClient({ adapter })`.

```ts
import { PrismaLibSQL } from '@prisma/adapter-libsql'

const adapter = new PrismaLibSQL({
  url: process.env.LIBSQL_DATABASE_URL!,
  authToken: process.env.LIBSQL_DATABASE_TOKEN,
})
```

### `better-sqlite3` driver adapter (Preview)

(6.7.0)

Use `PrismaBetterSQLite3` from `@prisma/adapter-better-sqlite3` with a SQLite file URL to connect Prisma Client through `better-sqlite3`.

```ts
import { PrismaBetterSQLite3 } from '@prisma/adapter-better-sqlite3'
import { PrismaClient } from './generated/prisma'

const adapter = new PrismaBetterSQLite3({ url: 'file:./prisma/dev.db' })
const prisma = new PrismaClient({ adapter })
```

### D1 and Turso/LibSQL schema commands (Early Access)

(6.6.0)

Connect the CLI through `migrate.adapter` in `prisma.config.ts`. Early Access is limited to `prisma db push`, `prisma db pull`, and `prisma migrate diff`.

```ts
import type { PrismaConfig } from 'prisma'
import { PrismaD1HTTP } from '@prisma/adapter-d1'
import 'dotenv/config'

type Env = {
  CLOUDFLARE_D1_TOKEN: string
  CLOUDFLARE_ACCOUNT_ID: string
  CLOUDFLARE_DATABASE_ID: string
}

export default {
  earlyAccess: true,
  schema: 'prisma/schema.prisma',
  migrate: {
    async adapter(env) {
      return new PrismaD1HTTP(env)
    },
  },
} satisfies PrismaConfig<Env>
```

## PostgreSQL adapters and connection settings

### PostgreSQL adapter accepts a connection string

(7.6.0)

Pass the database URL directly to the `PrismaPg` constructor.

```ts
import { PrismaPg } from '@prisma/adapter-pg'

const adapter = new PrismaPg(process.env.DATABASE_URL!)
```

### PostgreSQL prepared statement names

(7.6.0)

Set `statementNameGenerator` in the PostgreSQL adapter options to supply custom prepared statement names for `pg` statement caching. [Adapter option](https://github.com/prisma/prisma/pull/29395)

### PostgreSQL adapter type dependency and version range

(7.5.0)

`@prisma/adapter-pg` now installs `@types/pg` as a direct dependency, so a separate install is unnecessary for the adapter's types.

(7.6.0)

`@prisma/adapter-pg` now allows `@types/pg` versions in the `^8.16.0` range.

### PostgreSQL connection timeout

(7.0.0-guide)

Driver adapters inherit the driver's connection pool defaults. The `pg` pool defaults to `0` for its connection timeout, so set a five-second timeout in the adapter's pool options to retain the Prisma 6 default.

### PostgreSQL certificate validation

(7.0.0-guide)

The `pg` adapter validates TLS certificates by default. A certificate trust failure can surface as `P1010` (access denied). Set `NODE_EXTRA_CA_CERTS` to the database CA certificate file or launch Node with `--use-openssl-ca` to use the OpenSSL trust store.

### PostgreSQL missing-column errors

(7.6.0)

The PostgreSQL adapter extracts the column name for `ColumnNotFound` errors from both quoted and unquoted database messages.

## MariaDB connections and protocol settings

### MariaDB numeric conversion, protocol, and statement caching

(7.5.0)

`@prisma/adapter-mariadb` uses the binary MySQL protocol to avoid lossy numeric conversions.

(7.6.0)

Set `useTextProtocol: true` in the MariaDB adapter options to use the text protocol. The binary protocol is the default, and MariaDB statement caching is now disabled by default. [Adapter settings](https://github.com/prisma/prisma/pull/29392)

### Existing MariaDB connection pools

(7.10.0)

Pass an existing `mariadb` pool to the adapter, as in `new PrismaMariaDb(pool)`. The caller owns the pool by default. Set the adapter option `disposeExternalPool: true` to let Prisma close it.

### IPv6 in MariaDB connection URLs

(7.10.0)

Both `mysql://` and `mariadb://` URLs accepted by the MariaDB adapter support bracketed IPv6 hosts, as in `mariadb://user:password@[::1]:3306/app`.

### Non-ASCII database names in connection URLs

(7.4.0)

Connection URLs now decode percent-encoded database names, so a name such as `café` can be passed as `caf%C3%A9` in the URL.

## SQL Server adapter behavior

### Entra ID authentication for SQL Server

(6.17.0)

The SQL Server driver adapter accepts Entra ID authentication parameters. Set `authentication.type` to `'azure-active-directory-default'` to use `DefaultAzureCredential`.

```ts
import { PrismaMssql } from '@prisma/adapter-mssql'
import { PrismaClient } from '@prisma/client'

const adapter = new PrismaMssql({
  server: process.env.SQL_SERVER_HOST!,
  port: 1433,
  database: 'mydb',
  authentication: { type: 'azure-active-directory-default' },
  options: { encrypt: true },
})

const prisma = new PrismaClient({ adapter })
```

### Brace-escaped SQL Server passwords

(7.4.0)

The SQL Server adapter accepts brace-escaped passwords containing special characters in connection strings.

### Nullable binary fields on SQL Server

(7.9.0)

`@prisma/adapter-mssql` accepts `null` for optional `Bytes` fields backed by `@db.VarBinary` and sends it as a `VarBinary` parameter.

### SQL Server `VARCHAR` parameters

(7.8.0)

Prisma restores the missing `VARCHAR` casts for affected parameterized SQL Server queries.

## SQLite and adapter errors

### SQLite adapter upgrade

(7.3.0)

Upgrade the `better-sqlite3` driver adapter to 7.3.0. This release pins its `better-sqlite3` dependency to avoid a bug in SQLite 3.51.0.

### SQLite busy errors

(7.10.0)

With `@prisma/adapter-better-sqlite3`, previously unmapped SQLite result codes surface as typed database errors. The full `SQLITE_BUSY` family maps to socket timeout errors, with numeric extended result codes preserved when available.

### Unmapped driver errors use `P2039`

(7.9.0)

Unmapped database errors from driver adapters surface as `PrismaClientKnownRequestError` with code `P2039`. The error carries the original database error code and message.

### Unique constraint error metadata

(7.10.0)

For nested writes, `P2002` reports the Prisma model that violated the constraint in `meta.modelName`, including models with `@@map` or `@@schema`. The PostgreSQL adapter preserves the database constraint name, and Prisma Postgres Serverless prefers that name with parsed field names as a fallback.

### PostgreSQL deadlock and RESTRICT error codes

(7.10.0)

Handle SQLSTATE `40P01` deadlocks as Prisma `P2034` transaction conflicts. SQLSTATE `23001` RESTRICT violations surface as `P2003` and carry the field or constraint name when available.
