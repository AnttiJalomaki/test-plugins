# Schema Validation

## Package and imports

### `drizzle-zod` deprecation
Version boundary: Deprecated in drizzle-orm@1.0.0-beta.15

Install `zod` and import `createSelectSchema`, `createInsertSchema`, and `createUpdateSchema` from `drizzle-orm/zod`. The deprecated `drizzle-zod` package can still be used, and new updates go directly into Drizzle ORM.

Source: <https://orm.drizzle.team/docs/zod>

## Generating and customizing schemas

### Select schemas for views and enums
Version boundary: unversioned, documented as of 2026-12-20

Pass a view or a PostgreSQL enum directly to `createSelectSchema()` to validate the view's row shape or an individual enum value.

```ts
import { pgEnum, pgTable, pgView, text } from 'drizzle-orm/pg-core';
import { createSelectSchema } from 'drizzle-orm/zod';

const roles = pgEnum('roles', ['admin', 'basic']);
const users = pgTable('users', { name: text().notNull() });
const usersView = pgView('users_view').as((qb) => qb.select().from(users));
const roleSchema = createSelectSchema(roles);
const usersViewSchema = createSelectSchema(usersView);
```

Source: <https://orm.drizzle.team/docs/zod#select-schema>

### Field refinements and replacements
Version boundary: unversioned, documented as of 2026-12-20

Pass a callback in the second argument's field map to modify the generated field schema before Drizzle applies nullability and optionality. Pass a Zod schema in the same map to replace the entire field schema, including its nullability.

```ts
import { json, pgTable, text } from 'drizzle-orm/pg-core';
import { createSelectSchema } from 'drizzle-orm/zod';
import { z } from 'zod/v4';

const users = pgTable('users', { bio: text(), preferences: json() });
const userSchema = createSelectSchema(users, {
  bio: (schema) => schema.max(1000),
  preferences: z.object({ theme: z.string() }),
});
```

Source: <https://orm.drizzle.team/docs/zod#refinements>

### Zod instance and coercion options
Version boundary: unversioned, documented as of 2026-12-20

Use `createSchemaFactory({ zodInstance })` with an extended Zod instance so that field callbacks can use its methods. Set `coerce: true` to enable coercion across data types or pass an object to select types.

```ts
import { createSchemaFactory } from 'drizzle-orm/zod';

const { createInsertSchema } = createSchemaFactory({ coerce: { date: true } });
```

Source: <https://orm.drizzle.team/docs/zod#factory-functions>

## Generated validation rules

### Generated string constraints
Version boundary: unversioned, documented as of 2026-12-20

PostgreSQL `bit` accepts a nonempty string of zeroes and ones up to the configured width. Length-configured PostgreSQL and MySQL `char` require an exact length, while MySQL `tinytext`, `text`, `mediumtext`, and `longtext` use maximum string lengths of 255, 65,535, 16,777,215, and 4,294,967,295 respectively.

Source: <https://orm.drizzle.team/docs/zod#data-type-reference>

### Generated numeric bounds
Version boundary: unversioned, documented as of 2026-12-20

PostgreSQL `real` and MySQL `float` use signed 24-bit bounds, while PostgreSQL `doublePrecision`, MySQL `double` and `real`, and SQLite `real` use signed 48-bit bounds. MySQL's unsigned `float` and `double` use the corresponding unsigned ranges, and `year` accepts integers from 1901 through 2155.

Source: <https://orm.drizzle.team/docs/zod#data-type-reference>

### Vector and array dimensions
Version boundary: unversioned, documented as of 2026-12-20

PostgreSQL `vector` and `halfvec` generate number arrays whose length must match the configured dimensions, and `sparsevec` generates a string schema. A sized PostgreSQL column array generates an array of the base schema with the specified exact length.

Source: <https://orm.drizzle.team/docs/zod#data-type-reference>

### Shallow JSON validation
Version boundary: unversioned, documented as of 2026-12-20

The generated schemas for PostgreSQL `json` and `jsonb`, MySQL `json`, and SQLite JSON modes accept JSON primitives, records, and arrays. Record values and array elements use `z.any()`.

Source: <https://orm.drizzle.team/docs/zod#data-type-reference>
