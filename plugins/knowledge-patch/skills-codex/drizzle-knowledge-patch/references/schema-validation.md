# Schema Validation

## Integration and schema targets

### Built-in Zod integration
Starting with `drizzle-orm@1.0.0-beta.15`, install `zod` alongside the ORM and import the schema generators from `drizzle-orm/zod`. The deprecated `drizzle-zod` package still works, and future updates go to the built-in integration.

### Select schemas for views and enums
`createSelectSchema()` accepts PostgreSQL views and standalone enums. A view produces an object schema for its selected fields, and an enum produces a schema for its values.

```ts
import { pgEnum } from 'drizzle-orm/pg-core';
import { createSelectSchema } from 'drizzle-orm/zod';

const roles = pgEnum('roles', ['admin', 'basic']);
const roleSchema = createSelectSchema(roles);
roleSchema.parse('admin');
```

## Field customization and coercion

### Field refinements and replacements
In the second argument to a schema generator, a field callback runs before Drizzle applies the column's nullability and optionality. Passing a Zod schema directly takes over the whole field, so declare any required `.nullable()` or `.optional()` on that schema.

```ts
import { jsonb, pgTable, text } from 'drizzle-orm/pg-core';
import { createSelectSchema } from 'drizzle-orm/zod';
import { z } from 'zod/v4';

const profiles = pgTable('profiles', { bio: text(), settings: jsonb() });
const profileSchema = createSelectSchema(profiles, {
  bio: (schema) => schema.max(1000),
  settings: z.object({ theme: z.string() }).nullable(),
});
```

### Zod instance and coercion options
`createSchemaFactory({ zodInstance: z })` binds the returned generators to an extended Zod instance, so refinements can call its methods, such as `.openapi()` from `@hono/zod-openapi`. Use `coerce: true` for all supported coercions or pass a per-type map such as `{ date: true }` to generate `z.coerce.date()` for date-valued columns.

```ts
import { createSchemaFactory } from 'drizzle-orm/zod';
import { z } from '@hono/zod-openapi';

const { createInsertSchema } = createSchemaFactory({
  zodInstance: z,
  coerce: { date: true },
});
```

## Generated validation behavior

### Generated string constraints
PostgreSQL `bit({ dimensions })` generates `z.string().regex(/^[01]+$/).max(dimensions)`, so shorter nonempty bit strings can pass. PostgreSQL and MySQL `char({ length })` generate exact-length checks, and `varchar({ length })` generates a maximum-length check.

### Generated numeric bounds
The generated Zod schemas for PostgreSQL `real` and MySQL `float` use the signed 24-bit integer bounds, and PostgreSQL `doublePrecision`, MySQL `double` and `real`, and SQLite `real` use the signed 48-bit integer bounds. MySQL's unsigned `float` and `double` use the corresponding unsigned bounds, and `year()` validates integers from 1901 through 2155.

### Shallow JSON validation
Generated JSON validators check the top-level value as a JSON primitive, record, or array and accept arbitrary nested values. Supply a field refinement or replacement schema to enforce the nested shape.
