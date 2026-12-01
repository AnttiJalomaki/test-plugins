# Authentication and Token Exchange

## Authentication flow structure and enrollment

### Required and alternative executions at the same level

A **Required** execution causes **Alternative** siblings at the same flow level to be skipped. Put the alternatives inside a separate subflow when another step must always run.

### Conditional subflow evaluation

A **Conditional** subflow acts as **Required** when all its conditions pass and as **Disabled** when any condition fails or the subflow has no conditions. Condition executions are evaluated only in **Conditional** subflows.

### Form subflows

Choose **basic** for a top-level user authentication flow and **client** for a top-level application authentication flow. When adding a subflow, choose **form** to generate a form like the built-in registration flow.

### Passkey-aware Browser 2FA

The built-in **Browser - Conditional 2FA** uses **Condition - credential** to skip 2FA after passwordless WebAuthn authentication. Set the disabled **WebAuthn Authenticator** or **Recovery Authentication Code Form** executions to **Alternative** to offer them to users with those credentials, with the highest-priority credential shown first and **Try Another Way** for the others.

### Enrollment in a passwordless Browser flow

After **Username Form**, put **WebAuthn Passwordless Authenticator** and a password-and-OTP subflow as **Alternative** siblings in a **Required** authentication subflow. Require **Password Form** and **OTP Form** in the password branch to enroll users missing OTP during login, and enable and assign **WebAuthn Register Passwordless** to enroll passkeys for the alternative branch.

### WebAuthn second-factor enrollment

A **Required** **WebAuthn Authenticator** can enroll a user without a WebAuthn credential during the login itself. Require a first factor such as **Password Form** before it.

### Reusing the username during password reset

When the password form follows username collection and the user is already identified, the default **Reset Credentials** flow asks for the username again. To reuse that identity, duplicate the reset flow, remove **Choose user**, and bind the copy to **Reset credentials flow**.

### Direct registration and credential reset requests

Add `prompt=create` to the OIDC authorization request when realm registration is enabled. When **Forgot password** is enabled, keep the authorization parameters and replace the final `/auth` path segment with `/forgot-credentials` to open credential reset.

### 26.6.1 migration of custom Browser flows

