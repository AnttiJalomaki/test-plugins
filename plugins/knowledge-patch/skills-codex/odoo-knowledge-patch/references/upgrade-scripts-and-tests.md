# Upgrade scripts and tests

## Script placement, loading, and module states

### Upgrade script phases and ordering
Version boundary: unversioned, documented as of 2026-12-20

During a module update, Odoo runs scripts in version directories above the installed version and at or below the updated version, passing `migrate(cr, version)` the cursor and the installed module version. Within a version and phase, filenames run in lexical order: `pre-10-fields.py` runs before the module loads, `post-10-data.py` after the module and its dependencies are loaded and updated, and `end-10-links.py` after all modules are loaded and updated for that version.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_scripts.html>

### Upgrade script directory name
Version boundary: Added in Odoo 13

Odoo also recognizes `upgrades` as the top-level script directory and prefers that name, for example `awesome_partner/upgrades/17.0.2.0/pre-10-fields.py`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_scripts.html>

### Loading Upgrade utils
Version boundary: unversioned, documented as of 2026-12-20

Prepend the checkout's `src` directory to the comma-separated `--upgrade-path` to make `odoo.upgrade.util` and `odoo.upgrade.testing` available. You can also install the package with pip, and on Odoo.sh the recommended approach is to put `odoo_upgrade @ git+https://github.com/odoo/upgrade-util@master` in the custom repository's `requirements.txt`.

```sh
./odoo-bin --upgrade-path=/path/to/upgrade-util/src,/path/to/other/upgrade/scripts
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Module operations before base loads
Version boundary: Added in Odoo 16

`--pre-upgrade-scripts` runs scripts before `base` loads. Most module renames, merges, and removals should run in a `base` script so module metadata is ready by the time `base` is upgraded, and the CLI option is the recommended way to perform these operations after a major upgrade.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Upgrade scripts on fresh installation
Version boundary: unversioned, documented as of 2026-12-20

Use `util.force_upgrade_of_fresh_module(cr, "new_module")` to run a freshly installed module's upgrade scripts, such as when it takes over data during a module split. The default `init=True` puts it in init mode, which ignores `noupdate` flags in both XML files and `ir_model_data`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Pending module installation and upgrade states
Version boundary: unversioned, documented as of 2026-12-20

`util.modules_installed(cr, "sale", "stock")` checks whether all named modules are installed and counts modules marked for installation or upgrade as installed. `util.force_install_module(cr, "new_app", if_installed=["sale", "stock"])` can condition a forced installation on those modules and returns the new module state.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## Script reuse and upgrade reports

### Reusing code from another upgrade script
Version boundary: unversioned, documented as of 2026-12-20

`util.import_script("library/17.0.2.0/pre-10-fields.py")` loads a script available on the upgrade path as a Python module whose functions you can reuse. The path is relative in `module/version/file.py` form, and you can override the derived module name with `name=`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Running once across a multi-step upgrade
Version boundary: unversioned, documented as of 2026-12-20

With `ODOO_UPG_DB_SOURCE_VERSION` and `ODOO_UPG_DB_TARGET_VERSION` set, `util.once("17.0", "18.0")` matches only the first step whose destination lies within the inclusive interval, with `None` defaulting that bound to the upgrade source or target. Without those variables it checks the current version and treats `None` as unbounded, and in either case you must specify at least one bound.

```python
@util.once("17.0", "18.0")
def migrate(cr, version):
    util.rename_field(cr, "sale.order", "old_name", "new_name")
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Upgrade report entries
Version boundary: unversioned, documented as of 2026-12-20

`util.report_message("Reassigned legacy records.", category="Data", format="text")` adds a post-upgrade entry visible in the Administrator channel, with escaped `text`, raw `html`, or `md` and `rst` rendered to HTML. `report_with_list()` accepts query rows with named placeholders and optional record links, skips empty lists, and defaults to displaying up to 100 records.

```python
util.report_with_list(
    summary="Reassigned legacy records.", data=rows, columns=("id", "name"),
    row_format="Reassigned {partner_link}",
    links={"partner_link": ("res.partner", "id", "name")},
)
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

## Upgrade and integrity testing

### Upgrade test discovery and test cases
Version boundary: unversioned, documented as of 2026-12-20

Put `test_*.py` files in `<upgrade-path>/<module>/tests/` with an `__init__.py` so they are discovered for the upgraded module. A development-only `UpgradeCase` persists the JSON-serializable return from `prepare()` and passes it into `check()`, while an `IntegrityCase` compares the JSON-serializable return from `invariant()` before and after the upgrade.

```python
from odoo.upgrade.testing import IntegrityCase

class UserCount(IntegrityCase):
    def invariant(self):
        return self.env["res.users"].search_count([])
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Upgrade test tags and execution order
Version boundary: unversioned, documented as of 2026-12-20

With standard modules already upgraded, prepare on the target Odoo version, update the custom modules, then check using the same upgrade path. You must not run `UpgradeCase.prepare()` before submitting a database for a production upgrade.

```sh
./odoo-bin -d DB --upgrade-path=upgrade-util/src,myupgrades --test-tags=upgrade.test_prepare --stop
./odoo-bin -d DB --upgrade-path=upgrade-util/src,myupgrades -u mymodule --stop
./odoo-bin -d DB --upgrade-path=upgrade-util/src,myupgrades --test-tags=upgrade.test_check --stop
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Integrity test tags
Version boundary: unversioned, documented as of 2026-12-20

`--test-tags=upgrade.test_prepare` prepares both `UpgradeCase` and `IntegrityCase` tests. Use `--test-tags=integrity_case.test_prepare` to prepare just the integrity cases, and `--test-tags=integrity_test.test_check` to check them.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>

### Version windows for upgrade tests
Version boundary: unversioned, documented as of 2026-12-20

`@change_version("saas~17.2")` restricts test preparation to versions from `17.0` up to but excluding `saas~17.2`, and the check to `saas~17.2` up to but excluding the next major version, `18.0`. Do not use the decorator on tests for same-major-version upgrades, because the tests will not run.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>
