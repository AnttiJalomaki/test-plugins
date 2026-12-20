# Websites and eCommerce

## Website configuration and development

### Default website selection
Version boundary: Changed in 20.0

Reorder websites in the configuration to change which site is the default.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Website lookup from models
Version boundary: Changed in Odoo Online 19.4

The website is available to model code as `self.env.website`. This replaces the model code's use of `request` for website lookup.

Source: <https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html>

### Website page namespaces
Version boundary: Added in 20.0

Website pages have page-specific classes on the `body` element for targeting styles. For example, `body.o_website_sale_products` targets product category pages.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Website forms with property fields
Version boundary: Added in 20.0

Website forms can use property fields with the **Create a Customer** and **Subscribe to Newsletter** actions.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Localized website URLs and media
Version boundary: Added in 20.0

A multilingual website can translate static page URLs by language and show different images, videos, or documents for each language.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Storefront contacts and pricing

### eCommerce guest contacts
Version boundary: Changed in 20.0

Contacts created from guest orders are archived by default. Odoo unarchives the contact if the customer creates an account.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Tax display by eCommerce pricelist
Version boundary: Added in 20.0

A pricelist can control whether eCommerce displays tax-inclusive or tax-exclusive prices. This supports both B2B and B2C pricing on the same website.

Source: <https://www.odoo.com/odoo-20-release-notes>