26.6.1 fixes the 26.6.0 migration regression that modified custom Browser flows and could break realm authentication. [Migration fix](https://github.com/keycloak/keycloak/issues/47908)

### Registration credential setup in 26.7

With self-registration and **Verify Email** enabled, users verify their address before setting up a password or other credentials, and realm migration puts **Configure OTP** and **Update password** after **Verify Email**. To keep the password on the registration form, enable the deprecated **Always set password on register form** switch on the **Password validation** execution.

### Email verification after a restart (26.7.2)

Email verification can now complete from an incognito tab after a Keycloak restart.

### Authentication execution references

Set a reference on an authentication execution and add the **Authentication Method Reference (AMR)** protocol mapper to the OIDC client. Successfully completed executions contribute their configured reference values to the `amr` claim in access and ID tokens.

## WebAuthn policy and attestation

### WebAuthn discoverable credential policy and realm fields (26.7.0)

**26.7.0:**

In either WebAuthn Policy or WebAuthn Passwordless Policy, set **Discoverable credential** to `required`, `preferred`, or `discouraged`. The old **Require Discoverable Credential** option is deprecated.

In realm JSON, migrate `webAuthnPolicyRequireResidentKey` and `webAuthnPolicyPasswordlessRequireResidentKey` to `webAuthnPolicyResidentKey` and `webAuthnPolicyPasswordlessResidentKey`. The old setting acts as a fallback only when the replacement is left unspecified.

### Direct WebAuthn attestation in 24

With **Direct** attestation, WebAuthn registration now validates the authenticator's certificate chain even on deployments that previously omitted a truststore. Add the authenticator CA certificates to `conf/truststores` or a path supplied with `--truststore-paths` if registration fails with `invalid cert path`.

## OIDC and SAML step-up authentication

### Authentication flow selection through client policies

Pair `AuthenticationFlowSelectorExecutor` with `ACRCondition` to choose a flow by requested ACR and set the level of authentication (LoA) after the selected flow completes. Configure ACR-to-LoA mapping to emit the corresponding ACR in the token.

### Ordering OIDC step-up levels

Order **Conditional - Level Of Authentication** subflows from lowest to highest, since the first configured level runs on a fresh login regardless of the requested level. Keep the levels cumulative and consistent across flows because an SSO session can reuse its recorded LoA for other clients.

### OIDC step-up expiration

**Max Age** is measured in seconds, and `0` makes the level valid only for the current authentication. A request for an expired level reruns that level's checks, while an SSO login without a requested or client-default level can succeed with `acr=0` after the first level expires.

### Requesting an essential OIDC ACR

Pass the URL-encoded JSON below as the `claims` parameter to require one of the listed ACRs, such as `gold` mapped to a level of authentication. The server returns an error if it cannot supply any listed ACR, and `acr_values=gold` requests the ACR as nonessential.

```json
{"id_token":{"acr":{"essential":true,"values":["gold"]}}}
```

### OIDC ACR protocol mapper

The `acr loa level` mapper in the realm-default `acr` client scope supplies the token's `acr` claim for newly created clients. Remove the scope from a client to omit the claim or supply it through a custom mapper.

### SAML step-up authentication (26.7.0)

The `step-up-authentication-saml` feature is now supported. A SAML service provider can request a specific authentication context class in its authentication request.

### SAML step-up mapping

Map the OIDC ACR and SAML context URI to a numeric LoA in the realm, or override the URI-to-LoA mapping in the SAML client's **Advanced Settings**. The client can also set a minimum ACR there, and the response carries `NoAuthnContext` if none of the requested contexts maps to a level that satisfies the request.

### SAML AuthnContextClassRef mapper

The `AuthnContextClassRef` default client scope and mapper are installed when the feature is enabled at realm creation or migration. Create and assign the scope and mapper manually when enabling the feature later, since the response can fall back to `urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified` if the mapping is absent, the mapper does not run, or the flow fails to reach the calculated LoA.

### SAML requested context order

The server evaluates `AuthnContextClassRef` entries in `RequestedAuthnContext` in request order and selects the first it can satisfy under the `Comparison` rule.

### 26.8.2 minimum ACR for Device Authorization Grant (2026-11-keycloak-keycloak-release-notes)

Device Authorization Grant now enforces the client's `minimum.acr.value` setting. The user must authenticate at a level that satisfies the configured minimum. [Device authorization fix](https://github.com/keycloak/keycloak/issues/53618)

## Session limits and brute-force protection

### User session count limiter placement

Add **User session count limiter** as **Required** after the user is identified in every applicable Browser, Direct Grant, Reset Credentials, and Post Broker Login flow, binding the last under **Post Broker Flow** at each applicable identity provider. In Browser, put the limiter beside the required authentication subflow inside an **Alternative** branch next to **Cookie** so an existing SSO session bypasses the check, and use the same limiter settings across flows.

### User session limiter settings

Set per-user maxima independently for the realm and each client, using `0` to disable the corresponding check. Select **Deny new session** or **Terminate oldest session** when a limit is reached, with an optional custom error message.

### CIBA session limits

CIBA falls outside the supported flows for the **User session count limiter**.

### 26.8.2 concurrent session limits and brute-force protection (2026-11-keycloak-keycloak-release-notes)

Reaching the configured maximum concurrent session limit is excluded from the login failures counted by brute-force detection. [Session limit fix](https://github.com/keycloak/keycloak/issues/44474)

### 26.7.5 brute-force lockout at token redemption (2026-09-keycloak-keycloak-release-notes)

CIBA and Device Authorization Grant token redemption now enforce account lockouts from brute-force detection. [CIBA fix](https://github.com/keycloak/keycloak/issues/50996) · [Device Authorization Grant fix](https://github.com/keycloak/keycloak/issues/52783)

## JWT grants and authorization requests

### 26.6 JWT Authorization Grant

The RFC 7523 grant is supported for exchanging an externally signed JWT assertion for an OAuth access token. In 26.7.3, the grant also enforces the client's `consentRequired` setting. [JWT Authorization Grant guide](https://www.keycloak.org/securing-apps/jwt-authorization-grant)

### Identity Assertion JWT Authorization Grant (26.7.0)

Enable `--features=identity-assertion-jwt` for experimental receiving-side ID-JAG support. The token endpoint accepts signed identity assertions from another authorization server and issues access tokens in exchange.

### 26.7.5 interactive login after a pushed authorization request (2026-09-keycloak-keycloak-release-notes)

Use the Pushed Authorization Request `request_uri` within its configured lifespan. In 26.7.5, interactive login can continue past that expiry once the request URI has been used. [PAR lifespan fix](https://github.com/keycloak/keycloak/issues/51761)

### DPoP authorization flow compatibility in 26.7

Clients with **Require DPoP bound tokens** enabled must use a supported flow such as authorization code. The authorization endpoint now rejects implicit and hybrid response types for those clients.

### 26.8.2 encrypted OIDC request objects (2026-11-keycloak-keycloak-release-notes)

When decrypting a JWE request object, Keycloak checks its key-management algorithm against the algorithm of the configured key. [Request object validation](https://github.com/keycloak/keycloak/issues/52104)

## Standard token exchange

### Standard token exchange requester authorization

`token-exchange-standard:v2` is enabled on the server by default, and the same-realm confidential requester must enable **Standard token exchange** and authenticate with its configured method. The subject access token must list the requester in `aud` or have been issued to it, and **Consent required** clients need prior consent for all requested scopes.

### Standard token exchange token types

V2 takes a subject token of type `urn:ietf:params:oauth:token-type:access_token` and issues an access token by default. Requesting `urn:ietf:params:oauth:token-type:id_token` puts the ID token in the response's `access_token` field with `token_type=N_A`.

```bash
curl -u "requester-client:${CLIENT_SECRET}" \
  --data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:token-exchange' \
  --data-urlencode "subject_token=${SUBJECT_TOKEN}" \
  --data-urlencode 'subject_token_type=urn:ietf:params:oauth:token-type:access_token' \
  --data-urlencode 'requested_token_type=urn:ietf:params:oauth:token-type:id_token' \
  https://sso.example.com/realms/acme/protocol/openid-connect/token
```

### Standard token exchange scope, audience, and requester claims

`scope` adds the requester's optional scopes to its defaults, and `audience` filters the resulting audiences and client roles, dropping scopes whose client-role mappings match none of the requested clients even after resolving composite roles. Repeat `audience` for multiple clients, such as `audience=api-one&audience=api-two`, and ensure every requested audience is available from the resolved scopes or the request fails.

Scopes with no client-role mappings, including scopes that map only realm roles, survive the `audience` filter. The exchanged access token identifies the requester in `azp` independently of the filtered `aud`.

### Enforcing downscoping on standard token exchange

By default, the exchange can issue scopes and audiences absent from the subject token. Apply the `downscope-assertion-grant-enforcer` client policy executor to limit scopes to those already granted to the subject token.

### Sender-constrained subject tokens

For a DPoP- or mTLS-bound subject token, only the client that originally received the token can exchange it, using a valid DPoP proof or the matching mTLS client certificate.

### 26.8.1 mTLS binding in Standard Token Exchange (2026-10-keycloak-keycloak-release-notes)

Standard Token Exchange now requires the client certificate when the requester is configured to receive mTLS-bound access tokens. [Certificate binding fix](https://github.com/keycloak/keycloak/issues/53187)

### Same-session refresh tokens

Under **Advanced** → **OpenID Connect Compatibility Modes**, change **Allow refresh token in Standard Token Exchange** from **No** to **Same session** and request `urn:ietf:params:oauth:token-type:refresh_token` to receive both access and refresh tokens. The requester may acquire a client session within the existing user session, which must be online and non-transient, and the request must omit `offline_access`.

### Revoking a standard exchange chain

Revoking a still-valid subject access token removes the requester’s client session and invalidates its refresh tokens and downstream refresh-token exchanges, while exchanged access tokens expire independently. Once the subject token expires, another valid access token for the same original client in the same user session can revoke the chain.

### 26.7.5 refresh of exchanged tokens with disabled audiences (2026-09-keycloak-keycloak-release-notes)

Refreshing an exchanged token now fails when its audience client is disabled. [Token exchange refresh fix](https://github.com/keycloak/keycloak/issues/53074)

### 26.8.2 exchanged token lifetime (2026-11-keycloak-keycloak-release-notes)

Keycloak now enforces a finite expiration for tokens issued through token exchange. [Token expiration fix](https://github.com/keycloak/keycloak/issues/54700)

### RFC 8693 resource parameter

Omit `resource` from token exchange requests. Both V1 and V2 lack support for it.

### Removed experimental external-to-internal exchange flag in 26.7

Remove `--features=token-exchange-external-internal:v2` from server configuration and use standard token exchange.

## Delegation and impersonation

### Token exchange delegation and client delegation (26.7.0; 2026-10-keycloak-keycloak-release-notes)

In 26.7.0, enable `--features=token-exchange-delegation` to use the experimental `delegation` parameterized scope type. It requires user consent, checks whether the requester may act on behalf of the target user, and rechecks that permission on token refresh.

The October release notes move token exchange delegation to preview and specify Fine-Grained Admin Permissions V2 exclusively for authorization. The new realm-wide optional scope `delegation:client` lets users consent to a client acting on their behalf, and the issued token identifies that client in `act` without granting it Admin API access. [Token exchange delegation guide](https://www.keycloak.org/securing-apps/token-exchange#_token-exchange-delegation)

```text
scope=openid%20delegation%3Aclient%3Areporting-agent
```

### Admin delegation with Fine-Grained Admin Permissions V2

Use the Fine-Grained Admin Permissions V2 setup: `delegation:user` is installed as a realm-wide optional client scope in new and existing realms. In **Admin Permissions**, grant **Users → delegate** for all or selected users, or **Groups → delegate-members** for members of a selected group, then attach a policy selecting the permitted actor and pass the actor's identifier in the authorization request.

```text
scope=openid%20delegation%3Auser%3Aadmin
```

If no matching permission grants delegation, Keycloak drops the delegation scope from the token.

### Additional administrator claims with `delegation:user`

The default `may_act` claim contains the actor's user ID in `sub`. To include the actor's username, open **Client scopes**, select **delegation:user**, then add a **Parameterized Scope User Property** mapper. Set **User Property** to `username` and **Token Claim Name** to `may_act.preferred_username`. Enable the token types that should carry the claim.

### Delegation policies and token exchange (2026-10-keycloak-keycloak-release-notes)

Use the new client policy executor to restrict which clients may appear in `may_act`. Standard token exchange rejects subject tokens carrying delegation claims, and delegation audit events now include the client identity.

### 26.8.1 token introspection for delegation (2026-10-keycloak-keycloak-release-notes)

Token introspection now returns the `act` claim for delegation tokens. [Introspection fix](https://github.com/keycloak/keycloak/issues/53029)

### Target-user permissions for parameterized property mapping (26.7.2)

`UserPropertyMapper` now checks permissions on the target user before exposing that user’s attributes through a parameterized mapping.

### 26.7.4 realm administrator impersonation (2026-09-keycloak-keycloak-release-notes)

26.7.4 blocks holders of the `impersonation` role alone from impersonating a realm administrator. [Impersonation fix](https://github.com/keycloak/keycloak/issues/52838)

### Impersonation claims and audit events (2026-10-keycloak-keycloak-release-notes)

Access and ID tokens issued from impersonation sessions always include an `act` claim identifying the impersonator. Token lifecycle events such as `CODE_TO_TOKEN` and `REFRESH_TOKEN` also include `impersonator` and `impersonator_id`.

## Legacy token exchange

### Legacy token exchange permissions

Legacy V1 and standard V2 can be enabled together, and V1 clients must leave **Consent required** disabled. Grant legacy exchange permissions through Fine-Grained Admin Permissions V1, including the identity provider's `token-exchange` permission for external exchange.

### Legacy exchange target client

V1 takes a single `audience` client ID, defaults it to the requester, and uses the target client's scopes and protocol mappers to mint the token. To target a different client, attach a **Client** policy for the requester to that target client's `token-exchange` permission.

### Legacy refresh tokens and sender binding

V1 internal-to-internal exchange defaults to issuing both an access token and a refresh token. V1 issues exchanged tokens without sender binding and has no revocation chain for either token type.

### Legacy external token retrieval and linking

An internal-to-external exchange can return a linked provider's token with storage disabled if the provider login or linking happened in the same user session as the subject token. On HTTP 400 `token_expired` or `not_linked`, append a `redirect_uri` query parameter to the returned `account-link-url` to start browser linking.

### Legacy external subject validation

An external subject that maps to an existing user requires a prior link to the configured identity provider. Restrict its `token-exchange` permission to the clients that require it because legacy external-to-internal validation omits the subject token's `aud` check.

### Legacy internal-to-external issuer selection

Set `requested_issuer=partner-oidc` to the alias of a configured OAuth or OIDC identity provider. Omit `requested_token_type` or set it to `urn:ietf:params:oauth:token-type:access_token`.

### Legacy external-to-internal issuer selection

For an external access token, send `subject_issuer` with the provider alias and `subject_token_type=urn:ietf:params:oauth:token-type:access_token`, which causes validation to call the provider's UserInfo endpoint. For `subject_token_type=urn:ietf:params:oauth:token-type:jwt`, the provider is matched by the JWT's `iss` claim, which must match the alias or a configured issuer, and validation uses the signature if enabled or UserInfo otherwise.

### Legacy external-to-internal session creation

A successful exchange imports a new user if needed and creates a realm user session. The session stays active until timeout or a call to the realm logout endpoint with the exchanged access token.

## Token introspection

### 26.7.5 signed JWTs in token introspection (2026-09-keycloak-keycloak-release-notes)

When token introspection returns `active: false` because the caller is outside the token audience, the response omits the signed `jwt` claim. [Introspection fix](https://github.com/keycloak/keycloak/issues/51284)
