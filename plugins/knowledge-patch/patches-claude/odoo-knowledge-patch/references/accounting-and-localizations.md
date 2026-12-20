# Accounting and localizations

## Taxes and fiscal positions

### Account-level default taxes
Version boundary: Changed in 19.0

Default taxes set on accounts apply only to invoices and bills.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Tax-inclusive and tax-exclusive pricing
Version boundary: Added in 20.0

Switch between **Tax Included** and **Tax Excluded** prices on sales orders, purchase orders, and invoices. Individual taxes can override this choice.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Default taxes outside the invoice fiscal position
Version boundary: Changed in 20.0

An invoice drops a product's or account's default tax if it does not belong to the invoice's fiscal position, even when there is no replacement tax.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Tax report tag signs
Version boundary: Changed in 19.0

Tax report tags dropped the `+` and `-` signs. Report lines now handle sign inversion directly.

Source: <https://www.odoo.com/odoo-19-release-notes>

## Accounts, journals, and depreciation

### Down payment account location
Version boundary: Changed in 19.0

The Down Payment Account field moved from Product Category to Accounting Settings.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Parent accounts
Version boundary: Changed in 20.0

Parent accounts replace account groups for structuring the chart of accounts. Account codes are optional.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Depreciation models
Version boundary: Changed in 20.0

Depreciation models replace asset models and define the fixed-asset calculation logic. Asset accounts hold the core asset configuration and automated behavior.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Outgoing payment PAIN version
Version boundary: Changed in 20.0

Set the PAIN version for outgoing payments on the payment method. The setting moved from the journal.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Multi-ledger consolidation journals
Version boundary: Changed in 20.0

Select the journals to include in a multi-ledger consolidation. The selection previously listed the journals to exclude.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Payments and reconciliation

### Payment status and amounts due
Version boundary: Changed in 20.0

The old **In Process** status is now **Paid**, and the old **Paid** status is now **Reconciled**. **Mark as Reconciled** moved to the action menu, and the payment wizard deducts pending payments in the new **Paid** status from the amount due.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Manual and payment reconciliation
Version boundary: Changed in 20.0

Manual reconciliation is available on any account. **Allow Reconciliation** is now **Payment Reconciliation**. This option controls whether the bank reconciliation view suggests that account's open items and whether reconciliation is expected to create exchange-rate difference entries.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Automatic bill and invoice matching
Version boundary: Added in 20.0

Configure **Matching Rules** to set payment tolerance and matching order for automatic reconciliation of bills and invoices.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Wire transfer confirmation
Version boundary: Changed in 20.0

Bank transactions now confirm wire transfer payments automatically.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Point of Sale session accounting
Version boundary: Changed in 20.0

Closing a session generates a global sale that replaces miscellaneous entries. Payment journal entries are created automatically at the time specified in settings, even if the session remains open.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Invoicing access and review

### Enterprise partner report access
Version boundary: Changed in 19.0

Enterprise Invoicing now grants access to the account report module and activates partner reports by default for Invoicing users and Accounting users with only Invoicing & Banks access.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Review of moves posted by invoicing users
Version boundary: Added in 19.0

Users with only Invoicing or Invoicing & Banks access can post moves such as invoices. Odoo flags those moves as **To review** for Bookkeepers or Administrators. Review prevents invoicing users from resetting the posted move.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Employee expense bills
Version boundary: Changed in 20.0

Approved expenses now create draft bills in the default expense journal for accountants to review and post. The standalone **Employee Expenses** menu item was removed.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Stock valuation

### Inventory valuation closing and backdating
Version boundary: Changed in 19.0

Inventory valuation has a new closing interface and supports backdating transfers.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Inventory closing accruals
Version boundary: Added in 20.0

Under perpetual accounting, post **Bills To Receive**, **Billed Not Received**, **Invoices To Be Issued**, and **Invoiced Not Delivered** accruals from the inventory valuation closing report. These entries post directly to the inventory valuation account, bypassing the stock variation account.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Retroactive delivery costs
Version boundary: Changed in 20.0

When a product's cost changes after delivery or use, Odoo updates the delivery value retroactively. With perpetual accounting, Odoo also updates the invoice cost.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Stock management without Inventory
Version boundary: Added in 20.0

Accounting can track stock on hand and its valuation without the Inventory app. eCommerce and Point of Sale can use a single on-hand quantity per product with no required transfers, and Sales can manage fulfillment and send shipping confirmations without the Inventory app.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Localizations

### Colombian electronic invoicing connection
Version boundary: Changed in 20.0

Electronic invoicing uses the free DIAN connection exclusively. Odoo dropped support for Carvajal.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Indian Tally migration
Version boundary: Added in 20.0

The Indian localization can migrate master and transactional data directly from Tally.

Source: <https://www.odoo.com/odoo-20-release-notes>

### UK VAT submission authentication
Version boundary: Changed in 20.0

HMRC authentication is now saved per company. Team members can submit VAT returns for multiple companies without repeatedly authenticating.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Türkiye Nilvera e-invoicing availability
Version boundary: Changed in 20.0

The Nilvera e-invoicing integration is available only in Odoo Enterprise.

Source: <https://www.odoo.com/odoo-20-release-notes>
