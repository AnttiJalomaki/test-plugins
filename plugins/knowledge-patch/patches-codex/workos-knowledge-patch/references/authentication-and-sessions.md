# Authentication and Sessions

SDK release numbers in this reference refer to the WorkOS Node SDK.

## PKCE and authorization URL options

### PKCE for Node public clients

Initialize with only a client ID in a browser, mobile app, or CLI. Open the returned `url` for sign-in and keep `codeVerifier` in secure on-device storage until the callback, including across app restarts.

```ts
import { WorkOS } from '@workos-inc/node';

const clientId = 'client_...';
const sdk = new WorkOS({ clientId });

function beginSignIn() {
  return sdk.userManagement.getAuthorizationUrlWithPKCE({
    provider: 'authkit',
    redirectUri: 'myapp://callback',
    clientId,
  });
}

function exchangeCode(code: string, codeVerifier: string) {
  return sdk.userManagement.authenticateWithCode({ clientId, code, codeVerifier });
}
```

### PKCE for Node confidential clients

Use the same flow with `new WorkOS('sk_...')` on the server. When `authenticateWithCode()` receives `codeVerifier`, it sends both `client_secret` and `code_verifier`.

### User Management authorization URL options (since 10.10.0)

User Management's `getAuthorizationUrl()` supports the `max_age` parameter and accepts `invitationToken` in its options.

### Agent claim nonce in authorization URLs

From v8.9.0, forward the claim nonce as `sdk.userManagement.getAuthorizationUrl({ ...options, claimNonce })`, where `options` contains the rest of the authorization URL settings.

### Signals IDs in User Management (since 10.10.0)

User Management APIs accept `signalsId`.

## Session cookies and token validation

### User access tokens in session cookies

From v12.2.0, session-cookie authentication requires a user access token. [Release change](https://github.com/workos/workos-node/issues/1753)

### CookieSession root import

From v8.8.0, import `CookieSession` directly from `@workos-inc/node`.

### Cookie-session refresh failures (since 10.10.0)

`CookieSession.refresh()` distinguishes transient failures from terminal ones, so callers can decide whether to retry the refresh.

### Refreshed user and impersonator

From v10.14.0, a successful `CookieSession.refresh()` returns the refreshed `user` and `impersonator`. Use those values to update the application session. [Release change](https://github.com/workos/workos-node/issues/1708)

### Session token issuer validation

From v10.14.0, set the optional `issuer` in the session token validation options to require tokens from that issuer. [Release change](https://github.com/workos/workos-node/issues/1694)

### Access token verification

v12.0.0 exposes `verifyAccessToken()` on the User Management module for verifying access tokens. [Release change](https://github.com/workos/workos-node/issues/1733)

### JWT algorithm allowlist

From v12.4.1, JWT verification rejects algorithms outside the SDK's explicit allowlist. [Release change](https://github.com/workos/workos-node/issues/1775)

### Logout URLs for expired sessions

Starting in v12.3.0, `getLogoutUrl()` can build a logout URL after the session's access token expires. [Release change](https://github.com/workos/workos-node/issues/1756)

## Authentication data and error handling

### Optional TOTP data on listed authentication factors (since 10.10.0)

`totp` is optional on `AuthenticationFactor` values returned by list operations. Check that the field is present before reading its contents.

### Authentication method in action contexts (since 10.10.0)

Action handlers can read the authentication method from the action context.

### Profile, user, and action names

The Profile, User, and Actions interfaces expose a `name` field from v10.1.0.

### Authentication error typing

v9 types server and authentication errors. Use v9.1.1 or later for typed `AuthenticationErrorData` payloads and coverage of all its variants by `isAuthenticationErrorData`.

### GitHub identity provider value

From v9.0.0, compare the deserialized GitHub identity provider value to `GitHubOAuth`. The SDK normalizes the earlier spelling `GithubOAuth`.

## User and session lifecycle

### Session administration

Use the Sessions API to list active sessions or revoke a session by ID.

### Organization context on token refresh

AuthKit token refresh remembers the most recently used organization.

### User email changes

Change a user's email through the API or Dashboard. AuthKit also syncs email changes from the user's social sign-in provider.

### Password history

Enable password history to reject up to 10 of a user's previously used passwords.

### Invitation role

From v9.1.0, the invitation schema supports `role_slug` for specifying a role on an invitation. [Schema change](https://github.com/workos/workos-node/issues/1567)

### Invitation lifecycle events

Two additional invitation events support tracking the state of pending invitations.

### Authorized application endpoints

User Management exposes endpoints for a user's authorized applications starting in v12.3.0. [Release change](https://github.com/workos/workos-node/issues/1755)

## Sign-in providers and application configuration

### Built-in sign-in providers

AuthKit supports Intuit and Vercel as built-in sign-in providers. It also supports signing users in to your application through the Vercel Marketplace.

### Sign in with Slack in AuthKit

AuthKit supports Slack as a sign-in provider, so your app can offer a Sign in with Slack button. [Slack sign-in guide](https://workos.com/blog/how-to-add-sign-in-with-slack-to-your-app-using-workos)

### Multiple applications

Manage identity and users across multiple applications in the same AuthKit setup.

### Dashboard OAuth scopes

Configure custom OAuth scopes in the Dashboard.

### Production redirect URI wildcards

Production environments support wildcards in redirect URI patterns.

Source batches: `api-and-sdk-contracts`, `10.10.0`, `node-sdk-releases`, `2026-11-workos-workos-node-release-notes`, `2026-09-workos-workos-node-release-notes`, `2026-10-workos-workos-node-release-notes`, `product-changelog`, `engineering-and-product-blog`.
