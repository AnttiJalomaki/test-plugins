# Inventory and manufacturing

## Product variants, permissions, and packaging

### Product variant imports
Version boundary: Changed in 19.0

An import can define one product variant per row, including its attribute values, cost, and quantity on hand.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Product management permissions
Version boundary: Changed in 19.0

Product management access rights are separate from other groups by default.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Units of measure and product packaging
Version boundary: Changed in 19.0

Product units and product packaging now share one model. Odoo removed unit-of-measure categories.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Variant-level HS codes
Version boundary: Changed in 20.0

Harmonized System codes are now set on individual product variants.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Stock tracking and receipts

### Stock management without Inventory
Version boundary: Added in 20.0

Accounting can track stock on hand and its valuation without the Inventory app. eCommerce and Point of Sale can use a single on-hand quantity per product with no required transfers, and Sales can manage fulfillment and send shipping confirmations without the Inventory app.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Barcode receipt of pre-encoded packages
Version boundary: Added in 20.0

Pre-encode packages and their vendor-reported contents in Inventory. Scan a package in Barcode at receipt to mark both the package and its contents as received.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Routes and replenishment

### Reordering rule horizon and multiples
Version boundary: Changed in 19.0

Reordering rules have a forecast horizon of 365 days by default and show the latest reorder date before minimum stock. The default order multiple comes from the vendor pricelist or bill of materials unit. Rounding to a multiple can take the order quantity above the configured maximum.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Replenish on Order routing
Version boundary: Changed in 19.0

A setting activates the Replenish on Order (MTO) route. If a product on that route has no vendor, Odoo uses the default warehouse route.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Multiple routes on sales order lines
Version boundary: Added in 19.0

A sales order line can combine replenishment routes such as MTO and Buy.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Intercompany stock routes and fulfillment
Version boundary: Changed in 20.0

Routes can resupply one company from another, and a sales order can ship from another company's warehouse or use its pickup points. Product valuation carries across companies on transfers, and changes to linked sales and purchase orders are communicated to the other company.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Push routes by destination location
Version boundary: Added in 20.0

Configure a push route based on the location where a product arrives. For example, receipts into `WH/Input/A` can follow a different route from receipts into `WH/Input/B`.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Replenishment order quantity
Version boundary: Changed in 20.0

The replenishment dashboard has a single **Order** button. When ordering in advance by selecting products without the **To reorder** filter, Odoo orders the maximum quantity minus the forecast quantity.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Manufacturing and work orders

### Continuous production
Version boundary: Added in 20.0

Work orders can record quantities produced. Enable **Continuous Production** on the bill of materials to start downstream operations as soon as some quantity is ready.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Manufacturing order creation from procurement
Version boundary: Added in 20.0

Set the **Manufacturing** operation type to choose whether procurement creates draft or confirmed manufacturing orders.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Manufacturing order consumption
Version boundary: Changed in 20.0

All manufacturing orders use flexible consumption by default, with or without a bill of materials. Odoo removed the flexible consumption setting from bills of materials.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Manufacturing order scheduling priority
Version boundary: Changed in 20.0

Manufacturing orders are planned as soon as possible by default. When planning multiple orders, their order in the list sets scheduling priority. Backorders of planned productions are planned automatically when created.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Manufacturing lot and serial generation
Version boundary: Changed in 20.0

Odoo always generates lots and serial numbers automatically when closing manufacturing orders.

Source: <https://www.odoo.com/odoo-20-release-notes>
