# Protocols, Token Exchange, and Brokering

Load this reference for the topics below. Release-specific behavior is attributed beside the guidance.

## Standard token exchange

### Standard token exchange requester authorization

Attribution: `authentication-and-token-exchange` — Standard token exchange requester authorization.

`token-exchange-standard:v2` is enabled on the server by default, and the same-realm confidential requester must enable **Standard token exchange** and authenticate with its configured method. The subject access token must list the requester in `aud` or have been issued to it, and **Consent required** clients need prior consent for all requested scopes.

### Standard token exchange token types

Attribution: `authentication-and-token-exchange` — Standard token exchange token types.

V2 takes a subject token of type `urn:ietf:params:oauth:token-type:access_token` and issues an access token by default. Requesting `urn:ietf:params:oauth:token-type:id_token` puts the ID token in the response's `access_token` field with `token_type=N_A`.

```bash
curl -u "requester-client:${CLIENT_SECRET}" \
  --data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:token-exchange' \
  --data-urlencode "subject_token=${SUBJECT_TOKEN}" \
  --data-urlencode 'subject_token_type=urn:ietf:params:oauth:token-type:access_token' \
  --data-urlencode 'requested_token_type=urn:ietf:params:oauth:token-type:id_token' \
  https://sso.example.com/realms/acme/protocol/openid-connect/token
```

### Scope resolution, audience filtering, and requester identity

Attribution: `authentication-and-token-exchange` — Standard token exchange scope and audience resolution.

`scope` adds the requester's optional scopes to its defaults, and `audience` filters the resulting audiences and client roles, dropping scopes whose client-role mappings match none of the requested clients even after resolving composite roles. Repeat `audience` for multiple clients, such as `audience=api-one&audience=api-two`, and ensure every requested audience is available from the resolved scopes or the request fails.

Attribution: `token-exchange` — V2 audience filtering of scopes.

Scopes with no client-role mappings, including scopes that map only realm roles, survive the `audience` filter. The exchanged access token identifies the requester in `azp` independently of the filtered `aud`.

### Enforcing downscoping on standard token exchange

Attribution: `authentication-and-token-exchange` — Enforcing downscoping on standard token exchange.

By default, the exchange can issue scopes and audiences absent from the subject token. Apply the `downscope-assertion-grant-enforcer` client policy executor to limit scopes to those already granted to the subject token.

### Sender-constrained subject tokens and mTLS-bound output

Attribution: `authentication-and-token-exchange` — Sender-constrained subject tokens.

For a DPoP- or mTLS-bound subject token, only the client that originally received the token can exchange it, using a valid DPoP proof or the matching mTLS client certificate.

Attribution: `2026-10-keycloak-keycloak-release-notes` — 26.8.1 mTLS binding in Standard Token Exchange.

