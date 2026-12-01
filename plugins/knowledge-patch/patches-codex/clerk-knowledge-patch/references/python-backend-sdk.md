# Python Backend SDK

## Runtime, transport, retries, and error handling

### Python version support and async calls

The package gives users three months after a Python version reaches end of life before raising the SDK's minimum supported version. For async calls use `async with Clerk(bearer_auth=secret_key) as sdk` and await the resource's `_async` method, such as `sdk.email_addresses.get_async(email_address_id=email_id)`.

### Compatibility with cryptography 48

Python SDK 6.0.1 allows `cryptography` 48.x in the dependency resolution. [6.0.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v6.0.1)

### HTTP client overrides

Inject a configured `httpx.Client` with `Clerk(client=http_client)` or an `httpx.AsyncClient` with `Clerk(async_client=async_http_client)` to control transport settings such as timeouts or proxies. The constructor also accepts `server_url` to override the API base URL.

### Retry configuration

Operations that support retries use the API's default strategy unless overridden. Pass `retry_config` to the constructor for a shared override or `retries` to one call.

```python
from clerk_backend_api.utils import BackoffStrategy, RetryConfig

retry = RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False)
plans = sdk.billing.list_plans(retries=retry)
```

### Structured HTTP errors

Catch `clerk_backend_api.models.ClerkBaseError` to read `status_code`, `headers`, `body`, or the underlying `raw_response`. For `models.ClerkErrors`, use `err.data.errors` and `err.data.meta`. Some endpoints return their own subclasses, including API key and M2M endpoints, while transport failures raise `httpx.RequestError`.

### Breaking error contracts

*Attribution: `7.0.0`.*

Python SDK 7.0.0 flags breaking error-contract changes across resources including users, sessions, organizations, and billing. Check the exception types and HTTP statuses handled by your application against the 7.0.0 definitions for the methods you call.

### Conflict and payment-required errors

