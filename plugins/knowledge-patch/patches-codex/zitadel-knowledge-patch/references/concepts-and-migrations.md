# Concepts and migrations

## Importing identities and password hashes

### Password-hash migration

Enable the source hash algorithm under `Verifiers` before importing passwords, since only bcrypt is enabled by default and the hosted service disables Argon2. On the first successful verification, the stored hash is upgraded to the configured algorithm and parameters. [Self-hosted configuration](https://zitadel.com/docs/self-hosting/manage/configure)

### Imported password hash formats

*Source batch: `2025-05`.*

v3.0.0 supports salted MD5 for imported password hashes. v3.1.0 adds support for SHA-2 and PHPass hashes.

### Drupal 7 password-hash imports

*Source batch: `2025-10`.*

v4.6.0 can verify imported Drupal 7 password hashes, allowing migrated users to sign in with their existing passwords. [Release change](https://github.com/zitadel/zitadel/issues/10918)

### Activation state on import

*Source batch: `4.0.0`.*

Import preserves deactivated users and organizations in the deactivated state. [Release change](https://github.com/zitadel/zitadel/issues/9992)

## Storage, projections, and deployment continuity

### Database master key

Supply a `masterkey` of exactly 32 bytes and keep it outside the database. Make the same key available when restoring a database backup so the deployment can decrypt its stored secrets. [Self-hosted configuration](https://zitadel.com/docs/self-hosting/manage/configure)

### Rolling updates

Keep the old version serving while the new version starts and applies any required database schema changes. Route traffic to the new version once it passes readiness. [Deployment architecture](https://zitadel.com/docs/concepts/architecture/solution#zero-downtime-updates)

### Projection-backed reads

List and search results can lag after a write. Many get-by-ID requests check the event store for newer changes to the requested resource. [Software architecture](https://zitadel.com/docs/concepts/architecture/software#query-handler)

### Projection diagnostics

Use `projections.current_sequences` to check per-instance projection progress and `projections.failed_events` to investigate events that could not be applied. Once the retry limit is reached, the projection records the failure and continues with subsequent events. [Projection tables](https://zitadel.com/docs/concepts/eventstore/implementation#projections)

### Virtual instances

A fresh self-hosted installation creates one instance. Use the System API to add virtual instances with isolated data and independent instance defaults on the same deployment. [System API](https://zitadel.com/docs/reference/api/system)

## Audit events and ownership

### Audit event access

Instance administrators can filter instance-wide audit events under **Default Settings → Events** or at `/ui/console/events`. Use a service account with access to the Admin Event API to pull the same event history into an external audit system. [Event API guide](https://zitadel.com/docs/guides/integrate/zitadel-apis/event-api)

### Event resource-owner overrides

*Source batch: `2026-06`.*

Starting in v4.15.2, the event store allows the resource owner recorded for an event to be overridden. [Event-store change](https://github.com/zitadel/zitadel/issues/12261)

### Events API ordering

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.19.2, the Events API orders events by creation date. [Events API ordering change](https://github.com/zitadel/zitadel/issues/12789)

## Identity, delegated access, and self-service

### Sign-in for linked identities

Enable **Account linking allowed** on the identity-provider template when configuring matches by email or username. When a user enters the username of an already-linked account, Login redirects to the linked provider and falls back to local authentication if the provider login fails. [Account linking](https://zitadel.com/docs/concepts/features/account-linking)

### External user role assignments

Use `AuthorizationService.CreateAuthorization` to assign a project role to an individual in another organization within the same instance. The inviting organization manages the role assignment, and the user keeps their existing account. [CreateAuthorization API](https://zitadel.com/docs/reference/api/authorization/zitadel.authorization.v2.AuthorizationService.CreateAuthorization)

### Organization-scoped registration

Include `urn:zitadel:iam:org:domain:primary:<domain>` in the authorization request to restrict self-service registration to that organization. [Self-service registration](https://zitadel.com/docs/concepts/features/selfservice#registration)

### Self-service profile

Send signed-in users to `/ui/console/users/me` on the instance domain to edit profile and contact details or manage passkeys and second factors. [Self-service profile](https://zitadel.com/docs/concepts/features/selfservice#profile)

### Delegated administrator roles

Use `ORG_USER_MANAGER` for organization-level assignment of user authorizations and `PROJECT_OWNER` for managing a project's setup and applications. An `ORG_OWNER` can also configure identity providers, security policy, and branding for their own organization. [Administrator roles](https://zitadel.com/docs/guides/manage/console/administrators#roles)

### Passkey enrollment domain

Configure the custom authentication domain before enrolling users in passkeys, because enrollment binds the credential to the authentication domain. [Passkey guide](https://zitadel.com/docs/guides/integrate/login-ui/passkey)

### Default access-token format

Access tokens are opaque by default, so send them to the introspection endpoint for validation. [Token introspection guide](https://zitadel.com/docs/guides/integrate/token-introspection)
