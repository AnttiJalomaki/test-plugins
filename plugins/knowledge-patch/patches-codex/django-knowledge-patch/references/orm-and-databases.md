# ORM and Databases

## Database connections

### MySQL connection encoding (5.2)

MySQL connections default to `utf8mb4`. Set `DATABASES["default"]["OPTIONS"]["charset"] = "utf8mb3"` if a legacy database needs the previous connection encoding.

### Oracle connection pooling (5.2)

Enable Oracle connection pooling with `"OPTIONS": {"pool": True}` in the database configuration. The backend requires `oracledb` 2.3.0 or later.

## Fetching and saving model fields

### Fetching missing model fields (6.1)

Set the behavior with `QuerySet.fetch_mode()`. `FETCH_ONE` keeps the existing per-instance behavior, `FETCH_PEERS` fetches the missing field for peer instances from the same queryset, and `FETCH_RAISE` raises `FieldFetchBlocked` on access to a missing field.

```python
articles = Article.objects.only("id").fetch_mode(FETCH_PEERS)
```

### Deferred-field peer loading (2026-11-django-release-notes)

With `FETCH_PEERS`, accessing a deferred field now preserves peer values changed in memory or loaded explicitly with `refresh_from_db(fields=...)`. The fetch also handles peers whose database rows have been deleted.

### Field values after saving expressions (6.0)

After `save()`, Django refreshes generated fields and fields assigned expressions on SQLite, PostgreSQL, and Oracle. On MySQL and MariaDB, it defers those fields and fetches their values when accessed.

### Forced updates with no matching row (6.0)

Catch `Model.NotUpdated` when a forced update such as `instance.save(force_update=True)` affects zero rows.

### Repeatable field save hooks (6.0)

A single model save can call `Field.pre_save()` more than once. Keep custom implementations idempotent and free of side effects.

### Bulk creation with related primary keys (6.0.8)

On databases that support returning rows from bulk inserts, `bulk_create()` now works when you assign a related object that supplies the primary key, then save that object before the bulk insert.

### Database-enforced foreign-key deletion (6.1)

Set `ForeignKey.on_delete` to `DB_CASCADE`, `DB_SET_NULL`, or `DB_SET_DEFAULT` to have the database apply the deletion action.

```python
category = models.ForeignKey("Category", on_delete=models.DB_CASCADE)
```

### Custom field cache names (5.1)

Implement the `cache_name` cached property in custom `FieldCacheMixin` subclasses that override the deprecated `get_cache_name()` method.

## JSON, binary, and character fields

### Encoded JSON literals (5.1)

Pass Python values such as `{"enabled": True}` to `JSONField`, its lookups, and expressions. Support for supplying the same value as an already encoded JSON literal has been removed.

### Explicit JSON null (6.1)

Use `JSONNull` when an ORM expression needs an explicit JSON `null` value for a `JSONField`.

### Queries for top-level JSON nulls (deprecation-roadmap)

In Django 7.0, an exact lookup with `None` on a `JSONField` matches SQL `NULL`. Pass `JSONNull()` to match a top-level JSON `null`.

```python
from django.db.models import JSONNull

sql_nulls = Event.objects.filter(data=None)
json_nulls = Event.objects.filter(data=JSONNull())
```

### Negative JSON indexes on SQLite (6.0)

Use negative array indexes in SQLite `JSONField` paths, for example `Event.objects.filter(**{"data__tags__-1": "active"})`.

### Strict Base64 validation for binary fields (6.1)

`BinaryField` now validates Base64 input strictly, so malformed Base64 strings can fail where they previously decoded.

### Unlimited SQLite character fields (5.2)

SQLite allows `models.CharField()` without `max_length`, creating an unlimited `VARCHAR` column.

## Query expressions, ordering, and plans

### Window frame bounds and exclusions (5.1)

`RowRange(start=1, end=3)` selects following rows, and `RowRange(start=-3, end=-1)` selects preceding rows. Both `RowRange` and `ValueRange` accept `exclusion` to exclude the current row, a peer group, or ties from the frame.

### Ordering by annotation transforms (5.1)

An `order_by()` path can traverse an annotation such as a `JSONObject` key or an `ArrayAgg` index.

```python
from django.db.models.functions import JSONObject

queryset = queryset.annotate(sort_data=JSONObject(name="name")).order_by("sort_data__name")
```

### Set-returning ORM expressions (5.2)

Set `set_returning = True` on an expression that wraps a set-returning function to force subquery evaluation and preserve the rows produced by the function.

### Composite ORM expressions (5.2)

Set `allows_composite_expressions = True` on an expression that can consume a multi-column value such as a composite primary key.

### Composable PostgreSQL search terms (6.0)

Use `django.contrib.postgres.search.Lexeme` for automatically escaped full-text search terms that support prefix matching and weighting. Terms compose with `&`, `|`, and `~`, for example `Lexeme("django") & ~Lexeme("flask")`.

### UUID generation in database queries (6.1)

Use the `UUID4` and `UUID7` database functions to generate version 4 and version 7 UUIDs in SQL.

### PostgreSQL generic query plans (5.1)

Use `queryset.explain(generic_plan=True)` on PostgreSQL 16 or later to request a generic plan.

### Additional PostgreSQL explain options (5.2)

On PostgreSQL 17 or later, `QuerySet.explain()` accepts `memory` and `serialize`.

### Percent signs in query aliases (deprecation-roadmap)

In Django 7.0, a percent sign in a column or annotation alias raises `ValueError`. Use a name such as `completion_pct`.

### Field names for flat query results (deprecation-roadmap)

In Django 7.0, `values_list(flat=True)` raises `TypeError` without an explicit field. Use `queryset.values_list("pk", flat=True)` to retrieve primary keys.

