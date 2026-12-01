# Upgrades, Extensions, and Themes

Load this reference for the topics below. Release-specific behavior is attributed beside the guidance.

## Online-session migration and rolling upgrades

### Migrating sessions and enabling persistence in 25

Attribution: `major-version-migrations` — Migrating online sessions in 25.

The upgrade to 25 can migrate online sessions from remote Infinispan or embedded Infinispan with JDBC persistence when `persistent-user-sessions` is enabled. Stop all old nodes and back up the server database and session store before starting 25, then remove JDBC persistence or a single-site remote store from `sessions` and `clientSessions` after migration and roll the nodes to pick up the change.

```bash
bin/kc.sh build --features=persistent-user-sessions
```

Attribution: `major-version-migrations` — Enabling persistence after upgrading to 25.

Version 25 migrates sessions from external or JDBC stores only at upgrade time. To enable persistence later, stop all nodes and clear existing online sessions from the remote or JDBC cache before restarting with persistence enabled.

### Preserving sessions when moving to 26

Attribution: `major-version-migrations` — Preserving sessions when moving to 26.

Version 26 clears the caches when switching to Infinispan Protostream and uses the database for session persistence by default. To preserve existing online sessions, complete the migration to database-backed sessions in 25 first, as memory-only sessions are lost when the caches are cleared.

### Idle timeout grace period with persistent sessions

Attribution: `major-version-migrations` — Idle timeout grace period with persistent sessions.

With persistent sessions in 26, user and client idle timeouts expire without the previous two-minute grace period. Add two minutes to the configured realm session and client idle timeouts if you need to preserve the effective timeouts.

### Persistent session batching flags in 26.7

Attribution: `major-version-migrations` — Persistent session batching flags in 26.7.

Remove `spi-user-sessions--infinispan--use-batches` and `spi-user-sessions--infinispan--max-batch-size` from server configuration.

### Session and clustering deprecations

Attribution: `2026-10-keycloak-keycloak-release-notes` — Session and clustering deprecations.

