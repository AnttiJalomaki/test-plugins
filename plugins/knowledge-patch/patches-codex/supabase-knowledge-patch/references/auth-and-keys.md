# Authentication, OAuth, hooks, and keys

## Account and session compatibility

### OAuth client access tokens on Auth endpoints

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.198.0 limits access tokens issued by the OAuth 2.1 server to OAuth endpoints and read-only user access. `GET /oauth/userinfo` is supported, and `GET /user` (including `auth.getUser()`) is temporarily allowed for compatibility. Switch OAuth clients to `GET /oauth/userinfo` before support for `GET /user` is removed.

`PUT /user`, `/user/identities/*`, `/user/oauth/grants`, `/factors/*`, `/passkeys/*`, `/logout`, `/reauthenticate`, `/admin/*`, and `/invite` return HTTP 403 with `no_authorization` for these tokens. Perform account changes from your backend with a normal user session or service-role credentials where the endpoint supports them.

### Password invalidation during recovery

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.198.0 clears the existing password when the user verifies a password recovery link or OTP. The old password stops working at verification, so prompt the user to set a new password from the recovery session.

### Legacy sessions without an assurance level

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.198.0 invalidates legacy sessions whose `aal` is null. Affected users need to sign in again.

### Admin user deletion result

Source attribution: `2026-11-supabase-supabase-js-release-notes`.

**JavaScript client.**

v2.119.0 removes the placeholder `User` produced when `auth.admin.deleteUser()` receives an empty response. Check the returned `error` to determine whether deletion succeeded.

### Local session after failed global sign-out

