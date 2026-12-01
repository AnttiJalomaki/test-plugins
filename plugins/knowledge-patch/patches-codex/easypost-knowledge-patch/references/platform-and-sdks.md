# Platform APIs and SDKs

## SDK migration and API request behavior

### Node.js SDK transport migration

The August 8, 2026 release moved the Node.js SDK transport from `superagent` to `fetch` and dropped Node 16 support. When migrating custom HTTP integrations, use `httpMiddleware` in place of `superagentMiddleware` and `httpClient` in place of `fetchClient`.

### Node.js SDK response objects

Starting with the August 1, 2026 release, API resources return plain JSON-compatible objects. Update consumers that rely on SDK model classes or check responses with `instanceof`.

### Arbitrary SDK requests

The C#, Java, Node.js, PHP, and Ruby SDKs support making arbitrary API requests through a generic request interface. This lets callers reach endpoints that lack a resource-specific SDK method.

### Index endpoint rate limits

API index endpoints enforce request-per-second limits. Pace paginated reads and other workflows that call list endpoints in parallel.

## Carrier account setup and administration

### Carrier account availability and status

Bring-your-own carrier account support is available to all users. Platform Carrier Accounts endpoints expose available account types and configuration options, and authorized teams can update carrier account status through the API.

### USPS aggregation credentials

API responses for USPS aggregation accounts expose full credential details, and USPS carrier account status can be managed through the API.

### FedEx MFA account creation

Carrier account creation supports FedEx MFA, which is enabled by default in the web application. Forge supports the setup for both parent accounts and subaccounts.

### Amazon Shipping accounts

Amazon Shipping carrier accounts can be created for the EU and UK. Enterprise supports sellers in the US, UK, Italy, France, and Spain and uses Amazon Shipping in place of the retired Amazon MWS integration.

## Insurance, claims, payments, and billing

### Insurance defaults

New accounts no longer have an insurance option selected by default. The minimum included coverage increased from $50 to $100, a separate change from whether insurance is selected.

### Claim submission fields

Carrier claims accept `line_items`, and insurance claim CSV uploads no longer require a label value. For applicable BuySafe mailed-check claims, `payout_recipient` is optional. BuySafe package protection claims can be filed without platform-generated evidence attachments.

### Billing webhooks

Bank and credit card charges emit `payment.created` and `payment.failed` again. Billed shipment disputes can trigger `shipment.invoice.updated`.

### Subscription and wallet billing

Subscription plans can charge immediately on creation. Invoices applied to customer wallets can be refunded even when the invoice amount is zero.

### Primary payment method protection

The primary payment method is protected against deletion. Use **Replace Payment Method** on a financial account card in the customer portal to change it.

### Billing log source types

The customer portal's payment log includes payment log IDs and distinguishes `fulfillment_order` and `post_pay_shipment` sources.

### Advanced Tracking enrollment and billing

Enrollment supports opt-in during onboarding and a digital signature, and registration verifies that a payment method is present. The API supports syncing branding and canceling Advanced Tracking subscriptions, and cancellation is also available in billing settings.

## Tenants, sessions, identity, and groups

### Advanced Shipping tenant setup

Advanced Shipping supports onboarding subaccounts and inviting new tenants by email. Its API can synchronize API keys during tenant setup.

### Embeddables and customer portal sessions

The session API creates JWT-authenticated sessions for embedded components and customer portals. Use a session when initializing a component for an authenticated customer.

### Account info and default login app

External applications have an account-info endpoint. Account info includes `default_login_app`, which is also available from a dedicated endpoint.

### Account security verification

The customer portal exposes the aggregated `security_verification_required` flag used to indicate that account verification is needed.

### SAML invitation redirects

SAML invitations accept `return_to_url` for the post-acceptance redirect.

### Subaccount group management

The Group Management API supports creating, viewing, and listing subgroups, as well as deleting groups and assigning subaccounts. Subaccount list responses include group information, and default group names are protected from updates.

## Enterprise scripts and shipping dashboard

### Enterprise script table queries

Use the `Context.Tables` helper to query custom tables from scripts with `LookupAsync`, `FindAsync`, `QueryAsync`, and `ColumnsAsync`. The Tables builder tab can generate queries using live table and column pickers.

### Enterprise script address validation

Call `Carrier.ValidateAddressAsync` from any hook point to validate independently of the address validation hook. It returns a suggested address and a residential determination exposed as `AddressValidationResponseDto.Residential`, which drives residential service selection.

### Enterprise script timeout budget

A script's timeout clock pauses during host helper calls. The helpers share a separate 120-second wall-time budget per run.

### Enterprise pack verification

The Shipping Dashboard can require verification of 100% of loaded contents before shipping. Scripts can supply the items to verify through `PackageDto.PackVerificationItems`.

### Enterprise scanner hooks

Set `RunOnEveryScan` to run a script on every scan. Keyboard-wedge scanners can invoke Ship, Rate, Shop, and Clear via command barcodes such as `*SHIP-GS*`, and a scan can activate a script dialog's `IsDefault` button.

## Enterprise documents and integrations

### Enterprise document generation

The Document Library API can generate shipping documents, and Document Builder supports external PDFs and imports from the Document Library. Document print conditions can use table-based variables.

### Enterprise integration configuration

The SFTP Client Service supports FTP and SFTP, with SSH key authentication and secure credential storage for SFTP. Integration Manager supports External Targets, and Enterprise endpoints can enforce configurable concurrency limits.

## MCP sign-in and account lookups

### MCP app sign-in

Source: `2026-10-easypost-release-notes`.

Install the MCP app from a supported chat app directory and sign in with your shipping account. Signing in connects the app without an API key.

### MCP account lookups

Source: `2026-10-easypost-release-notes`.

`whoami` now includes the billing account’s postage wallet balance, and `list_payment_methods` returns each method’s brand, last four digits, and priority. Use `get_address` to retrieve a stored address.
