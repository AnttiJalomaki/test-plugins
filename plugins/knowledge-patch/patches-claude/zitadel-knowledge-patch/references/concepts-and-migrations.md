# Concepts and migrations

## Identity and data migration

### Password-hash migration

Enable the source hash algorithm under `Verifiers` before importing passwords, since only bcrypt is enabled by default and the hosted service disables Argon2. On the first successful verification, the stored hash is upgraded to the configured algorithm and parameters. [Self-hosted configuration](https://zitadel.com/docs/self-hosting/manage/configure)

Release context: `2025-05`.

v3.0.0 supports salted MD5 for imported password hashes. v3.1.0 adds support for SHA-2 and PHPass hashes.

Release context: `2025-10`.

v4.6.0 can verify imported Drupal 7 password hashes, allowing migrated users to sign in with their existing passwords. [Release change](https://github.com/zitadel/zitadel/issues/10918)

### Activation state on import

Release context: `4.0.0`.

Import preserves deactivated users and organizations in the deactivated state. [Release change](https://github.com/zitadel/zitadel/issues/9992)

### Sign-in for linked identities

Enable **Account linking allowed** on the identity-provider template when configuring matches by email or username. When a user enters the username of an already-linked account, Login redirects to the linked provider and falls back to local authentication if the provider login fails. [Account linking](https://zitadel.com/docs/concepts/features/account-linking)

### Passkey enrollment domain

Configure the custom authentication domain before enrolling users in passkeys, because enrollment binds the credential to the authentication domain. [Passkey guide](https://zitadel.com/docs/guides/integrate/login-ui/passkey)

## Consistency, updates, and audit history

### Rolling updates

Keep the old version serving while the new version starts and applies any required database schema changes. Route traffic to the new version once it passes readiness. [Deployment architecture](https://zitadel.com/docs/concepts/architecture/solution#zero-downtime-updates)

Release context: `2026-11-zitadel-zitadel-release-notes`.

v4.20.7 writes projection cursors to both the old and new locations so replicas running different versions can track projection progress during a rolling upgrade. [Rolling-upgrade change](https://github.com/zitadel/zitadel/issues/12913)

### Projection-backed reads

List and search results can lag after a write. Many get-by-ID requests check the event store for newer changes to the requested resource. [Software architecture](https://zitadel.com/docs/concepts/architecture/software#query-handler)

### Projection diagnostics

Use `projections.current_sequences` to check per-instance projection progress and `projections.failed_events` to investigate events that could not be applied. Once the retry limit is reached, the projection records the failure and continues with subsequent events. [Projection tables](https://zitadel.com/docs/concepts/eventstore/implementation#projections)

Release context: `2025-09`.

v3.4.2 and v4.2.1 update the failed-event records when a projection reducer encounters an error, making the failure visible in projection diagnostics. [Release change](https://github.com/zitadel/zitadel/issues/10726)

### Audit event access

Instance administrators can filter instance-wide audit events under **Default Settings → Events** or at `/ui/console/events`. Use a service account with access to the Admin Event API to pull the same event history into an external audit system. [Event API guide](https://zitadel.com/docs/guides/integrate/zitadel-apis/event-api)

## Instances, delegation, and self-service

### Virtual instances

A fresh self-hosted installation creates one instance. Use the System API to add virtual instances with isolated data and independent instance defaults on the same deployment. [System API](https://zitadel.com/docs/reference/api/system)

### External user role assignments

Use `AuthorizationService.CreateAuthorization` to assign a project role to an individual in another organization within the same instance. The inviting organization manages the role assignment, and the user keeps their existing account. [CreateAuthorization API](https://zitadel.com/docs/reference/api/authorization/zitadel.authorization.v2.AuthorizationService.CreateAuthorization)

### Self-service profile

Send signed-in users to `/ui/console/users/me` on the instance domain to edit profile and contact details or manage passkeys and second factors. [Self-service profile](https://zitadel.com/docs/concepts/features/selfservice#profile)

### Delegated administrator roles

Use `ORG_USER_MANAGER` for organization-level assignment of user authorizations and `PROJECT_OWNER` for managing a project's setup and applications. An `ORG_OWNER` can also configure identity providers, security policy, and branding for their own organization. [Administrator roles](https://zitadel.com/docs/guides/manage/console/administrators#roles)

### Self-deletion and self-management permissions

Release context: `4.0.0`.

Users can delete their own accounts. [Release change](https://github.com/zitadel/zitadel/issues/9828)

Release context: `2025-09`.

v4.3.0 corrects how user self-management applies to metadata operations and account deletion. [Release change](https://github.com/zitadel/zitadel/issues/10666)
