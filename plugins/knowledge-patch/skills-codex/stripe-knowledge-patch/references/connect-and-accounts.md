# Connect, Accounts, and Financial Data

## Account versions, configurations, and lifecycle

### Person political exposure
Version boundary: Changed in 2025-03-31.basil

The Person object's political exposure property changes from a string to an enum.

Source: <https://docs.stripe.com/changelog/basil>

### Accounts v2 platform-specific properties
Version boundary: Removed in 2025-09-30.preview

In public preview, the Accounts v2 object drops platform-specific properties that cannot be shared across operational contexts.

Source: <https://docs.stripe.com/changelog/clover>

### Closed Accounts v2 accounts
Version boundary: Added in 2025-10-29.preview

In public preview, the Accounts v2 API can retrieve and list closed accounts.

Source: <https://docs.stripe.com/changelog/clover>

### Accounts v2 for Connect
Version boundary: Added in 2025-12-15.clover

Connect platforms and marketplaces can use a unified Accounts v2 object to represent connected accounts and customers. The v1 APIs add a customer account property for interoperability with Accounts v2.

Source: <https://docs.stripe.com/changelog/clover>

### Connected-account rejection with a balance
Version boundary: Changed in 2026-07-29.dahlia

The rejection endpoint accepts connected accounts with non-zero balances. The platform can control whether rejection pauses payouts.

Source: <https://docs.stripe.com/changelog/dahlia>

### Reversing a platform rejection
Version boundary: Added in 2026-07-29.dahlia

A Connect platform can use the API to reverse a rejection it applied to a connected account.

Source: <https://docs.stripe.com/changelog/dahlia>

### Errors for eventually due requirements
Version boundary: unversioned, documented as of 2026-07-29

In the July Dahlia public preview, the Accounts, Persons, and Capabilities APIs also return errors for eventually due requirements. Previously errors were limited to currently due and past-due requirements.

Source: <https://docs.stripe.com/changelog/dahlia>

### Digital attestation in Accounts v2
Version boundary: Added in 2026-05-27.dahlia

Accounts v2 supports digital attestations for proof of registration and beneficial ownership verification.

Source: <https://docs.stripe.com/changelog/dahlia>

### Accounts v2 availability
Version boundary: Changed in 2026-04-22.preview

In public preview, all Stripe users can use the Accounts v2 API. Access previously required a Connect platform.

Source: <https://docs.stripe.com/changelog/dahlia>

### External account collection in Account Sessions
Version boundary: Removed in 2026-03-25.dahlia

Certain connected accounts no longer have to collect external account information through the Account Sessions API.

Source: <https://docs.stripe.com/changelog/dahlia>

### Accounts v2 capabilities and response inclusion
Version boundary: unversioned, documented as of 2026-12-20

The `merchant` configuration contains `card_payments` and `stripe_balance.payouts` (v1 `payouts`), and the `recipient` configuration contains `stripe_balance.stripe_transfers` (v1 `transfers`), which indirect charges require. Adding configurations reuses identity information, and `include` in the account creation request returns properties that otherwise appear as `null` regardless of their actual values.

```json
{"include": ["configuration.merchant", "identity", "requirements"]}
```

Source: <https://stripe.com/docs/connect/accounts-v2>

### Account IDs in customer and Accounts v1 requests
Version boundary: unversioned, documented as of 2026-12-20

For requests that accept a Customer ID in `customer`, pass the ID of a v2 Account with the `customer` configuration in `customer_account`, as in `customer_account=acct_123` on `POST /v1/setup_intents`. You can manage accounts created with Accounts v1 through Accounts v2, including adding the `customer` configuration, and you can pass an Accounts v2 ID to an Accounts v1 endpoint, where the response uses the v1 shape and updates apply to the corresponding v2 properties.

Source: <https://stripe.com/docs/connect/accounts-v2>

### Features that require Accounts v1
Version boundary: unversioned, documented as of 2026-12-20

You must use Accounts v1 for connected-account OAuth, recipient service agreements, and requesting or managing `treasury`, `card_issuing_*`, deprecated capabilities or payment methods, and certain payment methods in public or private preview. Use Global Payouts for cross-border payouts.

Source: <https://stripe.com/docs/connect/accounts-v2>

### Proof of registration in Account creation
Version boundary: Removed in Node v22.4.0 and Python v15.4.0

The Account creation parameters drop `documents.proof_of_registration`. The field was limited-use and is being deprecated.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Business addresses on Accounts
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Accounts v1 exposes `company.administrative_address` and `company.principal_place_of_business` on Account responses, create and update requests, and account token creation requests. Accounts v2 exposes `identity.business_details.additional_addresses` on Account responses and in account create, update, and token create requests.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### SEPA Direct Debit account settings
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Account update requests accept `settings.sepa_debit_payments`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Smart Disputes in account sessions
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Account Session creation parameters and responses support `smart_disputes_management` under `components.<component>.features` for `disputes_list`, `payment_details`, `payment_disputes`, and `payments`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Contact email for Accounts v2 recipients
Version boundary: unversioned, documented as of 2026-12-21

When creating a v2 Account with the `recipient` configuration, you must supply `contact_email` regardless of the capabilities you request.

Source: <https://stripe.com/docs/connect/accounts-v2>

### Closing an Accounts v2 account
Version boundary: unversioned, documented as of 2026-12-21

Closing an account is permanent, and the request's `applied_configurations` must match every entry in the retrieved Account's `applied_configurations` in any order. An omitted parameter or a missing or extra configuration produces `configs_must_match_to_close`.

