# Billing and integrations

## Webhook delivery and endpoint health

Webhook payloads include a timestamp. Endpoints are disabled after 10
consecutive failures by default and organization members receive email when
that happens. Events skipped while disabled do not count as failures.
Re-enable the endpoint manually in the dashboard after resolving delivery
issues. If you restrict webhook source IPs, account for the ranges added
October 27, 2025.

[Webhook IP allowlist](https://polar.sh/docs/integrate/webhooks/delivery#ip-allowlist)

## Metrics query and order totals

Use the `metrics` query parameter to select which metrics to compute. The
deprecated `focus_metrics` parameter was removed. Order-based metrics include
paid and refunded orders, and cumulative revenue includes history before
the requested date range.

## Customer balances and refunds

Customer credit balances can be managed through the API and apply
automatically to invoices. Refunding an order paid with balance restores the
applied credit, and an API flag can block refunds on specific orders.

## Invoice numbering default

Invoices default to per-customer numbering, starting at 1 for each customer.
Organization-wide numbering is still available in settings.

## Organization SSO

On the Scale plan, connect an OpenID Connect provider under **Settings → SSO**.
Successful sign-in automatically makes the user an organization member.
Enforcing SSO makes the identity provider the only sign-in route, so revoking
access there removes access to the organization.

### Verified domains for SSO

SSO setup now requires a verified domain. Add a domain you own under
**Settings → Domains** and verify it with a DNS TXT record.
(2026-11-polar-release-notes)

## Customer email behavior

Organizations can disable selected automatic customer emails. Yearly or
longer subscriptions get a reminder seven days before renewal, and trials
get a reminder three days before conversion or one day for very short trials.
Each reminder has an organization-level toggle. Confirmation emails for
one-time purchases now attach the invoice PDF.

## Email DNS validation

DNS validation applies to email addresses supplied during checkout, customer
creation, and user management. Use a valid mail domain for test addresses in
these flows.

## Payout accounts

Use **Finance → Manage** to create payout accounts and set the one active for
the organization. Deletion is available after the account has no remaining
balance and is unlinked from organizations. The **Payouts** page can also
generate a reverse invoice showing sales net of fees.

## Zapier triggers

The Zapier integration exposes webhook-backed triggers that can start
workflows in other apps.

[Zapier integration](https://zapier.com/apps/polar/integrations)

## Self-service Stripe migration

Organizations with an eligible Stripe account can use **Settings → Migrations**
to import customers and products, transfer saved cards, and switch
subscriptions over when ready. (2026-11-polar-release-notes)

[Migration guide](https://polar.sh/docs/migrate)
