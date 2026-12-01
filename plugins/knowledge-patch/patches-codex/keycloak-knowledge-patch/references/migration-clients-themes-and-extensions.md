# Client, Theme, and Extension Migrations

## Client configuration removals and deprecations

### Client configuration deprecations (2026-10-keycloak-keycloak-release-notes)

The **Full scope allowed** switch, legacy switches under **OpenID Connect Compatibility Modes**, and non-OIDC client registration providers are deprecated. [Full scope allowed](https://github.com/keycloak/keycloak/issues/52923) · [Compatibility modes](https://github.com/keycloak/keycloak/issues/51921) · [Client registration providers](https://github.com/keycloak/keycloak/issues/53219)

### Client private key persistence (2026-10-keycloak-keycloak-release-notes)

26.8.0 stops storing client private keys in the database and deprecates the endpoints that generate them. [Client key storage change](https://github.com/keycloak/keycloak/issues/49239)

### Legacy logout compatibility in 26

Migrate callers using `redirect_uri` on the OIDC logout endpoint to RP-Initiated Logout with `post_logout_redirect_uri`. Remove `--spi-login-protocol-openid-connect-legacy-logout-redirect-uri` and `--spi-login-protocol-openid-connect-suppress-logout-confirmation-screen`, which were removed in 26.

### Generated client secret length in 26.7

Allow at least 86 characters when storing newly generated client secrets. The length now applies regardless of the token endpoint signing algorithm.

### X.509 client authentication CA in 26.7

Set **Certificate Authority subject DN** when configuring X.509 clients in the Admin Console, ahead of server-side enforcement on create, update, and import in the next major release. Configure the server's truststore to validate the chain even behind a TLS-terminating proxy, and use the `tls-client-auth-ca-subject-dn` client policy executor to default or enforce the CA DN during client registration.

## Parameterized scopes and token claims

### Typed parameterized scopes and feature status (26.7.0; 2026-10-keycloak-keycloak-release-notes)

In 26.7.0, with the experimental feature enabled, a parameter type is required when creating a parameterized scope. Request-time validation uses `string`, `integer`, `boolean`, or `username`, or `custom` with an administrator-defined regex.

The October release notes move `parameterized-scopes` from experimental to preview. [Parameterized client scopes](https://www.keycloak.org/docs/26.8.0/server_admin/#_parameterized_client_scopes)

### Dynamic scope configuration migration in 26.7

Replace `--features=dynamic-scopes` with `--features=parameterized-scopes` and migrate custom `ClientScopeModel` code to the `parameterized` methods and constants. The upgrade converts scopes with no regexp or the default `<scope-name>:*` to `string`, and converts custom regexps to `custom` while stripping the scope-name prefix.

### Parameterized scope REST payloads in 26.7

Replace regexp-only Admin REST payloads with the `parameterized.scope.type` attribute and, for `custom`, provide `parameterized.scope.regexp` without the scope-name prefix.

```json
{"name":"tenant","protocol":"openid-connect","attributes":{"is.parameterized.scope":"true","parameterized.scope.type":"custom","parameterized.scope.regexp":"[a-z]+"}}
```

### OIDC basic client scope in 25

The upgrade attaches the new default `basic` scope to existing OIDC clients, supplying `sub` and `auth_time` mappers. An existing scope with that name causes the migration to skip the realm, so rename it before upgrading or configure the missing mappers yourself.

### Subject mapper scope and ordering in 25

The **Subject (sub)** mapper in `basic` controls `sub` for access tokens, lightweight access tokens, and introspection responses. The **Pairwise subject identifier** mapper runs later and can override its value, while ID tokens, UserInfo, and service-account access tokens always include `sub`.

### Compatibility mappers for older JavaScript adapters

In 25, `session_state` remains in the token response envelope and is removed from token claims, and `nonce` is issued only in the ID token by default. Add **Session State (session_state)** for adapters through 24.0.3 and **Nonce backwards compatible** for adapters before 24 to the affected clients or their scopes.

## Themes and console features

### Welcome theme migration in 24

The built-in welcome theme uses PatternFly 5, reads the background, logo, and favicon from common resources, and defaults to redirecting to the enabled Admin Console once an admin exists. Set `redirectToAdmin=false` to keep the welcome page visible, and set `import` to point to a custom common theme containing your replacement assets.

```properties
redirectToAdmin=false
import=common/my-theme
```

### Account Console theme migration in 24

Switch custom themes from `parent=keycloak.v2` to `parent=keycloak.v3` and import React from `react` in custom components. In `content.json`, rename `content` to `children`, keep `modulePath`, and remove `id`, `icon`, and `componentName`.

### Profile theme templates in 24

Move customizations from `register-user-profile.ftl` and `update-user-profile.ftl` to `register.ftl` and `login-update-profile.ftl`, respectively. Move first-broker-login profile changes to `idp-review-user-profile.ftl`.

### Common theme resource paths in 26

For inherited assets, replace `node_modules/patternfly/dist`, `node_modules/@patternfly/patternfly`, `node_modules/@patternfly-v5/patternfly`, and `node_modules/rfc4648/lib` with `vendor/patternfly-v3`, `vendor/patternfly-v4`, `vendor/patternfly-v5`, and `vendor/rfc4648`, respectively. Bundle Alpine.js and jQuery in your theme if it needs either removed asset.

### FreeMarker template defaults in 26.7

Custom themes now run with FreeMarker `VERSION_2_3_32` defaults. Review templates that rely on legacy directives, undocumented syntax, or access to Java internals via `?api`.

### Versioned console and login features in 26

The old `account3`, `admin2`, and `login2` feature names moved to versioned feature names. Select a version with a flag such as `--features=login:v1` and disable the Admin Console with `--features-disabled=admin`.

## JavaScript and Java clients

### JavaScript Admin Client group methods in 26

Replace `groups.setOrCreateChild()` with the explicit `groups.createChildGroup()` or `groups.updateChildGroup()` operation.

### JavaScript adapter loading and async methods in 26

Install `keycloak-js` with your app or self-host the ES module, since the server's `/js/` adapter files, the UMD global, and the theme's `keycloakJsUrl` are gone. Use HTTPS or localhost, pass the client configuration explicitly, and await `login()`, `createLoginUrl()`, and `createRegisterUrl()`.

```javascript
import Keycloak from "keycloak-js";

const keycloak = new Keycloak({
  url: "https://sso.example.com",
  realm: "acme",
  clientId: "portal",
});
await keycloak.init();
const loginUrl = await keycloak.createLoginUrl();
```

### Java Admin Client Jackson support (2026-10-keycloak-keycloak-release-notes)

The Java Admin Client now supports Jackson 3. [Jackson 3 support](https://github.com/keycloak/keycloak/issues/48216)

## User profile, identity provider, and session SPIs

### User Profile SPI changes in 24

On `org.keycloak.userprofile.Attributes`, replace `getValues` with `get`, `getFirstValue` with `getFirst`, and `isRootAttribute` with `UserProfileUtil.isRootAttribute`. `getReadable(boolean)` was removed and readable attribute results now include permitted root attributes.

### Java extensions and token timestamps in 25

On `AccessToken` and `JsonWebToken`, switch from `expiration`, `notBefore`, and `issuedAt` to `exp`, `nbf`, and `iat`, and handle missing `exp` and `nbf` claims. On `IDToken`, use `nbf`, `iat`, `getAuth_time`, `setAuth_time`, and `setSessionId` in place of the removed timestamp, auth-time, and session-state methods.

### Realm deletion events in 26

Extensions that clean up after groups should handle `RealmRemovedEvent` when a realm is deleted, because that operation suppresses per-group removal events. Custom `GroupProvider` implementations can handle realm-wide cleanup in `preRemove(RealmModel)`.

### Revoked access tokens and the single-use provider in 26

With embedded caches, revocation records persist in the database across restarts by default. Extensions must use only `put` and `contains` on `SingleUseObjectProvider` for revoked tokens unless `spi-single-use-object-infinispan-persist-revoked-tokens` is disabled.

### Required-action callbacks in 26

Application-initiated actions now return the provider name in the `kc_action` callback parameter and the result in `kc_action_status`. Upgrade the JavaScript adapter if the application needs to consume the new callback field.

### Identity providers in realm responses in 26

For Admin REST clients that read providers from the realm representation, query `/admin/realms/{realm}/identity-provider/instances` with its filters and pagination.

### Identity provider organization and visibility fields in 26

On `IdentityProviderRepresentation`, use `getOrganizationId` and `setOrganizationId` for organization association and `isHideOnLogin` and `setHideOnLogin` for login visibility. Migrate clients that write the legacy `kc.org` or `hideOnLoginPage` config keys.

### Organization identity provider SPI (2026-10-keycloak-keycloak-release-notes)

Custom providers must migrate away from `IdentityProviderModel.getOrganizationId()`, which was removed with the change to multiple organization links. [SPI change](https://github.com/keycloak/keycloak/issues/53253)

### Identity provider aliases in 26.7

Admin REST updates that attempt to change the alias of an existing identity provider now return HTTP 400. Choose the alias when creating the provider.

### Transactions in REST extensions in 26.7

A session's transaction can start only once, and the server starts it before calling the REST endpoint even if a filter already created the session. An asynchronous endpoint's initiating `KeycloakSession` closes immediately, so asynchronous work needs its own session and transaction management.

## Events, protocol mappers, and integration tests

### Temporary lockout event in 24

Monitor `USER_DISABLED_BY_TEMPORARY_LOCKOUT` in place of log message `KC-SERVICES0053`. The built-in logging listener emits this success event at DEBUG by default, with the level configurable through `spi-events-listener-jboss-logging-success-level`.

### Refresh token event fields in 25

`REFRESH_TOKEN` reports the session user's ID even when token `sub` differs. On `REFRESH_TOKEN_ERROR`, `userId` is null and token subject information is available from the `refresh_token_sub` event detail.

### Credential update and removal events in 26

Use `UPDATE_CREDENTIAL` and `REMOVE_CREDENTIAL` with the `credential_type` detail in place of the deprecated password- and TOTP-specific events. The email event listener supports both generalized events.

### 26.7.5 event delivery when reusing an EventBuilder (2026-09-keycloak-keycloak-release-notes)

Event listeners receive the original event type when an `EventBuilder` is reused. For example, identity linking is reported as `FEDERATED_IDENTITY_LINK`. [Event delivery fix](https://github.com/keycloak/keycloak/issues/52257)

### Token response mapper ordering in 26.7

Custom `OIDCAccessTokenResponseMapperProvider` implementations now run in `ProviderFactory#order()` order. Set factory order values to express dependencies between post-processors.

### 26.6 integration test framework

The supported Keycloak Test Framework replaces the Arquillian-based test setup for integration tests.

### Test framework builder updates in 26.7

Replace `ConfigBuilder` suffixes with `Builder`, `RoleBuilder.setSingleAttribute` with `attribute`, and `UserBuilder.roles` with `realmRoles`. On `RealmBuilder`, use `clients`, `users`, `realmRoles`, `clientRoles`, `authenticationFlows`, `clientScopes`, `identityProviders`, `identityProviderMappers`, and `requiredActions` in place of the old singular or `add*` methods.

## Federated client authentication and client metadata

### 26.6 federated client authentication

With a trust relationship configured, clients can authenticate using assertions from an external OpenID Connect identity provider or a Kubernetes Service Account. Both are supported in 26.6, and SPIFFE client authentication remains in preview.

### Managed Kubernetes federated client authentication (2026-10-keycloak-keycloak-release-notes)

**Signed JWT - Federated** supports dynamic OIDC issuer discovery for managed Kubernetes on EKS, GKE, and AKS. [Managed Kubernetes support](https://github.com/keycloak/keycloak/issues/49039)

### 26.6 OAuth Client ID Metadata Documents

Experimental OAuth Client ID Metadata Document (CIMD) support lets the server use JSON documents for OAuth client metadata and serve as an authorization server for Model Context Protocol (MCP) version 2025-11-25 and later. [MCP authorization server guide](https://www.keycloak.org/securing-apps/mcp-authz-server)

### Resource indicators with Client ID Metadata Documents (2026-10-keycloak-keycloak-release-notes)

Applications using Client ID Metadata Documents can use OAuth resource indicators in 26.8.0. [Resource indicators support](https://github.com/keycloak/keycloak/issues/51413)