Version 5.0.3 adds HTTP 409 to `clerk.email_addresses.create()`, `clerk.email_addresses.update()`, and `clerk.users.update()`, and HTTP 402 to `clerk.organization_invitations.create()`. Version 5.0.7 adds HTTP 409 to `clerk.email_addresses.delete()` and `clerk.enterprise_connections.create()`, and HTTP 402 to `clerk.users.create()`. [5.0.3 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.3) · [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Breaking public interstitial request

*Attribution: `5.1.0`.*

Python SDK 5.1.0 makes a breaking change to the request accepted by `clerk.miscellaneous.get_public_interstitial()`. Check existing calls against the 5.1.0 signature before upgrading.

### Deprecated generated methods

`clients.list()`, `organization_invitations.list_pending()`, `email_and_sms_templates`, `email_sms_templates`, and `templates.preview()` are marked deprecated in the reference.

## Request authentication, JWKS, and signing-key rotation

### Authenticate an incoming Python request

Pass an `httpx.Request` and `AuthenticateRequestOptions` to `sdk.authenticate_request()`. Check `state.is_signed_in` before using `state.payload`. Failed verification provides `state.reason`.

```python
from clerk_backend_api.security.types import AuthenticateRequestOptions

state = sdk.authenticate_request(
    request, AuthenticateRequestOptions(authorized_parties=["https://app.example.com"])
)
```

For a route that accepts only OAuth access tokens, use `AuthenticateRequestOptions(accepts_token=["oauth_token"])`.

### Signing key rotation during request authentication

In remote key mode (`secret_key`), a signature failure evicts the cached key for that `kid`, fetches the JWKS again, and retries JWT decoding once. When you supply `jwt_key`, signature failures return immediately, so update the pinned key when signing keys rotate. [Key rotation change](https://github.com/clerk/clerk-sdk-python/commit/83b192f9cf6c7773ef9988e92275b85315abebf6)

### EC public keys in JWKS

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

In 7.2.0, `clerk.jwks.get_jwks()` exposes `keys[].y` for the elliptic-curve public key's Y coordinate. [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

## User response migrations, listing, and updates

### Breaking user and organization update requests

*Attribution: `6.0.0`.*

`clerk-backend-api` 6.0.0 changes the requests accepted by `clerk.users.update()` and `clerk.organizations.update()` in breaking ways. Check existing arguments against the 6.0.0 SDK request definitions when upgrading.

### Breaking user responses

*Attribution: `7.0.0`.*

In `clerk.users`, response items change for `list()`, `bulk_ban()`, and `bulk_unban()`. Single-user responses change for `create()`, `get()`, `update()`, `ban()`, `unban()`, `lock()`, `unlock()`, `set_profile_image()`, `delete_profile_image()`, `update_metadata()`, `replace_metadata()`, `set_password_compromised()`, and `unset_password_compromised()`.

### User list cursor and response migration

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Use `starting_after` in the `clerk.users.list()` request for cursor pagination starting in 7.1.0. Version 7.2.0 changes the request and error contracts and makes a breaking change to the response, so check how callers pass arguments, consume results, and handle errors. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

### User and sign-up time zones

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

From 7.1.0, set `timezone` in the `clerk.users.update()` request. Read `timezone` on sign-up records returned by `clerk.sign_ups.get()` and `update()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### Streaming profile images

Pass a file payload with `file_name` and `content`, where `content` accepts a binary stream or bytes.

```python
with open("avatar.png", "rb") as image:
    sdk.users.set_profile_image(
        user_id=user_id, file={"file_name": "avatar.png", "content": image}
    )
```

### Backend password removal

*Attribution: `7.0.0`.*

Use `clerk.users.remove_password()` to remove an existing user's password.

## Email, phone, and lockout verification

### Backend email and phone verification

*Attribution: `5.1.0`.*

Both `clerk.email_addresses` and `clerk.phone_numbers` now expose `prepare_verification()` to start verification and `attempt_verification()` to submit the verification attempt.

### OTP verification channel

*Attribution: `5.1.0`.*

For both email addresses and phone numbers, the `verification_otp` variant of `response.verification` now exposes `channel` in the responses from `create()`, `get()`, `update()`, and `replace_for_user()`.

### SCIM email verification variant

From 5.0.7, handle the `verification_scim` variant of `verification` in responses from `clerk.email_addresses.create()`, `get()`, and `update()`. Code that assumes only the earlier variants needs to accept SCIM-managed addresses. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Breaking email verification responses

*Attribution: `7.0.0`.*

Check code that reads `response.verification` from `clerk.email_addresses.create()`, `get()`, `update()`, or `replace_for_user()` against the 7.0.0 response models.

### Replacement contact identification status

*Attribution: `5.1.0`; `7.0.0`.*

Set `identification_status` in the request to `clerk.email_addresses.replace_for_user()` or `clerk.phone_numbers.replace_for_user()` to specify the replacement identifier's status.

Set `identification_status` to `"unverified"` in the request to `clerk.phone_numbers.replace_for_user()` to mark the replacement number as unverified.

### Primary email change notifications

*Attribution: `7.0.0`.*

Set `notify_primary_email_address_changed` in the request to `clerk.email_addresses.create()` or `update()` to control whether a primary email address change triggers a notification.

### Lockout handling for verification and sign-in tokens

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

In 7.1.1, set `honor_lockout` to `True` in the requests to `clerk.email_addresses.attempt_verification()`, `clerk.phone_numbers.attempt_verification()`, `clerk.users.verify_password()`, `clerk.users.verify_totp()`, and `clerk.sign_in_tokens.create()` to respect account lockouts. Password and TOTP verification add HTTP 403 in 7.1.1 and HTTP 429 in 7.2.0, while email verification preparation adds HTTP 429 in 7.1.0. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0) · [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

## Sessions, biometrics, and client trust

### Trusted devices and biometric credential migration

*Attribution: `7.0.0`; `2026-11-clerk-clerk-sdk-python-release-notes`.*

Use `clerk.users.list_trusted_devices()` to retrieve a user's enrolled devices and `clerk.users.revoke_trusted_device()` to revoke a specific device.

In 7.1.0, `clerk.users.list_trusted_devices()` and `revoke_trusted_device()` are deprecated. To list and revoke a user's enrolled biometric credentials, use `clerk.users.list_biometric_credentials()` and `revoke_biometric_credential()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### Session reverification lookup

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Python 7.1.0 adds `clerk.sessions.get_reverification()` to retrieve reverification information for a session through the Backend API. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### Organization-specific sign-in tokens

*Attribution: `7.0.0`.*

Pass `org_id` in the request to `clerk.sign_in_tokens.create()` to specify an organization when creating a sign-in token.

### Session token and refresh permission errors

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

From 7.1.1, handle HTTP 403 from `clerk.sessions.refresh()`, `create_token()`, and `create_token_from_template()`. [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1)

### Client Trust reset

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Set `reset_client_trust` when calling `clerk.sessions.revoke()` in 7.1.1 or `clerk.users.update()` in 7.2.0 to reset trust as part of the operation. Session revocation also adds HTTP 422 in 7.1.1. [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

### Client revocation

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

In 7.2.0, call `clerk.clients.revoke()` to revoke a client and read `revoked_at` on client records returned by `clerk.clients.list()`, `verify()`, and `get()`. [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

## Actor tokens and agent tasks

### Actor tokens, actor types, and errors

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Use `sdk.actor_tokens.create(request={"user_id": target_user_id, "actor": {"sub": actor_user_id}})` to issue an impersonation token. The top-level `user_id` identifies the user being impersonated and `actor.sub` identifies the impersonator. Revoke a pending token with `sdk.actor_tokens.revoke(actor_token_id=token_id)`.

From 7.2.0, set the actor type with `actor.type` in the `clerk.actor_tokens.create()` request. This method adds HTTP 403 in 7.1.0. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

### Agent tasks

`sdk.agent_tasks.create(request=...)` takes an `on_behalf_of` object with user identification, plus `agent_name`, `task_description`, `permissions`, and `redirect_url`. Visiting the returned URL creates a session for the represented user. The agent ID is stable per name within an instance, and each call creates a unique task ID. Revoke a pending task with `sdk.agent_tasks.revoke(agent_task_id=task_id)`.

## API keys, machines, M2M, and OAuth tokens

### Backend API key ownership and secrets

On `sdk.api_keys`, pass `subject` explicitly to `create_api_key(name=..., subject=..., scopes=...)` and `get_api_keys(subject=...)`. Creation also accepts `type_`, claims, and a lifetime in `seconds_until_expiration`. Retrieve a key's secret with `get_api_key_secret(api_key_id=key_id)`, verify the raw secret with `verify_api_key(secret=secret)`, or record a reason with `revoke_api_key(api_key_id=key_id, revocation_reason=reason)`.

### API key creation response

Version 5.0.4 flags a breaking response change for `clerk.api_keys.create_api_key()`, so check code that reads the returned key against that version's model. The subsequent March 18 patch handles HTTP 201 Created from `POST /api_key`. [5.0.4 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.4) · [HTTP 201 fix](https://github.com/clerk/clerk-sdk-python/commit/98e5812bdd9fe919838614cd416608a8904a2f5d)

### M2M credential scopes

Initialize `Clerk(bearer_auth=machine_secret_key)` for `sdk.m2m.create_token()`. `list_tokens(subject=machine_id)` lists stored opaque tokens and `revoke_token(m2m_token_id=token_id)` revokes them. With a machine secret those operations are limited to that machine's own tokens, and `verify_token(token=token)` checks tokens granted access to that machine. An instance secret can list, revoke, or verify applicable tokens across the instance.

### M2M token format and reuse

Set `token_format` in the `clerk.m2m.create_token()` request to select the token format, starting in 5.0.3. In 5.0.7, `min_remaining_ttl_seconds` sets how many seconds an existing token must have left to qualify for reuse. [5.0.3 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.3) · [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Machine secret rotation

`sdk.machines.rotate_secret_key(machine_id=machine_id, previous_token_ttl=900)` returns a new secret and keeps the previous secret valid for 900 seconds. Set `previous_token_ttl=0` for immediate expiry or choose an overlap up to 28,800 seconds.

### Machine scope direction

Grant one machine access to another with `sdk.machines.create_scope(machine_id=caller_id, to_machine_id=target_id)`. Remove the same grant with `sdk.machines.delete_scope(machine_id=caller_id, other_machine_id=target_id)`. Each machine can have up to 150 scopes.

### OAuth application token revocation

*Attribution: `7.0.0`.*

Use `clerk.oauth_applications.revoke_token()` to revoke a token issued for an OAuth application.

### OAuth access token conflicts

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

From 7.1.1, handle HTTP 409 from `clerk.users.get_o_auth_access_token()` when fetching a user's provider token. [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1)

### Admin Portal link tokens

Version 5.0.7 exposes Admin Portal link token issuance and revocation through `clerk.admin_portal_link_tokens.create_admin_portal_link_token()` and `clerk.admin_portal_link_tokens.revoke_admin_portal_link_token()`. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

## Organization metadata, memberships, and invitations

### Organization metadata replacement

*Attribution: `6.0.0`.*

Use the new `clerk.organizations.replace_metadata()` method to replace an organization's metadata.

### Forbidden organization settings updates

*Attribution: `5.1.0`.*

`clerk.instance_settings.update_organization_settings()` now includes HTTP 403 (Forbidden) in its SDK error contract. Handle that status when an organization settings update is denied.

### Organization domain limit

From 5.0.7, read `max_allowed_domains` from the response to `clerk.instance_settings.update_organization_settings()` for the configured limit. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Ban status on membership records

In 5.0.7, read `public_user_data.banned` on entries from `clerk.users.get_organization_memberships()` and `get_instance_organization_memberships()`. The field is also present on membership records returned by `clerk.organization_memberships.create()`, `list()`, `update()`, `delete()`, and `update_metadata()`. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Membership deprovisioning status

*Attribution: `7.0.0`.*

Read `public_user_data.deprovisioned` on memberships returned by `clerk.organization_memberships.create()`, `list()`, `update()`, `delete()`, and `update_metadata()`, and on entries from `clerk.users.get_organization_memberships()` and `get_instance_organization_memberships()`.

### Bulk application invitations

`sdk.invitations.bulk_create(request=[...])` takes up to 10 invitation objects per call. Set `notify=True` on an entry to send its email. Use `ignore_existing=True` on an entry when an invitation already exists for that address. Addresses belonging to existing users are ineligible.

### Invitation filtering by email

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

In 7.1.1, pass `email_address` to `clerk.invitations.list()` to filter application invitations by address. [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1)

## Enterprise connections and directories

### Enterprise connection migration

Starting in 5.0.4, use `clerk.enterprise_connections` for `list()`, `create()`, `get()`, `update()`, and `delete()`. The corresponding `clerk.saml_connections` methods are deprecated. [5.0.4 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.4)

### Enterprise connection activation

Activating a connection with `sdk.enterprise_connections.update(enterprise_connection_id=connection_id, active=True)` can delete matching verified organization domains, including domains used for automatic enrollment.

### Enterprise connection test runs

*Attribution: `5.1.0`.*

Use `clerk.enterprise_connections.create_test_run()` to start an enterprise connection test and `clerk.enterprise_connections.list_test_runs()` to retrieve test runs.

### Multi-valued enterprise connection attributes

*Attribution: `5.1.0`.*

Set `custom_attributes[].multi_valued` when creating or updating an enterprise connection to configure an attribute mapping for multiple values. The field also appears in responses from `create()`, `update()`, `get()`, and `list()`.

### Enterprise SSO domain enrollment mode

*Attribution: `7.0.0`.*

Handle `"enterprise_sso"` in `enrollment_mode` on domains returned by `clerk.organization_domains.create()`, `update()`, `verify_ownership()`, `list()`, and `list_all()`. Check existing `list_all()` calls against the updated `enrollment_mode` request filter.

### SAML login hints

*Attribution: `7.0.0`.*

Set `saml.login_hint` in the request to `clerk.enterprise_connections.create()` or `update()`. For `clerk.saml_connections.update()`, set the top-level request field `login_hint`.

### SAML organization account linking

In 5.0.7, `clerk.saml_connections.update()` accepts the `allow_organization_account_linking` request field for controlling whether the connection permits organization account linking. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### SSO bypass allowlist

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

From 7.1.0, manage the users on the SSO bypass allowlist via `clerk.sso_bypass_allowlist_users.list()`, `create()`, and `delete()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### SCIM directory administration, pausing, and key errors

*Attribution: `7.0.0`; `2026-11-clerk-clerk-sdk-python-release-notes`.*

Use `clerk.scim_directories` to manage directories with `create()`, `list()`, `get()`, `update()`, and `delete()`, and rotate a directory key with `rotate_api_key()`. Manage group-to-role mappings with `list_group_role_mappings()`, `create_group_role_mapping()`, `delete_group_role_mapping()`, and `replace_group_role_mappings()`.

In 7.1.0, set `paused` in the `clerk.scim_directories.update()` request to control whether the directory is paused. Handle HTTP 422 from `clerk.scim_directories.rotate_api_key()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### Directory groups and role mappings

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Python 7.1.0 adds `clerk.directories` with directory CRUD and `rotate_api_key()`, plus `get_group()`, `list_group_members()`, `list_group_role_mappings()`, `create_group_role_mapping()`, `replace_group_role_mappings()`, and `delete_group_role_mapping()`. In 7.2.0, use `clerk.directories.list_groups()` to enumerate a directory's groups. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

## Billing prices, subscriptions, credits, and statements

### Billing list selectors

Pass `paginated=True` with `limit` and `offset` when paging the Python billing lists. Filter `sdk.billing.list_plans()` with `payer_type=PayerType.ORG` from `clerk_backend_api`, and `list_prices()` with `plan_id`. On `list_subscription_items()`, combine `plan_id`, `include_free`, `query`, and filters such as `status=GetCommerceSubscriptionItemListQueryParamStatus.FREE_TRIAL`. Use `get_statement_payment_attempts(statement_id=statement_id, paginated=True)` to page the attempts for one statement.

### Custom billing price units

`sdk.billing.create_price(plan_id=plan_id, amount=1500, annual_monthly_amount=1200)` sets a $15 monthly price and a $12 monthly equivalent for annual billing. Both amounts are in cents, `amount` has a 100-cent minimum, and `currency` defaults to USD.

### Supported billing periods on prices

*Attribution: `5.1.0`.*

Pass `supported_billing_periods` in the `clerk.billing.create_price()` request to specify which billing periods the price supports. Read the field on the created price and on each price returned by `clerk.billing.list_prices()`.

### Unit prices and default prices

In 5.0.3, `clerk.billing.list_plans()` adds `data[].unit_prices`. To identify a default price, read `is_default` on the price from `create_price()`, on each `list_prices()` entry, or on `transition.previous_price` from `create_price_transition()`. [5.0.3 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.3)

### Breaking billing models in 5.0.7

Audit `clerk.billing.list_plans()` consumers that read `data[].fee` and `extend_subscription_item_free_trial()` consumers that read `plan`. The same release flags breaking responses for `list_prices()`, `create_price()`, `list_subscription_items()`, `cancel_subscription_item()`, and `create_price_transition()`, and changes the `create_price()` request. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Extend a free trial from Python

For a subscription item already in a free trial on a plan that supports trials, call `sdk.billing.extend_subscription_item_free_trial(subscription_item_id=item_id, extend_to=parse_datetime(new_end))`, using `parse_datetime` from `clerk_backend_api.utils` and a future RFC 3339 timestamp for `new_end`. Repeating the same timestamp is idempotent.

### Payer credit balances

Starting in 5.0.3, call `get_billing_credit_balance()` on `clerk.users` for a user's credit balance or on `clerk.organizations` for an organization's credit balance. [5.0.3 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.3)

### Breaking billing credit adjustment responses

*Attribution: `7.0.0`.*

Check response handling for `adjust_billing_credit_balance()` on both `clerk.users` and `clerk.organizations` when upgrading.

### Payer credits in billing responses

*Attribution: `7.0.0`.*

Handle `"payer_credits"` as a `payment_method.payment_type` value on subscription items, statement items, and payment attempts. It can appear in `get_billing_subscription()` on users and organizations and in `clerk.billing.list_subscription_items()`, `cancel_subscription_item()`, `get_statement()`, `list_statements()`, and `get_statement_payment_attempts()`.

### Billing discount totals

*Attribution: `5.1.0`.*

Read `totals.discounts` on each grouped statement item returned by `clerk.billing.list_statements()` or `clerk.billing.get_statement()`. The same field appears on each payment attempt returned by `clerk.billing.get_statement_payment_attempts()`.

### Subscription item discounts

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Starting in 7.1.0, use `clerk.billing.apply_subscription_item_discount()` and `remove_subscription_item_discount()` to manage the discount on an individual subscription item. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

## Instance settings, Protect, and domains

### Instance restriction settings

Call `sdk.instance_settings.update_restrictions(request={"allowlist": True, "allowlist_blocklist_disabled_on_sign_in": True})` to enable the allowlist and skip allowlist and blocklist checks at sign-in. The request also accepts `blocklist`, `block_email_subaddresses`, and `block_disposable_email_domains`.

### Preferred sign-in strategy when passwords are required

In 5.0.7, set `preferred_sign_in_strategy_when_password_required` in the `clerk.instance_settings.update()` request to configure which sign-in strategy is preferred when the instance requires passwords. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Instance communication settings

From 5.0.7, use `clerk.instance_settings.get_communication()` to read the instance's communication settings and `update_communication()` to change them. [5.0.7 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v5.0.7)

### Instance OAuth settings and Protect request migration

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Use `sdk.instance_settings.get_o_auth_application_settings()` and `update_o_auth_application_settings(request=...)` with `dynamic_oauth_client_registration` and `oauth_jwt_access_tokens` for OAuth settings. Set the Protect flag `rules_enabled` in the request to `update_instance_protect()`.

Starting with Clerk Python SDK 7.1.0, omit `specter_enabled` from `clerk.instance_settings.update_instance_protect()` requests. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

### Instance Protect bypass information

*Attribution: `7.0.0`.*

Read `checks_bypassed` in the responses from `clerk.instance_settings.get_instance_protect()` and `update_instance_protect()`.

### Change a production domain

Use `sdk.instance_settings.change_domain(request={"home_url": "https://app.example.com", "is_secondary": False})` in place of the deprecated `beta_features.update_production_instance_domain()`. The change invalidates active sessions and requires updating DNS, TLS certificates, social connection redirect URLs, and the application's keys.

### Satellite domain administration

Use `sdk.domains.add(request={"name": "accounts.example.com", "is_satellite": True})` to add a secondary domain, with optional `proxy_url`. `sdk.domains.list()` returns the primary and satellite domains with their CNAME targets. On production instances, clear a proxy with `sdk.domains.update(domain_id=domain_id, proxy_url=None)` to switch to DNS setup.

### Domain DNS targets and permission errors

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

In 7.1.0, read `dns_targets` on domain records from `clerk.domains.list()`, `add()`, and `update()`. The release changes the `is_satellite` request field on `add()` and adds HTTP 403 to `add()`, `update()`, `clerk.instance_settings.change_domain()`, and `clerk.beta_features.update_production_instance_domain()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0)

## Log discovery, filtering, and errors

### Querying logs and migrating filters, results, and errors

*Attribution: `2026-11-clerk-clerk-sdk-python-release-notes`.*

Python 7.1.0 adds `clerk.logs.list()`, `get()`, `get_schema()`, and `list_group_events()` to query logs and discover their schema. In 7.2.0, use `clerk.logs.list_types()` to discover log types, migrate callers away from the deprecated `end_user_facing_only` filter on `list()`, and check the updated `started_at` argument on `list_group_events()`. [7.1.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.0) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)

From 7.1.1, the `log_group` variant of each result item can expose `subject` in both `clerk.logs.list()` and `list_group_events()`, and both methods can return HTTP 503. In 7.2.0, `list_group_events()` can also return HTTP 404. [7.1.1 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.1.1) · [7.2.0 release](https://github.com/clerk/clerk-sdk-python/releases/tag/v7.2.0)
