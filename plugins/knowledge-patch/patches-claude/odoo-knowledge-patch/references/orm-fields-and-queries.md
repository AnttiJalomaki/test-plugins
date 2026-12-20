# ORM fields and queries

## Field definitions and values

### Field storage initialization
Version boundary: unversioned, documented as of 2026-12-20

Set `init_storage` to the name of a function that initializes null values in the field's database column or initializes its relation. The hook cannot use the ORM, may call `model.pool.post_init` to run after other columns are initialized, and causes the ORM to recompute the field if it returns a truthy value.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Company checks on relational fields
Version boundary: unversioned, documented as of 2026-12-20

On a `Many2one` with `check_company=True`, the target's company must be compatible with the record's company for a regular field, or with the active company for a field that also sets `company_dependent=True`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Constraint messages with database diagnostics
Version boundary: unversioned, documented as of 2026-12-20

The error message in `models.Constraint("CHECK (x > y)", constraint_message)` can be a callable. Define `constraint_message(env, diag)` to receive the environment and the psycopg diagnostics.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Default copy function for name fields
Version boundary: Changed in 20.0

Fields now have a copy function. For a `Char` field named `name`, the default function adds `(copy)`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Field update and inverse order
Version boundary: Changed in Odoo Online 19.4

Both `create()` and `write()` order field updates and inverse calls by `(field.write_sequence, field_index)`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Binary field values in Python
Version boundary: Changed in Odoo Online 19.3

Binary field data now has the Python type `BinaryValue`. ORM code can pass the object through the data flow without encoding it as base64 at each step.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Binary field construction and write formats
Version boundary: unversioned, documented as of 2026-12-20

Use `BinaryBytes()` to construct a `BinaryValue` for assignment to a binary field. Binary fields also accept base64-encoded strings for RPC writes and retain support for writing `bytes` to the `raw` field, while `Model.read()` returns the field value as a base64-encoded string.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Multiple translations per write
Version boundary: Changed in Odoo Online 19.3

A single write can update translations for multiple languages.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

## Search domains

### Field search hooks and normalized operators
Version boundary: unversioned, documented as of 2026-12-20

A `search` hook on a stored or computed field must return a replacement domain for supported operators and should return `NotImplemented` for unsupported ones, so the ORM can try an equivalent operator. The ORM normalizes `=` to `in` before calling the hook and uses `in` or `not in` with `[True]` for Boolean conditions.

```python
def _search_partner_ref(self, operator, value):
    if operator not in ("in", "like"):
        return NotImplemented
    return [("partner_id.ref", operator, value)]
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### SQL in custom domains
Version boundary: Added in Odoo Online 18.4

Custom domains can supply SQL and can be combined with other domains.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Dynamic times in search domains
Version boundary: unversioned, documented as of 2026-12-20

Date and datetime domain values can use a relative expression in the user's timezone, starting optionally with `now` or `today` at midnight and followed by space-separated `+`, `-`, or `=` terms with a number and unit (`d`, `w`, `m`, `y`, `H`, `M`, `S`) or a lowercase weekday. Setting a component zeroes the lower time units, `+` and `-` on weekdays keep the current day when it matches, and `=` on a weekday uses the current Monday-based week, so `Domain('date_order', '>=', '=monday -1w')` selects dates from midnight on Monday of the previous week onward.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Transaction-independent domain optimization
Version boundary: unversioned, documented as of 2026-12-20

`domain.optimize(model)` uses field definitions to validate and simplify conditions without invoking model-specific overrides. Its result can be reused across transactions and serialized with `list()` for the client.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

## SQL, grouping, and sorting

### SQL for computed fields
Version boundary: Added in Odoo Online 19.1

Define `Field.compute_sql` to provide SQL for a computed field. The ORM can then group and sort by that field.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Literal percent signs in SQL
Version boundary: unversioned, documented as of 2026-12-20

The `SQL` wrapper requires `%%` for a literal percent sign even when the SQL has no parameters, as in `SQL("name LIKE 'A%%'")`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### SQL joins through query fields
Version boundary: unversioned, documented as of 2026-12-20

`Query(model)` exposes model fields through `query.table`. Chaining a field through a relation adds the join automatically, and `select()` returns the resulting `SQL` object.

```python
from odoo.models import Query

query = Query(self.env["res.partner"])
rows = self.env.execute_query(query.select(query.table.name, query.table.country_id.name))
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Numeric date parts in grouping and domains
Version boundary: Added in Odoo Online 17.3

Numeric date parts are available for grouping in `read_group()` and `_read_group()` and can also be used in domains.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Grouping and ordering by non-stored related fields
Version boundary: Added in Odoo Online 17.2

The ORM can group, aggregate, and order by non-stored related fields.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Multi-field recordset sorting
Version boundary: unversioned, documented as of 2026-12-20

`records.sorted("name DESC NULLS LAST, id")` returns a recordset sorted by multiple fields using a comma-separated order string, with optional `ASC` or `DESC` and `NULLS FIRST` or `NULLS LAST` on each field.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>
