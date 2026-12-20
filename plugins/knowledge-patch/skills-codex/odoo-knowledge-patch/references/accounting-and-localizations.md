# Accounting and localizations

## Taxes and fiscal positions

### Account-level default taxes
Version boundary: Changed in 19.0

Default taxes set on accounts apply only to invoices and bills.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Tax replacement by fiscal position
Version boundary: Changed in 19.0

Tax mappings on fiscal positions were removed. Each tax now declares its applicable fiscal positions (empty means all) and the taxes from other positions it replaces. Odoo always evaluates fiscal positions in sequence order and filters them for applicability.

By default, invoice tax choices are filtered by the current fiscal position and exclude taxes replaced in that position. Additional taxes are available through **Search More**. By default, product tax choices are filtered by the first fiscal position, Domestic.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Tax report tag signs
Version boundary: Changed in 19.0

Tax report tags dropped the `+` and `-` signs. Report lines now handle sign inversion directly.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Tax-inclusive and tax-exclusive pricing
Version boundary: Added in 20.0

Switch between **Tax Included** and **Tax Excluded** prices on sales orders, purchase orders, and invoices. Individual taxes can override this choice.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Default taxes outside the invoice fiscal position
Version boundary: Changed in 20.0

An invoice drops a product's or account's default tax if it does not belong to the invoice's fiscal position, even when there is no replacement tax.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Invoicing and journal entries

### Down payment account location
Version boundary: Changed in 19.0

The Down Payment Account field moved from Product Category to Accounting Settings.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Enterprise partner report access
Version boundary: Changed in 19.0

Enterprise Invoicing now grants access to the account report module and activates partner reports by default for Invoicing users and Accounting users with only Invoicing & Banks access.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Review of moves posted by invoicing users
Version boundary: Added in 19.0

Users with only Invoicing or Invoicing & Banks access can post moves such as invoices. Odoo flags those moves as **To review** for Bookkeepers or Administrators. Review prevents invoicing users from resetting the posted move.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Journal entries from Documents server actions
Version boundary: Added in 19.0

Documents provides a **Journal Entry** server action type that can create entries such as vendor bills or customer invoices from documents.

Source: <https://www.odoo.com/odoo-19-release-notes>

### Bank account journal entries
Version boundary: Changed in 20.0

All journal entries that affect bank accounts must originate from bank transactions.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Payments and reconciliation

### Reconciliation of draft entries
Version boundary: Added in 19.0

Draft entries can be reconciled. Any automatic currency exchange or cash basis moves are created in draft at reconciliation time. Posting the original entry confirms the reconciliation automatically.

Source: <https://www.odoo.com/odoo-19-release-notes>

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

### Outgoing payment PAIN version
Version boundary: Changed in 20.0

Set the PAIN version for outgoing payments on the payment method. The setting moved from the journal.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Accounts, depreciation, and consolidation

### Parent accounts
Version boundary: Changed in 20.0

Parent accounts replace account groups for structuring the chart of accounts. Account codes are optional.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Depreciation models
Version boundary: Changed in 20.0

Depreciation models replace asset models and define the fixed-asset calculation logic. Asset accounts hold the core asset configuration and automated behavior.

Source: <https://www.odoo.com/odoo-20-release-notes>

### Multi-ledger consolidation journals
Version boundary: Changed in 20.0

Select the journals to include in a multi-ledger consolidation. The selection previously listed the journals to exclude.

Source: <https://www.odoo.com/odoo-20-release-notes>

## Inventory valuation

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

## Country localizations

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
