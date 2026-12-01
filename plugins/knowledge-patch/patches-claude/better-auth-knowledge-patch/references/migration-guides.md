# Migration Guides

## Configuration, callbacks, and imports

### Database ID generation

_Source: `1.4.0`._

Move `advanced.generateId` to `advanced.database.generateId`. Replace `advanced.database.useNumberId` with `advanced.database.generateId: "serial"`. Use `advanced.database.generateId: "uuid"` for UUID primary keys.

### Email change verification

_Source: `1.4.0`._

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

### Password reset request

_Source: `1.4.0`._

Replace `authClient.forgotPassword` with `authClient.requestPasswordReset`.

### Account info requests

_Source: `1.4.0`._

Use `GET /account-info`. Pass endpoint parameters via `auth.api.accountInfo({ query })` in server calls.

### Plugin callback context

_Source: `1.4.0`._

The callbacks below now receive `ctx` where they previously received `request`. Access the request through `ctx.request`.

- Email OTP — `sendVerificationOTP`, `generateOTP`
- Magic Link — `sendMagicLink`
- Phone Number — `sendOTP`, `sendPasswordResetOTP`, `callbackOnVerification`
- Organization — `teams.defaultTeam.customCreateDefaultTeam`, `teams.maximumTeams`

### Removed APIs and moved imports

_Source: `1.5-guide`._

- Replace `/forget-password/email-otp` with the standard password reset flow.
- Import `testAdapter` and `createTestSuite` from `@better-auth/test-utils/adapter` in place of `better-auth/adapters/test`.
- Import `getMigrations` from `better-auth/db/migration` and Redis secondary storage from `@better-auth/redis-storage`.
- Replace the `@better-auth/core/utils` barrel with `@better-auth/core/utils/id` for `generateId`, `@better-auth/core/utils/json` for `safeJSONParse`, and `@better-auth/core/utils/error-codes` for `defineErrorCodes`.
- Replace `Adapter` and `TransactionAdapter` with `DBAdapter` and `DBTransactionAdapter`. Replace client `Store`, `AtomListener`, and `ClientOptions` with `ClientStore`, `ClientAtomListener`, and `BetterAuthClientOptions`.
- Import `LiteralUnion` and `DeepPartial` from `@better-auth/core`. Replace `onEmailVerification` with `afterEmailVerification`.
- Replace `InferUser` and `InferSession` with the generic `User` and `Session` types from `better-auth`. For example, use `User<typeof auth.$options["user"], typeof auth.$options["plugins"]>`.

### Custom adapter factory migration

_Source: `1.5.0`._

Replace `createAdapter` with `createAdapterFactory` when upgrading a custom database adapter to 1.5.

### OAuth state option placement

Configure `storeStateStrategy` and `skipStateCookieCheck` under `account`. Move either option there when migrating an older configuration that put it under `advanced`.

## API key package and schema

### API-key package and schema migration

_Source: `1.5-guide`._

Import `apiKey` from `@better-auth/api-key` and `apiKeyClient` from `@better-auth/api-key/client`. Migrate the `ApiKey` table by renaming `userId` to `referenceId` and adding `configId` with default `"default"`. SDK results expose `referenceId`, `references` (`"user"` or `"organization"`), and `configId`. The first argument to `permissions.defaultPermissions` is now `referenceId`. Server calls to `updateApiKey` must include `userId` or request headers.

## Legacy OIDC Provider and bundled MCP

### Legacy OIDC Provider deprecation

The legacy OIDC Provider plugin is deprecated in 1.6 and scheduled for removal in the next minor release.

### OIDC redirect URL migration

_Source: `1.4.0`._

Rename the OIDC plugin's `redirectURLs` field to `redirectUrls` in code and migrate the database field.

### Migration from the legacy OIDC provider

Supply a `consentPage` in place of `getConsentHTML` and convert `defaultScope` to the `clientRegistrationDefaultScopes` array. Migrate `oauthApplication` to `oauthClient` with `redirectUris` and the `public` flag, and transform legacy plaintext secrets to unpadded Base64url-encoded SHA-256 digests for the default storage mode.

### Preserving tokens during OIDC migration

Move legacy access and refresh tokens into separate `oauthAccessToken` and `oauthRefreshToken` tables, with hashed `token` values and access records pointing to their refresh records through `refreshId`. Users sign in again if the legacy tokens are discarded.

### MCP authorization package migration

The 1.7 release candidate changes the package used for MCP authorization. Check the migration requirements when upgrading an integration that uses the bundled plugin. [1.7 RC release notes](https://better-auth.com/blog/1-7-rc)

### Migration from the bundled MCP provider

Move authorize, token, and register calls from `/mcp/` to `/oauth2/` and replace `/mcp/get-session` with `/oauth2/introspect`. A separate resource server can use `oauthProviderResourceClient` from `@better-auth/oauth-provider/resource-client` and mount its protected-resource metadata at `/.well-known/oauth-protected-resource/<resource-path>`.

## Account identity schema

### Restored account identity and schema

_Source: `2026-09-better-auth-release-notes`._

As of 1.7.3, accounts are keyed by `(providerId, accountId)`, and upgrades from 1.6 can reuse the existing account schema. If you applied the issuer schema from 1.7.0–1.7.2, follow the cleanup steps without backfilling account data. [Account schema upgrade guide](https://better-auth.com/docs/guides/1-7-upgrade-guide#account-identity-keeps-the-provider-key)
