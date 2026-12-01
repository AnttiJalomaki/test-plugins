# Accounts, events, sessions, and subscriptions

## Payment methods, billing, and events

### Primary payment method protection

The primary payment method is protected against deletion. Use **Replace Payment Method** on a financial account card in the customer portal to change it.

### Subscription and wallet billing

Subscription plans can charge immediately on creation. Invoices applied to customer wallets can be refunded even when the invoice amount is zero.

### Billing log source types

The customer portal's payment log includes payment log IDs and distinguishes `fulfillment_order` and `post_pay_shipment` sources.

### Billing webhooks

Bank and credit card charges emit `payment.created` and `payment.failed` again. Billed shipment disputes can trigger `shipment.invoice.updated`.

## Sessions, account information, and sign-in

### Embeddables and customer portal sessions

The session API creates JWT-authenticated sessions for embedded components and customer portals. Use a session when initializing a component for an authenticated customer.

### Account info and default login app

External applications have an account-info endpoint. Account info includes `default_login_app`, which is also available from a dedicated endpoint.

### Account security verification

The customer portal exposes the aggregated `security_verification_required` flag used to indicate that account verification is needed.

### SAML invitation redirects

SAML invitations accept `return_to_url` for the post-acceptance redirect.

## Subscriptions, tenants, and subaccounts

### Advanced Tracking enrollment and billing

Enrollment supports opt-in during onboarding and a digital signature, and registration verifies that a payment method is present. The API supports syncing branding and canceling Advanced Tracking subscriptions, and cancellation is also available in billing settings.

### Advanced Shipping tenant setup

Advanced Shipping supports onboarding subaccounts and inviting new tenants by email. Its API can synchronize API keys during tenant setup.

### Subaccount group management

The Group Management API supports creating, viewing, and listing subgroups, as well as deleting groups and assigning subaccounts. Subaccount list responses include group information, and default group names are protected from updates.

## Carrier account setup and management

### Carrier account availability and status

Bring-your-own carrier account support is available to all users. Platform Carrier Accounts endpoints expose available account types and configuration options, and authorized teams can update carrier account status through the API.

### USPS aggregation credentials

API responses for USPS aggregation accounts expose full credential details, and USPS carrier account status can be managed through the API.

### UPS WWE account changes

UPS WWE bring-your-own-account label purchases use `ups_cif` in place of `ups_iparcel`. The integration also supports modifying account access controls.

### FedEx MFA account creation

Carrier account creation supports FedEx MFA, which is enabled by default in the web application. Forge supports the setup for both parent accounts and subaccounts.

### Amazon Shipping accounts

Amazon Shipping carrier accounts can be created for the EU and UK. Enterprise supports sellers in the US, UK, Italy, France, and Spain and uses Amazon Shipping in place of the retired Amazon MWS integration.
