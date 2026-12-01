# Authentication and Sessions

## Authorization URLs and authentication context

### User Management authorization URL options (10.10.0)

User Management's `getAuthorizationUrl()` supports the `max_age` parameter and accepts `invitationToken` in its options.

### Agent claim nonce in authorization URLs

From v8.9.0, forward the claim nonce as `sdk.userManagement.getAuthorizationUrl({ ...options, claimNonce })`, where `options` contains the rest of the authorization URL settings.

### Authentication method in action contexts (10.10.0)

Action handlers can read the authentication method from the action context.

### Optional TOTP data on listed authentication factors (10.10.0)

`totp` is optional on `AuthenticationFactor` values returned by list operations. Check that the field is present before reading its contents.

### Signals IDs in User Management (10.10.0)

User Management APIs accept `signalsId`.

### Production redirect URI wildcards

Production environments support wildcards in redirect URI patterns.

### Dashboard OAuth scopes

Configure custom OAuth scopes in the Dashboard.

## Session cookies, refresh, and logout

### CookieSession root import

From v8.8.0, import `CookieSession` directly from `@workos-inc/node`.

### Cookie-session refresh failures (10.10.0)

`CookieSession.refresh()` distinguishes transient failures from terminal ones, so callers can decide whether to retry the refresh.

### Refreshed user and impersonator

From v10.14.0, a successful `CookieSession.refresh()` returns the refreshed `user` and `impersonator`. Use those values to update the application session. [Release change](https://github.com/workos/workos-node/issues/1708) [^sdk-sep]

### User access tokens in session cookies

From v12.2.0, session-cookie authentication requires a user access token. [Release change](https://github.com/workos/workos-node/issues/1753) [^sdk-nov]

### Logout URLs for expired sessions

Starting in v12.3.0, `getLogoutUrl()` can build a logout URL after the session's access token expires. [Release change](https://github.com/workos/workos-node/issues/1756) [^sdk-nov]

### Organization context on token refresh

AuthKit token refresh remembers the most recently used organization.

### Session administration

Use the Sessions API to list active sessions or revoke a session by ID.

## Token verification

### Session token issuer validation

From v10.14.0, set the optional `issuer` in the session token validation options to require tokens from that issuer. [Release change](https://github.com/workos/workos-node/issues/1694) [^sdk-sep]

### Access token verification

v12.0.0 exposes `verifyAccessToken()` on the User Management module for verifying access tokens. [Release change](https://github.com/workos/workos-node/issues/1733) [^sdk-oct]

### JWT algorithm allowlist

From v12.4.1, JWT verification rejects algorithms outside the SDK's explicit allowlist. [Release change](https://github.com/workos/workos-node/issues/1775) [^sdk-nov]

## Sign-in providers and user lifecycle

### Built-in sign-in providers

AuthKit supports Intuit and Vercel as built-in sign-in providers. It also supports signing users in to your application through the Vercel Marketplace.

### Sign in with Slack in AuthKit

AuthKit supports Slack as a sign-in provider, so your app can offer a Sign in with Slack button. [Slack sign-in guide](https://workos.com/blog/how-to-add-sign-in-with-slack-to-your-app-using-workos)

### GitHub identity provider value

From v9.0.0, compare the deserialized GitHub identity provider value to `GitHubOAuth`. The SDK normalizes the earlier spelling `GithubOAuth`.

### User email changes

Change a user's email through the API or Dashboard. AuthKit also syncs email changes from the user's social sign-in provider.

### Password history

Enable password history to reject up to 10 of a user's previously used passwords.

### Multiple applications

Manage identity and users across multiple applications in the same AuthKit setup.

### Authorized application endpoints

User Management exposes endpoints for a user's authorized applications starting in v12.3.0. [Release change](https://github.com/workos/workos-node/issues/1755) [^sdk-nov]

### Invitation role

From v9.1.0, the invitation schema supports `role_slug` for specifying a role on an invitation. [Schema change](https://github.com/workos/workos-node/issues/1567)

### Invitation lifecycle events

Two additional invitation events support tracking the state of pending invitations.

## Radar integration and controls

### Radar and headless AuthKit

The SDK adds Radar in v10.0.0. Headless AuthKit methods add Radar fields in v10.1.0, followed by challenge completion and error handling in v10.2.0.

### Radar signup and traffic controls

Radar can block sign-ups from disposable email services and challenge suspicious sign-ups by SMS. It can also block traffic by country or region.

[^sdk-sep]: Source batch `2026-09-workos-workos-node-release-notes`.

[^sdk-oct]: Source batch `2026-10-workos-workos-node-release-notes`.

[^sdk-nov]: Source batch `2026-11-workos-workos-node-release-notes`.
