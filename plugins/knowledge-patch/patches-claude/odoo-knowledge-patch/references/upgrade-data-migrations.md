# Upgrade data migrations

## Modules and models

### Module merge collisions
Version boundary: unversioned, documented as of 2026-12-20

`merge_module()` moves references and records to the destination and updates the dependencies of modules that depend on the source by default. It preserves the records themselves and drops conflicting source XML IDs unless you give their names a new mapping, as in `util.merge_module(cr, "old_app", "new_app", xmlid_mapping={"default_rule": "legacy_rule"})`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Moving a model between modules
Version boundary: unversioned, documented as of 2026-12-20

Use `util.move_model(cr, "library.book", "old_app", "new_app", move_data=True, keep=["old_app.demo_book"])` to change the module that owns a model and reassign its records' external identifiers, with any IDs in `keep` left where they are. Reassigning record XML IDs is opt-in via `move_data`, and the helper raises if the destination module is not installed because the move may concern an override.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Merging model references
Version boundary: unversioned, documented as of 2026-12-20

Model operations are best done in the involved modules' `pre-` scripts. `util.merge_model(cr, "old.item", "new.item", drop_table=False, fields_mapping={"old_code": "code"})` moves references and removes the source model, but the source rows must be moved separately if needed and the source table is dropped by default.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Many2many tables on model rename
Version boundary: Changed in saas~18.1

When `util.rename_model()` also renames the model table, the default `ignored_m2ms="ALL_BEFORE_18_1"` skips all Many2many tables through Odoo 18.0 and skips none from `saas~18.1` onward. An explicit list overrides that behavior on either side of the boundary, so `util.rename_model(cr, "old.item", "new.item", ignored_m2ms=[])` includes all Many2many tables.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Retaining a removed model's table
Version boundary: unversioned, documented as of 2026-12-20

`util.remove_model(cr, "old.item", drop_table=False, ignore_m2m="*")` removes the model and its references while keeping its table and all Many2many tables. Some required indirect references are redirected to the empty unknown-model placeholder.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## Fields and saved references

### Removing fields inherited from a mixin
Version boundary: unversioned, documented as of 2026-12-20

`util.remove_inherit_from_model(cr, "library.book", "old.mixin", keep=("legacy_code",), with_inherit_parents=False)` removes fields supplied by the mixin from the model and its descendants while preserving `legacy_code`. The default also removes fields supplied by the mixin's parents, and `skip_inherit` can exempt descendant models.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Keeping column data after field removal
Version boundary: unversioned, documented as of 2026-12-20

Field operations are best done in `pre-` scripts, but `util.remove_field(cr, "library.book", "legacy_code", drop_column=False)` lets a `post-` script read and then drop the old column. Removal applies to inheriting models unless excluded via `skip_inherit`, and for binary fields you can use `keep_as_attachments=True` to keep the data as attachments.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Preserving retiring values in chatter
Version boundary: unversioned, documented as of 2026-12-20

`util.dump_field_to_chatter(cr, "res_partner", "team_id", label="Former Sales Team", fk_display="name")` saves the value in each record's chatter before the column is dropped and displays the related name and ID for the foreign key. If `mail` is absent, values are written to an existing `fallback_column` when supplied, and otherwise no values are saved.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Rewriting saved field references and domains
Version boundary: unversioned, documented as of 2026-12-20

`rename_field()` also rewrites stored references such as filters, server actions, related fields, and domains by default, while `update_field_usage()` can redirect those references to an existing field. A `domain_adapter` must accept `(leaf, in_or, negated)` and return a replacement domain in which the utility will rename the field automatically, and it is called for terminal field matches unless `adapt_domains(..., force_adapt=True)` allows matches anywhere in the relational path.

```python
def adapt_status(leaf, in_or, negated):
    field, operator, value = leaf
    if operator == "=" and value == "open":
        value = "in_progress"
    return [(field, operator, value)]

util.rename_field(cr, "library.book", "old_status", "status", domain_adapter=adapt_status)
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Remapping selection values
Version boundary: unversioned, documented as of 2026-12-20

`util.change_field_selection_values(cr, "library.book", "status", {"open": "in_progress"})` rewrites selection values and their references in saved domains. Use `skip_inherit="*"` to skip all inheriting models, or pass specific models to exclude.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## XML IDs and XML data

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

## Bulk data and SQL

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