## Aggregation

### PostgreSQL aggregate ordering (5.2)

Use `order_by=` in `ArrayAgg`, `JSONBAgg`, and PostgreSQL’s `StringAgg`. Their `ordering=` keyword is deprecated.

### Cross-backend string aggregation (6.0)

Import `StringAgg` from `django.db.models`. Pass a literal delimiter as `Value(", ")`, for example `StringAgg("title", delimiter=Value(", "), order_by="title")`. The PostgreSQL-specific class and its plain-string delimiter syntax are deprecated.

### Ordering custom aggregates (6.0)

Set `allow_order_by = True` on an `Aggregate` subclass whose SQL function accepts ordering. Custom PostgreSQL aggregates can migrate from the deprecated `OrderableAggMixin` to this API.

### Arbitrary non-null aggregate values (6.0)

`django.db.models.AnyValue("label")` selects an arbitrary non-null input value. It is supported on SQLite, MySQL, Oracle, and PostgreSQL 16 or newer.

### Bitwise aggregates (6.1)

Bitwise aggregation over rows is available on multiple database backends.

## Composite primary keys and relations

### Composite primary-key migrations (5.2-guide)

`makemigrations` can detect changes to an existing table’s composite key even when Django cannot apply the generated operations. Apply backend-specific SQL first and record the generated migration with `migrate --fake`, or pair the SQL and state operations in `SeparateDatabaseAndState`.

### Relations to composite primary keys (5.2-guide)

Use `ForeignObject` with explicit local columns to join to a composite key. This internal API supplies the ORM join, so manage the columns, constraints, indexes, and deletion behavior separately.

```python
from django.db import models


class LineItemNote(models.Model):
    order_id = models.CharField(max_length=20)
    product_id = models.IntegerField()
    item = models.ForeignObject(
        "OrderLineItem",
        from_fields=("order_id", "product_id"),
        to_fields=("order_id", "product_id"),
        on_delete=models.DO_NOTHING,
    )
```

### Multi-column relation checks (6.0)

An index, constraint, or `unique_together` entry naming a `ForeignObject` with multiple `from_fields` now fails system checks. Specify the component fields directly.

### Composite-key queries (6.0)

`QuerySet.raw()` supports models with composite primary keys. Subqueries returning a composite key can also be used with lookups such as `pk__exact`.

### Database functions on composite keys (5.2-guide)

`Count("pk")` accepts a composite key. A function that needs a single column, such as `Max`, raises `ValueError` for `"pk"` and can take a component field such as `Max("order_id")`.

### Composite primary keys in model forms (5.2-guide)

Include editable component fields in a `ModelForm` to accept their values. Listing the virtual `pk` in `Meta.fields` raises `FieldError`.

### Composite primary-key validation exclusions (5.2-guide)

Pass the component field names in `exclude` to `Model.clean_fields()`. To skip composite-key uniqueness validation, pass `exclude={"pk"}` to `Model.validate_unique()`.

### Discovering primary-key fields (5.2-guide)

Use `Model._meta.pk_fields` to get the fields that make up a primary key. It returns a one-element list for a single-column key and includes each component field for a composite key.

## Constraint validation

### Expression constraint validation (5.1)

Set `constraint_validation_compatible = False` on an expression wrapper to omit the wrapper during model constraint validation.

### Unique constraint error overrides (5.2)

`UniqueConstraint` now honors explicit `violation_error_code` and `violation_error_message` when validating unconditional constraints declared with `fields`.

### REST framework uniqueness validation (5.2-guide)

Django REST framework 3.16 improves generated serializer validators for `UniqueConstraint` declarations involving nullable fields or a `condition`.

## Migrations and schema changes

### Routing PostgreSQL extension migrations (6.0)

`CreateExtension` and its built-in subclasses accept `hints` for database routing, for example `UnaccentExtension(hints={"model_name": "article"})`.

### Re-squashing migrations (6.0)

`squashmigrations` can squash migrations that still have `replaces` entries, so you can generate another squash before transitioning the previous squash to a normal migration.

### Migration serialization (6.0)

Migration serialization supports `zoneinfo.ZoneInfo` instances and deconstructible objects whose keyword argument names are invalid Python identifiers.

### Dependencies when dropping columns (6.0)

The base and PostgreSQL schema editors now drop columns without `CASCADE`. Drop dependent objects such as unmanaged views before removing the column.

## Custom SQL and database backend hooks

### Parameters from custom SQL expressions (6.0)

Return a tuple of parameters from custom `as_sql()`, `process_lhs()`, and `process_rhs()` methods. Use `(*lhs_params, *rhs_params)` to combine inputs that may be lists on older Django versions.

### Decimal adaptation in database backends (5.2)

`BaseDatabaseOperations.adapt_decimalfield_value()` returns the supplied value unchanged. Custom backends that need decimal adaptation must implement it in their backend hook.

### Database backend returning hooks (6.0)

Custom backends should rename `return_insert_columns()` to `returning_columns()` and consolidate the old fetch hooks into `fetch_returned_rows(cursor, returning_params)`. Set `DatabaseFeatures.can_return_rows_from_update = True` if the backend supports `UPDATE … RETURNING`.

### Custom field placeholder hooks (deprecation-roadmap)

Django 7.0 removes the compatibility shim that let `Field.get_placeholder_sql()` call a custom field’s legacy `get_placeholder()` method. Implement `get_placeholder_sql()` for custom SQL placeholders.

### Test database creation (deprecation-roadmap)

Django 7.0 removes the `serialize` keyword from `BaseDatabaseCreation.create_test_db()`. Drop it from calls to the method and update custom backend overrides.