Standard Token Exchange now requires the client certificate when the requester is configured to receive mTLS-bound access tokens. [Certificate binding fix](https://github.com/keycloak/keycloak/issues/53187)

### Same-session refresh tokens

Attribution: `authentication-and-token-exchange` — Same-session refresh tokens.

Under **Advanced** → **OpenID Connect Compatibility Modes**, change **Allow refresh token in Standard Token Exchange** from **No** to **Same session** and request `urn:ietf:params:oauth:token-type:refresh_token` to receive both access and refresh tokens. The requester may acquire a client session within the existing user session, which must be online and non-transient, and the request must omit `offline_access`.

### Revoking a standard exchange chain

Attribution: `authentication-and-token-exchange` — Revoking a standard exchange chain.

Revoking a still-valid subject access token removes the requester’s client session and invalidates its refresh tokens and downstream refresh-token exchanges, while exchanged access tokens expire independently. Once the subject token expires, another valid access token for the same original client in the same user session can revoke the chain.

### 26.7.5 refresh of exchanged tokens with disabled audiences

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 refresh of exchanged tokens with disabled audiences.

Refreshing an exchanged token now fails when its audience client is disabled. [Token exchange refresh fix](https://github.com/keycloak/keycloak/issues/53074)

### 26.8.2 exchanged token lifetime

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 exchanged token lifetime.

Keycloak now enforces a finite expiration for tokens issued through token exchange. [Token expiration fix](https://github.com/keycloak/keycloak/issues/54700)

### RFC 8693 resource parameter

Attribution: `token-exchange` — RFC 8693 resource parameter.

Omit `resource` from token exchange requests. Both V1 and V2 lack support for it.

### Removed experimental external-to-internal exchange flag in 26.7

Attribution: `major-version-migrations` — Removed experimental external-to-internal exchange flag in 26.7.

Remove `--features=token-exchange-external-internal:v2` from server configuration and use standard token exchange.

## Delegation and impersonation

### Delegation enablement, authorization, and client consent

Attribution: `26.7.0` — Token exchange delegation.

In 26.7.0, enable `--features=token-exchange-delegation` to use the experimental `delegation` parameterized scope type. It requires user consent, checks whether the requester may act on behalf of the target user, and rechecks that permission on token refresh.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Client delegation preview.

Token exchange delegation is now preview and uses Fine-Grained Admin Permissions V2 exclusively for authorization. The new realm-wide optional scope `delegation:client` lets users consent to a client acting on their behalf, and the issued token identifies that client in `act` without granting it Admin API access. [Token exchange delegation guide](https://www.keycloak.org/securing-apps/token-exchange#_token-exchange-delegation)

```text
scope=openid%20delegation%3Aclient%3Areporting-agent
```

### Admin delegation with Fine-Grained Admin Permissions V2

Attribution: `token-exchange` — Admin delegation with Fine-Grained Admin Permissions V2.

Keycloak installs `delegation:user` as a realm-wide optional client scope in new and existing realms. In **Admin Permissions**, grant **Users → delegate** for all or selected users, or **Groups → delegate-members** for members of a selected group, then attach a policy selecting the permitted actor and pass the actor's identifier in the authorization request.

```text
scope=openid%20delegation%3Auser%3Aadmin
```

If no matching permission grants delegation, Keycloak drops the delegation scope from the token.

### Delegation policies and token exchange

Attribution: `2026-10-keycloak-keycloak-release-notes` — Delegation policies and token exchange.

Use the new client policy executor to restrict which clients may appear in `may_act`. Standard token exchange rejects subject tokens carrying delegation claims, and delegation audit events now include the client identity.

### 26.8.1 token introspection for delegation

Attribution: `2026-10-keycloak-keycloak-release-notes` — 26.8.1 token introspection for delegation.

Token introspection now returns the `act` claim for delegation tokens. [Introspection fix](https://github.com/keycloak/keycloak/issues/53029)

### Additional administrator claims with `delegation:user`

The default `may_act` claim contains the actor's user ID in `sub`. To include the actor's username, open **Client scopes**, select **delegation:user**, then add a **Parameterized Scope User Property** mapper. Set **User Property** to `username` and **Token Claim Name** to `may_act.preferred_username`. Enable the token types that should carry the claim.

### Administrator impersonation, token claims, and audit events

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.4 realm administrator impersonation.

26.7.4 blocks holders of the `impersonation` role alone from impersonating a realm administrator. [Impersonation fix](https://github.com/keycloak/keycloak/issues/52838)

Attribution: `2026-10-keycloak-keycloak-release-notes` — Impersonation claims and audit events.

Access and ID tokens issued from impersonation sessions always include an `act` claim identifying the impersonator. Token lifecycle events such as `CODE_TO_TOKEN` and `REFRESH_TOKEN` also include `impersonator` and `impersonator_id`.

## Legacy token exchange

### Legacy token exchange permissions

Attribution: `authentication-and-token-exchange` — Legacy token exchange permissions.

Legacy V1 and standard V2 can be enabled together, and V1 clients must leave **Consent required** disabled. Grant legacy exchange permissions through Fine-Grained Admin Permissions V1, including the identity provider's `token-exchange` permission for external exchange.

### Legacy exchange target client

Attribution: `token-exchange` — Legacy exchange target client.

V1 takes a single `audience` client ID, defaults it to the requester, and uses the target client's scopes and protocol mappers to mint the token. To target a different client, attach a **Client** policy for the requester to that target client's `token-exchange` permission.

### Legacy refresh tokens and sender binding

Attribution: `token-exchange` — Legacy refresh tokens and sender binding.

V1 internal-to-internal exchange defaults to issuing both an access token and a refresh token. V1 issues exchanged tokens without sender binding and has no revocation chain for either token type.

### Internal-to-external issuer selection, retrieval, and linking

Attribution: `token-exchange` — Legacy internal-to-external issuer selection.

Set `requested_issuer=partner-oidc` to the alias of a configured OAuth or OIDC identity provider. Omit `requested_token_type` or set it to `urn:ietf:params:oauth:token-type:access_token`.

Attribution: `authentication-and-token-exchange` — Legacy external token retrieval and linking.

An internal-to-external exchange can return a linked provider's token with storage disabled if the provider login or linking happened in the same user session as the subject token. On HTTP 400 `token_expired` or `not_linked`, append a `redirect_uri` query parameter to the returned `account-link-url` to start browser linking.

### External-to-internal issuer selection, validation, and sessions

Attribution: `token-exchange` — Legacy external-to-internal issuer selection.

For an external access token, send `subject_issuer` with the provider alias and `subject_token_type=urn:ietf:params:oauth:token-type:access_token`, which causes validation to call the provider's UserInfo endpoint. For `subject_token_type=urn:ietf:params:oauth:token-type:jwt`, the provider is matched by the JWT's `iss` claim, which must match the alias or a configured issuer, and validation uses the signature if enabled or UserInfo otherwise.

Attribution: `authentication-and-token-exchange` — Legacy external subject validation.

An external subject that maps to an existing user requires a prior link to the configured identity provider. Restrict its `token-exchange` permission to the clients that require it because legacy external-to-internal validation omits the subject token's `aud` check.

Attribution: `token-exchange` — Legacy external-to-internal session creation.

A successful exchange imports a new user if needed and creates a realm user session. The session stays active until timeout or a call to the realm logout endpoint with the exchanged access token.

## Identity brokering and SAML assertion checks

### Identity Brokering API V2

Attribution: `26.7.0` — Identity Brokering API V2.

V2 is supported and opt-in, and deprecated V1 is enabled by default. V2 accepts `POST` requests from authenticated confidential clients, uses the client’s **Allow retrieve external tokens** setting and identity provider allowlist in place of per-user broker roles, and returns OAuth JSON fields (`access_token`, `error`, `error_description`). **Store token in session** ties external token storage to session expiry, and database storage supports persistence across sessions.

### 26.8.2 verified email in identity brokering

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 verified email in identity brokering.

Automatic account linking by email and organization domain checks now require the brokered email to be verified. [Account linking](https://github.com/keycloak/keycloak/issues/54707) · [Organization domain checks](https://github.com/keycloak/keycloak/issues/53815)

### 26.8.2 SAML adapter issuer validation

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 SAML adapter issuer validation.

The SAML adapter checks the assertion issuer against the configured identity provider. [Issuer validation](https://github.com/keycloak/keycloak/issues/54703)

### 26.8.2 SAML identity broker assertion checks

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 SAML identity broker assertion checks.

Holder-of-Key assertions require proof of key possession. The SAML broker also honors an upstream assertion's `ProxyRestriction` when deciding whether it can issue a downstream assertion. [Holder-of-Key validation](https://github.com/keycloak/keycloak/issues/54711) · [ProxyRestriction enforcement](https://github.com/keycloak/keycloak/issues/54712)

## Assertion grants and client metadata

### 26.6 JWT Authorization Grant

Attribution: `releases` — 26.6 JWT Authorization Grant.

The RFC 7523 grant is supported for exchanging an externally signed JWT assertion for an OAuth access token. In 26.7.3, the grant also enforces the client's `consentRequired` setting. [JWT Authorization Grant guide](https://www.keycloak.org/securing-apps/jwt-authorization-grant)

### Identity Assertion JWT Authorization Grant

Attribution: `26.7.0` — Identity Assertion JWT Authorization Grant.

Enable `--features=identity-assertion-jwt` for experimental receiving-side ID-JAG support. The token endpoint accepts signed identity assertions from another authorization server and issues access tokens in exchange.

### Client ID Metadata Documents, MCP, and resource indicators

Attribution: `releases` — 26.6 OAuth Client ID Metadata Documents.

Experimental OAuth Client ID Metadata Document (CIMD) support lets the server use JSON documents for OAuth client metadata and serve as an authorization server for Model Context Protocol (MCP) version 2025-11-25 and later. [MCP authorization server guide](https://www.keycloak.org/securing-apps/mcp-authz-server)

Attribution: `2026-10-keycloak-keycloak-release-notes` — Resource indicators with Client ID Metadata Documents.

Applications using Client ID Metadata Documents can use OAuth resource indicators in 26.8.0. [Resource indicators support](https://github.com/keycloak/keycloak/issues/51413)

## Parameterized scopes and OIDC token claims

### Typed parameterized scopes and support status

Attribution: `26.7.0` — Typed parameterized scopes.

With the experimental feature enabled, a parameter type is required when creating a parameterized scope. Request-time validation uses `string`, `integer`, `boolean`, or `username`, or `custom` with an administrator-defined regex.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Parameterized scope preview.

The `parameterized-scopes` feature moves from experimental to preview. [Parameterized client scopes](https://www.keycloak.org/docs/26.8.0/server_admin/#_parameterized_client_scopes)

### Dynamic scope migration and parameterized REST payloads

Attribution: `major-version-migrations` — Dynamic scope configuration migration in 26.7.

Replace `--features=dynamic-scopes` with `--features=parameterized-scopes` and migrate custom `ClientScopeModel` code to the `parameterized` methods and constants. The upgrade converts scopes with no regexp or the default `<scope-name>:*` to `string`, and converts custom regexps to `custom` while stripping the scope-name prefix.

Attribution: `major-version-migrations` — Parameterized scope REST payloads in 26.7.

Replace regexp-only Admin REST payloads with the `parameterized.scope.type` attribute and, for `custom`, provide `parameterized.scope.regexp` without the scope-name prefix.

```json
{"name":"tenant","protocol":"openid-connect","attributes":{"is.parameterized.scope":"true","parameterized.scope.type":"custom","parameterized.scope.regexp":"[a-z]+"}}
```

### Target-user permissions for parameterized property mapping

Attribution: `26.7.2` — Target-user permissions for parameterized property mapping.

`UserPropertyMapper` now checks permissions on the target user before exposing that user’s attributes through a parameterized mapping.

### Basic client scope and subject mapper behavior in 25

Attribution: `major-version-migrations` — OIDC basic client scope in 25.

The upgrade attaches the new default `basic` scope to existing OIDC clients, supplying `sub` and `auth_time` mappers. An existing scope with that name causes the migration to skip the realm, so rename it before upgrading or configure the missing mappers yourself.

Attribution: `major-version-migrations` — Subject mapper scope and ordering in 25.

The **Subject (sub)** mapper in `basic` controls `sub` for access tokens, lightweight access tokens, and introspection responses. The **Pairwise subject identifier** mapper runs later and can override its value, while ID tokens, UserInfo, and service-account access tokens always include `sub`.

### Compatibility mappers for older JavaScript adapters

Attribution: `major-version-migrations` — Compatibility mappers for older JavaScript adapters.

In 25, `session_state` remains in the token response envelope and is removed from token claims, and `nonce` is issued only in the ID token by default. Add **Session State (session_state)** for adapters through 24.0.3 and **Nonce backwards compatible** for adapters before 24 to the affected clients or their scopes.

### 26.7.5 signed JWTs in token introspection

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 signed JWTs in token introspection.

When token introspection returns `active: false` because the caller is outside the token audience, the response omits the signed `jwt` claim. [Introspection fix](https://github.com/keycloak/keycloak/issues/51284)

### 26.8.2 encrypted OIDC request objects

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 encrypted OIDC request objects.

When decrypting a JWE request object, Keycloak checks its key-management algorithm against the algorithm of the configured key. [Request object validation](https://github.com/keycloak/keycloak/issues/52104)

### 26.7.5 interactive login after a pushed authorization request

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 interactive login after a pushed authorization request.

Use the Pushed Authorization Request `request_uri` within its configured lifespan. In 26.7.5, interactive login can continue past that expiry once the request URI has been used. [PAR lifespan fix](https://github.com/keycloak/keycloak/issues/51761)

## Redirects, origins, and logout

### Redirect wildcard and fragment validation

Attribution: `identity-model` — Redirect URI wildcard matching.

Use a trailing wildcard such as `https://app.example.com/callback/*` to match multiple callback paths. Redirects with userinfo or a `/../` path segment require a case-sensitive exact match, and the standalone `*` allows any HTTP or HTTPS redirect and should be reserved for development.

Attribution: `releases` — 26.6.3 redirect wildcard host boundaries.

OIDC redirect matching enforces the hostname boundary when a wildcard immediately follows the hostname. List each intended redirect hostname explicitly.

Attribution: `releases` — 26.7.3 OIDC redirect fragment validation.

The authorization endpoint checks both the query string and fragment of an OIDC redirect URI for disallowed response parameters.

### Web Origins in access tokens

Attribution: `identity-model` — Web Origins in access tokens.

The server embeds the origins configured under **Web Origins** in access tokens. Keycloak client adapters can use that allowlist to enforce CORS at the client application.

### Front-channel logout URL and session parameters

Attribution: `identity-model` — Front-channel logout URL and session parameters.

With **Front channel logout** enabled, an empty **Front-channel logout URL** falls back to **Home URL**. Enable **Front-channel logout session required** to include the `sid` and `iss` request parameters.

### Backchannel logout delivery and offline-session revocation

Attribution: `identity-model` — Backchannel logout delivery.

With **Front channel logout** off, set **Backchannel logout URL** to receive standard OIDC logout tokens and enable **Backchannel logout session required** to include the `sid` claim. If the backchannel URL is empty, the server can use **Admin URL** as a fallback in the callback format supported by the legacy Java OIDC and WildFly Elytron OIDC adapters.

Attribution: `identity-model` — Revoking offline sessions through backchannel logout.

Enable **Backchannel logout revoke offline sessions** to add the `revoke_offline_access` event to the logout token sent to the backchannel URL. A receiving Keycloak instance revokes the associated offline sessions when it processes that event.

### Logout confirmation and redirects

Attribution: `identity-model` — Logout confirmation and redirects.

Enable **Logout confirmation** to show the “You are logged out” page after browser logout, including RP-Initiated Logout. A validated `post_logout_redirect_uri` becomes a continuation link on that page.

### Legacy logout compatibility in 26

Attribution: `major-version-migrations` — Legacy logout compatibility in 26.

Migrate callers using `redirect_uri` on the OIDC logout endpoint to RP-Initiated Logout with `post_logout_redirect_uri`. Remove `--spi-login-protocol-openid-connect-legacy-logout-redirect-uri` and `--spi-login-protocol-openid-connect-suppress-logout-confirmation-screen`, which were removed in 26.

### 26.8.2 backchannel logout settings in Dynamic Client Registration

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 backchannel logout settings in Dynamic Client Registration.

An OIDC Dynamic Client Registration read-modify-write round trip now preserves the setting that revokes offline tokens on backchannel logout. [Registration round-trip fix](https://github.com/keycloak/keycloak/issues/53749)

## Client policies and dynamic registration

### Client configuration deprecations

Attribution: `2026-10-keycloak-keycloak-release-notes` — Client configuration deprecations.

The **Full scope allowed** switch, legacy switches under **OpenID Connect Compatibility Modes**, and non-OIDC client registration providers are deprecated. [Full scope allowed](https://github.com/keycloak/keycloak/issues/52923) · [Compatibility modes](https://github.com/keycloak/keycloak/issues/51921) · [Client registration providers](https://github.com/keycloak/keycloak/issues/53219)

### 26.7.5 source-host wildcard matching

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 source-host wildcard matching.

A wildcard domain in the `source-host` client policy condition now matches on a subdomain boundary. [Source-host matching fix](https://github.com/keycloak/keycloak/issues/51278)

### 26.7.5 localhost exception for secure client URIs

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 localhost exception for secure client URIs.

The `secure-client-uris` client policy executor now uses an exact hostname match for its `localhost` exception. [Localhost validation fix](https://github.com/keycloak/keycloak/issues/51285)

### 26.7.5 source-group client policy matching

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 source-group client policy matching.

The `source-group` client policy condition now distinguishes groups that share a name and applies the configured negative logic. [Source-group matching fix](https://github.com/keycloak/keycloak/issues/51281)

### Adapter node registration policy

Attribution: `2026-10-keycloak-keycloak-release-notes` — Adapter node registration policy.

Attach the opt-in `secure-client-node-hostname` executor to a client policy for deployments that use legacy adapter node registration. Its allowlist takes regex patterns for bare DNS hostnames and IPv4 addresses, and registrations with port suffixes or unmatched names are rejected.

### Admin REST protocol mapper allowlist

Attribution: `2026-10-keycloak-keycloak-release-notes` — Admin REST protocol mapper allowlist.

Add the `allowed-protocol-mappers` client policy executor to restrict the types that can be created or updated through the dedicated Admin REST protocol mapper endpoints.

### 26.8.2 token claims from Dynamic Client Registration mappers

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 token claims from Dynamic Client Registration mappers.

Dynamic Client Registration now protects built-in identity and role claims such as `sub`, `aud`, and `realm_access.roles` from being overwritten by registered protocol mappers. [Identity claim fix](https://github.com/keycloak/keycloak/issues/54705) · [Role claim fix](https://github.com/keycloak/keycloak/issues/54698)

### 26.7.5 confidential client secrets in registration reads

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 confidential client secrets in registration reads.

A Client Registration GET authorized only by `view-clients` no longer returns the confidential client's secret. [Client Registration fix](https://github.com/keycloak/keycloak/issues/52692)

### 26.7.5 protocol changes through Dynamic Client Registration

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 protocol changes through Dynamic Client Registration.

26.7.5 rejects OIDC-to-SAML protocol changes authorized by a Dynamic Client Registration access token. [Registration update fix](https://github.com/keycloak/keycloak/issues/51340)

## Shared Signals Framework

### Transmitter configuration and account events

Attribution: `26.7.0` — Shared Signals Framework transmitter.

Enable `--features=ssf` for experimental transmission of signed Security Event Tokens under CAEP 1.0 and RISC 1.0, using push or poll delivery. Each realm opts in individually and can manage streams, subjects, and event types in the Admin Console or REST API.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Shared Signals account events.

SSF now emits RISC `account-disabled` and `account-enabled` when a user is disabled or enabled, and supports account purge events. [Shared Signals Framework guide](https://www.keycloak.org/securing-apps/ssf-support) · [Account purge event](https://github.com/keycloak/keycloak/issues/48899)
