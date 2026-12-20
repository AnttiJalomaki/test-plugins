# Access control and module setup

## Access rights and group privileges

### Access right records
Version boundary: unversioned, documented as of 2026-12-20

Define access entries on `ir.access`. Set `operation` to a subsequence of `crud` (create, read, update, delete), such as `r` for read or `cd` for create and delete.

```xml
<odoo>
    <record id="access_company_internal_read" model="ir.access">
        <field name="name">Read allowed companies</field>
        <field name="model_id" ref="base.model_res_company"/>
        <field name="group_id" ref="base.group_user"/>
        <field name="operation">r</field>
        <field name="domain">[('id', 'in', company_ids)]</field>
    </record>
</odoo>
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Global restrictions and group grants
Version boundary: unversioned, documented as of 2026-12-20

An empty `group_id` makes an access entry a restriction for every user. For the given model and operation, a record must satisfy every global restriction and at least one grant from a group the user belongs to directly or through `implied_ids`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Access right domain evaluation
Version boundary: unversioned, documented as of 2026-12-20

An unset `domain` behaves like `[]` and matches every record of the model. The Python expression can use `time` (the Python module), `user` (a singleton recordset), `company_id` (the selected company's ID), and `company_ids` (a list of IDs of all companies the user can access).

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

### Group privileges on the user form
Version boundary: unversioned, documented as of 2026-12-20

`res.groups.privilege_id` associates groups with an app and presents them as an exclusive selection on the user form.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html>

## Manifests and lifecycle hooks

### Module lifecycle hook signatures
Version boundary: unversioned, documented as of 2026-12-20

`pre_init_hook`, `post_init_hook`, and `uninstall_hook` each take only `env` and run before installation, immediately after installation, and after uninstallation, respectively. Their manifest values should name functions defined in the module's `__init__.py`, and the hooks should only be used when required setup or cleanup is extremely difficult or impossible through the API.

```python
# __manifest__.py
{"name": "Library", "post_init_hook": "setup_library"}

# __init__.py
def setup_library(env):
    pass
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html>

### Apps list ordering
Version boundary: unversioned, documented as of 2026-12-20

The manifest's integer `sequence` defaults to `100`. For example, `{"name": "Library", "sequence": 80}` places Library above modules that use the default in the Apps list.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html>

### Manifest translations
Version boundary: Changed in 20.0

Translations for manifest terms have moved from `base` to the translation files of the module that defines them.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

## Module reinitialization and demo data

### Module reinitialization
Version boundary: Added in Odoo Online 18.4

The CLI's `reinit` option reinitializes modules.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Demo data loading default
Version boundary: Changed in Odoo Online 18.3

The default is to skip loading demo data.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>
