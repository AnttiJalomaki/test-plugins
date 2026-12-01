# Migration Guides

[Return to the skill index](../SKILL.md).

## Organization and API-key schema migrations

### Multi-team membership migration (1.3.0)

Organization members can belong to multiple teams. Migrate existing `member.teamId` associations to the new `teamMembers` table before dropping the column. Use `maximumMembersPerTeam` to cap membership in each team.

### API-key package and schema migration (1.5-guide)

Import `apiKey` from `@better-auth/api-key` and `apiKeyClient` from `@better-auth/api-key/client`. Migrate the `ApiKey` table by renaming `userId` to `referenceId` and adding `configId` with default `"default"`. SDK results expose `referenceId`, `references` (`"user"` or `"organization"`), and `configId`. The first argument to `permissions.defaultPermissions` is now `referenceId`. Server calls to `updateApiKey` must include `userId` or request headers.

## Database adapter and ID migrations

### Database ID generation (1.4.0)

Move `advanced.generateId` to `advanced.database.generateId`. Replace `advanced.database.useNumberId` with `advanced.database.generateId: "serial"`. Use `advanced.database.generateId: "uuid"` for UUID primary keys.

### Custom adapter factory migration (1.5.0)

Replace `createAdapter` with `createAdapterFactory` when upgrading a custom database adapter to 1.5.

### Restored account identity and schema (2026-09-better-auth-release-notes)

As of 1.7.3, accounts are keyed by `(providerId, accountId)`, and upgrades from 1.6 can reuse the existing account schema. If you applied the issuer schema from 1.7.0–1.7.2, follow the cleanup steps without backfilling account data. [Account schema upgrade guide](https://better-auth.com/docs/guides/1-7-upgrade-guide#account-identity-keeps-the-provider-key)

## Core API, type, and callback migrations

### Email change verification (1.4.0)

Replace `user.changeEmail.sendChangeEmailVerification` with `emailVerification.sendVerificationEmail` for verifying the new address. To require approval from the current address first, set `user.changeEmail.enabled: true` and provide `user.changeEmail.sendChangeEmailConfirmation`.

```ts
changeEmail: {
  enabled: true,
  sendChangeEmailConfirmation: async ({ user, newEmail, url }) => {
    await sendEmail({
      to: user.email,
      subject: "Approve email change",
      text: `Approve the change to ${newEmail}: ${url}`,
    })
  },
}
```

### Password reset request (1.4.0)

Replace `authClient.forgotPassword` with `authClient.requestPasswordReset`.

### Account info requests (1.4.0)

Use `GET /account-info`. Pass endpoint parameters via `auth.api.accountInfo({ query })` in server calls.

### Plugin callback context (1.4.0)

The callbacks below now receive `ctx` where they previously received `request`. Access the request through `ctx.request`.

- Email OTP — `sendVerificationOTP`, `generateOTP`
- Magic Link — `sendMagicLink`
- Phone Number — `sendOTP`, `sendPasswordResetOTP`, `callbackOnVerification`
- Organization — `teams.defaultTeam.customCreateDefaultTeam`, `teams.maximumTeams`

### OIDC redirect URL migration (1.4.0)

Rename the OIDC plugin's `redirectURLs` field to `redirectUrls` in code and migrate the database field.

### Removed APIs and moved imports (1.5-guide)

- Replace `/forget-password/email-otp` with the standard password reset flow.
- Import `testAdapter` and `createTestSuite` from `@better-auth/test-utils/adapter` in place of `better-auth/adapters/test`.
- Import `getMigrations` from `better-auth/db/migration` and Redis secondary storage from `@better-auth/redis-storage`.
- Replace the `@better-auth/core/utils` barrel with `@better-auth/core/utils/id` for `generateId`, `@better-auth/core/utils/json` for `safeJSONParse`, and `@better-auth/core/utils/error-codes` for `defineErrorCodes`.
- Replace `Adapter` and `TransactionAdapter` with `DBAdapter` and `DBTransactionAdapter`. Replace client `Store`, `AtomListener`, and `ClientOptions` with `ClientStore`, `ClientAtomListener`, and `BetterAuthClientOptions`.
- Import `LiteralUnion` and `DeepPartial` from `@better-auth/core`. Replace `onEmailVerification` with `afterEmailVerification`.
- Replace `InferUser` and `InferSession` with the generic `User` and `Session` types from `better-auth`. For example, use `User<typeof auth.$options["user"], typeof auth.$options["plugins"]>`.

## Package and framework imports

### Passkey plugin package (1.4.0)

Install `@better-auth/passkey` and switch your passkey imports to the standalone package.

### TanStack Start cookies (1.4.0)

Replace `reactStartCookies()` from `better-auth/react-start` with `tanstackStartCookies()` from `better-auth/tanstack-start`.

## OAuth, OIDC, and MCP migrations

### Legacy OIDC Provider deprecation

The legacy OIDC Provider plugin is deprecated in 1.6 and scheduled for removal in the next minor release.

### MCP authorization package migration

The 1.7 release candidate changes the package used for MCP authorization. Check the migration requirements when upgrading an integration that uses the bundled plugin. [1.7 RC release notes](https://better-auth.com/blog/1-7-rc)

### OAuth state option placement

Configure `storeStateStrategy` and `skipStateCookieCheck` under `account`. Move either option there when migrating an older configuration that put it under `advanced`.

### Migration from the legacy OIDC provider

Supply a `consentPage` in place of `getConsentHTML` and convert `defaultScope` to the `clientRegistrationDefaultScopes` array. Migrate `oauthApplication` to `oauthClient` with `redirectUris` and the `public` flag, and transform legacy plaintext secrets to unpadded Base64url-encoded SHA-256 digests for the default storage mode.

### Preserving tokens during OIDC migration

Move legacy access and refresh tokens into separate `oauthAccessToken` and `oauthRefreshToken` tables, with hashed `token` values and access records pointing to their refresh records through `refreshId`. Users sign in again if the legacy tokens are discarded.

### Migration from the bundled MCP provider

Move authorize, token, and register calls from `/mcp/` to `/oauth2/` and replace `/mcp/get-session` with `/oauth2/introspect`. A separate resource server can use `oauthProviderResourceClient` from `@better-auth/oauth-provider/resource-client` and mount its protected-resource metadata at `/.well-known/oauth-protected-resource/<resource-path>`.

### OAuth Proxy upgrades (2026-09-better-auth-release-notes)

The legacy `/oauth-proxy-callback` endpoint was deprecated in 1.7.3 and is slated for removal in the next minor release. Upgrade every OAuth Proxy participant together when deploying 1.7.7. [OAuth Proxy upgrade guide](https://www.better-auth.com/docs/plugins/oauth-proxy#upgrading-existing-deployments)

### Provider client IDs required for ID-token sign-in (2026-10-better-auth-release-notes)

Before upgrading to 1.7.12, configure the provider's `clientId` with the IDs of all apps that use ID-token sign-in. The provider needs these IDs to verify the audience. OIDC SSO also requires a configured client ID and ID tokens with both `exp` and `iat`. [Social sign-in requirements](https://github.com/better-auth/better-auth/pull/11931) · [OIDC SSO requirements](https://github.com/better-auth/better-auth/pull/11935)

### Cloudflare OAuth token endpoint authentication (2026-10-better-auth-release-notes)

In 1.7.13, move the value of the Cloudflare provider's `tokenEndpointAuthMethod` into `tokenEndpointAuth: { method }`. The old option is deprecated and continues to work. [Cloudflare provider options](https://github.com/better-auth/better-auth/pull/11997)
