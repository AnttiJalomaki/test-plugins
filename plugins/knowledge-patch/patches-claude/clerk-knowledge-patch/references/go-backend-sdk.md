# Go Backend SDK

## Setup, requests, and migration

### Go 1.24 minimum in v2.5.1

*Batch attribution: `2.5.0`.*

Use Go 1.24 or newer when upgrading to Go SDK v2.5.1. [Go version update](https://github.com/clerk/clerk-sdk-go/pull/473)

### Metadata fields on user and organization updates

*Batch attribution: `2.7.0`.*

Go SDK v2.7.0 deprecates the metadata fields accepted by the user and organization update methods. [Release change](https://github.com/clerk/clerk-sdk-go/pull/559)

### v2 imports and resource clients

Import `github.com/clerk/clerk-sdk-go/v2` and a subpackage for each resource. For a single key, set it once with `clerk.SetKey(secretKey)` and call package functions such as `user.Get(ctx, id)` directly. For multiple keys, construct each resource client with its own key in the shared `clerk.ClientConfig`.

```go
package example

import (
    "context"

    "github.com/clerk/clerk-sdk-go/v2"
    "github.com/clerk/clerk-sdk-go/v2/user"
)

func getUser(ctx context.Context, secretKey, id string) (*clerk.User, error) {
    config := &clerk.ClientConfig{}
    config.Key = secretKey
    return user.NewClient(config).Get(ctx, id)
}
```

### List parameters and results

Pass a pointer to the resource's parameter struct, such as `user.List(ctx, &user.ListParams{})`, and read `page.Users` and `page.TotalCount` from the returned page. Set optional pointer fields with helpers such as `clerk.Int64(10)` for `ListParams.Limit` or `clerk.String(name)` for `organization.CreateParams.Name`.

### HTTP response metadata and API errors

Read `Response` on a returned resource for the HTTP status, headers, raw JSON, and trace ID. Test errors for `*clerk.APIErrorResponse` to get the API's error list and trace ID, with the original payload in `apiErr.Response.RawJSON`.

### Test backends

For parallel tests, configure each resource client with its own transport or `httptest.Server` via `ClientConfig.HTTPClient` and `ClientConfig.URL`. For tests using package-level calls, install a backend with `clerk.SetBackend(clerk.NewBackend(&clerk.BackendConfig{HTTPClient: server.Client(), URL: &server.URL}))`.

```go
config := &clerk.ClientConfig{}
config.HTTPClient = server.Client() // server is a running httptest.Server
config.URL = &server.URL
client := user.NewClient(config)
```

## Authentication, JWT verification, and sessions

### JWT v2 organization claims

*Batch attribution: `2.3.1`.*

When decoding a v2 session JWT, the Go SDK populates organization claims only if the token includes an organization.

### Large JWT v2 permission masks

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.8.0 decodes JWT v2 permission masks as arbitrary-precision integers, so permission bits beyond a fixed-width integer's range are preserved. [Permission mask decoding](https://github.com/clerk/clerk-sdk-go/pull/594)

### Public JWT claim types

The SDK supplies its own JWT claim types. `RegisteredClaims` holds standard JWT claims, `Claims` holds service-specific fields such as the session ID, and `SessionClaims` includes both and any custom claims. [JWT types](https://github.com/clerk/clerk-sdk-go/pull/254)

### Go session middleware

`RequireHeaderAuthorization()` returns HTTP 403 if valid claims are missing. With `WithHeaderAuthorization()`, the handler can apply its own response after reading claims via `clerk.SessionClaimsFromContext(r.Context())`. For manual verification, use `jwt.GetJSONWebKey()` with the decoded key ID and cache the key for `jwt.Verify()`.

### Automatic signing-key lookup

When its parameters omit the signing key, `jwt.Verify` fetches it from `GET /v1/jwks`. Supply a `jwks.Client` to control which client performs that lookup. [Key lookup](https://github.com/clerk/clerk-sdk-go/pull/266)

### ES256 session token verification

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.11.0 adds verification for ES256 (ECDSA P-256) session tokens alongside RS256. The default JWKS lookup supports both without configuration changes. [ES256 support](https://github.com/clerk/clerk-sdk-go/pull/647) · [Verification guidance](https://github.com/clerk/clerk-sdk-go/releases/tag/v2.11.1)

- A key pinned with `http.JSONWebKey` or `clerk.JSONWebKeyFromPEM` verifies tokens signed with its own algorithm. RSA maps to RS256, ECDSA P-256/P-384/P-521 map to ES256/ES384/ES512 respectively, and Ed25519 maps to EdDSA. Use JWKS lookup to accept tokens signed by any of the instance's keys. [Pinned key behavior](https://github.com/clerk/clerk-sdk-go/releases/tag/v2.11.1)
- If you cache keys for `jwt.Verify`, cache by instance and `kid` and refetch the JWKS when a token has an uncached `kid`. The HTTP middleware already handles this. [Manual key caching](https://github.com/clerk/clerk-sdk-go/releases/tag/v2.11.1)

### HTTP middleware JWK cache

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

In v2.9.0, the HTTP middleware scopes cached JWKs by instance and a cache hit leaves the entry's expiration unchanged. A custom `Backend` must implement `clerk.CacheScoper` to use the cache. [Cache expiration](https://github.com/clerk/clerk-sdk-go/pull/631) · [Instance scoping](https://github.com/clerk/clerk-sdk-go/pull/632)

### Session reverification middleware

The v2 `http` package provides middleware for sensitive routes that checks authentication factor ages and triggers reverification when they exceed the required freshness. [Go reverification](https://github.com/clerk/clerk-sdk-go/pull/381)

### Reverification with missing factor ages

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

From v2.8.0, Go reverification checks fail closed when a session JWT omits the `fva` claim. A request that requires reverification needs a token carrying factor verification ages. [Missing claim handling](https://github.com/clerk/clerk-sdk-go/pull/584)

### Session token creation

*Batch attribution: `2.4.0`.*

The Go SDK can now mint a session token for an existing session from the backend.

### Session updates

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.9.0 adds `session.Update` for updating an existing session. [Session and user operations](https://github.com/clerk/clerk-sdk-go/pull/634)

### Session activity

The `Session` response carries a latest-activity field for callers inspecting activity on a session. [Session field](https://github.com/clerk/clerk-sdk-go/pull/333)

### Reset device trust

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

In v2.11.0, enable `ResetDeviceTrust` when calling `session.Revoke` or `user.Update` to reset device trust as part of the operation. [Device trust option](https://github.com/clerk/clerk-sdk-go/pull/644)

### Client authentication strategy

Read `Client.LastAuthenticationStrategy` in v2.4.1 and later to see the last authentication strategy used on that client. [Client field](https://github.com/clerk/clerk-sdk-go/pull/445)

### Go sign-in token creation options

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

In v2.8.0, the Go `signintoken` package can issue organization-scoped sign-in tokens. Set `SecondFactorVerification` on `signintoken.CreateParams` to specify second-factor verification when creating a token. [Organization scope](https://github.com/clerk/clerk-sdk-go/pull/580) · [Second-factor option](https://github.com/clerk/clerk-sdk-go/pull/616)

### Sign-in token URLs

Use the `signintoken` resource for sign-in tokens and check for `nil` before dereferencing a returned token's `URL`. [Sign-in token API](https://github.com/clerk/clerk-sdk-go/pull/340)

### Testing tokens

The `testingtoken` resource package exposes the Backend API for testing tokens. [Testing token package](https://github.com/clerk/clerk-sdk-go/tree/v2/testingtoken)

## Users, identifiers, and invitations

### User password verification

*Batch attribution: `2.4.0`.*

The Go SDK can now verify a supplied password for an existing user.

### Password removal in Go

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.8.0 adds backend password removal to the `user` package. [Password removal](https://github.com/clerk/clerk-sdk-go/pull/586)

### Passkeys on users

*Batch attribution: `2.5.0`.*

The Go SDK exposes enrolled passkeys on the `User` model as `Passkey` values. [User passkey model](https://github.com/clerk/clerk-sdk-go/pull/460)

### Locale field

*Batch attribution: `2.5.0`.*

The Go SDK supports the Backend API's `locale` field. [Locale support](https://github.com/clerk/clerk-sdk-go/pull/463)

### User and enterprise account fields

In v2.5.0, `User` exposes `EnterpriseAccounts`, `CreatedAt`, `UpdatedAt`, `MFAEnabledAt`, `MFADisabledAt`, and `LegalAcceptedAt`. Enterprise accounts expose the `EnterpriseAccountConnection` and `SAMLAccountConnection` types, `EmailAddress.MatchesSSOConnection` identifies matching addresses, and `ExternalAccount.PhoneNumber` exposes the external account's phone number. [User model update](https://github.com/clerk/clerk-sdk-go/pull/461)

### Verification and membership fields

Email and phone identifiers share `Verification` and `LinkedIdentification` types. Read `Verification.Message` for the verification message and `OrganizationMembershipPublicUserData.Username` for the member's username. [Model update](https://github.com/clerk/clerk-sdk-go/pull/461)

### Time zones for email timestamps

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.8.0 adds support in the `user` package for localizing timestamps in emails by time zone. [Email timestamp localization](https://github.com/clerk/clerk-sdk-go/pull/597)

### User creation restriction checks

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

In v2.8.0, enable `SkipRestrictionChecks` on `user.CreateParams` to skip restriction checks when creating a user through the Backend API. [Create parameter](https://github.com/clerk/clerk-sdk-go/pull/592)

### User merging

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Go SDK v2.9.0 adds `user.Merge` for merging users through the Backend API. [Session and user operations](https://github.com/clerk/clerk-sdk-go/pull/634)

### User listing and last-sign-in filters

*Batch attribution: `2.6.0`.*

Go SDK 2.6.0 adds `LastSignInAt` filters to user-list requests to select users based on when they last signed in. Use `LastSignInAtBefore` and `LastSignInAtAfter` in `user.ListParams` to set the bounds independently. The `user` package also exposes `ListWithoutCount` for callers that only need the records. [Range fields](https://github.com/clerk/clerk-sdk-go/pull/498) · [Count-free listing](https://github.com/clerk/clerk-sdk-go/pull/451)

### Cursor pagination for users

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Use `user.Search` starting in v2.10.0 to paginate `GET /v1/users` results by cursor. [Cursor pagination](https://github.com/clerk/clerk-sdk-go/pull/643)

### Create waitlist entries in bulk

*Batch attribution: `2.6.0`.*

The Go SDK can create multiple waitlist entries in a single request. [Bulk waitlist creation](https://github.com/clerk/clerk-sdk-go/pull/505)

### Bulk invitations and templates

The `invitation` resource supports creating multiple application invitations in one request and using multiple invitation templates. [Bulk creation](https://github.com/clerk/clerk-sdk-go/pull/351) · [Template support](https://github.com/clerk/clerk-sdk-go/pull/359)

### Application invitation deletion

*Batch attribution: `2026-11-clerk-clerk-sdk-go-release-notes`.*

Use `invitation.Delete` in v2.8.0 and later to delete an application invitation by ID. It calls `DELETE /v1/invitations/{invitation_id}`. [Invitation deletion](https://github.com/clerk/clerk-sdk-go/pull/609)

### Suspicious flag on templates

*Batch attribution: `2.4.0`.*

The Go SDK exposes `flagged_as_suspicious` on templates.

### Identifier list administration

The `allowlistidentifier` and `blocklistidentifier` packages each support creating, deleting, and listing identifiers through the Backend API. [Allowlist operations](https://github.com/clerk/clerk-sdk-go/pull/218) · [Blocklist operations](https://github.com/clerk/clerk-sdk-go/pull/222)

## Organizations and enterprise connections

### Organization role sets

*Batch attribution: `2.5.0`.*

Go SDK 2.5.0 adds a `RoleSet` resource and integrates it with the `Organization` model. Read `Organization.RoleSetKey` to identify the assigned role set. The `RoleSet` type distinguishes the default set (`initial`) from user-created sets (`custom`). [Role set support and fields](https://github.com/clerk/clerk-sdk-go/pull/451)

### Custom organization roles and permissions in v2.5.1

*Batch attribution: `2.5.0`.*

Go SDK v2.5.1 adds support for managing custom organization roles and permissions from the v2 module. [Roles and permissions backport](https://github.com/clerk/clerk-sdk-go/pull/490)

### Organization membership limit source

*Batch attribution: `2.6.0`.*

Read `membership_limit_set_by` from the Organization response to determine how its membership limit was set. [Organization response field](https://github.com/clerk/clerk-sdk-go/pull/525)

### Organization invitation listing

*Batch attribution: `2.4.0`.*

The `organizationinvitation.List` request accepts additional parameters in the Go SDK. [List request changes](https://github.com/clerk/clerk-sdk-go/pull/430)

### Organization invitation URLs

From v2.4.1, the `OrganizationInvitation` response includes `URL`, so callers can retrieve the invitation link from the resource. [Invitation field](https://github.com/clerk/clerk-sdk-go/pull/449)

### Organization domain operations

Use `organizationdomain` to create, retrieve, update, and delete an organization's domain records. [Organization domain support](https://github.com/clerk/clerk-sdk-go/pull/326)

### Instance organization selection

The `instancesettings` organization-settings update accepts `force_organization_selection` on `/v1/instance/organization_settings`. [Organization setting](https://github.com/clerk/clerk-sdk-go/pull/385)

### SAML forced authentication

The v2.4.1 `samlconnection` package supports `force_authn` to request fresh authentication at the identity provider. [SAML option](https://github.com/clerk/clerk-sdk-go/pull/446)

### Organization filters in v1

v1.37.0 adds `UserID` as an organization-list filter. [Organization filter](https://github.com/clerk/clerk-sdk-go/pull/107)

### Organization deletion setting in v1

v1.42.0 exposes `admin_delete_enabled` on both organization settings and individual organizations. [Deletion setting](https://github.com/clerk/clerk-sdk-go/pull/134)

### SAML attribute sync in v1

v1.42.0 exposes the `sync_user_attributes` field on a SAML connection and allows updates to it. [SAML sync field](https://github.com/clerk/clerk-sdk-go/pull/135)

## Machines, OAuth, billing, and instance administration

### API key endpoints in v2.5.1

*Batch attribution: `2.5.0`.*

Go SDK v2.5.1 backports the Backend API endpoints for managing API keys to the v2 module. [API key backport](https://github.com/clerk/clerk-sdk-go/pull/471)

### Machines, scopes, and secrets

*Batch attribution: `2.4.0`.*

The Go SDK adds machine endpoints with support for machine scopes and secrets. The release removes the scoped-machine parameter from machine updates.

### Machine secret rotation

*Batch attribution: `2.5.0`.*

The Go SDK adds an endpoint for rotating an existing machine's secret key. [Machine secret rotation](https://github.com/clerk/clerk-sdk-go/pull/441)

### Machine-to-machine tokens

*Batch attribution: `2.4.0`.*

The Go SDK adds machine-to-machine (M2M) token endpoints. The M2M API uses `token` in place of `secret`, and the M2M query accepts `orderBy`.

### Choose a machine-to-machine token format

*Batch attribution: `2.6.0`.*

Specify the token format in the Go SDK's machine-to-machine (M2M) token creation parameters. [M2M token creation parameters](https://github.com/clerk/clerk-sdk-go/pull/519)

### OAuth application fields and registration

*Batch attribution: `2.4.0`.*

The Go SDK supports additional OAuth application fields in 2.4.0. Set `consent_screen_enabled` when creating or updating an OAuth application to control whether it shows a consent screen. Read `dynamically_registered` on an OAuth application to check how it was registered. [OAuth fields](https://github.com/clerk/clerk-sdk-go/pull/397)

### OAuth access token account IDs

Use `external_account_id` from the OAuth access token response to identify the corresponding external account. [Access token field](https://github.com/clerk/clerk-sdk-go/pull/275)

### Billing endpoints

Use the `billing` resource package for Backend API billing calls starting in v2.4.2. v2.5.0 updates the Backend API version used by the SDK and the associated billing types. [Billing endpoints](https://github.com/clerk/clerk-sdk-go/pull/443) · [API version update](https://github.com/clerk/clerk-sdk-go/pull/465)

### Secondary instance domains

On a `domain` update, set `is_secondary` to `true` to preserve the full hostname, including its subdomains, when the application supports secondary domains. [Domain update](https://github.com/clerk/clerk-sdk-go/commit/6bcb219872f05251c9cd8d9a8750cc70950c458c)

### Webhook endpoint administration

Use `svixwebhook` to create or delete webhook endpoints and call `RefreshURL` to refresh a webhook URL. [Webhook operations](https://github.com/clerk/clerk-sdk-go/pull/236)