Source attribution: `2026-11-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.119.0, when `auth.signOut({ scope: 'global' })` returns a server logout error, the local session remains active.

### Password minimum length in Unicode

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.198.0 measures minimum password length in Unicode code points. Use the same unit in client-side validation for passwords containing multibyte characters.

### Auth request body limit

Auth v2.188.0 caps request bodies at 1 MB. Keep large payloads, such as user metadata supplied through the admin API, within that limit.

### Database connection pool advisor removal

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.199.0 removes its database connection pool advisor.

## API keys, JWT signing, and external issuers

### Hosted opaque API keys

Send `sb_publishable_...` or `sb_secret_...` in the `apikey` header. For signed-in client requests, send the user's JWT in `Authorization: Bearer ...`. Requests authenticated by a secret key use the `service_role` role, which bypasses RLS, and browser requests with secret keys return HTTP 401.

Legacy keys can stay active during migration. To rotate an opaque secret key, create a replacement in Project Settings → API Keys, switch its callers, then delete the old key. Check the last-used indicators before disabling the legacy keys. Disabled legacy keys can be reactivated, and deletion of an opaque secret key is permanent.

### Opaque keys with Edge Functions and Realtime

To use an opaque key with an Edge Function that uses the legacy gateway JWT check, deploy with `--no-verify-jwt` and implement authorization in the function. In this mode the gateway skips the `apikey` check. Public Realtime connections have a 24-hour limit unless maintained with user-level authentication.

### JWT signing key migration

**Migrate JWT secret** imports the legacy secret and publishes an asymmetric standby key at `/auth/v1/.well-known/jwks.json`. Before rotating to it, update verification that depends on the legacy secret, including legacy Edge Function gateway checks, and make sure custom JWKS consumers have refreshed their caches.

Rotation signs new tokens with the new key while the previous key stays trusted until revocation. Allow for outstanding JWTs to expire and for JWKS caches to refresh (10 minutes at the edge and potentially 10 more in the client). To revoke the legacy secret, migrate to publishable and secret API keys and disable the legacy `anon` and `service_role` keys.

### Third-party access tokens

Register the issuer under Third-Party Auth and pass its token through the client's `accessToken` callback. The JWT needs an asymmetric signing key discoverable through OIDC and a `kid` header. The `role` claim selects the Postgres role, and rotated issuer keys can take up to 30 minutes to propagate.

### Shared issuer keys on self-hosted projects

With `[auth.third_party.firebase]`, hosted projects reject tokens from unregistered project IDs. On self-hosted projects, add restrictive RLS on exposed tables and applicable Storage and Realtime policies that match both `iss = 'https://securetoken.google.com/<project-id>'` and `aud = '<project-id>'`, with an explicit allowance for the deployment's own Auth issuer if it is also used.

## OAuth server, consent, clients, and grants

### OAuth 2.1 server and consent

Enable the OAuth 2.1 server beta under Authentication → OAuth Server or in local config. Auth sends an `authorization_id` to the consent path under your Site URL. Preserve that ID through sign-in, read the client and space-separated `scope` with `auth.oauth.getAuthorizationDetails(id)`, then redirect the browser to the `redirect_to` returned by `approveAuthorization(id)` or `denyAuthorization(id)`.

```toml
[auth.oauth_server]
enabled = true
authorization_url_path = "/oauth/consent"
allow_dynamic_registration = false
```

### OAuth clients, discovery, and authentication methods

Register clients with exact callback URLs via OAuth Apps or `auth.admin.oauth.createClient({ name, redirect_uris, client_type })`. Use authorization code with S256 PKCE at `/auth/v1/oauth/authorize` and code exchange and refresh at `/auth/v1/oauth/token`. Public clients use `token_endpoint_auth_method: 'none'` and confidential clients default to `'client_secret_basic'` with `'client_secret_post'` also supported.

MCP clients discover the issuer at `/.well-known/oauth-authorization-server/auth/v1` and can register automatically when dynamic registration is enabled. OIDC clients can use `/auth/v1/.well-known/openid-configuration`. Issuing an ID token with `openid` requires asymmetric JWT signing.

Auth v2.188.0 lets you change `token_endpoint_auth_method` on an existing OAuth client.

### OAuth access tokens in RLS

OAuth scopes control ID token and UserInfo claims. OAuth access tokens inherit the user's data permissions, so use `auth.jwt()->>'client_id'` to restrict client access, using a restrictive policy when existing permissive policies already grant access.

```sql
create policy payment_methods_direct_sessions
on payment_methods as restrictive to authenticated
using ((select auth.jwt()->>'client_id') is null);
```

### User-managed OAuth grants

List a signed-in user's authorized apps with `auth.oauth.getUserGrants()`. Calling `auth.oauth.revokeGrant(clientId)` invalidates that client's sessions and refresh tokens for the user and requires reauthorization.

### OAuth token exchange metering

Source attribution: `2026-09-supabase-auth-release-notes`.

Auth v2.197.0 emits login metering events for OAuth server token exchanges. Include those events when reconciling login activity against the meter.

### MFA step-up and OAuth client sessions

Source attribution: `2026-11-supabase-auth-release-notes`.

From Auth v2.198.0, OAuth client sessions are exempt from the session invalidation that occurs on MFA step-up.

## Identity providers, wallets, and SAML

### Custom OAuth and OIDC providers

Starting in Auth v2.188.0, support for custom OAuth and OIDC providers is enabled by default.

Create a provider under Auth Providers or through `auth.admin.customProviders.createProvider()` and register the displayed callback URL with the identity provider. Identifiers start with `custom:` and the default limit is three per project. Supply `authorization_url`, `token_url`, and `userinfo_url` for generic OAuth2, or supply `issuer` for OIDC discovery with `openid` automatically included. Server-side PKCE is enabled by default, and `email_optional: true` permits sign-in without an email claim.

```js
await supabase.auth.signInWithOAuth({ provider: 'custom:my-idp' })
```

### Client assertions for custom identity providers

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.199.0 adds a configurable client authentication method for custom OAuth providers. To use `private_key_jwt` for a custom OIDC provider's token exchange, configure the experimental client-assertion signing keys on Auth. The custom provider admin API gates that method on the experimental configuration.

### Unverified provider email conflicts

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.199.0 returns HTTP 422 with `email_exists` when an OAuth provider supplies an unverified email address that is already in use.

### X OAuth 2.0 sign-in

Auth supports X as an OAuth 2.0 sign-in provider. [Provider announcement](https://supabase.com/blog/x-twitter-oauth-2-provider)

### Wallet sign-in

Enable `[auth.web3.ethereum]` or `[auth.web3.solana]` in local config with `enabled = true`. Auth accepts signatures created within 10 minutes and checks the signed URI and domain against the redirect allowlist, so register the sign-in page URL with a trailing slash. Most Solana wallets require a `statement`.

```js
await supabase.auth.signInWithWeb3({ chain: 'solana', statement: 'Sign in to Example' })
```

### Sign-In with Solana resources header

Source attribution: `2026-11-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.120.0, generated Sign-In with Solana messages use `Resources:` as the resources section header.

