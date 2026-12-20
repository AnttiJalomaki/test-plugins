# Sales and payments

## Orders, pricing, and subscriptions

### Purchase order lock state
Version boundary: Changed in 19.0

A boolean field now controls whether a purchase order is locked. It replaces the **Done** status.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Subscriptions automation dependency
Version boundary: Changed in 19.0

The Subscriptions app dropped its dependency on automation rules. Users who need automations can install Studio to use them across apps.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Unified rental and subscription pricing
Version boundary: Changed in 20.0

Sales, Subscription, and Rental prices share a **Prices** tab and use the standard pricelist engine.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Rental availability schedules
Version boundary: Changed in 20.0

Working schedules replace **Unavailability days** for Rental.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Description-only sales order lines
Version boundary: Changed in 20.0

A sales order line can contain only a description by default. Enable **Mandatory Product** to require a linked product.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Fixed-price pricelist rules
Version boundary: Changed in 20.0

Attribute value price extras now apply on top of **Fixed Price** pricelist rules.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Payment providers and wire transfers

### Payment provider records in new companies
Version boundary: Changed in 19.0

New companies automatically get records for all payment providers.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Payment provider eligibility
Version boundary: Added in 20.0

Restrict a payment provider by pricelist or by minimum and maximum amounts.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Pay on Invoice provider
Version boundary: Added in 20.0

Enable the **Pay on Invoice** provider to let customers confirm an order without paying immediately.

Source: <https://www.odoo.com/odoo-20-release-notes>

### SOFORT payments
Version boundary: Removed in 20.0

Odoo payment providers no longer support SOFORT.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Wire transfer confirmation
Version boundary: Changed in 20.0

Bank transactions now confirm wire transfer payments automatically.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Point of Sale

### Point of Sale session accounting
Version boundary: Changed in 20.0

Closing a session generates a global sale that replaces miscellaneous entries. Payment journal entries are created automatically at the time specified in settings, even if the session remains open.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Point of Sale employee access
Version boundary: Changed in 20.0

Employee access levels were renamed, and a restrictive **Supervised** access level was added.

Source: <https://www.odoo.com/odoo-20-release-notes>
