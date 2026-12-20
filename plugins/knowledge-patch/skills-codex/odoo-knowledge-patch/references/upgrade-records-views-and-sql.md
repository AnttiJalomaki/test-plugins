# Upgrade records, views, and SQL

## External IDs and XML records

### External IDs for referenced records during cleanup
Version boundary: Changed in saas~18.1

`delete_unused()` keeps referenced records, marks them `noupdate=True`, and checks cascade-deleted children for references before deleting a parent. Through Odoo 18.0 it keeps the XML IDs of records that cannot be deleted by default, while from `saas~18.1` you need `util.delete_unused(cr, "library.old_record", keep_xmlids=True)` to retain those IDs.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Binding XML IDs to existing data
Version boundary: unversioned, documented as of 2026-12-20

`util.ensure_xmlid_match_record(cr, "library.book_legacy", "library.book", {"id": 123})` creates or repoints an XML ID when it finds a matching record, helping avoid duplicates when a module takes ownership of existing records. It leaves the database alone if no match exists.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Merging XML IDs and redirecting references
Version boundary: unversioned, documented as of 2026-12-20

`util.rename_xmlid(cr, "old_app.rule", "new_app.rule", on_collision="merge")` merges references when the target ID exists and preserves the records themselves, while the default `"fail"` raises. To redirect direct and indirect references by database ID, use `util.replace_record_references_batch(cr, {old_id: new_id}, "old.item", model_dst="new.item")`, with `model_dst` required for a different target model and XML IDs redirected by default.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Reloading XML data during an upgrade
Version boundary: unversioned, documented as of 2026-12-20

`util.update_record_from_xml(cr, "library.default_rule", fields={"name"})` reloads the declared field even for a `noupdate` record, using NULL or its default if it is absent from the declaration and disabling automatic creation by default when `fields` is supplied. Run it only once all models referenced by the declaration are loaded, normally in `post-` or `end-`, and set `from_module` if the XML definition is in another module's manifest.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Preserving customized XML records
Version boundary: unversioned, documented as of 2026-12-20

`util.if_unchanged(cr, "library.default_rule", util.update_record_from_xml)` calls the reload only for an unchanged record and marks a changed record `noupdate=True`. The change check looks for `write_date > create_date + interval` before the current upgrade started, defaults to a one-minute interval, and can yield a false positive if an earlier upgrade updated the record and the current upgrade has left it alone.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## Views and themes

### Editing view XML in place
Version boundary: unversioned, documented as of 2026-12-20

Use `skippable_cm()` with `edit_view()` because the latter may yield nothing, including when an XML ID selects a view with `noupdate=False` unless `skip_if_not_noupdate=False` is passed. Edits are written back on exit and also update translated architectures, while the default `active="auto"` activates a view selected by XML ID and preserves the state of a view selected by database ID.

```python
with util.skippable_cm(), util.edit_view(cr, xmlid="library.book_form") as arch:
    arch.set("string", "Library Book")
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Removing view hierarchies
Version boundary: unversioned, documented as of 2026-12-20

`util.remove_views(cr, "library.old_form", "library.old_list")` also handles inherited and multi-website copy-on-write views. The linked XML ID determines whether a child or website copy is deleted as a module-owned view or disabled as a user-defined view.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Theme removal phases
Version boundary: unversioned, documented as of 2026-12-20

`util.uninstall_theme(cr, "theme_example")` uninstalls the theme and removes it from websites, and can only run in a `post-` script of `website`. `util.remove_theme(cr, "theme_example")` also requires a `post-` script.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## SQL changes, cache, and transactions

### Rewriting translated JSONB values
Version boundary: unversioned, documented as of 2026-12-20

`replace_in_all_jsonb_values()` can replace values across all translations of a field, with `PGRegexp` for a PostgreSQL regular expression and `<number>` for a captured group in the replacement. An SQL `extra_filter` must use the `t` table alias and can include `{parallel_filter}`.

```python
util.replace_in_all_jsonb_values(
    cr, "product_template", "name", util.PGRegexp(r"^Old (.+)$"), "New <1>",
    extra_filter="t.active",
)
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### ORM cache after SQL changes
Version boundary: unversioned, documented as of 2026-12-20

`util.env(cr)` creates an ORM environment while retaining the superuser's empty-context cache on the cursor. Cache invalidation may be necessary after each direct database change.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Transaction strategy for bulk ORM work
Version boundary: unversioned, documented as of 2026-12-20

`util.iter_browse(util.env(cr)["library.book"], ids, strategy="flush")` can iterate or call model methods in chunks, and defaults to flushing after each chunk with `"commit"` available to commit each chunk. `util.recompute_fields(cr, "library.book", ["score"], ids=ids, strategy="flush")` defaults instead to `"auto"`, which chooses between flush and commit, and accepts a SQL `query` instead of `ids` when processing in ascending ID order is acceptable.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Formatting SQL identifiers and column lists
Version boundary: unversioned, documented as of 2026-12-20

`format_query()` uses Python format placeholders and quotes plain string arguments as SQL identifiers. `get_columns()` returns a composable `ColumnList`, excludes `id` by default, and lets you add an alias or commas for use within a query.

```python
columns = util.get_columns(cr, "res_partner")
cr.execute(util.format_query(
    cr, "SELECT p.id{cols} FROM {table} p",
    cols=columns.using(alias="p", leading_comma=True), table="res_partner",
))
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Creating a column with a foreign key
Version boundary: unversioned, documented as of 2026-12-20

`util.create_column(cr, "library_book", "partner_id", util.AUTO, fk_table="res_partner", on_delete_action="SET NULL")` infers the type from the referenced table's `id`. The helper logs a type mismatch for a column that already exists and can update its foreign key to match.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Table constraints and module metadata
Version boundary: unversioned, documented as of 2026-12-20

`util.remove_constraint(cr, "library_book", "code_unique")` also removes the associated `ir_model_constraint` records and XML IDs. If the literal constraint name is absent, it tries the ORM's `{table}_{name}` form.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Parallel SQL transaction behavior
Version boundary: unversioned, documented as of 2026-12-20

`parallel_execute()` commits the cursor and retries failing queries sequentially on a concurrency issue. `explode_execute()` inserts a bucket condition at `{parallel_filter}` or in the last `WHERE` clause, and callers must keep buckets from updating the same records and should avoid using it for deletes on self-referencing tables.

```python
util.explode_execute(
    cr,
    "UPDATE res_users u SET active = FALSE WHERE u.login = 'demo' AND {parallel_filter}",
    table="res_users", alias="u",
)
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>
