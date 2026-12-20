# ORM fields and records

## Binary field values and formats

### Binary field filenames and RPC format
Version boundary: Changed in 20.0

`BinaryValue` now exposes `filename`. The RPC format for binary fields also changed.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Binary field values in Python
Version boundary: Changed in Odoo Online 19.3

Binary field data now has the Python type `BinaryValue`. ORM code can pass the object through the data flow without encoding it as base64 at each step.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Binary field construction and write formats
Version boundary: unversioned, documented as of 2026-12-20

Use `BinaryBytes()` to construct a `BinaryValue` for assignment to a binary field. Binary fields also accept base64-encoded strings for RPC writes and retain support for writing `bytes` to the `raw` field, while `Model.read()` returns the field value as a base64-encoded string.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

## Field initialization, copying, and writes

### Field storage initialization
Version boundary: unversioned, documented as of 2026-12-20

Set `init_storage` to the name of a function that initializes null values in the field's database column or initializes its relation. The hook cannot use the ORM, may call `model.pool.post_init` to run after other columns are initialized, and causes the ORM to recompute the field if it returns a truthy value.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Default copy function for name fields
Version boundary: Changed in 20.0

Fields now have a copy function. For a `Char` field named `name`, the default function adds `(copy)`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Field update and inverse order
Version boundary: Changed in Odoo Online 19.4

Both `create()` and `write()` order field updates and inverse calls by `(field.write_sequence, field_index)`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Multiple translations per write
Version boundary: Changed in Odoo Online 19.3

A single write can update translations for multiple languages.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

## Relational fields and constraints

### Accessible records in x2many fields
Version boundary: Changed in Odoo Online 19.3

Reading a `One2many` or `Many2many` field returns only the related records accessible to the caller.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Company checks on relational fields
Version boundary: unversioned, documented as of 2026-12-20

On a `Many2one` with `check_company=True`, the target's company must be compatible with the record's company for a regular field, or with the active company for a field that also sets `company_dependent=True`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Constraint messages with database diagnostics
Version boundary: unversioned, documented as of 2026-12-20

The error message in `models.Constraint("CHECK (x > y)", constraint_message)` can be a callable. Define `constraint_message(env, diag)` to receive the environment and the psycopg diagnostics.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

## Recordset ordering and website lookup

### Multi-field recordset sorting
Version boundary: unversioned, documented as of 2026-12-20

`records.sorted("name DESC NULLS LAST, id")` returns a recordset sorted by multiple fields using a comma-separated order string, with optional `ASC` or `DESC` and `NULLS FIRST` or `NULLS LAST` on each field.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html>

### Website lookup from models
Version boundary: Changed in Odoo Online 19.4

The website is available to model code as `self.env.website`. This replaces the model code's use of `request` for website lookup.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>