Volatile sessions are deprecated, and deployments can opt out of session caching. The release also deprecates the `clusterless` feature and reliance on the route in the `AUTH_SESSION_ID` cookie for sticky sessions. [Volatile sessions](https://github.com/keycloak/keycloak/issues/52121) · [Clusterless](https://github.com/keycloak/keycloak/issues/52130) · [Cookie routing](https://github.com/keycloak/keycloak/issues/51897)

### 26.6 rolling patch upgrades

Attribution: `releases` — 26.6 rolling patch upgrades.

Zero-downtime rolling upgrades are supported for updates to a newer patch within the same `major.minor` release stream.

## Realm imports

### Realm import defaults in 26

Attribution: `major-version-migrations` — Realm import defaults in 26.

Standalone `kc.sh import` now substitutes placeholders, and startup with `--import-realm` can import a supplied master realm when one has yet to be created. Set the JVM property `-Dkeycloak.migration.replace-placeholders=false` to preserve placeholders during standalone import.

### 26.8.2 realm import with a separate users file

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 realm import with a separate users file.

Realm import can migrate older JSON representations when the export includes a separate users file, fixing a failure introduced in 26.3. [Realm import fix](https://github.com/keycloak/keycloak/issues/52870)

## Java storage and extension APIs

### User Profile SPI changes in 24

Attribution: `major-version-migrations` — User Profile SPI changes in 24.

On `org.keycloak.userprofile.Attributes`, replace `getValues` with `get`, `getFirstValue` with `getFirst`, and `isRootAttribute` with `UserProfileUtil.isRootAttribute`. `getReadable(boolean)` was removed and readable attribute results now include permitted root attributes.

### User representation attributes in 24

Attribution: `major-version-migrations` — User representation attributes in 24.

Both Java user representations now inherit the root fields from `AbstractUserRepresentation`. Use `getAttributes()` for custom attributes and server-side `getRawAttributes()` for a map that includes root attributes.

### Model and JPA migration settings in 24 and 25

Attribution: `major-version-migrations` — Model and JPA migration settings in 24 and 25.

In 24, rename the JPA migration options `spi-connections-jpa-legacy-{initialize-empty,migration-export,migration-strategy}` to use `quarkus` in place of `legacy`, and switch `keycloak-model-legacy-private` and `keycloak-model-legacy-services` dependencies to their `keycloak-model-storage-*` counterparts. Version 25 removes `org.keycloak:keycloak-model-legacy`, whose replacement is `org.keycloak:keycloak-model-storage`.

### Java extensions and token timestamps in 25

Attribution: `major-version-migrations` — Java extensions and token timestamps in 25.

On `AccessToken` and `JsonWebToken`, switch from `expiration`, `notBefore`, and `issuedAt` to `exp`, `nbf`, and `iat`, and handle missing `exp` and `nbf` claims. On `IDToken`, use `nbf`, `iat`, `getAuth_time`, `setAuth_time`, and `setSessionId` in place of the removed timestamp, auth-time, and session-state methods.

### Realm deletion events in 26

Attribution: `major-version-migrations` — Realm deletion events in 26.

Extensions that clean up after groups should handle `RealmRemovedEvent` when a realm is deleted, because that operation suppresses per-group removal events. Custom `GroupProvider` implementations can handle realm-wide cleanup in `preRemove(RealmModel)`.

### Revoked access tokens and the single-use provider in 26

Attribution: `major-version-migrations` — Revoked access tokens and the single-use provider in 26.

With embedded caches, revocation records persist in the database across restarts by default. Extensions must use only `put` and `contains` on `SingleUseObjectProvider` for revoked tokens unless `spi-single-use-object-infinispan-persist-revoked-tokens` is disabled.

### Transactions in REST extensions in 26.7

Attribution: `major-version-migrations` — Transactions in REST extensions in 26.7.

A session's transaction can start only once, and the server starts it before calling the REST endpoint even if a filter already created the session. An asynchronous endpoint's initiating `KeycloakSession` closes immediately, so asynchronous work needs its own session and transaction management.

### Token response mapper ordering in 26.7

Attribution: `major-version-migrations` — Token response mapper ordering in 26.7.

Custom `OIDCAccessTokenResponseMapperProvider` implementations now run in `ProviderFactory#order()` order. Set factory order values to express dependencies between post-processors.

### Custom provider migration SQL in 26.7

Attribution: `major-version-migrations` — Custom provider migration SQL in 26.7.

With `--spi-connections-jpa--quarkus--migration-strategy=manual`, the SQL export now includes custom `JpaEntityProvider` changesets. Adjust deployment scripts that previously applied those provider changes separately.

### Organization identity provider SPI

Attribution: `2026-10-keycloak-keycloak-release-notes` — Organization identity provider SPI.

Custom providers must migrate away from `IdentityProviderModel.getOrganizationId()`, which was removed with the change to multiple organization links. [SPI change](https://github.com/keycloak/keycloak/issues/53253)

## Admin clients and integration testing

### JavaScript Admin Client group methods in 26

Attribution: `major-version-migrations` — JavaScript Admin Client group methods in 26.

Replace `groups.setOrCreateChild()` with the explicit `groups.createChildGroup()` or `groups.updateChildGroup()` operation.

### Java Admin Client Jackson support

Attribution: `2026-10-keycloak-keycloak-release-notes` — Java Admin Client Jackson support.

The Java Admin Client now supports Jackson 3. [Jackson 3 support](https://github.com/keycloak/keycloak/issues/48216)

### Integration test framework and builder migration

Attribution: `releases` — 26.6 integration test framework.

The supported Keycloak Test Framework replaces the Arquillian-based test setup for integration tests.

Attribution: `major-version-migrations` — Test framework builder updates in 26.7.

Replace `ConfigBuilder` suffixes with `Builder`, `RoleBuilder.setSingleAttribute` with `attribute`, and `UserBuilder.roles` with `realmRoles`. On `RealmBuilder`, use `clients`, `users`, `realmRoles`, `clientRoles`, `authenticationFlows`, `clientScopes`, `identityProviders`, `identityProviderMappers`, and `requiredActions` in place of the old singular or `add*` methods.

## JavaScript application adapters

### JavaScript adapter loading and async methods in 26

Attribution: `major-version-migrations` — JavaScript adapter loading and async methods in 26.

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

### Required-action callbacks in 26

Attribution: `major-version-migrations` — Required-action callbacks in 26.

Application-initiated actions now return the provider name in the `kc_action` callback parameter and the result in `kc_action_status`. Upgrade the JavaScript adapter if the application needs to consume the new callback field.

## Themes and console configuration

### Welcome theme migration in 24

Attribution: `major-version-migrations` — Welcome theme migration in 24.

The built-in welcome theme uses PatternFly 5, reads the background, logo, and favicon from common resources, and defaults to redirecting to the enabled Admin Console once an admin exists. Set `redirectToAdmin=false` to keep the welcome page visible, and set `import` to point to a custom common theme containing your replacement assets.

```properties
redirectToAdmin=false
import=common/my-theme
```

### Account Console theme migration in 24

Attribution: `major-version-migrations` — Account Console theme migration in 24.

Switch custom themes from `parent=keycloak.v2` to `parent=keycloak.v3` and import React from `react` in custom components. In `content.json`, rename `content` to `children`, keep `modulePath`, and remove `id`, `icon`, and `componentName`.

### Profile theme templates in 24

Attribution: `major-version-migrations` — Profile theme templates in 24.

Move customizations from `register-user-profile.ftl` and `update-user-profile.ftl` to `register.ftl` and `login-update-profile.ftl`, respectively. Move first-broker-login profile changes to `idp-review-user-profile.ftl`.

### Common theme resource paths in 26

Attribution: `major-version-migrations` — Common theme resource paths in 26.

For inherited assets, replace `node_modules/patternfly/dist`, `node_modules/@patternfly/patternfly`, `node_modules/@patternfly-v5/patternfly`, and `node_modules/rfc4648/lib` with `vendor/patternfly-v3`, `vendor/patternfly-v4`, `vendor/patternfly-v5`, and `vendor/rfc4648`, respectively. Bundle Alpine.js and jQuery in your theme if it needs either removed asset.

### Versioned console and login features in 26

Attribution: `major-version-migrations` — Versioned console and login features in 26.

The old `account3`, `admin2`, and `login2` feature names moved to versioned feature names. Select a version with a flag such as `--features=login:v1` and disable the Admin Console with `--features-disabled=admin`.

### FreeMarker template defaults in 26.7

Attribution: `major-version-migrations` — FreeMarker template defaults in 26.7.

Custom themes now run with FreeMarker `VERSION_2_3_32` defaults. Review templates that rely on legacy directives, undocumented syntax, or access to Java internals via `?api`.
