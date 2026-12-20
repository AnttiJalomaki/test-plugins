---
name: odoo-knowledge-patch
description: >-
  Use when configuring Odoo apps, developing modules, or running upgrades.
  Covers Odoo 19.0 and 20.0 changes, Odoo Online version boundaries, and
  developer reference guidance.
---

# Odoo knowledge patch

## Reference index

- Access records, domains, groups, and app permissions. [Access control and permissions](references/access-control-and-permissions.md)
- Field hooks, binary values, search domains, and SQL. [ORM fields and queries](references/orm-fields-and-queries.md)
- Manifest translations, installation hooks, demo data, and reinitialization. [Module development](references/module-development.md)
- JavaScript modules, asset loading, QWeb, and Owl. [Frontend assets and components](references/frontend-assets-and-components.md)
- List and search views, field widgets, Kanban cards, and scheduling. [Views and widgets](references/views-and-widgets.md)
- List exports, offline edits, contact identifiers, translations, and messages. [Data entry and communication](references/data-entry-and-communication.md)
- Taxes, reconciliation, reporting, valuation, and local integrations. [Accounting and localizations](references/accounting-and-localizations.md)
- Stock routing, replenishment, purchase orders, and production. [Inventory and manufacturing](references/inventory-and-manufacturing.md)
- Sales lines, pricelists, Rental, Subscriptions, and payment providers. [Sales and payments](references/sales-and-payments.md)
- Website selection, forms, localization, and storefront behavior. [Websites and eCommerce](references/websites-and-ecommerce.md)
- Contracts, attendance, payroll, time off, Field Service, and Maintenance. [Employees and Planning](references/employees-and-planning.md)
- Server actions, AI, MCP, Sign, and reports. [Automation and Studio](references/automation-and-studio.md)
- Script directories, module states, reports, and upgrade test execution. [Upgrade scripts and tests](references/upgrade-scripts-and-tests.md)
- Module and model moves, fields, XML IDs, views, and SQL updates. [Upgrade data migrations](references/upgrade-data-migrations.md)

## Breaking changes and removals

### Access right domains
Version boundary: Changed in 20.0

Odoo removed record rules. A domain on the access right itself now determines which records the right applies to.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Removal of `Model._table_query`
Version boundary: Removed in 20.0

Models can no longer define their SQL query through `Model._table_query`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Binary field filenames and RPC format
Version boundary: Changed in 20.0

`BinaryValue` now exposes `filename`. The RPC format for binary fields also changed.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Chatter tracking values
Version boundary: Removed in 20.0

Odoo generates tracking messages on the fly and uses the new framework for features such as burndown charts and stage durations. Administrators who still need tracking values can install a dedicated module.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Contact Mobile field
Version boundary: Removed in 19.0

Odoo removed the **Mobile** field from the Contacts model and logged its value in the chatter.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Product and contact blocking messages
Version boundary: Removed in 19.0

Product and contact messages support warnings only. These warnings appear at the top of the screen and allow users to continue.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Units of measure and product packaging
Version boundary: Changed in 19.0

Product units and product packaging now share one model. Odoo removed unit-of-measure categories.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Tax replacement by fiscal position
Version boundary: Changed in 19.0

Tax mappings on fiscal positions were removed. Each tax now declares its applicable fiscal positions (empty means all) and the taxes from other positions it replaces. Odoo always evaluates fiscal positions in sequence order and filters them for applicability.

By default, invoice tax choices are filtered by the current fiscal position and exclude taxes replaced in that position. Additional taxes are available through **Search More**. By default, product tax choices are filtered by the first fiscal position, Domestic.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Bank account journal entries
Version boundary: Changed in 20.0

All journal entries that affect bank accounts must originate from bank transactions.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Expense reports
Version boundary: Removed in 19.0

Select multiple expenses in the list view to submit, approve, or post them together. Posting multiple employee-paid expenses together generates one bill per employee.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Payroll work entries and Planning integration
Version boundary: Removed in 20.0

Payroll work entries and the Planning–Payroll integration were removed. Work entry types and time off types were merged.

Source: <https://www.odoo.com/odoo-20-release-notes>

### eCommerce shipping address setting
Version boundary: Removed in 19.0

Product type now determines automatically whether checkout shows a secondary address and delivery methods.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Mondial Relay pickup points
Version boundary: Removed in 20.0

Odoo removed the standalone Mondial Relay pickup point module for eCommerce. Mondial Relay pickup points remain available through Sendcloud.

Source: <https://www.odoo.com/odoo-20-release-notes>

### SOFORT payments
Version boundary: Removed in 20.0

Odoo payment providers no longer support SOFORT.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Membership app
Version boundary: Removed in 19.0

The Partnership module replaces Membership and lets users assign grades and pricelists to members or partners.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Field Service in Planning
Version boundary: Changed in 20.0

The standalone Field Service app was discontinued and its features moved to Planning.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Deprecations

### Backend and public grouping APIs
Version boundary: Deprecated in Odoo Online 18.2

`read_group()` is deprecated. Use `_read_group()` in backend code and `formatted_read_group()` for the formatted public API.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Flushing through SQL metadata
Version boundary: Deprecated in Odoo Online 17.1

`_flush_search()` is deprecated. `Environment.execute_query()` flushes fields using the metadata that `_search()` and other low-level query builders put on the `SQL` object. Those builders are responsible for checking access rights on the fields used in the SQL.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Legacy `active` manifest key
Version boundary: unversioned, documented as of 2026-12-20

The manifest key `auto_install` replaces the deprecated `active` key.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html>

## Common workflows

### Activity lifecycle
Version boundary: Changed in 19.0

Marking an activity as done keeps the activity. My Activities also lets users create standalone activities without a linked record.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Relative mass edits in list views
Version boundary: Added in 19.0

When bulk-editing a numeric field in a list, enter `+=`, `-=`, `*=`, or `/=` followed by a number to apply the operation to each selected record's current value. For example, enter `*=1.1` in the price field to raise each selected product's price by 10%.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Product variant imports
Version boundary: Changed in 19.0

An import can define one product variant per row, including its attribute values, cost, and quantity on hand.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Multilingual field imports and exports
Version boundary: Added in 20.0

Import translations for text fields from Excel or CSV. Exports can include translatable fields per language with the ISO language code.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Reconciliation of draft entries
Version boundary: Added in 19.0

Draft entries can be reconciled. Any automatic currency exchange or cash basis moves are created in draft at reconciliation time. Posting the original entry confirms the reconciliation automatically.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Upgrade script phases and ordering
Version boundary: unversioned, documented as of 2026-12-20

During a module update, Odoo runs scripts in version directories above the installed version and at or below the updated version, passing `migrate(cr, version)` the cursor and the installed module version. Within a version and phase, filenames run in lexical order: `pre-10-fields.py` runs before the module loads, `post-10-data.py` after the module and its dependencies are loaded and updated, and `end-10-links.py` after all modules are loaded and updated for that version.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_scripts.html>

### Loading Upgrade utils
Version boundary: unversioned, documented as of 2026-12-20

Prepend the checkout's `src` directory to the comma-separated `--upgrade-path` to make `odoo.upgrade.util` and `odoo.upgrade.testing` available. You can also install the package with pip, and on Odoo.sh the recommended approach is to put `odoo_upgrade @ git+https://github.com/odoo/upgrade-util@master` in the custom repository's `requirements.txt`.

```sh
./odoo-bin --upgrade-path=/path/to/upgrade-util/src,/path/to/other/upgrade/scripts
```

Source: <https://www.odoo.com/documentation/20.0/developer/reference/upgrades/upgrade_utils.html>
