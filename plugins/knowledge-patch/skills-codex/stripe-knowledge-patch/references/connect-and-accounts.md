# Connect, Accounts, and Financial Data

## Accounts v2 configurations and interoperability

### Accounts v2 configurations and response fields

An Account can gain roles without collecting the same identity information again. Use `configuration.merchant` for payment acceptance, with `card_payments` and `stripe_balance.payouts` (v1 `payouts`), and `configuration.recipient` for transfers, with `stripe_balance.stripe_transfers` (v1 `transfers`) required for indirect charges. [Account configurations](https://stripe.com/docs/connect/accounts-v2#use-the-accounts-v2-api-to-represent-connected-accounts)

Accounts v2 can return `null` for populated fields until you request them with `include`. Include `requirements` on create to see the account's default requirements. [Includable response values](https://stripe.com/api-includable-response-values)

```bash
curl https://api.stripe.com/v2/core/accounts \
  -H "Authorization: Bearer ${API_SECRET_KEY}" \
  -H "Stripe-Version: 2026-07-29.preview" \
  --json '{
    "contact_email": "merchant@example.com",
    "display_name": "Example Merchant",
    "dashboard": "full",
    "identity": {"country": "us", "entity_type": "company", "business_details": {"registered_name": "Example Merchant"}},
    "configuration": {"merchant": {"capabilities": {"card_payments": {"requested": true}}}},
    "defaults": {"currency": "usd", "responsibilities": {"fees_collector": "stripe", "losses_collector": "stripe"}, "locales": ["en-US"]},
    "include": ["configuration.merchant", "identity", "requirements"]
  }'
```

### Account-backed customers and v1 interoperability

Set `configuration.customer` and send `customer_account=acct_…` on customer-facing requests such as `POST /v1/setup_intents` and when creating invoices or subscriptions. Accounts v2 can manage accounts originally created with v1 and add that configuration. An Accounts v1 endpoint can also take a v2 account ID, return the v1 response shape, and apply updates to the corresponding properties of the same account. [Accounts as customers](https://stripe.com/docs/connect/accounts-v2#use-accounts-as-customers) · [Account migration](https://stripe.com/connect/accounts-v2/migrate-integration)

Keep Accounts v1 for connected-account OAuth, recipient service agreements, and capabilities such as `treasury`, `card_issuing_*`, and `legacy_payments`. Use Global payouts for cross-border payouts. [Accounts v2 limitations](https://stripe.com/docs/connect/accounts-v2)

### Public preview of Accounts v2 availability (2026-07-29.dahlia)

Accounts v2 is available to all users in the April public preview, including those without a Connect platform. [Accounts v2 availability](https://docs.stripe.com/changelog/dahlia/2026-04-22/accounts-v2-expanded-availability)

## Onboarding, identity, and verification

### Connect risk review descriptions (2025-09-30.clover)

Account requirements can provide more specific status descriptions during legal, politically exposed person, and sanctions reviews. Use the returned descriptions in verification workflows. [Risk requirement descriptions](https://docs.stripe.com/changelog/clover/2025-09-30/expanded-risk-requirement-descriptions)

### Connect business type validation (2025-09-30.clover)

Connect adds a dedicated error code for business type validation. Include it in onboarding validation handling. [Business type error code](https://docs.stripe.com/changelog/clover/2025-09-30/business-type-error-code)

### Person political exposure (2025-03-31.basil)

Treat the Person object's `political_exposure` as an enum when validating values. [Political exposure enum](https://docs.stripe.com/changelog/basil/2025-03-31/political-exposure-persons-api)

### Customer name fields (2025-09-30.clover)

Customers support separate business and individual names. Use those fields when your integration needs to distinguish the two. [Customer name fields](https://docs.stripe.com/changelog/clover/2025-09-30/customer-business-individual-names)

### Connect capability requirements (2026-07-29.dahlia)

The Capabilities API exposes risk requirements, so capability-level verification can inspect those requirements directly. [Capability risk requirements](https://docs.stripe.com/changelog/dahlia/2026-03-25/capabilities-api-risk-requirements)

### Connected account external account collection (2026-07-29.dahlia)

The Account Sessions API lets eligible connected accounts complete onboarding without collecting external account information. [External account collection](https://docs.stripe.com/changelog/dahlia/2026-03-25/relaxed_external_account_collection_account_session)

### Public preview of eventually due requirement errors (2026-07-29.dahlia)

Accounts, Persons, and Capabilities responses can include validation errors for requirements that are eventually due. Handle those errors before the corresponding requirements become currently due. [Eventually due requirement errors](https://docs.stripe.com/changelog/dahlia/2026-07-29/shows-errors-for-eventually-due-requirements)

### Public preview of Express account responsibility (2026-07-29.dahlia)

Through either Accounts v1 or Accounts v2, Express connected accounts can use processor-owned pricing and negative balance liability. [Accounts v1 Express settings](https://docs.stripe.com/changelog/dahlia/2026-06-24/express-connected-accounts-v1-stripe-owned-pricing-negative-balance-liability) · [Accounts v2 Express settings](https://docs.stripe.com/changelog/dahlia/2026-06-24/express-connected-accounts-v2-stripe-owned-pricing-negative-balance-liability)

### Account creation document field removal

Node 22.4.0 and Python 15.4.0 remove `documents.proof_of_registration` from the generated Account creation parameters. [Node types](https://github.com/stripe/stripe-node/pull/2795) · [Python types](https://github.com/stripe/stripe-python/pull/1857)

### Singapore connected account addresses (2026-07-29.dahlia)

Accounts v1 and v2 support additional address fields for Singapore compliance. [Accounts v1 address fields](https://docs.stripe.com/changelog/dahlia/2026-07-29/accounts-v1-address-fields) · [Accounts v2 address fields](https://docs.stripe.com/changelog/dahlia/2026-07-29/accounts-v2-address-fields)

### Connected account verification inputs (Node SDK; 2026-10-stripe-release-notes)

V1 account creation and updates accept `company.physical_address` and `documents.proof_of_business_presence` in October Endive. Verification handlers can receive `invalid_address_cmra_address` and `invalid_address_registered_agent_address`, and Accounts v2 responses can return `alternatives` in both `requirements` and `future_requirements`. [Address validation errors](https://github.com/stripe/stripe-node/pull/2832) · [Verification fields](https://github.com/stripe/stripe-node/pull/2893)

## Account links and platform rejection

### Connected account rejection (2026-07-29.dahlia)

Platforms can reject connected accounts that have balances and choose whether to pause their payouts. Use the unreject endpoint to reverse a rejection your platform initiated. [Reject accounts with balances](https://docs.stripe.com/changelog/dahlia/2026-07-29/reject-connected-accounts-with-non-zero-balances) · [Reverse a platform rejection](https://docs.stripe.com/changelog/dahlia/2026-07-29/unreject-connected-account-endpoint)

### Accounts v2 links and rejection (Node SDK; 2026-10-stripe-release-notes)

Remove `configurations` from both the `account_onboarding` and `account_update` use cases in Accounts v2 link requests and response readers. V1 account rejection now types `reason` as an enum, and v2 capability handlers should account for `status: 'rejected'` and status detail codes such as `rejected_incomplete_verification` or `rejected_platform_terms_of_service`. [Account link and rejection changes](https://github.com/stripe/stripe-node/pull/2832)

### Accounts v2 dashboard links (Node SDK; 2026-11-stripe-release-notes)

When creating a v2 Account Link, set `use_case.type` to `'account_dashboard'` and pass the dashboard options in `use_case.account_dashboard`. Both fields appear on the response for that use case. [Account Link use cases](https://github.com/stripe/stripe-node/pull/2919)

## Merchant capabilities and payment settings

### Accounts v2 merchant payment capabilities (Node SDK; 2026-11-stripe-release-notes)

Account create and update requests and Account responses support `billie_payments`, `mb_way_payments`, `nz_bank_account_becs_debit_payments`, `paypay_payments`, and `pix_payments` under `configuration.merchant.capabilities`. Those names can also appear in `requirements` and `future_requirements` at `entries[].impact.restricts_capabilities[].capability` and as `updated_capability` in `EventsV2CoreAccountIncludingConfigurationMerchantCapabilityStatusUpdatedEvent`. [Merchant capability contracts](https://github.com/stripe/stripe-node/pull/2919)

### Accounts v2 merchant payment settings (Node SDK; 2026-11-stripe-release-notes)

Account create and update requests and Account responses expose `configuration.merchant.paypay_payments` and `configuration.merchant.konbini_payments.additional_material`. [Merchant payment settings](https://github.com/stripe/stripe-node/pull/2919)

### SEPA Debit account settings

Account updates now accept `settings.sepa_debit_payments` in the generated Node and Python parameters. [Node parameters](https://github.com/stripe/stripe-node/pull/2795) · [Python parameters](https://github.com/stripe/stripe-python/pull/1857)

## Embedded components and app installations

### Embedded tax settings and registrations (2024-09-30.acacia)

Connect embedded components support managing tax settings and registrations for connected accounts.

### Smart Disputes in Account Sessions (2026-07-29.dahlia)

An Account Session can enable Smart Disputes management in embedded components. [Smart Disputes management](https://docs.stripe.com/changelog/dahlia/2026-07-29/account-session-embedded-components-smart-disputes-management)

### App installation lifecycle (Node SDK; 2026-10-stripe-release-notes)

`Apps.Install` supports create, retrieve, list, update, and uninstall. Subscribe to the snapshot events `apps.install.created`, `apps.install.updated`, and `apps.install.deleted` to track changes. [App installs](https://github.com/stripe/stripe-node/pull/2832)

## Balance settings, payouts, and Top-ups

### Balance Settings API (2025-09-30.clover)

Use the Balance Settings API to configure account balance and payout settings. [Balance Settings API](https://docs.stripe.com/changelog/clover/2025-09-30/balance-settings-ga)

### Automatic balance transfers (2026-07-29.dahlia)

Balance Settings supports rules that automatically transfer funds from your payments balance to a Financial Account. [Automatic transfer rules](https://docs.stripe.com/changelog/dahlia/2026-05-27/balance-settings-automatic-transfer-rules)

### Connected account payout day boundaries (2026-07-29.dahlia)

Configure the start of day per connected account to change the day boundary used for payout timing. [Custom start of day](https://docs.stripe.com/changelog/dahlia/2026-05-27/custom-start-of-day)

### Top-up funding and attribution (2026-07-29.dahlia)

Fund Top-ups with a US bank account PaymentMethod and its payment method options. July Dahlia adds initiator information to Top-up responses. [US bank account Top-ups](https://docs.stripe.com/changelog/dahlia/2026-06-24/top-ups-payment-method-support-for-us-bank-accounts) · [Top-up initiator](https://docs.stripe.com/changelog/dahlia/2026-07-29/top-up-initiated-by-property)

## Reserve holds, releases, and plans

### Reserve Hold release attribution (2026-07-29.dahlia)

Reserve Hold details identify which Reserve Releases drew funds and the amount drawn from the hold by each release. [Reserve Hold release details](https://docs.stripe.com/changelog/dahlia/2026-06-24/reserve-hold-reserve-release-details)

### Reserve releases (Node SDK; 2026-10-stripe-release-notes)

Use `hold_expired` in place of `bulk_hold_expiry` when handling `Reserve.Release.reason`. Reserve holds, plans, and releases expose `destination`, and plans expose `manual_release` with new `manual_release` and `other` plan types and an `other` status. [Reserve changes](https://github.com/stripe/stripe-node/pull/2832)

## Financial Connections sessions and accounts

### Financial Connections account subcategory filters (2024-09-30.acacia)

Financial Connections Sessions can filter eligible accounts by subcategory, such as checking, savings, or mortgage. [Account subcategory filters](https://docs.stripe.com/changelog/acacia/2024-09-30/financial-connections-filters)

### Financial Connections payment method errors (2025-09-30.clover)

Creating a PaymentMethod from a Financial Connections Account can return new failure codes. Review error handling for that creation path. [Payment method creation errors](https://docs.stripe.com/changelog/clover/2025-09-30/financial-connections-payment-method-error-codes)

### Financial Connections deactivation (2026-07-29.dahlia)

Read upcoming deactivation information on Financial Connections Accounts. Four new webhook events provide notice 30 days before an Account or Authorization is expected to become inactive. [Account deactivation data](https://docs.stripe.com/changelog/dahlia/2026-06-24/financial-connections-upcoming-deactivations) · [Deactivation notifications](https://docs.stripe.com/changelog/dahlia/2026-07-29/financial-connections-deactivation-event-notifications)

### Financial Connections Session configuration (2026-07-29.dahlia)

Configure payment eligibility filters, account limits, and manual entry mode together when creating a Financial Connections Session. [Session configuration](https://docs.stripe.com/changelog/dahlia/2026-07-29/financial-connections-advanced-session-config)

### Financial Connections filters and account numbers (Node SDK; 2026-10-stripe-release-notes)

Use `filters.country` when creating a Financial Connections Session. Remove `filters.countries` from create requests and response readers, and handle `pending` and `expired` in `FinancialConnections.Account.account_numbers[].status`. [Financial Connections contracts](https://github.com/stripe/stripe-node/pull/2832)

### Financial Connections bank account token

Read `bank_account_token` on the Financial Connections Session response. [Node Session type](https://github.com/stripe/stripe-node/pull/2795) · [Python Session type](https://github.com/stripe/stripe-python/pull/1857)

### Financial Connections payment method support event

Subscribe to `financial_connections.account.supported_payment_method_types_updated` via `enabled_events` to receive a Financial Connections Account snapshot when its supported payment method types change. [Node event types](https://github.com/stripe/stripe-node/pull/2795) · [Python event types](https://github.com/stripe/stripe-python/pull/1857)

## Treasury tracking, failures, and returns

### Treasury wire tracking (2024-09-30.acacia)

Treasury exposes CHIPS tracking details for outbound wire payments and transfers.

### Treasury transfer failure and return details (Node SDK; 2026-11-stripe-release-notes)

Read `network_details` in `Treasury.InboundTransfer.failure_details` and in `returned_details` on `Treasury.OutboundPayment` and `Treasury.OutboundTransfer`. Inbound transfer test helpers accept `failure_details.network_details` when simulating a failure and `failure_details` when simulating a return. [Treasury failure and return fields](https://github.com/stripe/stripe-node/pull/2919)

## Money Management, recipient verification, and Vault

### Money Management transfers and payouts (Node SDK; 2026-10-stripe-release-notes)

October Endive adds `V2.MoneyManagement` operations for inbound transfers, outbound payments, and payout intents. On `PayoutIntent`, use the confirm, FX quote refresh, and recipient verification refresh operations, and use the typed notifications for payout states, posted or returned outbound payments, and inbound bank debit outcomes. [Money Management operations and events](https://github.com/stripe/stripe-node/pull/2893)

### Recipient verification and transaction receipts (Node SDK; 2026-10-stripe-release-notes)

Use `V2.MoneyManagement.RecipientVerification` to create, retrieve, or acknowledge a verification. `V2.MoneyManagement.Transaction` exposes a `refresh_regulatory_receipt` operation, and `FinancialAddressCreditSimulation` exposes a credit operation. [Verification, receipts, and simulated credits](https://github.com/stripe/stripe-node/pull/2893)

### Vaulted bank accounts and payout setup (Node SDK; 2026-10-stripe-release-notes)

`V2.Core.Vault.UsBankAccount` supports sending and confirming microdeposits, and both US and GB Vault bank accounts support archiving and unarchiving. Accounts v2 exposes `defaults.payout_methods` and recipient capabilities `bank_accounts` and `cards`; handle capability paths such as `bank_accounts.ach`, `bank_accounts.fps`, and `bank_accounts.sepa` in requirement impacts and recipient capability events. [Vault and payout settings](https://github.com/stripe/stripe-node/pull/2893)
