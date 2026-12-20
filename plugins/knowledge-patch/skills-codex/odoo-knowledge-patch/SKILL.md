---
name: odoo-knowledge-patch
description: "Odoo"
---

# Odoo knowledge patch

Load this skill when configuring Odoo apps, developing Odoo modules, or planning an Odoo upgrade. Use the version boundary on each item.

## Reference index

- [Access control and module setup](references/access-control-and-module-setup.md)
- [ORM fields and records](references/orm-fields-and-records.md)
- [ORM domains and queries](references/orm-domains-and-queries.md)
- [Web client extensions](references/web-client-extensions.md)
- [Views and search](references/views-and-search.md)
- [Accounting and localizations](references/accounting-and-localizations.md)
- [Inventory and manufacturing](references/inventory-and-manufacturing.md)
- [Employees and payroll](references/employees-and-payroll.md)
- [Sales and payments](references/sales-and-payments.md)
- [Website and eCommerce](references/website-and-ecommerce.md)
- [Records and collaboration](references/records-and-collaboration.md)
- [Studio and automation](references/studio-and-automation.md)
- [Upgrade scripts and tests](references/upgrade-scripts-and-tests.md)
- [Upgrade modules, models, and fields](references/upgrade-modules-models-and-fields.md)
- [Upgrade records, views, and SQL](references/upgrade-records-views-and-sql.md)

## Breaking changes and deprecations

### Access right domains
Version boundary: Changed in 20.0

Odoo removed record rules. A domain on the access right itself now determines which records the right applies to.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Removal of `Model._table_query`
Version boundary: Removed in 20.0

Models can no longer define their SQL query through `Model._table_query`.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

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

### App removals and replacements

- [Product and contact blocking messages](references/records-and-collaboration.md#product-and-contact-blocking-messages), [Contact Mobile field](references/records-and-collaboration.md#contact-mobile-field), [Membership app](references/records-and-collaboration.md#membership-app), and [chatter tracking values](references/records-and-collaboration.md#chatter-tracking-values)
- [Expense reports](references/employees-and-payroll.md#expense-reports) and [payroll work entries and Planning integration](references/employees-and-payroll.md#payroll-work-entries-and-planning-integration)
- [eCommerce shipping address setting](references/website-and-ecommerce.md#ecommerce-shipping-address-setting), [Mondial Relay pickup points](references/website-and-ecommerce.md#mondial-relay-pickup-points), and [SOFORT payments](references/sales-and-payments.md#sofort-payments)
- [Field Service in Planning](references/records-and-collaboration.md#field-service-in-planning)

## Common workflows

- Define [access right records](references/access-control-and-module-setup.md#access-right-records) and check [global restrictions and group grants](references/access-control-and-module-setup.md#global-restrictions-and-group-grants).
- Define [field search hooks](references/orm-domains-and-queries.md#field-search-hooks-and-normalized-operators) and [browse the field initialization and write rules](references/orm-fields-and-records.md#field-initialization-copying-and-writes).
- Configure [list views](references/views-and-search.md#dialogs-list-columns-and-relative-edits) and [search filters](references/views-and-search.md#search-filters-and-search-panels).
- Configure [taxes and fiscal positions](references/accounting-and-localizations.md#taxes-and-fiscal-positions) and [reconcile payments](references/accounting-and-localizations.md#payments-and-reconciliation).
- Configure [routes and replenishment](references/inventory-and-manufacturing.md#routes-and-replenishment).
- Place and run [upgrade scripts](references/upgrade-scripts-and-tests.md#script-placement-loading-and-module-states) and [upgrade and integrity tests](references/upgrade-scripts-and-tests.md#upgrade-and-integrity-testing).
