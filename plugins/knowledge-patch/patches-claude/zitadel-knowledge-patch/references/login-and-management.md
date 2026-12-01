# Login and management

## Login deployment and selection

### Login V2 selection

An instance-wide `loginV2` flag enables Login V2 for every application and takes precedence over the application's **Use new login UI** checkbox. With the instance flag disabled, enable the checkbox per application and leave the custom base URL empty for `/ui/v2/login` or supply the deployed Login UI's full base URL.

Release context: `4.0.0`.

Login V2 uses the Session API and is the default experience for new customers in 4.0.0. [Release notes](https://github.com/zitadel/zitadel/releases/tag/v4.0.0)

Release context: `2025-09`.

v4.1.0 adds configuration for default URL templates and makes the Login V2 feature's base URI configurable as a string. In v4.2.0, the Console exposes the Login V2 URL for identity-provider integrations. [URL templates](https://github.com/zitadel/zitadel/issues/10416) · [Base URI](https://github.com/zitadel/zitadel/issues/10533) · [Console URL](https://github.com/zitadel/zitadel/issues/10583)

### Custom Login domain and credentials

Register the HTTPS Login hostname as an instance Trusted Domain and have its OIDC proxy set `x-zitadel-public-host` to the Login hostname and `x-zitadel-instance-host` to the backend instance hostname. The Login app accepts the instance URL without a trailing slash in `ZITADEL_API_URL` and an `IAM_LOGIN_CLIENT` service account's PAT in `ZITADEL_SERVICE_USER_TOKEN`.

Release context: `4.0.0`.

The initial admin personal access token has `IAM_LOGIN_CLIENT` permissions and can serve as a Login client credential. [Release change](https://github.com/zitadel/zitadel/issues/10143)

Release context: `2026-03`.

Starting in v4.12.0, set `LOGIN_SERVICE_KEY_FILE` to the path of a service key file to authenticate the Login service. [Service key configuration](https://github.com/zitadel/zitadel/issues/11572)

```sh
export LOGIN_SERVICE_KEY_FILE=/run/secrets/login-service-key
```

Release context: `2026-04`.

In v4.14.0, Login service authentication accepts PKCS #1 RSA private keys. [Key format support](https://github.com/zitadel/zitadel/issues/11888)

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.18.0, Login verifies its API credentials at startup. Diagnose credential verification failures during startup. [Credential verification change](https://github.com/zitadel/zitadel/issues/12742)

### Shared cookie secret, signed proofs, and session recovery

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.19.2, set `ZITADEL_SESSION_COOKIE_SECRET` on every Login V2 replica to the same secret of at least 32 characters. Shorter values leave Login unready. For Docker Compose, set `LOGIN_SESSION_COOKIE_SECRET`, and use a comma-separated list of secrets to rotate without signing users out. [Login V2 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

Generate the secret once and distribute the resulting value to every replica.

```sh
export ZITADEL_SESSION_COOKIE_SECRET="$(openssl rand -base64 32)"
```

When the secret is unset, Login derives the signing key from its API credential and logs a startup deprecation warning. Rotating that credential then signs users out of the Login UI. The upgrade discards old unsigned cookies, so users must sign back in to the Login UI, potentially more than once during a rolling deployment. [Login V2 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.2)

Release context: `2026-10-zitadel-zitadel-release-notes`.

v4.19.5 extends `ZITADEL_SESSION_COOKIE_SECRET` signing to email and invite verification, passkey registration, and identity-provider linking. Replace any example value such as `SessionCookieSecretNeedsAtLeast32Chars` with a random secret, and expect users to repeat any of these steps that were in progress during the upgrade. [v4.19.5 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.5)

Release context: `2026-10-zitadel-zitadel-release-notes`.

v4.20.0 also signs the device-code check with `ZITADEL_SESSION_COOKIE_SECRET`. Users in the middle of device authorization during the upgrade must enter the user code again. [v4.20.0 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.0)

Release context: `2026-11-zitadel-zitadel-release-notes`.

v4.20.1 keeps the sessions cookie within the browser's size limit, and v4.20.2 treats a rejected cookie token as an absent session. Starting in v4.20.7, Login explains why a session could not be resolved and offers to restart sign-in. [Cookie size](https://github.com/zitadel/zitadel/issues/12995) · [Rejected tokens](https://github.com/zitadel/zitadel/issues/13037) · [Session recovery](https://github.com/zitadel/zitadel/issues/13080)

### Login TLS and certificate trust

Release context: `2026-03`.

v4.12.0 adds optional TLS termination in the Login service and uses the OpenSSL CA store to validate TLS certificates. [TLS termination](https://github.com/zitadel/zitadel/issues/11663) · [CA store](https://github.com/zitadel/zitadel/issues/11562)

Release context: `2026-04`.

In v4.14.0, Login loads certificates from `SSL_CERT_DIR` under ordinary filenames, so operators can mount CA files there without generating OpenSSL hash names. [Certificate loading](https://github.com/zitadel/zitadel/issues/12029)

### Initial API connection at Login startup

Release context: `2026-04`.

v4.14.0 adds `ZITADEL_API_AWAITINITIALCONN` to make Login wait for its initial API connection during startup. [Startup setting](https://github.com/zitadel/zitadel/issues/12032)

```sh
export ZITADEL_API_AWAITINITIALCONN=true
```

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.3, Login retries gRPC calls that fail to connect with `UNAVAILABLE`. [Retry behavior](https://github.com/zitadel/zitadel/issues/13063)

### Server Action allowlist in custom Login V2 builds

Release context: `2026-11-zitadel-zitadel-release-notes`.

For v4.20.3 custom builds, update imports for modules moved to `src/lib/server/` and `src/lib/actions/`. List Server Actions in `checks/server-actions.allowlist.json` to pass the build check. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

## Custom Login sessions and protocol responses

### Custom login request lookup

For a custom Login UI, use `SessionService.CreateSession` and session updates to check credentials in stages. Read the protocol request with `OIDCService.GetAuthRequest` or `SAMLService.GetSAMLRequest`.

### Session checks and token lifecycle

In `POST /v2/sessions`, identify the user with `{"checks":{"user":{"loginName":"alex@example.com"}}}` or substitute `userId` for `loginName`. Check the password with `{"checks":{"password":{"password":"<password>"}}}` in `PATCH /v2/sessions/{sessionId}` and keep the latest opaque `sessionToken` after each update.

Release context: `2025-07`.

v2.70.14, v2.71.13, and v3.3.2 correct permission enforcement for Session API requests. [v2.70.14 fix](https://github.com/zitadel/zitadel/commit/6cf453f8f759fdec10764a6a815111ad74bcf92c) · [v2.71.13 fix](https://github.com/zitadel/zitadel/commit/17f033f0b4d27bb45fc24acfb0b0573914896297) · [v3.3.2 fix](https://github.com/zitadel/zitadel/commit/b76d8d37cbc6da7e062648083d80c03a7d89c6cd)

### Session assurance and expiration

Use `GetSession` to read `factors.*.verifiedAt` and `expirationDate` and enforce the factors and freshness your application requires. A session with no configured lifetime does not expire, a create or update with `{"lifetime":"18000s"}` sets expiration relative to that operation, and expired sessions cannot be updated.

Release context: `2025-08`.

The Session API's List Sessions operation can filter sessions by expiration date in v2.71.16, v3.3.3, and v4.0.1. [Release change](https://github.com/zitadel/zitadel/issues/10384)

Release context: `2026-03`.

Starting in v4.12.0, deleting or deactivating a user terminates that user’s sessions. [Session termination](https://github.com/zitadel/zitadel/issues/11644)

### Finalizing OIDC and SAML from a custom Login UI

Pass the ID from the Login redirect's `authRequest` query parameter to the protocol API and finalize with an `IAM_LOGIN_CLIENT` credential and the latest session token. For OIDC, `POST /v2/oidc/auth_requests/{requestId}` and redirect to `callbackUrl`, and for SAML, `POST /v2/saml/saml_requests/{requestId}` and follow the returned binding by redirecting to `url` or submitting `binding.post.relayState` and `binding.post.samlResponse` to `url` as `RelayState` and `SAMLResponse`.

```json
{"session":{"sessionId":"<session-id>","sessionToken":"<latest-session-token>"}}
```

Release context: `2026-11-zitadel-zitadel-release-notes`.

In v4.20.3, completing or failing an OIDC or SAML request through `CreateCallback` or `CreateResponse` requires `session.link` regardless of request headers. Calls without it return `PERMISSION_DENIED`, so grant `IAM_LOGIN_CLIENT` before upgrading if your custom Login service user lacks that permission. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Session tokens and OAuth introspection

An opaque Session API token cannot be introspected at the OAuth endpoint. Complete an OIDC authorization request with the session, then redeem the authorization code for the OAuth access token.

### Custom Login logout handoff

When the proxied OIDC end-session endpoint needs the user to select or confirm a session, it sends the browser to the custom UI's `/logout` with `post_logout_redirect`. Use `SessionService.DeleteSession` on the selected session before sending the browser to the supplied continuation URL.

Release context: `2025-08`.

In v4.0.3, Login uses `/logout/done` as its logout success page and accepts `post_logout_redirect` as the query parameter for a post-logout URI, for example `post_logout_redirect=https%3A%2F%2Fapp.example%2Fsigned-out`. [Release change](https://github.com/zitadel/zitadel/issues/10500)

### Device authorization in a custom Login UI

Create a **Native** application with **Device Code**, and proxy `POST /oauth/v2/device_authorization` from the Login host. On the verification page, `GET /v2/oidc/device_authorization/{userCode}` to obtain the device request ID, app and project names, and scopes, then use an `IAM_LOGIN_CLIENT` credential to `POST /v2/oidc/device_authorization/{id}` with the authenticated `session` object or `{"deny":{}}`.

Release context: `2026-10-zitadel-zitadel-release-notes`.

Starting in v4.19.5, users confirm the device on a consent screen, and device sign-in requires a grant when the project requires one. Custom Login UIs need `session.read` to call `GetDeviceAuthorizationRequest`. [v4.19.5 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.19.5)

## Identity-provider intents and linking

### External identity-provider intents

Start with `POST /v2/idp_intents` using `idpId` and `urls.successUrl` and `urls.failureUrl`, open the returned `authUrl`, then retrieve the result with `POST /v2/idp_intents/{intentId}` and the callback's `idpIntentToken`. For a callback with a linked local user ID, create the session with `checks.user.userId` and `checks.idpIntent` containing `idpIntentId` and `idpIntentToken`, and for an unlinked identity, use the provider ID and the external subject as the link's `idpId` and `userId` when creating a user or adding a link to a verified existing account.

Release context: `2025-05`.

In v3.0.0, identity-provider intent tokens are single-use and expire. Start a new intent when the token has expired or already been consumed.

Release context: `2026-03`.

v4.12.0 adds `login_hint` to identity-provider intents and populates the external provider’s refresh token in `RetrieveIdentityIntentResponse`. [Login hint](https://github.com/zitadel/zitadel/issues/11552) · [Refresh token](https://github.com/zitadel/zitadel/issues/11613)

Release context: `4.0.0`.

The identity-provider intent API returns typed SAML form POST data so callers can handle the form submission from the structured response. [Release change](https://github.com/zitadel/zitadel/issues/10136)

Release context: `2026-08`.

v4.17.0 models `userAction` in the Login identity-provider flow as a `oneof`. Handle the populated case when processing the next action.

v4.17.3 uses authenticated encryption for identity-provider intent tokens. A modified token fails validation. [Token integrity change](https://github.com/zitadel/zitadel/commit/41b11149c6997eddd7e38390912e12ff5f918a73)

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.19.2, SAML assertions are accepted only from the identity provider associated with the authentication intent. [Provider binding](https://github.com/zitadel/zitadel/commit/450c0560bc832760e58ac9b1dee21bec1ae1d4e7)

### Upstream provider callback migration

Register `/idps/callback` for Login V2, which handles both redirect and form POST callbacks. Login V1 uses `/ui/login/login/externalidp/callback` for redirects and adds `/form` for form POST.

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.3, users must complete external identity-provider sign-in in the browser that started it. Sign-ins in progress at the upgrade must be restarted. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

### Explicit identity-provider linking

Release context: `2026-01`.

Starting in v4.9.0, Login can explicitly link an external identity provider to a user account using an existing session ID. [Account linking change](https://github.com/zitadel/zitadel/issues/11225)

Release context: `2025-11`.

v2.71.19, v3.4.4, and v4.6.6 validate identity-provider linking conditions before linking an external identity to an account. [v2.71.19 change](https://github.com/zitadel/zitadel/commit/85122bd18b310ea8d6578c07e1cf07698ee28055) · [v3.4.4 change](https://github.com/zitadel/zitadel/commit/4da0c1c1caa42a141d9bc7c7621b8ab4488bb7c2) · [v4.6.6 change](https://github.com/zitadel/zitadel/commit/a20dbc4ac80b5708669fb525262fad38a3928814)

In v4.17.3, Login requires the session to pass its enrollment authorization checks before it can link an external identity provider. [Linking authorization](https://github.com/zitadel/zitadel/commit/a53fbc4b71bac5f9fd5dc46ff97485ac1bd75774)

## Enrollment and authentication factors

### Enrollment authorization and confirmation

Release context: `2026-08`.

v4.16.2 and v3.4.14 require authentication before WebAuthn, U2F, TOTP, or OTP enrollment in Login. v4.17.1 and v3.4.15 also require the MFA prompt step before two-factor enrollment.

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.3, adding email or SMS OTP as a second factor in Login V2 requires a confirmation click. Starting in v4.20.5, users must pass their configured second-factor check before adding an authenticator. [OTP confirmation](https://github.com/zitadel/zitadel/releases/tag/v4.20.3) · [Second-factor check](https://github.com/zitadel/zitadel/commit/59827a8ec6dd0c23acbba5d0ebdf41fdc857d66c)

v4.17.3 checks permission to manage authentication methods against the target user's organization. For cross-organization administration, ensure the caller has the required permission for that organization. [Permission check](https://github.com/zitadel/zitadel/commit/20f0984a344cd5f873ffd23f2ced427b5e9ccae8)

### TOTP enrollment and checks

Start enrollment with `POST /v2/users/{userId}/totp` and use the returned `uri` for the authenticator QR code, then send `{"code":"123456"}` to `POST /v2/users/{userId}/totp/verify`. At sign-in, send the authenticator's code as `checks.totp.code` in the session update.

Starting in v4.17.2, a TOTP code that has already passed verification cannot be reused. Use a fresh code for the next verification. [TOTP replay protection](https://github.com/zitadel/zitadel/issues/12616)

### SMS and email OTP enrollment and checks

With a verified phone or email on the user, enable the corresponding factor with `POST /v2/users/{userId}/otp_sms` or `/otp_email` under the same user path. Request delivery with `challenges.otpSms` or `challenges.otpEmail` set to `{"returnCode":false}` on the session, then submit the received code as `checks.otpSms.code` or `checks.otpEmail.code`.

Release context: `2026-08`.

Starting in v4.17.1, Login rejects browser requests to receive OTP values through `returnCode`. Browser flows should use the configured delivery channel.

### Passkey and U2F enrollment

For a passkey enrollment link, `POST /v2/users/{userId}/passkeys/registration_link` with either `sendLink.urlTemplate` using `{{.UserID}}`, `{{.OrgID}}`, `{{.CodeID}}`, and `{{.Code}}` or `{"returnCode":{}}` for server-side delivery. Start with `POST /v2/users/{userId}/passkeys` (include `code.id` and `code.code` for link enrollment) and POST the browser's `publicKeyCredential` with `passkeyName` to the same route plus `/{passkeyId}`, while U2F uses `/v2/users/{userId}/u2f` with `domain` to start and `/{u2fId}` with `publicKeyCredential` and `tokenName` to verify.

Release context: `2026-08`.

v4.17.1 and v3.4.15 enforce a permission check when issuing passkey enrollment codes.

Release context: `2026-06`.

Starting in v4.15.2, Login accepts sessions established through an identity provider for passkey registration. [Passkey registration change](https://github.com/zitadel/zitadel/issues/12275)

### Passkey and U2F session challenges

Set `challenges.webAuthN.domain` to the Login domain and `userVerificationRequirement` to `USER_VERIFICATION_REQUIREMENT_REQUIRED` for passkey sign-in or `USER_VERIFICATION_REQUIREMENT_DISCOURAGED` for U2F as a second factor. Use the returned `challenges.webAuthN.publicKeyCredentialRequestOptions` for the browser assertion and submit the assertion in a session update.

Release context: `2025-07`.

Starting in v3.3.1, users can authenticate through the Session API with legacy passkeys and U2F credentials they already enrolled. [Release change](https://github.com/zitadel/zitadel/issues/10150)

Release context: `2026-08`.

Login's session validity check counts a user-verified passkey as fulfilling MFA starting in v4.17.0.

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.7, Login runs only one passkey ceremony at a time. [Passkey flow change](https://github.com/zitadel/zitadel/issues/13168)

### Recovery-code MFA

Release context: `2026-01`.

v4.9.0 adds recovery codes as an MFA option for users who lose access to their usual second factor. [Recovery-code support](https://github.com/zitadel/zitadel/issues/9954)

Release context: `2026-04`.

In v4.13.1, a recovery code is active as soon as it is added. [Activation change](https://github.com/zitadel/zitadel/issues/11734)

### Optional and ready factors in session validation

Release context: `2025-10`.

v2.71.18, v3.4.3, and v4.6.0 check for a configured second factor even when the login policy does not require enrollment. [Release change](https://github.com/zitadel/zitadel/commit/f7309f82953713922421add61d85994d876e8999)

Release context: `2025-11`.

v2.71.19, v3.4.4, and v4.6.5 exclude authentication methods that are still being set up when evaluating MFA requirements. [MFA requirement check](https://github.com/zitadel/zitadel/issues/11056)

Release context: `2025-09`.

v4.3.0 supports session validation for users with multiple authentication methods. [Release change](https://github.com/zitadel/zitadel/issues/10610)

## Password, email, and invitation policies

### Login app verification settings

Set `EMAIL_VERIFICATION=true` to require a verified address at sign-in. Login leaves codes unsubmitted on page load by default so link scanners cannot consume them during prefetching, and `NEXT_PUBLIC_AUTO_SUBMIT_CODE=true` enables automatic submission.

Release context: `2026-02`.

v4.11.0 adds the option to disable automatic email verification in Login. [Email verification option](https://github.com/zitadel/zitadel/issues/11515)

Release context: `2025-09`.

Starting in v4.1.0, Login checks the user's email verification status before continuing to the callback. [Release change](https://github.com/zitadel/zitadel/issues/10516)

### Custom password-reset delivery

`POST /v2/users/{userId}/password_reset` with `sendLink.urlTemplate` to customize the delivered link with `{{.UserID}}`, `{{.OrgID}}`, and `{{.Code}}`, or with `{"returnCode":{}}` to obtain `verificationCode` for server-side delivery. Then `POST /v2/users/{userId}/password` with `{"newPassword":{"password":"<new-password>","changeRequired":false},"verificationCode":"<code>"}`.

Release context: `2026-03`.

v4.12.0 adds a current-password field to password reset requests. [Password reset change](https://github.com/zitadel/zitadel/issues/11534)

### Password and OTP lockout thresholds

Password and OTP failures have separate attempt limits in **Lockout**, and setting either limit to `0` disables lockout for that category. An administrator unlocks a locked account from the Management Console.

Release context: `2025-10`.

In v2.71.18, v3.4.3, and v4.6.0, password changes that supply the old password honor the lockout policy, and password checks can incur a delay. [Release change](https://github.com/zitadel/zitadel/commit/d3713dfaed56e60ae029896a472200c72f6fb396)

### Organization login policy in Session API password checks

Release context: `2026-11-zitadel-zitadel-release-notes`.

In v4.20.3, Session API password checks follow the user's organization login policy, so route users to their identity provider when that policy disables username/password sign-in, which also blocks password-based password changes. A check returns `FAILED_PRECONDITION` with `Errors.Org.LoginPolicy.UsernamePasswordNotAllowed` when username/password login is disabled, `Errors.Org.LoginPolicy.NotFound` when the policy cannot be read, or `Errors.User.UserIDMissing` (`COMMAND-Vz4tb`) when the session has no user organization. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

Release context: `2026-02`.

In v4.11.0, Login replaces `allowUsernamePassword` with `allowLocalAuthentication` when deciding whether to offer local sign-in. [Local authentication change](https://github.com/zitadel/zitadel/issues/11413)

### Invite-code eligibility, delivery, replacement, and expiry

Release context: `2025-05`.

v3.2.1 and v2.71.11 allow invite codes for users whose email addresses are already verified.

Release context: `4.0.0`.

Invite-code generation is available after repeated verification failures. [Release change](https://github.com/zitadel/zitadel/issues/10323)

Release context: `2025-10`.

Starting in v4.5.0, Login sends invite codes only to users whose email addresses are unverified. [Release change](https://github.com/zitadel/zitadel/issues/10943)

Release context: `2026-03`.

v4.12.0 lets callers generate a new invite code while the previous code is still valid. v4.12.2 and v3.4.8 determine WebAuthn invite-code expiration from the code’s creation date. [New code generation](https://github.com/zitadel/zitadel/issues/11649) · [v4.12.2 expiration fix](https://github.com/zitadel/zitadel/commit/dd4bc2fba06a9a4b4d7db4140b686b85e69d5321) · [v3.4.8 expiration fix](https://github.com/zitadel/zitadel/commit/ad81f3264ae0d326c6dac74dec48dbb44ffbc4f2)

Release context: `2026-08`.

v4.17.0 allows invite codes for users whose authentication methods have all been removed. Invite-code settings are manageable through secret generators starting in v4.16.0.

## Redirects, domains, and administrator policies

### Development-mode redirect patterns

Development mode enables insecure HTTP and glob patterns in registered redirect URIs. Use `/**/` for zero or more directories, as in `http://localhost:3000/**/callback`, and escape IPv6 brackets, as in `http://\[::1\]:80`.

### Login policy without an authorization request

Direct visits to Login and email flows that lack the original authorization request use the policy's **Default Redirect URI**, which defaults to `/ui/console/` on the instance domain. Configure this under **Default Settings → Login Behavior and Security** to send those users to your application.

Release context: `2026-06`.

In v4.15.3, Login checks that `defaultRedirectUri` is set before redirecting from the OIDC and SAML `FailedPrecondition` handlers. [Redirect guard](https://github.com/zitadel/zitadel/commit/038265925a3b05ac1df8aad461ab071983e9eb85)

### Organization domain verification

Keep the DNS TXT challenge record after verification because domain ownership is checked periodically. Claiming a domain can rename an existing global user's colliding login name to a generated domain and trigger a notification to the affected user.

Release context: `2026-08`.

Starting in v4.16.2, HTTP-based organization domain verification uses the protected HTTP client.

### Public organization registration restriction

New instances allow public organization registration by default, and self-hosted operators can set defaults in `DefaultInstance.Restrictions` or use the Feature Restrictions Admin API as `IAM_OWNER`. Disallowing public registration restricts organization creation to instance owners and makes `/ui/login/register/org` return HTTP 404 for GET and 409 for POST.

### Self-hosted administrator permission mappings

Define custom administrator roles in `InternalAuthZ.RolePermissionMappings` in the instance configuration. Each entry has a `Role` and a `Permissions` list, for example `{Role: IAM_OWNER, Permissions: [iam.read, iam.write]}`.

## Notification providers

### Notification provider activation

Only the active provider for a channel delivers notifications, and the hosted instance's built-in SMTP provider is for testing and evaluation. SMS starts without a provider, and the built-in SMS integration accepts a sender number or a verification service SID alongside the account SID and token.

### HTTP notification providers

Create an HTTP provider at `POST /admin/v1/email/http` or `POST /admin/v1/sms/http` with `{"endpoint":"https://relay.example.com/notify","description":"Notification relay"}`, then activate it with `POST /admin/v1/{email|sms}/{id}/_activate`. The webhook JSON has `contextInfo` for the event, provider and recipient, `templateData` for rendered text and presentation, and `args` for values such as the raw verification code.

Release context: `2025-09`.

v4.2.0 adds a signing key for HTTP providers so receivers can verify signed provider requests. [Release change](https://github.com/zitadel/zitadel/issues/10641)

### SMTP password, relay, and XOAUTH2 support

Release context: `2026-01`.

Starting in v4.9.1, the SMTP configuration accepts an omitted password. [SMTP configuration change](https://github.com/zitadel/zitadel/issues/11193)

Release context: `2026-02`.

v4.11.0 adds XOAUTH2 SMTP authentication, configurable in the Console. The SMTP test API accepts relays without SMTP credentials, and SMTP gRPC responses expose scopes and report `none` when no SMTP authentication is configured. [XOAUTH2](https://github.com/zitadel/zitadel/issues/11239) · [Console settings](https://github.com/zitadel/zitadel/issues/11545) · [SMTP testing](https://github.com/zitadel/zitadel/issues/11514) · [gRPC response](https://github.com/zitadel/zitadel/issues/11554)

### Hosted service egress addresses

Allowlist the instance region's static address for inbound connections to your identity providers, notification servers, or Actions targets. Switzerland uses `34.65.158.196`, Europe `34.107.19.72`, United States `34.69.146.246`, and Australia `34.87.243.23`.
