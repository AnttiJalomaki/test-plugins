# Module development

## Manifest and lifecycle hooks

### Manifest translations
Version boundary: Changed in 20.0

Translations for manifest terms have moved from `base` to the translation files of the module that defines them.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Apps list ordering
Version boundary: unversioned, documented as of 2026-12-20

The manifest's integer `sequence` defaults to `100`. For example, `{"name": "Library", "sequence": 80}` places Library above modules that use the default in the Apps list.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html>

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

## Data loading and reinitialization

### Demo data loading default
Version boundary: Changed in Odoo Online 18.3

The default is to skip loading demo data.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Module reinitialization
Version boundary: Added in Odoo Online 18.4

The CLI's `reinit` option reinitializes modules.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>
