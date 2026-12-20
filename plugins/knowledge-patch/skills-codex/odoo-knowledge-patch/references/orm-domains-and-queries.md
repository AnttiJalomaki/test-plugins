# ORM domains and queries

## Field search and domain expressions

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

### Dynamic times in search domains
Version boundary: unversioned, documented as of 2026-12-20

Date and datetime domain values can use a relative expression in the user's timezone, starting optionally with `now` or `today` at midnight and followed by space-separated `+`, `-`, or `=` terms with a number and unit (`d`, `w`, `m`, `y`, `H`, `M`, `S`) or a lowercase weekday. Setting a component zeroes the lower time units, `+` and `-` on weekdays keep the current day when it matches, and `=` on a weekday uses the current Monday-based week, so `Domain('date_order', '>=', '=monday -1w')` selects dates from midnight on Monday of the previous week onward.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Transaction-independent domain optimization
Version boundary: unversioned, documented as of 2026-12-20

`domain.optimize(model)` uses field definitions to validate and simplify conditions without invoking model-specific overrides. Its result can be reused across transactions and serialized with `list()` for the client.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Comodel permissions in domains
Version boundary: Added in Odoo Online 19.3

A domain can use the `access` operator to check permissions on a relational field's comodel explicitly.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

## SQL expressions and joins

### SQL for computed fields
Version boundary: Added in Odoo Online 19.1

Define `Field.compute_sql` to provide SQL for a computed field. The ORM can then group and sort by that field.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### SQL in custom domains
Version boundary: Added in Odoo Online 18.4

Custom domains can supply SQL and can be combined with other domains.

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

## Grouping and ordering

### Numeric date parts in grouping and domains
Version boundary: Added in Odoo Online 17.3

Numeric date parts are available for grouping in `read_group()` and `_read_group()` and can also be used in domains.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Grouping and ordering by non-stored related fields
Version boundary: Added in Odoo Online 17.2

The ORM can group, aggregate, and order by non-stored related fields.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>
