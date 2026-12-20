# Upgrade modules, models, and fields

## Module and model moves, merges, and removals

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

## Field removal and reference updates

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