### Native identity linking

A signed-in user can attach a native OAuth identity by passing its ID token as `token` to `linkIdentity()` or using `linkIdentityWithIdToken()` in Dart. Enable manual linking in Auth Providers or set `GOTRUE_SECURITY_MANUAL_LINKING_ENABLED=true` when self-hosting.

```js
await supabase.auth.linkIdentity({ provider: 'google', token: idToken, access_token: accessToken })
```

### Tenant-specific SAML SSO

Add one SAML connection per tenant with `supabase sso add --type saml` and use the provider UUID from the `sso/saml` entry in the JWT's `amr` array for tenant RLS. MFA can move that entry away from index zero, and separate SAML accounts can share email addresses.

```bash
supabase sso add --type saml --project-ref "$PROJECT_REF" \
  --metadata-url https://example.com/saml/metadata --domains example.com
```

### Dedicated SAML scopes and CLI creation

Source attribution: `2026-11-supabase-auth-release-notes`; `2026-11-supabase-cli-release-notes`.

Auth v2.198.0 adds the per-provider `dedicated_scope` option for SAML.

Use `supabase sso add --dedicated-scope` in v3.3 or later to create a SAML provider with a separate entity ID, metadata URL, and ACS URL. The flag is create-only.

## Passkeys and multifactor authentication

### Discoverable passkeys and progressive enrollment

Auth v2.188.0 supports discoverable passkeys, so users can start sign-in without supplying an email address. The passkey authentication `/options` endpoint is rate-limited.

Users can add a passkey after signing in. Auth enforces the passkey limit when it verifies the registration.

### Passkey management

Auth adds passkey management endpoints, including admin endpoints to list and delete a user's passkeys. A successful passkey deletion returns HTTP `204 No Content`.

### Passkey display names and Unicode length

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth derives a passkey's friendly name from the authenticator's AAGUID.

Auth v2.198.0 measures the length of a passkey's `friendly_name` in Unicode code points.

### Passkey API enabled by default

Source attribution: `2026-09-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.117.0, the Auth client enables its passkey API by default and deprecates the experimental opt-in.

### Passkey credential mediation

Source attribution: `2026-09-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.117.0, `signInWithPasskey` forwards `options.mediation` to `navigator.credentials.get()` so callers can select the browser's credential mediation mode.

### Phone MFA delivery and expiry

Phone MFA shares the phone login messaging configuration and can also use the Send SMS hook. Call `mfa.challenge()` to send a code by SMS or WhatsApp, then pass the returned challenge ID to `mfa.verify()`. Codes can remain valid for up to five minutes even if a newer code is issued.

### MFA recovery codes in Auth and the JavaScript client

Source attribution: `2026-09-supabase-auth-release-notes`; `2026-09-supabase-supabase-js-release-notes`.

Auth v2.197.0 adds configurable MFA recovery codes, with endpoints to check recovery-code status and to generate, regenerate, verify, and delete codes. Recovery-code operations have dedicated API errors and audit events.

**JavaScript client.**

The Auth client exposes an MFA recovery-code API starting in v2.116.0.

### Recovery codes and MFA factor unenrollment

Source attribution: `2026-11-supabase-auth-release-notes`.

Auth v2.198.0 applies a recovery-code guard when users unenroll MFA factors. The guard ignores factors whose type has verification disabled.

### Factor cleanup after failed registration

