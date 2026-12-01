# Data Model, Storage, and Adapters

[Return to the skill index](../SKILL.md).

## Adapter packages and initialization

### Minimal server entry point (1.4.0)

With an adapter such as Prisma, Drizzle, or MongoDB, import `betterAuth` from `better-auth/minimal` to omit Kysely from the server bundle. Use the main entry point for direct database connections.

### Standalone database adapters (1.5-guide)

The Drizzle, Prisma, Kysely, MongoDB, and memory adapters are available from `@better-auth/drizzle-adapter`, `@better-auth/prisma-adapter`, `@better-auth/kysely-adapter`, `@better-auth/mongo-adapter`, and `@better-auth/memory-adapter`. The main package still re-exports them. Importing an adapter directly allows using it with `better-auth/minimal`.

### Native transactions with direct database instances (1.7.1)

Passing a raw `better-sqlite3`, `node:sqlite`, `bun:sqlite`, `mysql2`, or `pg` instance as `database` now enables native adapter transactions. Plugins that require them, such as SCIM, work with the direct `database: new Database(...)` configuration.

### Database validation at startup and migration time (2026-09-better-auth-release-notes)

In 1.7.3, the Kysely, Drizzle, and Prisma adapters validate the database schema during initialization by default, including in production. Detected mismatches block auth requests, and `auth generate` can flag required fields the library never writes while `auth migrate` stops if those columns require manual repair.

### Optional custom-adapter methods (2026-09-better-auth-release-notes)

Custom database adapters can omit `consumeOne` and `incrementOne` again as of 1.7.3.

## Schema mapping, IDs, and field inference

### Physical schema names and field defaults

Map tables and columns with options such as `user: { modelName: "users", fields: { name: "full_name" } }`. API responses and database-hook payloads still use `user.name`. An additional field's `defaultValue` is applied in JavaScript and leaves the database column optional. Use `input: false` for fields such as roles that clients should never set.

### Client inference for additional fields

Use `inferAdditionalFields<typeof auth>()` in the client's `plugins` when it can import the server auth type. An independently built client can declare the same fields with `inferAdditionalFields({ user: { role: { type: "string", input: false } } })`.

### Per-model ID generation

Return `false` or `undefined` from the ID generator to let the database assign the ID for that model. A global `generateId: false` delegates every model. Under `"serial"`, use string IDs in API inputs and outputs even though the database uses numeric IDs.

```ts
advanced: {
  database: {
    generateId: ({ model }) =>
      model === "user" || model === "users" ? false : crypto.randomUUID(),
  },
}
```

## Queries and experimental joins

### Experimental joins and relation schemas (1.4.0)

Set `experimental.joins: true` and rerun database migrations or regenerate the adapter schema. The experimental option is available across adapters.

When using experimental joins, pass relation definitions as entries in `drizzleAdapter`'s `schema` object alongside the table definitions. The CLI can generate the relations or you can add them to your existing schema. Prisma schemas need the corresponding `@relation` definitions for their joins.

```ts
drizzleAdapter(db, {
  provider: "pg",
  schema: { user, session, userRelations, sessionRelations },
});
```

### Case-insensitive adapter predicates

Plugin authors can set `mode: "insensitive"` on individual string predicates with the Drizzle, Prisma, Kysely, MongoDB, and memory adapters.

```ts
const user = await adapter.findOne({
  model: "user",
  where: [{ field: "email", value: "user@example.com", mode: "insensitive" }],
});
```

### Drizzle schema keys and plural tables

The adapter resolves models and fields by the TypeScript keys in the supplied schema. For a table exported as `users`, pass `schema: { ...schema, user: schema.users }` while using the default model name, or configure `user.modelName: "users"`. Set `usePlural: true` on the adapter when all table keys are plural. A Drizzle field such as `email: varchar("email_address", { length: 255 })` can keep its `email` key even when the SQL column is `email_address`.

### Prisma updates with non-unique filters (2026-11-better-auth-release-notes)

In 1.7.21, the Prisma adapter's `update` changes a single matching row. Call `updateMany` to update every row matched by a non-unique filter. [Prisma update behavior](https://github.com/better-auth/better-auth/pull/12390)

## Secondary storage and verification records

### Verification records in secondary storage (1.5-guide)

With `secondaryStorage` configured, set `verification.storeInDatabase: false` to keep verification records only in secondary storage. `storeIdentifier: "hashed"` hashes identifiers globally. Use a default and overrides to apply different policies by identifier type.

```ts
verification: {
  storeInDatabase: false,
  storeIdentifier: {
    default: "plain",
    overrides: { "email-verification": "hashed", "password-reset": "hashed" },
  },
}
```

### Redis secondary storage

Configure `secondaryStorage: redisStorage({ client: redis, keyPrefix: "my-app:" })` with an ioredis client. The prefix defaults to `"better-auth:"`. A custom implementation provides async `get`, `set(key, value, ttl?)`, and `delete`, with TTLs in seconds. Return serialized strings if the Redis client automatically parses stored JSON.

## MongoDB

### MongoDB string IDs (1.4.0)

The MongoDB adapter supports string IDs in place of ObjectIDs.

### MongoDB transaction opt-in

Pass the originating `MongoClient` in the adapter options to enable transactions. Supplying only `client.db()` leaves transactions disabled.

```ts
const client = new MongoClient(process.env.MONGODB_URI!);
const auth = betterAuth({
  database: mongodbAdapter(client.db(), { client }),
});
```

### MongoDB index creation (2026-11-better-auth-release-notes)

In 1.7.21, the MongoDB adapter builds indexes for schema fields marked `unique` or `index`. If index creation fails, resolve duplicate values, conflicting indexes, or missing `createIndex` permission as applicable, then restart. [MongoDB indexes](https://github.com/better-auth/better-auth/pull/12299)

## SQL databases and D1

### Native Cloudflare D1 binding (1.5-guide)

Pass the Worker's D1 binding directly to `betterAuth({ database: env.DB })`. Atomic operations use D1 batches because D1 lacks interactive transactions.

### SQL Server dialect

Pass `{ dialect, type: "mssql" }` as `database`. The Kysely dialect takes Tarn pooling and a Tedious connection factory. Override its `DateTime` binding with `Tedious.TYPES.DateTime2`.

```ts
const dialect = new MssqlDialect({
  tarn: { ...Tarn, options: { min: 0, max: 10 } },
  tedious: {
    ...Tedious,
    connectionFactory: () => new Tedious.Connection(connectionConfig),
  },
  TYPES: { ...Tedious.TYPES, DateTime: Tedious.TYPES.DateTime2 },
});

const auth = betterAuth({ database: { dialect, type: "mssql" } });
```

### MySQL connection timezone

Set `timezone: "Z"` on the `mysql2` pool passed as the auth database to keep timestamp handling consistent in UTC.

```ts
const auth = betterAuth({
  database: createPool({ host, user, password, database, timezone: "Z" }),
});
```

### PostgreSQL migration schema selection

For a dedicated auth schema, create it and give the migration role access before connecting with `new Pool({ connectionString, options: "-c search_path=auth" })`. `SHOW search_path` should list `auth` first. Migration introspection scopes its table checks to that schema, so the CLI can create auth tables there even if `public` has tables with the same names.

### Explicit PostgreSQL schema selection (2026-09-better-auth-release-notes)

In 1.7.5, set `database.schemaName` to the target schema name for a direct PostgreSQL connection. For example, add `schemaName: "auth"` to the PostgreSQL database configuration.
