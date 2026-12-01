# Data Model, Storage, and Adapters

## Adapter setup and transactions

### Standalone database adapters

_Source: `1.5-guide`._

The Drizzle, Prisma, Kysely, MongoDB, and memory adapters are available from `@better-auth/drizzle-adapter`, `@better-auth/prisma-adapter`, `@better-auth/kysely-adapter`, `@better-auth/mongo-adapter`, and `@better-auth/memory-adapter`. The main package still re-exports them. Importing an adapter directly allows using it with `better-auth/minimal`.

### Native transactions with direct database instances

_Source: `1.7.1`._

Passing a raw `better-sqlite3`, `node:sqlite`, `bun:sqlite`, `mysql2`, or `pg` instance as `database` now enables native adapter transactions. Plugins that require them, such as SCIM, work with the direct `database: new Database(...)` configuration.

### Native Cloudflare D1 binding

_Source: `1.5-guide`._

Pass the Worker's D1 binding directly to `betterAuth({ database: env.DB })`. Atomic operations use D1 batches because D1 lacks interactive transactions.

### MongoDB transaction opt-in

Pass the originating `MongoClient` in the adapter options to enable transactions. Supplying only `client.db()` leaves transactions disabled.

```ts
const client = new MongoClient(process.env.MONGODB_URI!);
const auth = betterAuth({
  database: mongodbAdapter(client.db(), { client }),
});
```

### MongoDB string IDs

_Source: `1.4.0`._

The MongoDB adapter supports string IDs in place of ObjectIDs.

### MongoDB index creation

_Source: `2026-11-better-auth-release-notes`._

In 1.7.21, the MongoDB adapter builds indexes for schema fields marked `unique` or `index`. If index creation fails, resolve duplicate values, conflicting indexes, or missing `createIndex` permission as applicable, then restart. [MongoDB indexes](https://github.com/better-auth/better-auth/pull/12299)

### Drizzle schema keys and plural tables

The adapter resolves models and fields by the TypeScript keys in the supplied schema. For a table exported as `users`, pass `schema: { ...schema, user: schema.users }` while using the default model name, or configure `user.modelName: "users"`. Set `usePlural: true` on the adapter when all table keys are plural. A Drizzle field such as `email: varchar("email_address", { length: 255 })` can keep its `email` key even when the SQL column is `email_address`.

### Prisma updates with non-unique filters

_Source: `2026-11-better-auth-release-notes`._

In 1.7.21, the Prisma adapter's `update` changes a single matching row. Call `updateMany` to update every row matched by a non-unique filter. [Prisma update behavior](https://github.com/better-auth/better-auth/pull/12390)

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

### Explicit PostgreSQL schema selection

_Source: `2026-09-better-auth-release-notes`._

In 1.7.5, set `database.schemaName` to the target schema name for a direct PostgreSQL connection. For example, add `schemaName: "auth"` to the PostgreSQL database configuration.

## Experimental joins

### Experimental database joins

_Source: `1.4.0`._

Set `experimental.joins: true` and rerun database migrations or regenerate the adapter schema. The experimental option is available across adapters.

### Drizzle join schema

When using experimental joins, pass relation definitions as entries in `drizzleAdapter`'s `schema` object alongside the table definitions. The CLI can generate the relations or you can add them to your existing schema. Prisma schemas need the corresponding `@relation` definitions for their joins.

```ts
drizzleAdapter(db, {
  provider: "pg",
  schema: { user, session, userRelations, sessionRelations },
});
```

## Schema fields, inference, and identifiers

### Physical schema names and field defaults

Map tables and columns with options such as `user: { modelName: "users", fields: { name: "full_name" } }`. API responses and database-hook payloads still use `user.name`. An additional field's `defaultValue` is applied in JavaScript and leaves the database column optional. Use `input: false` for fields such as roles that clients should never set.

### Client inference for additional fields

Use `inferAdditionalFields<typeof auth>()` in the client's `plugins` when it can import the server auth type. An independently built client can declare the same fields with `inferAdditionalFields({ user: { role: { type: "string", input: false } } })`.

### Hidden custom fields in response types

_Source: `2026-10-better-auth-release-notes`._

Starting in 1.7.8, the inferred output schema excludes custom fields configured to be withheld from responses. [Output schema inference](https://github.com/better-auth/better-auth/pull/11565)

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

## Adapter queries and custom methods

### Case-insensitive adapter queries

Plugin authors can set `mode: "insensitive"` on individual string predicates with the Drizzle, Prisma, Kysely, MongoDB, and memory adapters.

```ts
const user = await adapter.findOne({
  model: "user",
  where: [{ field: "email", value: "user@example.com", mode: "insensitive" }],
});
```

### Optional custom-adapter methods

_Source: `2026-09-better-auth-release-notes`._

Custom database adapters can omit `consumeOne` and `incrementOne` again as of 1.7.3.

## Database hooks and verification writes

### Database before hooks

`databaseHooks` covers the `user`, `session`, and `account` models. A write's `before` hook can return `{ data: { ...data, name: data.name.trim() } }` to replace the payload, return `false` to cancel the operation, or throw an `APIError` to give the caller a specific failure.

### Database hooks run after commit

_Source: `1.5-guide`._

Database `create.after`, `update.after`, and `delete.after` hooks now run after the transaction commits. For additional writes that must commit atomically with the operation, call the adapter inside the main operation.

### Database after hooks without transactions

_Source: `2026-10-better-auth-release-notes`._

From 1.7.8, database after hooks run for writes that an adapter without transactions retains even when the enclosing request fails. [After-hook behavior](https://github.com/better-auth/better-auth/pull/11645)

### Verification writes and hook vetoes

_Source: `2026-11-better-auth-release-notes`._

In 1.7.29, `createVerificationValue` and `updateVerificationByIdentifier` both return `Promise<Verification | null>`. Guard against `null` before using the record when a hook vetoes a write or the update has no stored value. Verification update hooks also run on secondary storage, and a veto suppresses issuance of the associated code, link, token or challenge. [Create hook vetoes](https://github.com/better-auth/better-auth/pull/12958) · [Update hook vetoes](https://github.com/better-auth/better-auth/pull/12975)

## Secondary storage and verification records

### Redis secondary storage

Configure `secondaryStorage: redisStorage({ client: redis, keyPrefix: "my-app:" })` with an ioredis client. The prefix defaults to `"better-auth:"`. A custom implementation provides async `get`, `set(key, value, ttl?)`, and `delete`, with TTLs in seconds. Return serialized strings if the Redis client automatically parses stored JSON.

### Verification records in secondary storage

_Source: `1.5-guide`._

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
