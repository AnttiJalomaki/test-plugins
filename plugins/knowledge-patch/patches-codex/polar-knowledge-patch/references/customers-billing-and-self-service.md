# Customers, Billing, and Self-Service

## Customer external IDs

Use `external_id` to tie a customer to your own account ID and use the dedicated external-ID operations for `GET`, `PATCH`, and `DELETE`. The List Customers API also matches this ID in its `query` parameter. Set `external_customer_id` when creating a Checkout Session to assign the ID to the newly created customer after a successful checkout.

## Customer balances and refunds

Customer credit balances can be managed through the API and apply automatically to invoices. Refunding an order paid with balance restores the applied credit, and an API flag can block refunds on specific orders.

## Invoice numbering default

Invoices default to per-customer numbering, starting at 1 for each customer. Organization-wide numbering is still available in settings.

## Customer self-service

Customers can edit their own email in the customer portal by verifying the new address. The portal's **Privacy** section also exports a JSON copy of personal data, subscriptions, orders, and benefit grants.

## Customer email behavior

Organizations can disable selected automatic customer emails. Yearly or longer subscriptions get a reminder seven days before renewal, and trials get a reminder three days before conversion or one day for very short trials. Each reminder has an organization-level toggle. Confirmation emails for one-time purchases now attach the invoice PDF.

## Email DNS validation

DNS validation applies to email addresses supplied during checkout, customer creation, and user management. Use a valid mail domain for test addresses in these flows.

## Payout accounts

Use **Finance → Manage** to create payout accounts and set the one active for the organization. Deletion is available after the account has no remaining balance and is unlinked from organizations. The **Payouts** page can also generate a reverse invoice showing sales net of fees.

## Self-service Stripe migration (2026-11-polar-release-notes)

Organizations with an eligible Stripe account can use **Settings → Migrations** to import customers and products, transfer saved cards, and switch subscriptions over when ready. [Migration guide](https://polar.sh/docs/migrate)
