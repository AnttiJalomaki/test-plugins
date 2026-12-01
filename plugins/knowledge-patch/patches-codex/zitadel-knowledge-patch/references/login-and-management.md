# Login and management

## Login selection, deployment, and credentials

### Login V2 selection

An instance-wide `loginV2` flag enables Login V2 for every application and takes precedence over the application's **Use new login UI** checkbox. With the instance flag disabled, enable the checkbox per application and leave the custom base URL empty for `/ui/v2/login` or supply the deployed Login UI's full base URL.

### Custom Login domain and credentials

Register the HTTPS Login hostname as an instance Trusted Domain and have its OIDC proxy set `x-zitadel-public-host` to the Login hostname and `x-zitadel-instance-host` to the backend instance hostname. The Login app accepts the instance URL without a trailing slash in `ZITADEL_API_URL` and an `IAM_LOGIN_CLIENT` service account's PAT in `ZITADEL_SERVICE_USER_TOKEN`.

### Login app verification settings

Set `EMAIL_VERIFICATION=true` to require a verified address at sign-in. Login leaves codes unsubmitted on page load by default so link scanners cannot consume them during prefetching, and `NEXT_PUBLIC_AUTO_SUBMIT_CODE=true` enables automatic submission.

### Login V2 default

*Source batch: `4.0.0`.*