```bash
curl -X POST "https://api.stripe.com/v2/core/accounts/$ACCOUNT_ID/close" \
  -H "Authorization: Bearer $STRIPE_SECRET_KEY" \
  -H 'Stripe-Version: 2026-12-16.preview' \
  --json '{"applied_configurations":["customer","merchant"]}'
```

Source: <https://stripe.com/docs/connect/accounts-v2>

### Accounts v1 access for new Connect integrations
Version boundary: unversioned, documented as of 2026-12-21

New Connect integrations might need to enable Accounts v1 support before using the Accounts v1 API.

Source: <https://stripe.com/docs/connect/accounts-v2>

## Balances, financial accounts, and payouts

### Treasury wire tracking and debit failures
Version boundary: Added in 2024-09-30.acacia

Treasury exposes CHIPS tracking details for outbound wire payments and transfers. A `ReceivedDebit` failure value can identify an international transaction.

Source: <https://docs.stripe.com/changelog/acacia>

### Connect balance and payout settings
Version boundary: Added in 2025-09-30.clover

The Balance Settings API exposes account balance and payout settings.

Source: <https://docs.stripe.com/changelog/clover>

### Connected balance transfers to Financial Accounts
Version boundary: Added in 2025-12-15.preview

In public preview, a platform can transfer funds from a connected account's Balance to the platform's Financial Account. Use Received Credits to track the transfers.

Source: <https://docs.stripe.com/changelog/clover>

### Treasury top-up links
Version boundary: Added in 2026-01-28.clover

Treasury `ReceivedDebit` linked flows can identify the top-up that originated the debit.

Source: <https://docs.stripe.com/changelog/clover>

### Top-ups funded by US bank accounts
Version boundary: Added in 2026-06-24.dahlia

The Top-ups API accepts a payment method and payment method options for US bank accounts. You can use a bank account from the Payment Methods API to fund a top-up.

Source: <https://docs.stripe.com/changelog/dahlia>

### Reserve Hold release details
Version boundary: Added in 2026-06-24.dahlia

A Reserve Hold identifies which Reserve Releases drew from it and the amount drawn by each release.

Source: <https://docs.stripe.com/changelog/dahlia>

### Automatic transfers to a Financial Account
Version boundary: Added in 2026-05-27.dahlia

Balance settings can configure automatic transfers from your payments balance to a Financial Account.

Source: <https://docs.stripe.com/changelog/dahlia>

### Top-up initiator
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Top-up responses expose `initiated_by`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Global Payouts payout method controls
Version boundary: Added in 2026-08-26.dahlia

You can disable a v2 Payout Method to prevent outbound money movement with it. The v2 Payout Method and Vault Bank Account resources expose bank account information you can use to determine whether an account can receive payouts.

Source: <https://docs.stripe.com/changelog/dahlia>

### Payment credential reuse for Global Payouts
Version boundary: unversioned, documented as of 2026-12-21

Attaching an eligible `PaymentMethod` to a v2 `Account` with the `customer` configuration automatically makes it available as a `PayoutMethod`. You can reuse it for Global Payouts after completing the required recipient setup and activation.

Source: <https://stripe.com/docs/connect/accounts-v2>

### Cross-border payout routing
Version boundary: unversioned, documented as of 2026-12-21

Use Connect cross-border payouts to transfer funds to connected accounts in other supported countries. Use Global Payouts for recipients without connected accounts or in countries outside Connect's cross-border payout coverage.

Source: <https://stripe.com/docs/connect/accounts-v2>

## Financial Connections

### Financial Connections account filters
Version boundary: Added in 2024-09-30.acacia

Financial Connections Sessions can filter by account subcategory, such as checking, savings, or mortgage.

Source: <https://docs.stripe.com/changelog/acacia>

### Financial Connections Session client secrets
Version boundary: Changed in 2025-11-17.clover

The client secret on a Financial Connections Session is now optional.

Source: <https://docs.stripe.com/changelog/clover>

### Financial Connections Session configuration
Version boundary: Added in 2026-07-29.dahlia

Financial Connections Sessions can combine explicit settings for payment eligibility filters, account limits, and manual entry mode.

Source: <https://docs.stripe.com/changelog/dahlia>

### Financial Connections deactivation notifications
Version boundary: Added in 2026-07-29.dahlia

Four webhook events notify integrations 30 days before a Financial Connections Account or Authorization is expected to become inactive.

Source: <https://docs.stripe.com/changelog/dahlia>

### Upcoming Financial Connections deactivations
Version boundary: Added in 2026-06-24.dahlia

The Financial Connections Account object includes information about upcoming deactivations.

Source: <https://docs.stripe.com/changelog/dahlia>

### Bank account token on Financial Connections Sessions
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Financial Connections Session responses expose `bank_account_token`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### Financial Connections payment method support event
Version boundary: Added in Node v22.4.0 and Python v15.4.0

Webhook endpoints can subscribe to `financial_connections.account.supported_payment_method_types_updated`. The snapshot event carries a Financial Connections Account.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

## App distribution and account activity

### KYC prerequisite for app distribution
Version boundary: Removed in 2026-04-22.dahlia

Stripe Apps no longer require payments KYC onboarding for app distribution.

Source: <https://docs.stripe.com/changelog/dahlia>

### Activity Logs API
Version boundary: Added in 2026-04-22.preview

The v2 Activity Logs API is in public preview and provides programmatic access to account security activity such as API key management, user invitations, and role changes.

Source: <https://docs.stripe.com/changelog/dahlia>