Source attribution: `2026-09-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.114.0, the Auth client unenrolls the unverified MFA factor after a failed registration.

## Auth hooks and email delivery

### Before User Created hook

The hook receives the proposed `user` and request metadata such as `metadata.ip_address` before the row exists in `auth.users`. Allow signup with `{}` or HTTP 204, or reject it with an error response such as `{"error":{"http_code":400,"message":"Only company emails are allowed."}}`.

### After User Created hook

Source attribution: `2026-11-supabase-auth-release-notes`.

From Auth v2.198.0, the After User Created hook runs only when Auth creates an account.

### Auth hook configuration

A Postgres hook accepts and returns JSONB. Give `supabase_auth_admin` schema usage, function execution, and any table privileges and RLS access the hook needs, and revoke function execution from `public`, `anon`, and `authenticated`.

```toml
[auth.hook.custom_access_token]
enabled = true
uri = "pg-functions://postgres/public/custom_access_token_hook"
```

An HTTP hook verifies the raw body and `webhook-id`, `webhook-timestamp`, and `webhook-signature` headers using a Standard Webhooks secret configured as `v1,whsec_<base64-secret>`. HTTP retries require status `429` or `503` plus a nonempty `Retry-After` header and share a five-second budget with the first attempt.

### Custom Access Token hook claims

Return `{ claims: { ...event.claims, app_role: 'member' } }` to add a claim while keeping required fields, including `aal`, `session_id`, and `is_anonymous`. The hook also runs for OAuth issuance, when the token claims include `client_id`.

### Send Email hook and secure email changes

With the Email provider enabled, an active Send Email hook takes over from SMTP. For `email_change` with Secure Email Change enabled, send `token` and `token_hash_new` to `user.email`, and `token_new` and `token_hash` to `user.new_email`. With it disabled, send only to the new address using `token_hash` and whichever OTP field is present.

### Hosted email delivery limits

The built-in SMTP service sends only to project team addresses and rejects other addresses with `Email address not authorized`. Configuring custom SMTP starts with a 30-message-per-hour limit, adjustable in Authentication → Rate Limits.

### Auth security notification templates

Auth includes email templates for password, email, and phone changes, identity linking and unlinking, and MFA enrollment and unenrollment.

### Per-IP Auth rate limits

IP-limited operations use a token bucket with capacity for 30 requests and a refill rate set by the endpoint's limit. Update limits through Authentication → Rate Limits or patch fields such as `rate_limit_anonymous_users` and `rate_limit_web3` at `/v1/projects/<project-ref>/config/auth`.

## Session verification, redirects, and audit records

### SSR verification and refresh headers

Use `auth.getClaims()` to verify the project's access token in SSR, and use `auth.getUser()` when the decision requires checking current server-side session state. Starting with `@supabase/ssr` 0.10.0, forward the `Cache-Control`, `Expires`, and `Pragma` headers passed as the second argument to `cookies.setAll` onto the same response as the refreshed cookies.

### Auth redirect errors

The client initializes the session from the URL or storage on construction. Call `auth.initialize()` directly to inspect the initialization error after an OAuth, magic-link, or password-recovery redirect.

```ts
const { error } = await supabase.auth.initialize()
```

### Session refresh across tabs

Source attribution: `2026-09-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.117.1, a session refresh that loses to another tab returns the stored session.

### Auth audit log storage

Hosted projects record Auth audit events both in `auth.audit_log_entries` and in external log storage. Enable **Disable writing auth audit logs to project database** under Authentication → Audit Logs to stop database writes while keeping external logs available in the Dashboard.

### One-time token storage and expiry

Source attribution: `2026-09-supabase-auth-release-notes`; `2026-11-supabase-auth-release-notes`.

Auth v2.197.0 adds `expires_at` to `one_time_tokens`, so you can inspect token expiration directly in the database.

Auth v2.198.0 uses `one_time_tokens` as the authoritative store for OTPs. The new path also handles configured test OTPs and Twilio Verify, and the table adds `link_token_hash` for link tokens.

### Importing existing password hashes

The server-side Auth Admin API accepts existing bcrypt and Argon2 hashes through `password_hash`. Pass `id` to preserve an existing UUID v4 and `email_confirm` or `phone_confirm` when the original provider verified that contact.

```ts
await supabase.auth.admin.createUser({
  id: existingUuid,
  email,
  password_hash: exportedHash,
  email_confirm: true,
})
```