Login V2 uses the Session API and is the default experience for new customers in 4.0.0. [Release notes](https://github.com/zitadel/zitadel/releases/tag/v4.0.0)

### Bootstrap Login permission

*Source batch: `4.0.0`.*

The initial admin personal access token has `IAM_LOGIN_CLIENT` permissions and can serve as a Login client credential. [Release change](https://github.com/zitadel/zitadel/issues/10143)

### Login V2 URLs

*Source batch: `2025-09`.*

v4.1.0 adds configuration for default URL templates and makes the Login V2 feature's base URI configurable as a string. In v4.2.0, the Console exposes the Login V2 URL for identity-provider integrations. [URL templates](https://github.com/zitadel/zitadel/issues/10416) · [Base URI](https://github.com/zitadel/zitadel/issues/10533) · [Console URL](https://github.com/zitadel/zitadel/issues/10583)

### Login behind reverse proxies

*Source batch: `2025-09`.*

v4.3.0 corrects how Login resolves its public host when served behind a reverse proxy. [Release change](https://github.com/zitadel/zitadel/issues/10770)

### Dual-stack Login listener

*Source batch: `2025-10`.*

The Login UI serves traffic over both IPv4 and IPv6 starting in v4.4.0. [Release change](https://github.com/zitadel/zitadel/issues/10554)

### Login service credentials from a file

*Source batch: `2026-03`.*

Starting in v4.12.0, set `LOGIN_SERVICE_KEY_FILE` to the path of a service key file to authenticate the Login service. [Service key configuration](https://github.com/zitadel/zitadel/issues/11572)

```sh
export LOGIN_SERVICE_KEY_FILE=/run/secrets/login-service-key
```

### Login TLS and certificate trust

*Source batch: `2026-03`.*

v4.12.0 adds optional TLS termination in the Login service and uses the OpenSSL CA store to validate TLS certificates. [TLS termination](https://github.com/zitadel/zitadel/issues/11663) · [CA store](https://github.com/zitadel/zitadel/issues/11562)

### Multi-domain Login redirects

*Source batch: `2026-03`.*

v4.12.0 adds redirect configuration options for multi-domain Login deployments. [Redirect configuration](https://github.com/zitadel/zitadel/issues/11527)

### Login readiness probe

*Source batch: `2026-03`.*

v4.13.0 exposes a dedicated readiness endpoint for the Login service. [Readiness endpoint](https://github.com/zitadel/zitadel/issues/11828)

### Login service key format

*Source batch: `2026-04`.*

In v4.14.0, Login service authentication accepts PKCS #1 RSA private keys. [Key format support](https://github.com/zitadel/zitadel/issues/11888)

### Login CA directory

*Source batch: `2026-04`.*

In v4.14.0, Login loads certificates from `SSL_CERT_DIR` under ordinary filenames, so operators can mount CA files there without generating OpenSSL hash names. [Certificate loading](https://github.com/zitadel/zitadel/issues/12029)

### Initial API connection at Login startup

*Source batch: `2026-04`.*

v4.14.0 adds `ZITADEL_API_AWAITINITIALCONN` to make Login wait for its initial API connection during startup. [Startup setting](https://github.com/zitadel/zitadel/issues/12032)

```sh
export ZITADEL_API_AWAITINITIALCONN=true
```

### Login API credential verification

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.18.0, Login verifies its API credentials at startup. Diagnose credential verification failures during startup. [Credential verification change](https://github.com/zitadel/zitadel/issues/12742)

## Session cookies and custom Login builds

### Login V2 session-cookie signing

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.19.2, set `ZITADEL_SESSION_COOKIE_SECRET` on every Login V2 replica to the same secret of at least 32 characters. Shorter values leave Login unready. For Docker Compose, set `LOGIN_SESSION_COOKIE_SECRET`, and use a comma-separated list of secrets to rotate without signing users out. [Login V2 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

Generate the secret once and distribute the resulting value to every replica.

```sh
export ZITADEL_SESSION_COOKIE_SECRET="$(openssl rand -base64 32)"
```

When the secret is unset, Login derives the signing key from its API credential and logs a startup deprecation warning. Rotating that credential then signs users out of the Login UI. The upgrade discards old unsigned cookies, so users must sign back in to the Login UI, potentially more than once during a rolling deployment. [Login V2 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

### Login V2 verification and enrollment proofs

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.19.5 extends `ZITADEL_SESSION_COOKIE_SECRET` signing to email and invite verification, passkey registration, and identity-provider linking. Replace any example value such as `SessionCookieSecretNeedsAtLeast32Chars` with a random secret, and expect users to repeat any of these steps that were in progress during the upgrade. [v4.19.5 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.5)

### Login V2 device-code proof

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.20.0 also signs the device-code check with `ZITADEL_SESSION_COOKIE_SECRET`. Users in the middle of device authorization during the upgrade must enter the user code again. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

### Login V2 session-cookie recovery

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

v4.20.1 keeps the sessions cookie within the browser's size limit, and v4.20.2 treats a rejected cookie token as an absent session. Starting in v4.20.7, Login explains why a session could not be resolved and offers to restart sign-in. [Cookie size](https://github.com/zitadel/zitadel/issues/12995) · [Rejected tokens](https://github.com/zitadel/zitadel/issues/13037) · [Session recovery](https://github.com/zitadel/zitadel/issues/13080)

### Server Action allowlist in custom Login V2 builds

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

For v4.20.3 custom builds, update imports for modules moved to `src/lib/server/` and `src/lib/actions/`. List Server Actions in `checks/server-actions.allowlist.json` to pass the build check. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Login compatibility with older Safari and iOS

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

v4.20.4 restores Login support for Safari and iOS versions earlier than 16.4. [Compatibility fix](https://github.com/zitadel/zitadel/issues/13074)

## Proxy headers and backend connections

### Login header forwarding

*Source batch: `2025-12`.*

Starting in v4.7.1, Login resolves the host header consistently and forwards request headers when calling backend APIs. [Header forwarding change](https://github.com/zitadel/zitadel/commit/4c879b47334e01d4fcab921ac1b44eda39acdb96)

### Empty custom Login headers

*Source batch: `2026-01`.*

Starting in v4.9.0, Login removes custom request headers whose configured value is empty. [Header handling change](https://github.com/zitadel/zitadel/issues/11263)

### Custom headers in the Login proxy

*Source batch: `2026-06`.*

In v4.15.1, the Login proxy applies custom request headers configured through the environment to proxied requests. [Header forwarding fix](https://github.com/zitadel/zitadel/issues/12144)

### Login gRPC connection retries

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.3, Login retries gRPC calls that fail to connect with `UNAVAILABLE`. [Retry behavior](https://github.com/zitadel/zitadel/issues/13063)

## Session checks and protocol completion

### Custom login request lookup

For a custom Login UI, use `SessionService.CreateSession` and session updates to check credentials in stages. Read the protocol request with `OIDCService.GetAuthRequest` or `SAMLService.GetSAMLRequest`.

### Session checks and token lifecycle

In `POST /v2/sessions`, identify the user with `{"checks":{"user":{"loginName":"alex@example.com"}}}` or substitute `userId` for `loginName`. Check the password with `{"checks":{"password":{"password":"<password>"}}}` in `PATCH /v2/sessions/{sessionId}` and keep the latest opaque `sessionToken` after each update.

### Session assurance and expiration

Use `GetSession` to read `factors.*.verifiedAt` and `expirationDate` and enforce the factors and freshness your application requires. A session with no configured lifetime does not expire, a create or update with `{"lifetime":"18000s"}` sets expiration relative to that operation, and expired sessions cannot be updated.

### Finalizing OIDC and SAML from a custom Login UI

Pass the ID from the Login redirect's `authRequest` query parameter to the protocol API and finalize with an `IAM_LOGIN_CLIENT` credential and the latest session token. For OIDC, `POST /v2/oidc/auth_requests/{requestId}` and redirect to `callbackUrl`, and for SAML, `POST /v2/saml/saml_requests/{requestId}` and follow the returned binding by redirecting to `url` or submitting `binding.post.relayState` and `binding.post.samlResponse` to `url` as `RelayState` and `SAMLResponse`.

```json
{"session":{"sessionId":"<session-id>","sessionToken":"<latest-session-token>"}}
```

### Session tokens and OAuth introspection

An opaque Session API token cannot be introspected at the OAuth endpoint. Complete an OIDC authorization request with the session, then redeem the authorization code for the OAuth access token.

### Session API permission checks

*Source batch: `2025-07`.*

v2.70.14, v2.71.13, and v3.3.2 correct permission enforcement for Session API requests. [v2.70.14 fix](https://github.com/zitadel/zitadel/commit/6cf453f8f759fdec10764a6a815111ad74bcf92c) · [v2.71.13 fix](https://github.com/zitadel/zitadel/commit/17f033f0b4d27bb45fc24acfb0b0573914896297) · [v3.3.2 fix](https://github.com/zitadel/zitadel/commit/b76d8d37cbc6da7e062648083d80c03a7d89c6cd)

### Legacy WebAuthn credentials in the Session API

*Source batch: `2025-07`.*

Starting in v3.3.1, users can authenticate through the Session API with legacy passkeys and U2F credentials they already enrolled. [Release change](https://github.com/zitadel/zitadel/issues/10150)

### Session expiration filter

*Source batch: `2025-08`.*

The Session API's List Sessions operation can filter sessions by expiration date in v2.71.16, v3.3.3, and v4.0.1. [Release change](https://github.com/zitadel/zitadel/issues/10384)

### Login UI selection and SAML request permissions

*Source batch: `2025-05`.*

In v3.0.0, the Console lets administrators choose the Login UI for a SAML application. Callers querying a SAML request are now subject to a permission check.

### SAML POST payloads beyond cookie limits

*Source batch: `2026-02`.*

v4.11.0 lets Login handle SAML POST payloads that exceed browser cookie limits and fixes the SAML service-provider POST flow. [SAML POST handling](https://github.com/zitadel/zitadel/issues/11170)

### Session termination on account changes

*Source batch: `2026-03`.*

Starting in v4.12.0, deleting or deactivating a user terminates that user’s sessions. [Session termination](https://github.com/zitadel/zitadel/issues/11644)

### Login Connect error handling

*Source batch: `2026-04`.*

In v4.14.0, Login’s `ClassifiedConnectError` passes `instanceof ConnectError` checks, so Connect error handlers also catch classified errors. [Connect error compatibility](https://github.com/zitadel/zitadel/issues/12022)

### Session creation after registration

*Source batch: `2026-06`.*

In v4.15.1, Login retries session creation when it returns `NotFound` immediately after registration. [Session retry fix](https://github.com/zitadel/zitadel/issues/12189)

### Organization scope for authentication-method permissions

v4.17.3 checks permission to manage authentication methods against the target user's organization. For cross-organization administration, ensure the caller has the required permission for that organization. [Permission check](https://github.com/zitadel/zitadel/commit/20f0984a344cd5f873ffd23f2ced427b5e9ccae8)

### Custom Login permission for OIDC and SAML responses

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

In v4.20.3, completing or failing an OIDC or SAML request through `CreateCallback` or `CreateResponse` requires `session.link` regardless of request headers. Calls without it return `PERMISSION_DENIED`, so grant `IAM_LOGIN_CLIENT` before upgrading if your custom Login service user lacks that permission. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Organization login policy in Session API password checks

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

In v4.20.3, Session API password checks follow the user's organization login policy, so route users to their identity provider when that policy disables username/password sign-in, which also blocks password-based password changes. A check returns `FAILED_PRECONDITION` with `Errors.Org.LoginPolicy.UsernamePasswordNotAllowed` when username/password login is disabled, `Errors.Org.LoginPolicy.NotFound` when the policy cannot be read, or `Errors.User.UserIDMissing` (`COMMAND-Vz4tb`) when the session has no user organization. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

## Logout and device authorization

### Custom Login logout handoff

When the proxied OIDC end-session endpoint needs the user to select or confirm a session, it sends the browser to the custom UI's `/logout` with `post_logout_redirect`. Use `SessionService.DeleteSession` on the selected session before sending the browser to the supplied continuation URL.

### Device authorization in a custom Login UI

Create a **Native** application with **Device Code**, and proxy `POST /oauth/v2/device_authorization` from the Login host. On the verification page, `GET /v2/oidc/device_authorization/{userCode}` to obtain the device request ID, app and project names, and scopes, then use an `IAM_LOGIN_CLIENT` credential to `POST /v2/oidc/device_authorization/{id}` with the authenticated `session` object or `{"deny":{}}`.

### Login logout completion

*Source batch: `2025-08`.*

In v4.0.3, Login uses `/logout/done` as its logout success page and accepts `post_logout_redirect` as the query parameter for a post-logout URI, for example `post_logout_redirect=https%3A%2F%2Fapp.example%2Fsigned-out`. [Release change](https://github.com/zitadel/zitadel/issues/10500)

### Account selection after RP-initiated logout

v4.17.2 restores the Login account chooser after RP-initiated logout. [Account selection fix](https://github.com/zitadel/zitadel/issues/12638)

### Device authorization consent and permissions

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

Starting in v4.19.5, users confirm the device on a consent screen, and device sign-in requires a grant when the project requires one. Custom Login UIs need `session.read` to call `GetDeviceAuthorizationRequest`. [v4.19.5 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.5)

## Account discovery and login policy

### Development-mode redirect patterns

Development mode enables insecure HTTP and glob patterns in registered redirect URIs. Use `/**/` for zero or more directories, as in `http://localhost:3000/**/callback`, and escape IPv6 brackets, as in `http://\[::1\]:80`.

### Login policy without an authorization request

Direct visits to Login and email flows that lack the original authorization request use the policy's **Default Redirect URI**, which defaults to `/ui/console/` on the instance domain. Configure this under **Default Settings → Login Behavior and Security** to send those users to your application.

### Case-insensitive Login user discovery

*Source batch: `2025-08`.*

In v4.0.2, Login matches login names and email addresses without regard to letter case during user discovery. [Release change](https://github.com/zitadel/zitadel/issues/10475)

### Previously authenticated accounts in the Login chooser

*Source batch: `2025-08`.*

Login limits account selection to previously authenticated users in v2.71.15, v3.4.0, and v4.0.3. [v2.71.15 change](https://github.com/zitadel/zitadel/commit/9b16054138d345734dc2d1536b4dd82dbf548a15) · [v3.4.0 change](https://github.com/zitadel/zitadel/commit/9daec3dd5efb18c8d14240323992d87d100d01c7) · [v4.0.3 change](https://github.com/zitadel/zitadel/commit/1df24bebfe995e190aae7f081327772a016949ca)

### Organization scope in Login

*Source batch: `2025-10`.*

v4.3.1 supports organization-domain scoping in Login. In v4.5.0, automatic account linking during identity-provider sign-in also respects the organization scope. [Domain scope](https://github.com/zitadel/zitadel/issues/10729) · [Account linking](https://github.com/zitadel/zitadel/issues/10931)

### Organization discovery in Login

*Source batch: `2025-11`.*

v4.7.0 supports organization discovery when Login starts without an explicit organization context. [Organization discovery](https://github.com/zitadel/zitadel/issues/10996)

### Handling unknown usernames in Login

*Source batch: `2026-01`.*

v4.9.0 fixes the application of the `LoginPolicy.IgnoreUnknownUsernames` configuration setting. With the setting enabled, v4.9.1 routes an unknown username to `/password`. [Configuration fix](https://github.com/zitadel/zitadel/issues/11243) · [Login routing fix](https://github.com/zitadel/zitadel/issues/11130)

```yaml
LoginPolicy:
  IgnoreUnknownUsernames: true
```

### Login V1 reauthentication with an ID-token hint

*Source batch: `2026-01`.*

v4.9.1 fixes automatic reauthentication in Login V1 when an OIDC request includes `id_token_hint`. [ID-token hint handling](https://github.com/zitadel/zitadel/issues/11326)

### Login local authentication

*Source batch: `2026-02`.*

In v4.11.0, Login replaces `allowUsernamePassword` with `allowLocalAuthentication` when deciding whether to offer local sign-in. [Local authentication change](https://github.com/zitadel/zitadel/issues/11413)

### Primary authentication methods during user discovery

*Source batch: `2026-03`.*

In v4.12.0, Login checks the user’s primary authentication methods during account discovery. [User discovery change](https://github.com/zitadel/zitadel/issues/11689)

### Login V2 and deactivated organizations

*Source batch: `2026-08`.*

Starting in v4.17.1, Login V2 blocks authentication for users in deactivated organizations.

### OIDC login hints

*Source batch: `2026-08`.*

v4.16.0 uses the `oidc_` request ID prefix in Login for `prompt=login` with `login_hint`. v4.17.0 honors the hint without repeated automatic form submission.

### Organization-scoped account chooser

*Source batch: `2026-08`.*

In v4.16.0, Login preserves the organization domain suffix through account chooser navigation. If organization scoping filters out every session, Login goes to the login-name entry page.

### External sign-in for unknown usernames

Starting in v4.17.2, Login can redirect an unknown user to the external identity provider found through domain discovery even with username enumeration protection enabled. [Domain discovery fix](https://github.com/zitadel/zitadel/issues/12581)

### Organization selection during registration

v4.17.2 aligns the organization selected for registration with the organization used to resolve the login policy. [Registration organization fix](https://github.com/zitadel/zitadel/issues/12621)

## Identity-provider intents, linking, and redirects

### External identity-provider intents

Start with `POST /v2/idp_intents` using `idpId` and `urls.successUrl` and `urls.failureUrl`, open the returned `authUrl`, then retrieve the result with `POST /v2/idp_intents/{intentId}` and the callback's `idpIntentToken`. For a callback with a linked local user ID, create the session with `checks.user.userId` and `checks.idpIntent` containing `idpIntentId` and `idpIntentToken`, and for an unlinked identity, use the provider ID and the external subject as the link's `idpId` and `userId` when creating a user or adding a link to a verified existing account.

### Upstream provider callback migration

Register `/idps/callback` for Login V2, which handles both redirect and form POST callbacks. Login V1 uses `/ui/login/login/externalidp/callback` for redirects and adds `/form` for form POST.

### Identity-provider intent token lifetime

*Source batch: `2025-05`.*

In v3.0.0, identity-provider intent tokens are single-use and expire. Start a new intent when the token has expired or already been consumed.

### Login V1 account auto-linking with suffixed usernames

*Source batch: `2025-07`.*

v3.3.1 fixes automatic account linking in organizations that use suffixed usernames. [Release change](https://github.com/zitadel/zitadel/issues/10205)

### User organization in the Login V1 token context

*Source batch: `2025-07`.*

Starting in v3.3.1, Login V1 consistently sets the user's organization in the token context. [Release change](https://github.com/zitadel/zitadel/issues/10221)

### Identity-provider login routing

*Source batch: `2025-10`.*

Starting in v4.3.1, Login routes users to the identity-provider flow when password authentication is disabled. v4.5.0 adds a fallback for identity-provider login and provides a redirect URL for failed provider flows. [Password-disabled routing](https://github.com/zitadel/zitadel/issues/10839) · [Fallback](https://github.com/zitadel/zitadel/issues/10876) · [Error redirect](https://github.com/zitadel/zitadel/issues/10883)

### Identity-provider callbacks

*Source batch: `2025-10`.*

v4.6.0 prevents Login from processing the same identity-provider callback token twice. v4.6.1 corrects the redirect URL used after successful provider sign-in. [Callback token](https://github.com/zitadel/zitadel/issues/10948) · [Success URL](https://github.com/zitadel/zitadel/issues/10997)

### Default organization for identity-provider user creation

*Source batch: `2025-11`.*

Starting in v4.6.3, Login falls back to the default organization when it creates a user through an external identity provider without an organization context. [Default organization fallback](https://github.com/zitadel/zitadel/issues/11026)

### External identity-provider account linking

*Source batch: `2025-11`.*

v2.71.19, v3.4.4, and v4.6.6 validate identity-provider linking conditions before linking an external identity to an account. [v2.71.19 change](https://github.com/zitadel/zitadel/commit/85122bd18b310ea8d6578c07e1cf07698ee28055) · [v3.4.4 change](https://github.com/zitadel/zitadel/commit/4da0c1c1caa42a141d9bc7c7621b8ab4488bb7c2) · [v4.6.6 change](https://github.com/zitadel/zitadel/commit/a20dbc4ac80b5708669fb525262fad38a3928814)

### External identity-provider profile updates

*Source batch: `2025-11`.*

v4.6.5 fixes updates to user information during external identity-provider sign-in. [User update change](https://github.com/zitadel/zitadel/issues/11046)

### Explicit identity-provider linking

*Source batch: `2026-01`.*

Starting in v4.9.0, Login can explicitly link an external identity provider to a user account using an existing session ID. [Account linking change](https://github.com/zitadel/zitadel/issues/11225)

### Implicit identity-provider redirect URLs

*Source batch: `2026-01`.*

v4.10.0 corrects the success and failure redirect URLs that Login generates for identity-provider flows using implicit URLs. [Redirect URL fix](https://github.com/zitadel/zitadel/issues/11389)

### Identity-provider intent hints and tokens

*Source batch: `2026-03`.*

v4.12.0 adds `login_hint` to identity-provider intents and populates the external provider’s refresh token in `RetrieveIdentityIntentResponse`. [Login hint](https://github.com/zitadel/zitadel/issues/11552) · [Refresh token](https://github.com/zitadel/zitadel/issues/11613)

### Identity-provider registration in Login

*Source batch: `2026-03`.*

v4.13.0 removes the `loginSettings.allowRegister` check for identity-provider flows, so this setting no longer gates those flows. [Identity-provider registration policy](https://github.com/zitadel/zitadel/issues/11731)

### Identity-provider user action in Login

*Source batch: `2026-08`.*

v4.17.0 models `userAction` in the Login identity-provider flow as a `oneof`. Handle the populated case when processing the next action.

### External provider redirect after domain discovery

*Source batch: `2026-08`.*

Starting in v4.16.2, Login redirects to the external identity provider after domain discovery even when registration is disabled.

### Login V1 external sign-in hardening

*Source batch: `2026-08`.*

v4.16.2 and v3.4.14 fix an account pre-hijacking issue in Login V1's external identity-provider flow.

### Identity-provider profiles without names

*Source batch: `2026-08`.*

In v4.16.0, Login can automatically create users from an identity provider even when the profile lacks name fields.

### Enrollment authorization for identity-provider linking

In v4.17.3, Login requires the session to pass its enrollment authorization checks before it can link an external identity provider. [Linking authorization](https://github.com/zitadel/zitadel/commit/a53fbc4b71bac5f9fd5dc46ff97485ac1bd75774)

### Identity-provider intent token integrity

v4.17.3 uses authenticated encryption for identity-provider intent tokens. A modified token fails validation. [Token integrity change](https://github.com/zitadel/zitadel/commit/41b11149c6997eddd7e38390912e12ff5f918a73)

### Absolute identity-provider redirects from login hints

Starting in v4.17.2, when `login_hint` leads to an absolute identity-provider URL, Login redirects to that URL as issued, including when Login is deployed under a base path. [Absolute redirect fix](https://github.com/zitadel/zitadel/issues/12610)

### External identity-provider login hints

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.18.0, Login forwards `login_hint` to the external identity provider. [Login hint forwarding](https://github.com/zitadel/zitadel/issues/12760)

### Browser-bound external sign-in in Login V2

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.3, users must complete external identity-provider sign-in in the browser that started it. Sign-ins in progress at the upgrade must be restarted. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Default redirects on OIDC and SAML failures

*Source batch: `2026-06`.*

In v4.15.3, Login checks that `defaultRedirectUri` is set before redirecting from the OIDC and SAML `FailedPrecondition` handlers. [Redirect guard](https://github.com/zitadel/zitadel/commit/038265925a3b05ac1df8aad461ab071983e9eb85)

## Invitation and email verification

### Invite codes for verified email addresses

*Source batch: `2025-05`.*

v3.2.1 and v2.71.11 allow invite codes for users whose email addresses are already verified.

### Invite-code retries

*Source batch: `4.0.0`.*

Invite-code generation is available after repeated verification failures. [Release change](https://github.com/zitadel/zitadel/issues/10323)

### Login email verification before callback

*Source batch: `2025-09`.*

Starting in v4.1.0, Login checks the user's email verification status before continuing to the callback. [Release change](https://github.com/zitadel/zitadel/issues/10516)

### Invite-code delivery

*Source batch: `2025-10`.*

Starting in v4.5.0, Login sends invite codes only to users whose email addresses are unverified. [Release change](https://github.com/zitadel/zitadel/issues/10943)

### Code verification errors

*Source batch: `2026-01`.*

Login uses a generic error message for failed code verification in v4.9.1 and v3.4.6. [v4.9.1 change](https://github.com/zitadel/zitadel/commit/b85ab69e4679b0268e2b0e9b4cd04e934af10dd2) · [v3.4.6 change](https://github.com/zitadel/zitadel/commit/0bb00dd9fc4e5e965f8e14fa2161a5076f3c308d)

### Automatic email verification in Login

*Source batch: `2026-02`.*

v4.11.0 adds the option to disable automatic email verification in Login. [Email verification option](https://github.com/zitadel/zitadel/issues/11515)

### Invite-code replacement and expiration

*Source batch: `2026-03`.*

v4.12.0 lets callers generate a new invite code while the previous code is still valid. v4.12.2 and v3.4.8 determine WebAuthn invite-code expiration from the code’s creation date. [New code generation](https://github.com/zitadel/zitadel/issues/11649) · [v4.12.2 expiration fix](https://github.com/zitadel/zitadel/commit/dd4bc2fba06a9a4b4d7db4140b686b85e69d5321) · [v3.4.8 expiration fix](https://github.com/zitadel/zitadel/commit/ad81f3264ae0d326c6dac74dec48dbb44ffbc4f2)

### Login invitations without a primary authentication method

*Source batch: `2026-04`.*

In v4.14.0, Login routes users who have no primary authentication method through the invitation flow so they can set up sign-in. [Invitation flow](https://github.com/zitadel/zitadel/issues/11837)

### Login request context during verification and resends

*Source batch: `2026-04`.*

In v4.14.0, Login carries the OIDC or SAML `requestId` when resending an invite or email code. Email verification also preserves the OIDC request context. [Resend context](https://github.com/zitadel/zitadel/issues/11927) · [Verification context](https://github.com/zitadel/zitadel/issues/11990)

### Email verification when MFA is required

*Source batch: `2026-06`.*

In v4.15.1, Login redirects users to email verification when the login policy requires MFA and there are no visible factors to choose from. [Email verification fallback](https://github.com/zitadel/zitadel/issues/12060)

### Invite codes after authentication methods are removed

*Source batch: `2026-08`.*

v4.17.0 allows invite codes for users whose authentication methods have all been removed. Invite-code settings are manageable through secret generators starting in v4.16.0.

### Duplicate verification emails

v4.16.0 prevents the same verification email from being triggered twice. [Verification email fix](https://github.com/zitadel/zitadel/issues/11995)

### Duplicate email-code verification in Login

v4.14.0 fixes duplicate email-code verification in Login. [Email-code verification fix](https://github.com/zitadel/zitadel/issues/11893)

## Passwords and lockout

### Custom password-reset delivery

`POST /v2/users/{userId}/password_reset` with `sendLink.urlTemplate` to customize the delivered link with `{{.UserID}}`, `{{.OrgID}}`, and `{{.Code}}`, or with `{"returnCode":{}}` to obtain `verificationCode` for server-side delivery. Then `POST /v2/users/{userId}/password` with `{"newPassword":{"password":"<new-password>","changeRequired":false},"verificationCode":"<code>"}`.

### Password and OTP lockout thresholds

Password and OTP failures have separate attempt limits in **Lockout**, and setting either limit to `0` disables lockout for that category. An administrator unlocks a locked account from the Management Console.

### Login V1 password reset with email or phone sign-in

*Source batch: `2025-07`.*

v3.3.1 fixes password reset in Login V1 when the user signs in with an email address or phone number. [Release change](https://github.com/zitadel/zitadel/issues/10228)

### Password-change lockout

*Source batch: `2025-10`.*

In v2.71.18, v3.4.3, and v4.6.0, password changes that supply the old password honor the lockout policy, and password checks can incur a delay. [Release change](https://github.com/zitadel/zitadel/commit/d3713dfaed56e60ae029896a472200c72f6fb396)

### Login V1 password expiration

*Source batch: `2026-01`.*

Starting in v4.10.0, Login V1 checks password expiration only for local users who have a password. [Password expiration change](https://github.com/zitadel/zitadel/issues/11344)

### Login password changes

*Source batch: `2026-01`.*

v4.10.0 fixes failures on Login’s `/password/change` route caused by eventual consistency and missing permissions. [Password-change fix](https://github.com/zitadel/zitadel/issues/11371)

### Password complexity in Login

*Source batch: `2026-02`.*

In v4.11.0, the Login UI applies the configured password complexity settings. [Password complexity handling](https://github.com/zitadel/zitadel/issues/11528)

### Current password in password reset

*Source batch: `2026-03`.*

v4.12.0 adds a current-password field to password reset requests. [Password reset change](https://github.com/zitadel/zitadel/issues/11534)

### Login password forms

*Source batch: `2026-08`.*

v4.17.0 includes a hidden username field in password-set and password-change forms. It also fixes the password page's `unknownContext` error caused by inconsistent handling of `ignoreUnknownUsernames`.

## MFA enrollment and OTP checks

### TOTP enrollment and checks

Start enrollment with `POST /v2/users/{userId}/totp` and use the returned `uri` for the authenticator QR code, then send `{"code":"123456"}` to `POST /v2/users/{userId}/totp/verify`. At sign-in, send the authenticator's code as `checks.totp.code` in the session update.

### SMS and email OTP enrollment and checks

With a verified phone or email on the user, enable the corresponding factor with `POST /v2/users/{userId}/otp_sms` or `/otp_email` under the same user path. Request delivery with `challenges.otpSms` or `challenges.otpEmail` set to `{"returnCode":false}` on the session, then submit the received code as `checks.otpSms.code` or `checks.otpEmail.code`.

### Login MFA with multiple authentication methods

*Source batch: `2025-09`.*

v4.3.0 supports session validation for users with multiple authentication methods. [Release change](https://github.com/zitadel/zitadel/issues/10610)

### Optional second factors

*Source batch: `2025-10`.*

v2.71.18, v3.4.3, and v4.6.0 check for a configured second factor even when the login policy does not require enrollment. [Release change](https://github.com/zitadel/zitadel/commit/f7309f82953713922421add61d85994d876e8999)

### MFA checks count ready authentication methods

*Source batch: `2025-11`.*

v2.71.19, v3.4.4, and v4.6.5 exclude authentication methods that are still being set up when evaluating MFA requirements. [MFA requirement check](https://github.com/zitadel/zitadel/issues/11056)

### Username changes from the two-factor prompt

*Source batch: `2025-12`.*

In v4.7.2, the Back button on the two-factor authentication screen lets users return and change their sign-in username. [Login change](https://github.com/zitadel/zitadel/issues/11125)

### Recovery-code MFA

*Source batch: `2026-01`.*

v4.9.0 adds recovery codes as an MFA option for users who lose access to their usual second factor. [Recovery-code support](https://github.com/zitadel/zitadel/issues/9954)

### SMS OTP country-code selector in Login V1

*Source batch: `2026-01`.*

Use v4.10.1 for the country-code selector in Login V1’s SMS OTP flow. A packaging issue affected the selector in v4.10.0. [Release note](https://github.com/zitadel/zitadel/releases/tag/v4.10.0)

### Recovery-code activation

*Source batch: `2026-04`.*

In v4.13.1, a recovery code is active as soon as it is added. [Activation change](https://github.com/zitadel/zitadel/issues/11734)

### User-verified passkeys satisfy MFA

*Source batch: `2026-08`.*

Login's session validity check counts a user-verified passkey as fulfilling MFA starting in v4.17.0.

### Authentication and MFA prompting before enrollment

*Source batch: `2026-08`.*

v4.16.2 and v3.4.14 require authentication before WebAuthn, U2F, TOTP, or OTP enrollment in Login. v4.17.1 and v3.4.15 also require the MFA prompt step before two-factor enrollment.

### Permission to issue passkey enrollment codes

*Source batch: `2026-08`.*

v4.17.1 and v3.4.15 enforce a permission check when issuing passkey enrollment codes.

### OTP code delivery in browser flows

*Source batch: `2026-08`.*

Starting in v4.17.1, Login rejects browser requests to receive OTP values through `returnCode`. Browser flows should use the configured delivery channel.

### TOTP replay protection

Starting in v4.17.2, a TOTP code that has already passed verification cannot be reused. Use a fresh code for the next verification. [TOTP replay protection](https://github.com/zitadel/zitadel/issues/12616)

### Confirmation and second-factor checks during Login enrollment

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.3, adding email or SMS OTP as a second factor in Login V2 requires a confirmation click. Starting in v4.20.5, users must pass their configured second-factor check before adding an authenticator. [OTP confirmation](https://github.com/zitadel/zitadel/releases/tag/v4.20.3) · [Second-factor check](https://github.com/zitadel/zitadel/commit/59827a8ec6dd0c23acbba5d0ebdf41fdc857d66c)

### SMS OTP resend behavior

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

v4.20.4 adds a resend countdown to the SMS OTP page and prevents duplicate code sends. [SMS resend change](https://github.com/zitadel/zitadel/issues/13009)

## Passkeys, U2F, and native applications

### Passkey and U2F enrollment

For a passkey enrollment link, `POST /v2/users/{userId}/passkeys/registration_link` with either `sendLink.urlTemplate` using `{{.UserID}}`, `{{.OrgID}}`, `{{.CodeID}}`, and `{{.Code}}` or `{"returnCode":{}}` for server-side delivery. Start with `POST /v2/users/{userId}/passkeys` (include `code.id` and `code.code` for link enrollment) and POST the browser's `publicKeyCredential` with `passkeyName` to the same route plus `/{passkeyId}`, while U2F uses `/v2/users/{userId}/u2f` with `domain` to start and `/{u2fId}` with `publicKeyCredential` and `tokenName` to verify.

### Passkey and U2F session challenges

Set `challenges.webAuthN.domain` to the Login domain and `userVerificationRequirement` to `USER_VERIFICATION_REQUIREMENT_REQUIRED` for passkey sign-in or `USER_VERIFICATION_REQUIREMENT_DISCOURAGED` for U2F as a second factor. Use the returned `challenges.webAuthN.publicKeyCredentialRequestOptions` for the browser assertion and submit the assertion in a session update.

### External passkey registration

*Source batch: `2025-10`.*

Login supports external passkey registration starting in v4.3.1. v4.6.0 fixes code generation for passkeys and restores the automatic passkey authentication prompt. [External registration](https://github.com/zitadel/zitadel/issues/10729) · [Code generation](https://github.com/zitadel/zitadel/issues/10966) · [Automatic prompt](https://github.com/zitadel/zitadel/issues/10991)

### Passkey reauthentication

*Source batch: `2026-01`.*

v4.10.0 restores passkey use during Login reauthentication. [Passkey reauthentication change](https://github.com/zitadel/zitadel/issues/11365)

### Passkey registration from an identity-provider session

*Source batch: `2026-06`.*

Starting in v4.15.2, Login accepts sessions established through an identity provider for passkey registration. [Passkey registration change](https://github.com/zitadel/zitadel/issues/12275)

### Native-app callbacks and passkey links

*Source batch: `2026-08`.*

v4.16.0 restores custom URI schemes for native-app callbacks in Login. v4.17.0 adds native-app links for passkeys.

### Native app-link association files

v4.17.2 corrects the association relations served in the well-known native app-link files and keeps cached responses scoped to the instance. [Association relations](https://github.com/zitadel/zitadel/issues/12634) · [Instance-scoped caching](https://github.com/zitadel/zitadel/issues/12644)

### One passkey ceremony at a time

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.7, Login runs only one passkey ceremony at a time. [Passkey flow change](https://github.com/zitadel/zitadel/issues/13168)

## Organization administration and domain policy

### Organization domain verification

Keep the DNS TXT challenge record after verification because domain ownership is checked periodically. Claiming a domain can rename an existing global user's colliding login name to a generated domain and trigger a notification to the affected user.

### Public organization registration restriction

New instances allow public organization registration by default, and self-hosted operators can set defaults in `DefaultInstance.Restrictions` or use the Feature Restrictions Admin API as `IAM_OWNER`. Disallowing public registration restricts organization creation to instance owners and makes `/ui/login/register/org` return HTTP 404 for GET and 409 for POST.

### Self-hosted administrator permission mappings

Define custom administrator roles in `InternalAuthZ.RolePermissionMappings` in the instance configuration. Each entry has a `Role` and a `Permissions` list, for example `{Role: IAM_OWNER, Permissions: [iam.read, iam.write]}`.

### HTTP client for organization domain verification

*Source batch: `2026-08`.*

Starting in v4.16.2, HTTP-based organization domain verification uses the protected HTTP client.

## Notification delivery and providers

### Notification provider activation

Only the active provider for a channel delivers notifications, and the hosted instance's built-in SMTP provider is for testing and evaluation. SMS starts without a provider, and the built-in SMS integration accepts a sender number or a verification service SID alongside the account SID and token.

### HTTP notification providers

Create an HTTP provider at `POST /admin/v1/email/http` or `POST /admin/v1/sms/http` with `{"endpoint":"https://relay.example.com/notify","description":"Notification relay"}`, then activate it with `POST /admin/v1/{email|sms}/{id}/_activate`. The webhook JSON has `contextInfo` for the event, provider and recipient, `templateData` for rendered text and presentation, and `args` for values such as the raw verification code.

### Hosted service egress addresses

Allowlist the instance region's static address for inbound connections to your identity providers, notification servers, or Actions targets. Switzerland uses `34.65.158.196`, Europe `34.107.19.72`, United States `34.69.146.246`, and Australia `34.87.243.23`.

### HTTP provider signing key

*Source batch: `2025-09`.*

v4.2.0 adds a signing key for HTTP providers so receivers can verify signed provider requests. [Release change](https://github.com/zitadel/zitadel/issues/10641)

### Optional SMTP password

*Source batch: `2026-01`.*

Starting in v4.9.1, the SMTP configuration accepts an omitted password. [SMTP configuration change](https://github.com/zitadel/zitadel/issues/11193)

### SMTP XOAUTH2 and unauthenticated relays

*Source batch: `2026-02`.*

v4.11.0 adds XOAUTH2 SMTP authentication, configurable in the Console. The SMTP test API accepts relays without SMTP credentials, and SMTP gRPC responses expose scopes and report `none` when no SMTP authentication is configured. [XOAUTH2](https://github.com/zitadel/zitadel/issues/11239) · [Console settings](https://github.com/zitadel/zitadel/issues/11545) · [SMTP testing](https://github.com/zitadel/zitadel/issues/11514) · [gRPC response](https://github.com/zitadel/zitadel/issues/11554)

### Login V2 links in email notifications

*Source batch: `2026-03`.*

v4.12.0 fixes email notification links for deployments configured to use Login V2. [Notification links](https://github.com/zitadel/zitadel/issues/10711)

### Password-change notification policy

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.2, password changes skip the notification email when its policy is missing. [Notification behavior](https://github.com/zitadel/zitadel/issues/13057)

### Notification links with an invalid host

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

In v4.20.3, links use the instance's primary domain if the host that triggered the notification is invalid. This also applies to notifications queued before the upgrade. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

## Web key management

### Web key creation and activation

Create a key with `POST /v2/web_keys`, where `{}` generates RSA-2048 with RS256 and the `rsa`, `ecdsa`, and `ed25519` options select the generator. `POST /v2/web_keys/{id}/_activate` replaces the sole signing key, and inactive keys remain in JWKS until deleted, so retain them for outstanding tokens and any `id_token_hint` values you still need to accept.

### Web key cache control

With the web key feature enabled, JWKS responses default to `Cache-Control: max-age=300, must-revalidate`. Set `OIDC.JWKSCacheControlMaxAge` to a duration such as `5m` on self-hosted instances or to `0` for `no-store`.

### OIDC Web Keys management moves to API v2 beta

*Source batch: `2025-05`.*

v3.0.0 removes the API v3 alpha Web Key management requests and moves OIDC Web Key management to API v2 beta. The management Console can manage Web Keys, and instance defaults now include Web Key generation.

### Web key setup

*Source batch: `4.0.0`.*

Setup includes a step to generate web keys. [Release change](https://github.com/zitadel/zitadel/issues/10105)

### OIDC Web Keys feature default

*Source batch: `2025-09`.*

v3.4.1 enables the OIDC Web Keys feature by default. [Release change](https://github.com/zitadel/zitadel/issues/10683)

### Web Keys v2 in the Console

*Source batch: `2026-03`.*

v4.13.0 moves the Console’s Web Key management calls from the v2beta service to v2. [Web Keys service switch](https://github.com/zitadel/zitadel/issues/11807)
