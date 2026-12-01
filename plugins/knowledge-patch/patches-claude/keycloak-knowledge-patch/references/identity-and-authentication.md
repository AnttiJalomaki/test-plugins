# Identity and Authentication

Load this reference for the topics below. Release-specific behavior is attributed beside the guidance.

## Authentication flow construction

### Required and alternative executions at the same level

Attribution: `authentication-flows` — Required and alternative executions at the same level.

A **Required** execution causes **Alternative** siblings at the same flow level to be skipped. Put the alternatives inside a separate subflow when another step must always run.

### Conditional subflow evaluation

Attribution: `authentication-flows` — Conditional subflow evaluation.

A **Conditional** subflow acts as **Required** when all its conditions pass and as **Disabled** when any condition fails or the subflow has no conditions. Condition executions are evaluated only in **Conditional** subflows.

### Form subflows

Attribution: `authentication-flows` — Form subflows.

Choose **basic** for a top-level user authentication flow and **client** for a top-level application authentication flow. When adding a subflow, choose **form** to generate a form like the built-in registration flow.

### 26.6.1 migration of custom Browser flows

Attribution: `releases` — 26.6.1 migration of custom Browser flows.

26.6.1 fixes the 26.6.0 migration regression that modified custom Browser flows and could break realm authentication. [Migration fix](https://github.com/keycloak/keycloak/issues/47908)

### Passkey-aware Browser 2FA

Attribution: `authentication-and-token-exchange` — Passkey-aware Browser 2FA.

The built-in **Browser - Conditional 2FA** uses **Condition - credential** to skip 2FA after passwordless WebAuthn authentication. Set the disabled **WebAuthn Authenticator** or **Recovery Authentication Code Form** executions to **Alternative** to offer them to users with those credentials, with the highest-priority credential shown first and **Try Another Way** for the others.

### Enrollment in a passwordless Browser flow

Attribution: `authentication-and-token-exchange` — Enrollment in a passwordless Browser flow.

After **Username Form**, put **WebAuthn Passwordless Authenticator** and a password-and-OTP subflow as **Alternative** siblings in a **Required** authentication subflow. Require **Password Form** and **OTP Form** in the password branch to enroll users missing OTP during login, and enable and assign **WebAuthn Register Passwordless** to enroll passkeys for the alternative branch.

### WebAuthn second-factor enrollment

Attribution: `authentication-flows` — WebAuthn second-factor enrollment.

A **Required** **WebAuthn Authenticator** can enroll a user without a WebAuthn credential during the login itself. Require a first factor such as **Password Form** before it.

### Reusing the username during password reset

Attribution: `authentication-and-token-exchange` — Reusing the username during password reset.

When the password form follows username collection and the user is already identified, the default **Reset Credentials** flow asks for the username again. To reuse that identity, duplicate the reset flow, remove **Choose user**, and bind the copy to **Reset credentials flow**.

### Direct registration and credential reset requests

Attribution: `authentication-and-token-exchange` — Direct registration and credential reset requests.

Add `prompt=create` to the OIDC authorization request when realm registration is enabled. When **Forgot password** is enabled, keep the authorization parameters and replace the final `/auth` path segment with `/forgot-credentials` to open credential reset.

### Registration credential setup in 26.7

Attribution: `major-version-migrations` — Registration credential setup in 26.7.

With self-registration and **Verify Email** enabled, users verify their address before setting up a password or other credentials, and realm migration puts **Configure OTP** and **Update password** after **Verify Email**. To keep the password on the registration form, enable the deprecated **Always set password on register form** switch on the **Password validation** execution.

### Email verification after a restart

Attribution: `26.7.2` — Email verification after a restart.

Email verification can now complete from an incognito tab after a Keycloak restart.

### Admin email verification in 24

Attribution: `major-version-migrations` — Admin email verification in 24.

`PUT /admin/realms/{realm}/users/{id}/send-verify-email` now renders `email-verification.ftl` and accepts a `lifespan` override for its 12-hour default. To use the generic action email, send the following body to `PUT /admin/realms/{realm}/users/{id}/execute-actions-email`.

```json
["VERIFY_EMAIL"]
```

## Authentication references and step-up

### Authentication execution references

Attribution: `authentication-and-token-exchange` — Authentication execution references.

Set a reference on an authentication execution and add the **Authentication Method Reference (AMR)** protocol mapper to the OIDC client. Successfully completed executions contribute their configured reference values to the `amr` claim in access and ID tokens.

### Authentication flow selection through client policies

Attribution: `authentication-and-token-exchange` — Authentication flow selection through client policies.

Pair `AuthenticationFlowSelectorExecutor` with `ACRCondition` to choose a flow by requested ACR and set the level of authentication (LoA) after the selected flow completes. Configure ACR-to-LoA mapping to emit the corresponding ACR in the token.

### OIDC step-up ordering and expiration

Attribution: `authentication-and-token-exchange` — Ordering OIDC step-up levels.

Order **Conditional - Level Of Authentication** subflows from lowest to highest, since the first configured level runs on a fresh login regardless of the requested level. Keep the levels cumulative and consistent across flows because an SSO session can reuse its recorded LoA for other clients.

Attribution: `authentication-and-token-exchange` — OIDC step-up expiration.

**Max Age** is measured in seconds, and `0` makes the level valid only for the current authentication. A request for an expired level reruns that level's checks, while an SSO login without a requested or client-default level can succeed with `acr=0` after the first level expires.

### Requesting and mapping OIDC ACR

Attribution: `authentication-flows` — Requesting an essential OIDC ACR.

Pass the URL-encoded JSON below as the `claims` parameter to require one of the listed ACRs, such as `gold` mapped to a level of authentication. The server returns an error if it cannot supply any listed ACR, and `acr_values=gold` requests the ACR as nonessential.

```json
{"id_token":{"acr":{"essential":true,"values":["gold"]}}}
```

Attribution: `authentication-flows` — OIDC ACR protocol mapper.

The `acr loa level` mapper in the realm-default `acr` client scope supplies the token's `acr` claim for newly created clients. Remove the scope from a client to omit the claim or supply it through a custom mapper.

### SAML step-up requests, mappings, and context selection

Attribution: `26.7.0` — SAML step-up authentication.

The `step-up-authentication-saml` feature is now supported. A SAML service provider can request a specific authentication context class in its authentication request.

Attribution: `authentication-and-token-exchange` — SAML step-up mapping.

Map the OIDC ACR and SAML context URI to a numeric LoA in the realm, or override the URI-to-LoA mapping in the SAML client's **Advanced Settings**. The client can also set a minimum ACR there, and the response carries `NoAuthnContext` if none of the requested contexts maps to a level that satisfies the request.

Attribution: `authentication-and-token-exchange` — SAML AuthnContextClassRef mapper.

The `AuthnContextClassRef` default client scope and mapper are installed when the feature is enabled at realm creation or migration. Create and assign the scope and mapper manually when enabling the feature later, since the response can fall back to `urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified` if the mapping is absent, the mapper does not run, or the flow fails to reach the calculated LoA.

Attribution: `authentication-flows` — SAML requested context order.

The server evaluates `AuthnContextClassRef` entries in `RequestedAuthnContext` in request order and selects the first it can satisfy under the `Comparison` rule.

### 26.8.2 minimum ACR for Device Authorization Grant

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 minimum ACR for Device Authorization Grant.

Device Authorization Grant now enforces the client's `minimum.acr.value` setting. The user must authenticate at a level that satisfies the configured minimum. [Device authorization fix](https://github.com/keycloak/keycloak/issues/53618)

## Session limits and brute-force protection

### Session limiter placement, settings, and CIBA limitation

Attribution: `authentication-and-token-exchange` — User session count limiter placement.

Add **User session count limiter** as **Required** after the user is identified in every applicable Browser, Direct Grant, Reset Credentials, and Post Broker Login flow, binding the last under **Post Broker Flow** at each applicable identity provider. In Browser, put the limiter beside the required authentication subflow inside an **Alternative** branch next to **Cookie** so an existing SSO session bypasses the check, and use the same limiter settings across flows.

Attribution: `authentication-flows` — User session limiter settings.

Set per-user maxima independently for the realm and each client, using `0` to disable the corresponding check. Select **Deny new session** or **Terminate oldest session** when a limit is reached, with an optional custom error message.

Attribution: `authentication-flows` — CIBA session limits.

CIBA falls outside the supported flows for the **User session count limiter**.

### 26.8.2 concurrent session limits and brute-force protection

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 concurrent session limits and brute-force protection.

Reaching the configured maximum concurrent session limit is excluded from the login failures counted by brute-force detection. [Session limit fix](https://github.com/keycloak/keycloak/issues/44474)

### 26.7.5 brute-force lockout at token redemption

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 brute-force lockout at token redemption.

CIBA and Device Authorization Grant token redemption now enforce account lockouts from brute-force detection. [CIBA fix](https://github.com/keycloak/keycloak/issues/50996) · [Device Authorization Grant fix](https://github.com/keycloak/keycloak/issues/52783)

### Persistent login failures

Attribution: `2026-10-keycloak-keycloak-release-notes` — Persistent login failures.

Brute-force detection now stores login failures in the database by default, preserving temporary lockouts across cluster restarts. Deployments using `multi-site` or `clusterless` still use external Infinispan for this data, and the previous in-memory mode is available as deprecated `login-failures:v1`. [Upgrade guide](https://www.keycloak.org/docs/26.8.0/upgrading/)

## WebAuthn policy and attestation

### Discoverable credential policy and realm JSON migration

Attribution: `26.7.0` — WebAuthn discoverable credential policy.

In either WebAuthn Policy or WebAuthn Passwordless Policy, set **Discoverable credential** to `required`, `preferred`, or `discouraged`. The old **Require Discoverable Credential** option is deprecated.

Attribution: `major-version-migrations` — Discoverable credential fields in 26.7.

In realm JSON, migrate `webAuthnPolicyRequireResidentKey` and `webAuthnPolicyPasswordlessRequireResidentKey` to `webAuthnPolicyResidentKey` and `webAuthnPolicyPasswordlessResidentKey`. The old setting acts as a fallback only when the replacement is left unspecified.

### Direct WebAuthn attestation in 24

Attribution: `major-version-migrations` — Direct WebAuthn attestation in 24.

With **Direct** attestation, WebAuthn registration now validates the authenticator's certificate chain even on deployments that previously omitted a truststore. Add the authenticator CA certificates to `conf/truststores` or a path supplied with `--truststore-paths` if registration fails with `invalid cert path`.

## User profiles and LDAP federation

### User profile and unmanaged attributes in 24

Attribution: `major-version-migrations` — User profile and unmanaged attributes in 24.

Version 24 replaces **User Profile Enabled** with **Unmanaged attributes**. On upgrade, realms with the old switch on get unmanaged attributes off, and realms with it off get unmanaged attributes on. New realms enable **Verify Profile** by default, while migrated realms keep their configured action state.

### User profile validation in 24

Attribution: `major-version-migrations` — User profile validation in 24.

The default profile enforces 255-character limits on username, email, first name, and last name, with a three-character minimum and the `username-prohibited-characters` and `up-username-not-idn-homograph` validators for usernames. The `person-name-prohibited-characters` validator can require users with existing invalid first or last names to correct them on profile update.

### Long user attributes in 24

Attribution: `major-version-migrations` — Long user attributes in 24.

Custom user attribute values can exceed 255 characters, with a 2,048-character default limit and a configurable `length` validator for managed attributes. Declare longer editable LDAP or MySQL/MariaDB federated attributes as managed and set their length explicitly, allowing 33% for Base64 encoding of binary LDAP values.

### 26.6 mandatory LDAP password changes

Attribution: `releases` — 26.6 mandatory LDAP password changes.

Turn on **Enable LDAP password policy** in the LDAP provider's advanced settings to prompt users to update their passwords when the directory reports that a change is required. This is the extent of the initial LDAP password policy control support.

### LDAP connection pool configuration in 26

Attribution: `major-version-migrations` — LDAP connection pool configuration in 26.

The server now configures LDAP connection pooling exclusively through JVM system properties. Move per-provider pool authentication, sizing, timeout, protocol, and logging settings to the JVM configuration.

### LDAP binary attribute decoding in 26.7

Attribution: `major-version-migrations` — LDAP binary attribute decoding in 26.7.

In the User Attribute LDAP mapper, **Decode Binary Attribute As** defaults to **auto** for new mappers and decodes the configured UUID attribute as a UUID and other values as Base64, while **uuid** falls back to Base64 for values other than 16 bytes. Existing binary user mappers migrate to **base64**, and the Group LDAP mapper's **Decode UUID Attribute to UUID Format** toggle defaults on for new mappers and off for migrated mappers.

### 26.8.2 periodic user storage synchronization

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 periodic user storage synchronization.

Periodic user storage sync follows the configured interval for runs that take longer than about a second. [Sync scheduling fix](https://github.com/keycloak/keycloak/issues/53930)

## Client credentials and keys

### Vault client secrets and secret rotation

Attribution: `releases` — 26.6 client secret lookup through the Vault SPI.

Client secrets can be managed in a vault and resolved through the Vault SPI.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Supported client secret rotation.

Client secret rotation is now supported. Configure it through client policies to keep up to two secrets active during a transition. [Client secret rotation guide](https://www.keycloak.org/docs/26.8.0/server_admin/#_secret_rotation)

Attribution: `26.7.2` — Vault-resolved rotated client secrets.

The Admin REST API suppresses the Vault-resolved value of rotated OIDC client secrets.

Attribution: `26.7.2` — Rotated secrets after rotation is disabled.

Disabling client secret rotation now invalidates the previously rotated OIDC client secret.

### Generated client secret length in 26.7

Attribution: `major-version-migrations` — Generated client secret length in 26.7.

Allow at least 86 characters when storing newly generated client secrets. The length now applies regardless of the token endpoint signing algorithm.

### AES key rotation in 26.7

Attribution: `major-version-migrations` — AES key rotation in 26.7.

New `aes-generated` providers default to 256-bit keys. To rotate an existing realm, create a higher-priority `aes-generated` provider with key size `32` and retire the old provider after all sessions using its key expire.

### Client private key persistence

Attribution: `2026-10-keycloak-keycloak-release-notes` — Client private key persistence.

26.8.0 stops storing client private keys in the database and deprecates the endpoints that generate them. [Client key storage change](https://github.com/keycloak/keycloak/issues/49239)

### Federated client authentication and managed Kubernetes

Attribution: `releases` — 26.6 federated client authentication.

With a trust relationship configured, clients can authenticate using assertions from an external OpenID Connect identity provider or a Kubernetes Service Account. Both are supported in 26.6, and SPIFFE client authentication remains in preview.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Managed Kubernetes federated client authentication.

**Signed JWT - Federated** supports dynamic OIDC issuer discovery for managed Kubernetes on EKS, GKE, and AKS. [Managed Kubernetes support](https://github.com/keycloak/keycloak/issues/49039)

### X.509 client authentication CA in 26.7

Attribution: `major-version-migrations` — X.509 client authentication CA in 26.7.

Set **Certificate Authority subject DN** when configuring X.509 clients in the Admin Console, ahead of server-side enforcement on create, update, and import in the next major release. Configure the server's truststore to validate the chain even behind a TLS-terminating proxy, and use the `tls-client-auth-ca-subject-dn` client policy executor to default or enforce the CA DN during client registration.

### DPoP authorization flow compatibility in 26.7

Attribution: `major-version-migrations` — DPoP authorization flow compatibility in 26.7.

Clients with **Require DPoP bound tokens** enabled must use a supported flow such as authorization code. The authorization endpoint now rejects implicit and hybrid response types for those clients.

## Verifiable credentials and wallet authentication

### Credential issuance, refresh intervals, and lifecycle

Attribution: `26.7.0` — Verifiable credential issuance.

Experimental OID4VCI now supports full Admin Console configuration and per-user credential assignments, with users able to start issuance in the Account Console. HAIP support adds `client-auth-abca` for attestation-based client authentication, and the pre-authorized code grant now requires `oid4vc-vci-preauth-code`.

Set the client scope attribute `vc.refresh_interval_in_seconds` to `86400` for a one-day refresh interval independent of credential lifetime. The default is the shorter of seven days and the credential lifetime.

Attribution: `2026-10-keycloak-keycloak-release-notes` — OID4VCI preview and credential lifecycle.

Enable the OID4VCI preview with `--features=oid4vc-vci` or `--features=preview`. Revoking a refresh token can now revoke its issued credentials, and applications can initiate credential issuance as an Application Initiated Action in an authenticated session.

### OID4VCI attestation and mdoc

Attribution: `2026-10-keycloak-keycloak-release-notes` — OID4VCI attestation and mdoc.

Configure key attestation in the Admin Console to use HAIP validation of the `x5c` certificate chain. Enable `--features=oid4vc-mdoc` for experimental mdoc format support, or `--features=oid4vc-vci-rest-credential-offer` for the separate experimental REST credential offer endpoint.

### Wallet credential verification

Attribution: `2026-10-keycloak-keycloak-release-notes` — Wallet credential verification.

Enable experimental `--features=oid4vc-vp` to accept wallet credential presentations in authentication flows, including cross-device flows and encrypted `direct_post.jwt` responses. Reference an external identity provider by alias for verification trust material, and use the SD-JWT User Attribute or Session mapper to extract claims.

## Authorization policies

### AuthZEN Evaluation API

Attribution: `26.7.0` — AuthZEN Evaluation API.

Enable `--features=authzen` to expose experimental single and batch AuthZEN evaluation endpoints. Applications submit a subject, resource, and action and receive a permit or deny decision based on configured authorization policies.

### Authorization Services URI template validation in 26.7

Attribution: `major-version-migrations` — Authorization Services URI template validation in 26.7.

Resource creation and updates now require balanced, nonempty placeholders with slash-free names and wildcards only at the end of a path or in a suffix pattern. Inspect each authorization resource's `uris` before upgrading, since an existing malformed template must be corrected when the resource is updated.

```http
GET /admin/realms/acme/clients/{client-id}/authz/resource-server/resource
```

### 26.7.5 child groups in authorization policies

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 child groups in authorization policies.

When a group policy extends to children, inherited access applies only to actual descendants of the selected group. [Group policy fix](https://github.com/keycloak/keycloak/issues/51280)
