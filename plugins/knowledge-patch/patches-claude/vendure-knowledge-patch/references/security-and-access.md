# Security and access

## Authentication and account changes

### Production superadmin password

*Source: `official-changelog-2025-current`.*

Version 3.7.0 refuses to start in production with the default superadmin password. Set a non-default password before upgrading.

### External account linking

*Source: `official-changelog-2025-current`.*

From 3.7.0, a custom `AuthenticationStrategy` must return `verified: true` for provider-verified emails to link an external login to an existing account.

### Native login timing protection

*Source: `official-changelog-2025-current`; `2026-09-vendure-core-release-notes`.*

Version 3.5.3 fixes timing-based account enumeration in `NativeAuthenticationStrategy`.

In 3.7.3, native login timing protection also covers existing accounts without a native password.

### Password validation and verification tokens

*Source: `official-changelog-2025-current`.*

The password validation strategy supports `maxLength` and applies a default maximum from 3.2.4. Version 3.2.0 adds a strategy for customizing verification tokens.

### Native passwords for external customer accounts

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

For an existing external-auth customer without a native password, `registerCustomerAccount` emails a verification token regardless of `authOptions.requireVerification`, and `verifyCustomerAccount` sets the password using that token. Registration ignores supplied `firstName`, `lastName`, `phoneNumber`, and custom fields whenever a `User` already exists for the email address.

### Empty authentication inputs

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

`authenticate` returns `InvalidCredentialsError` when the input is empty or a strategy's data is `null`.

### Customer email conflicts

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

A customer email change returns `EmailAddressConflictError` if another customer already owns the address, including a guest customer without a `User`.

## API keys and row-level access

### API keys and row-level access

*Source: `official-changelog-2025-current`.*

Version 3.6.0 adds API keys with a management page in the Dashboard and adds `EntityAccessControlStrategy` for row-level access rules. In 3.7.2, an API-key session resolves its `Administrator` through the key owner.

### Delegated API key management

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, `createApiKey`, `updateApiKey`, `rotateApiKey`, and `deleteApiKeys` require the caller to hold every permission granted by the key's roles. Keys outside that scope are omitted from lists and return a not-found result on lookup.

### API key service export

*Source: `2026-10-vendure-core-release-notes`.*

In 3.7.4, plugins can import `ApiKeyService` from `@vendure/core`.

## Channel and administrator authorization

### Authorization fixes in 3.7.2

*Source: `official-changelog-2025-current`.*

Upgrade to 3.7.2 for fixes to authorization on `adjustDraftOrderLine` and administrator password resets through `updateAdministrator`. The update also scopes promotion and facet value deletion and asset and stock location updates to the active channel.

### Active-channel checks in the Admin API

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The Admin API rejects targets outside the active channel for `duplicateEntity`, assignment to and removal from channels, `updateChannel`, `deleteChannel`, `createProductOption`, and order payment, refund, fulfillment, and customer-note operations. `deleteProductVariant` and `deleteProductVariants` throw `EntityNotFoundError` for unknown IDs or variants outside the active channel.

### Promotion channel permissions

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Assigning or removing a promotion requires permission on the channel. The default channel retains the promotion when removal is requested.

### Administrator query visibility

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

The `administrators` and `administrator` queries return only staff whose roles the caller has authority over.

### Customer channel assignment

*Source: `official-changelog-2025-current`.*

Use `CustomerChannelAssignmentStrategy` in 3.7.0 to control automatic assignment of customers to channels.

### Roles on programmatically created channels

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

`ChannelService.create()` assigns the SuperAdmin and Customer roles to the new channel.

## Request security and error responses

### Trusted reverse proxies

*Source: `official-changelog-2025-current`.*

From 3.4.0, set `apiOptions.trustProxy` to match the trusted proxies in the deployment.

### CORS and Apollo CSRF protection

*Source: `2026-09-vendure-core-release-notes` (3.7.3).*

Startup now warns about the default CORS configuration that reflects origins with credentials. Set an explicit production allowlist in `apiOptions.cors.origin`, or configure `CORS_ORIGINS` in a newly scaffolded project.

Set `apiOptions.csrfPrevention` to `true` to enable Apollo CSRF protection on both APIs. The option defaults to `false`.

```ts
const apiOptions = {
  cors: { origin: ['https://shop.example.com', 'https://admin.example.com'], credentials: true },
  csrfPrevention: true,
}
```

With CSRF protection enabled, send `Apollo-Require-Preflight: true` on GET queries and file uploads, including from custom clients using `apollo-upload-client`. The packaged Admin UI, Dashboard, and test clients already send the header.

### GraphQL error responses

*Source: `2026-10-vendure-core-release-notes`.*

In 3.8.1, GraphQL error responses omit stack traces in every environment. The `adminApiDebug` and `shopApiDebug` options have been deprecated no-ops since 3.8.0.

## Stored jobs and response redaction

### Session tokens and redacted job data

*Source: `2026-09-vendure-core-release-notes`; `2026-10-vendure-core-release-notes`.*

In 3.7.3, the Admin API redacts session tokens from job responses, and `RequestContext.serialize()` still persists them. After upgrading, purge settled job data and consider invalidating existing administrator sessions.

In 3.8.1, Admin API job queries return redacted copies in `Job.data`, `Job.result`, and `Job.error`, with credential values and email template variables shown as `[redacted]` and email attachments reduced to `filename` and `contentType`. The telemetry plugin's `job.data` span attribute contains only the job-data key names. [Post-upgrade advisory](https://github.com/vendurehq/vendure/security/advisories/GHSA-hxvp-ff3g-qcj7)

## Other security fixes

### Security fixes in 3.6.x

*Source: `official-changelog-2025-current`.*

Version 3.6.2 fixes SQL injection in language selection, and 3.6.4 hardens `DefaultAssetImportStrategy` against server-side request forgery. Version 3.6.5 fixes Admin Dashboard XSS, denial of service in SQLite list filtering, and data exposure in Shop API list queries.
