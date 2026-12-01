# Release changes by topic

## Console configuration and administration

### Actions V1 visibility in the Console

Release context: `2026-05`.

In v4.15.0, the Console shows Actions V1 to users with the permissions required to access it. [Console permissions](https://github.com/zitadel/zitadel/issues/12001)

### Administrator access to Console settings

Release context: `2026-04`.

In v4.14.0, the Console consistently shows the Settings page to administrators. [Settings visibility](https://github.com/zitadel/zitadel/issues/11779)

### Application authentication method in the Console

Release context: `2025-06`.

Starting in v3.3.0, the Console application page shows the name of the application's configured authentication method. [Release change](https://github.com/zitadel/zitadel/issues/9639)

### Console API origin

Release context: `2026-10-zitadel-zitadel-release-notes`.

Starting in v4.20.0, the Console derives the `api` value in `environment.json` from the origin used to request the file. [Console origin change](https://github.com/zitadel/zitadel/issues/12893)

### Console API v2 feature flag

Release context: `2025-05`.

In v3.0.0, enable the Console API v2 feature flag to use API v2 for human-user creation and session listing in the Console. The Console also exposes all feature flags available in that release.

### Console application framework configuration

Release context: `2025-11`.

v4.6.5 adds configuration for additional frameworks in the Console's application creation flow. [Console framework change](https://github.com/zitadel/zitadel/issues/11057)

### Console self-management

Release context: `2026-02`.

In v4.11.0, users can perform permitted self-management operations in the Console even when they have no explicit role. [Console self-management fix](https://github.com/zitadel/zitadel/issues/11583)

### Console user API configuration key

Release context: `2026-04`.

Use `ConsoleUseV2UserApi` in configuration. v4.13.1 restores this exact key for the Console’s V2 user API feature. [Configuration key](https://github.com/zitadel/zitadel/issues/11928)

### Console user API default

Release context: `2025-09`.

v4.1.2 enables `ConsoleUseV2UserApi` by default, so the Console uses the V2 user API without requiring administrators to enable the feature. [Release change](https://github.com/zitadel/zitadel/issues/10631)

### Cross-organization metadata in the Console

Release context: `2025-05`.

v3.0.0 restores management of user metadata for users in other organizations through the Console.

### Duplicate SMTP creation in the Console

Release context: `2026-04`.

In v4.14.0, the Console prevents duplicate SMTP configuration creation from the creation flow. [SMTP creation guard](https://github.com/zitadel/zitadel/issues/11868)

### Empty OIDC redirect URIs in the Console

Release context: `2026-04`.

In v4.14.0, the Console normalizes empty redirect URI values when updating OIDC applications. [Redirect URI handling](https://github.com/zitadel/zitadel/issues/12067)

### Enabled authentication factors on user pages

Release context: `2025-06`.

In v3.3.0, the Console user page only shows authentication factors that are enabled. [Release change](https://github.com/zitadel/zitadel/issues/9313)

### Individual feature updates in the Console

Release context: `2025-09`.

In v3.4.1 and v4.1.0, changing a feature in the Console patches that feature individually. [Release change](https://github.com/zitadel/zitadel/issues/10476)

### JWT identity-provider callback URLs

Release context: `2026-04`.

v4.14.0 corrects the JWT identity-provider callback URLs shown in the Console. [Callback URLs](https://github.com/zitadel/zitadel/issues/11966)

### Login policy creation in the Console

Release context: `2025-10`.

In v4.5.0, adding an authentication factor in the Console creates the required login policy if it is missing. [Release change](https://github.com/zitadel/zitadel/issues/10202)

### Login UI selection and SAML request permissions

Release context: `2025-05`.

In v3.0.0, the Console lets administrators choose the Login UI for a SAML application. Callers querying a SAML request are now subject to a permission check.

### Management Console feature flag

Release context: `2026-03`.

v4.12.0 restores the previous name of the Management Console feature flag. [Flag name change](https://github.com/zitadel/zitadel/issues/11706)

### Manager removal in the Console

v4.13.0 fixes removing managers through the Console. [Manager removal fix](https://github.com/zitadel/zitadel/issues/11627)

### Organization column in the Console grants list

v4.13.0 corrects the organization column in the Console's grants list. [Grants display fix](https://github.com/zitadel/zitadel/issues/11742)

### Organization context for Console API v2 user creation

Release context: `2025-06`.

With the Console API v2 feature enabled, v3.3.0 creates users in the organization selected in the Console. [Release change](https://github.com/zitadel/zitadel/issues/9971)

### Organization ID filter in the Console

Release context: `2025-05`.

In v3.1.0, administrators can filter the Console's organization list by organization ID.

### Read-only OIDC client ID

Release context: `2025-08`.

The client ID field in the OIDC application configuration is read-only in v3.3.3 and v4.0.1. [Release change](https://github.com/zitadel/zitadel/issues/10177)

### Role assignment changes in the Console

v4.13.0 fixes changing role assignments through the Console. [Role assignment fix](https://github.com/zitadel/zitadel/issues/11756)

### Role assignment removal from the admin profile

Release context: `2026-05`.

In v4.15.0, administrators can remove a role assignment directly from the admin profile in the Console. [Role assignment removal](https://github.com/zitadel/zitadel/issues/10376)

### Support identity provider in the Console

v4.17.2 adds Console support for the dedicated Support identity provider. [Console support](https://github.com/zitadel/zitadel/issues/12619)

## API authorization, queries, and errors

### Adjacent roles on user grants

Release context: `2026-08`.

v4.16.0 correctly removes consecutive roles from a user grant in one update.

### API binding for URLs with a type

Release context: `2025-11`.

v4.6.5 adds an HTTP API binding for a URL form that includes a type. [Binding change](https://github.com/zitadel/zitadel/commit/41543725dbef34d5b2354a9641d6ce9f87918b31)

### API user-state filters

Release context: `2025-05`.

v3.2.1 and v2.71.11 correct the mapping of requested user states in API queries.

### Distinct user-list totals

Release context: `2025-10`.

v4.4.0 counts distinct users in user-list query totals, so a user contributes only once to the total. [Release change](https://github.com/zitadel/zitadel/issues/10840)

### Event resource-owner overrides

Release context: `2026-06`.

Starting in v4.15.2, the event store allows the resource owner recorded for an event to be overridden. [Event-store change](https://github.com/zitadel/zitadel/issues/12261)

### gRPC response size

Release context: `2026-04`.

v4.14.0 raises the gRPC server’s outbound message size limit (`MaxSendMsgSize`). [gRPC message limit](https://github.com/zitadel/zitadel/issues/12066)

### HTTP status for unauthenticated v1 requests

Release context: `2026-04`.

The v1 gRPC gateway returns HTTP 401 for unauthenticated requests in v4.14.0. [Gateway status](https://github.com/zitadel/zitadel/issues/11786)

### Instance lookup errors

Release context: `2026-04`.

In v4.14.0, the instance interceptor propagates lookup errors other than `NotFound`, allowing clients to distinguish a lookup failure from a missing instance. [Error propagation](https://github.com/zitadel/zitadel/issues/12019)

### Localized API instance errors

Release context: `2026-03`.

v4.12.0 fixes translation of instance errors returned by the API. [API error translations](https://github.com/zitadel/zitadel/issues/11708)

### Organization scope for user grants

Release context: `2025-09`.

v4.1.0 corrects user grants on projects granted to their own organization. In v4.3.0, user-grant queries use the user's organization for scoping. [Same-organization grants](https://github.com/zitadel/zitadel/issues/10568) · [Query scope](https://github.com/zitadel/zitadel/issues/10732)

### Organization v2beta permissions

Release context: `2025-11`.

v4.6.3 corrects permission enforcement in the Organization v2beta service. [Permission check change](https://github.com/zitadel/zitadel/commit/8dcfff97ed52a8b9fc77ecb1f972744f42cff3ed)

### System users in permission checks

Release context: `2025-05`.

The permission-check framework introduced in v3.0.0 supports system users as callers.

### User-list permissions and upgrade regression

Release context: `2025-12`.

v3.4.5 and v4.7.2 enforce v2 permission checks for user listing. Some users lost the ability to list users after upgrading to those releases, and the regression was fixed in v3.4.6 and v4.7.4, respectively. [v3.4.5 release notes](https://github.com/zitadel/zitadel/releases/tag/v3.4.5) · [v4.7.2 release notes](https://github.com/zitadel/zitadel/releases/tag/v4.7.2)

### User-update permissions

Release context: `2026-02`.

In v4.11.1 and v3.4.7, the user-update API checks permissions based on the fields supplied in the request. [v4.11.1 permission check](https://github.com/zitadel/zitadel/commit/288f064e3ca990fde195e9a7ab363616e4fccdf1) · [v3.4.7 permission check](https://github.com/zitadel/zitadel/commit/61baf06b01af9d6aaa452ecacffb4f49765e762c)

## Account discovery, registration, and provider routing

### Absolute identity-provider redirects from login hints

Starting in v4.17.2, when `login_hint` leads to an absolute identity-provider URL, Login redirects to that URL as issued, including when Login is deployed under a base path. [Absolute redirect fix](https://github.com/zitadel/zitadel/issues/12610)

### Account selection after RP-initiated logout

v4.17.2 restores the Login account chooser after RP-initiated logout. [Account selection fix](https://github.com/zitadel/zitadel/issues/12638)

### Browser text correction on Login usernames

Starting in v4.13.0, Login disables browser auto-capitalization, autocorrect, and spell check on username fields. [Username input change](https://github.com/zitadel/zitadel/issues/11129)

### Case-insensitive external identity checks

Release context: `2025-08`.

External identity provider ID checks ignore letter case in v3.3.6 and v4.0.2. [Release change](https://github.com/zitadel/zitadel/issues/10460)

### Case-insensitive Login user discovery

Release context: `2025-08`.

In v4.0.2, Login matches login names and email addresses without regard to letter case during user discovery. [Release change](https://github.com/zitadel/zitadel/issues/10475)

### Configurable external-user message in Login

Release context: `2026-10-zitadel-zitadel-release-notes`.

v4.20.0 adds configurable Login text for an external-user creation failure case. [Login text change](https://github.com/zitadel/zitadel/issues/12724)

### Default organization for identity-provider user creation

Release context: `2025-11`.

Starting in v4.6.3, Login falls back to the default organization when it creates a user through an external identity provider without an organization context. [Default organization fallback](https://github.com/zitadel/zitadel/issues/11026)

### External identity-provider login hints

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.18.0, Login forwards `login_hint` to the external identity provider. [Login hint forwarding](https://github.com/zitadel/zitadel/issues/12760)

### External identity-provider profile updates

Release context: `2025-11`.

v4.6.5 fixes updates to user information during external identity-provider sign-in. [User update change](https://github.com/zitadel/zitadel/issues/11046)

### External provider redirect after domain discovery

Release context: `2026-08`.

Starting in v4.16.2, Login redirects to the external identity provider after domain discovery even when registration is disabled.

### External sign-in for unknown usernames

Starting in v4.17.2, Login can redirect an unknown user to the external identity provider found through domain discovery even with username enumeration protection enabled. [Domain discovery fix](https://github.com/zitadel/zitadel/issues/12581)

### Handling unknown usernames in Login

Release context: `2026-01`.

v4.9.0 fixes the application of the `LoginPolicy.IgnoreUnknownUsernames` configuration setting. With the setting enabled, v4.9.1 routes an unknown username to `/password`. [Configuration fix](https://github.com/zitadel/zitadel/issues/11243) · [Login routing fix](https://github.com/zitadel/zitadel/issues/11130)

```yaml
LoginPolicy:
  IgnoreUnknownUsernames: true
```

### Identity-provider callbacks

Release context: `2025-10`.

v4.6.0 prevents Login from processing the same identity-provider callback token twice. v4.6.1 corrects the redirect URL used after successful provider sign-in. [Callback token](https://github.com/zitadel/zitadel/issues/10948) · [Success URL](https://github.com/zitadel/zitadel/issues/10997)

### Identity-provider login routing

Release context: `2025-10`.

Starting in v4.3.1, Login routes users to the identity-provider flow when password authentication is disabled. v4.5.0 adds a fallback for identity-provider login and provides a redirect URL for failed provider flows. [Password-disabled routing](https://github.com/zitadel/zitadel/issues/10839) · [Fallback](https://github.com/zitadel/zitadel/issues/10876) · [Error redirect](https://github.com/zitadel/zitadel/issues/10883)

### Identity-provider profiles without names

Release context: `2026-08`.

In v4.16.0, Login can automatically create users from an identity provider even when the profile lacks name fields.

### Identity-provider registration in Login

Release context: `2026-03`.

v4.13.0 removes the `loginSettings.allowRegister` check for identity-provider flows, so this setting no longer gates those flows. [Identity-provider registration policy](https://github.com/zitadel/zitadel/issues/11731)

### Implicit identity-provider redirect URLs

Release context: `2026-01`.

v4.10.0 corrects the success and failure redirect URLs that Login generates for identity-provider flows using implicit URLs. [Redirect URL fix](https://github.com/zitadel/zitadel/issues/11389)

### Login V1 account auto-linking with suffixed usernames

Release context: `2025-07`.

v3.3.1 fixes automatic account linking in organizations that use suffixed usernames. [Release change](https://github.com/zitadel/zitadel/issues/10205)

### Login V1 external sign-in hardening

Release context: `2026-08`.

v4.16.2 and v3.4.14 fix an account pre-hijacking issue in Login V1's external identity-provider flow.

### Login V2 and deactivated organizations

Release context: `2026-08`.

Starting in v4.17.1, Login V2 blocks authentication for users in deactivated organizations.

### OIDC login hints

Release context: `2026-08`.

v4.16.0 uses the `oidc_` request ID prefix in Login for `prompt=login` with `login_hint`. v4.17.0 honors the hint without repeated automatic form submission.

### Organization discovery in Login

Release context: `2025-11`.

v4.7.0 supports organization discovery when Login starts without an explicit organization context. [Organization discovery](https://github.com/zitadel/zitadel/issues/10996)

### Organization scope in Login

Release context: `2025-10`.

v4.3.1 supports organization-domain scoping in Login. In v4.5.0, automatic account linking during identity-provider sign-in also respects the organization scope. [Domain scope](https://github.com/zitadel/zitadel/issues/10729) · [Account linking](https://github.com/zitadel/zitadel/issues/10931)

### Organization selection during registration

v4.17.2 aligns the organization selected for registration with the organization used to resolve the login policy. [Registration organization fix](https://github.com/zitadel/zitadel/issues/12621)

### Organization-scoped account chooser

Release context: `2026-08`.

In v4.16.0, Login preserves the organization domain suffix through account chooser navigation. If organization scoping filters out every session, Login goes to the login-name entry page.

### Previously authenticated accounts in the Login chooser

Release context: `2025-08`.

Login limits account selection to previously authenticated users in v2.71.15, v3.4.0, and v4.0.3. [v2.71.15 change](https://github.com/zitadel/zitadel/commit/9b16054138d345734dc2d1536b4dd82dbf548a15) · [v3.4.0 change](https://github.com/zitadel/zitadel/commit/9daec3dd5efb18c8d14240323992d87d100d01c7) · [v4.0.3 change](https://github.com/zitadel/zitadel/commit/1df24bebfe995e190aae7f081327772a016949ca)

### Primary authentication methods during user discovery

Release context: `2026-03`.

In v4.12.0, Login checks the user’s primary authentication methods during account discovery. [User discovery change](https://github.com/zitadel/zitadel/issues/11689)

### Session creation after registration

Release context: `2026-06`.

In v4.15.1, Login retries session creation when it returns `NotFound` immediately after registration. [Session retry fix](https://github.com/zitadel/zitadel/issues/12189)

### User organization in the Login V1 token context

Release context: `2025-07`.

Starting in v3.3.1, Login V1 consistently sets the user's organization in the token context. [Release change](https://github.com/zitadel/zitadel/issues/10221)

### Username changes from the two-factor prompt

Release context: `2025-12`.

In v4.7.2, the Back button on the two-factor authentication screen lets users return and change their sign-in username. [Login change](https://github.com/zitadel/zitadel/issues/11125)

## Password, passkey, and MFA flow fixes

### Code verification errors

Release context: `2026-01`.

Login uses a generic error message for failed code verification in v4.9.1 and v3.4.6. [v4.9.1 change](https://github.com/zitadel/zitadel/commit/b85ab69e4679b0268e2b0e9b4cd04e934af10dd2) · [v3.4.6 change](https://github.com/zitadel/zitadel/commit/0bb00dd9fc4e5e965f8e14fa2161a5076f3c308d)

### Email verification when MFA is required

Release context: `2026-06`.

In v4.15.1, Login redirects users to email verification when the login policy requires MFA and there are no visible factors to choose from. [Email verification fallback](https://github.com/zitadel/zitadel/issues/12060)

### External passkey registration

Release context: `2025-10`.

Login supports external passkey registration starting in v4.3.1. v4.6.0 fixes code generation for passkeys and restores the automatic passkey authentication prompt. [External registration](https://github.com/zitadel/zitadel/issues/10729) · [Code generation](https://github.com/zitadel/zitadel/issues/10966) · [Automatic prompt](https://github.com/zitadel/zitadel/issues/10991)

### Login invitations without a primary authentication method

Release context: `2026-04`.

In v4.14.0, Login routes users who have no primary authentication method through the invitation flow so they can set up sign-in. [Invitation flow](https://github.com/zitadel/zitadel/issues/11837)

### Login password changes

Release context: `2026-01`.

v4.10.0 fixes failures on Login’s `/password/change` route caused by eventual consistency and missing permissions. [Password-change fix](https://github.com/zitadel/zitadel/issues/11371)

### Login password forms

Release context: `2026-08`.

v4.17.0 includes a hidden username field in password-set and password-change forms. It also fixes the password page's `unknownContext` error caused by inconsistent handling of `ignoreUnknownUsernames`.

### Login V1 password expiration

Release context: `2026-01`.

Starting in v4.10.0, Login V1 checks password expiration only for local users who have a password. [Password expiration change](https://github.com/zitadel/zitadel/issues/11344)

### Login V1 password reset with email or phone sign-in

Release context: `2025-07`.

v3.3.1 fixes password reset in Login V1 when the user signs in with an email address or phone number. [Release change](https://github.com/zitadel/zitadel/issues/10228)

### Login V1 reauthentication with an ID-token hint

Release context: `2026-01`.

v4.9.1 fixes automatic reauthentication in Login V1 when an OIDC request includes `id_token_hint`. [ID-token hint handling](https://github.com/zitadel/zitadel/issues/11326)

### Native app-link association files

v4.17.2 corrects the association relations served in the well-known native app-link files and keeps cached responses scoped to the instance. [Association relations](https://github.com/zitadel/zitadel/issues/12634) · [Instance-scoped caching](https://github.com/zitadel/zitadel/issues/12644)

### Native-app callbacks and passkey links

Release context: `2026-08`.

v4.16.0 restores custom URI schemes for native-app callbacks in Login. v4.17.0 adds native-app links for passkeys.

### Passkey reauthentication

Release context: `2026-01`.

v4.10.0 restores passkey use during Login reauthentication. [Passkey reauthentication change](https://github.com/zitadel/zitadel/issues/11365)

### Password complexity in Login

Release context: `2026-02`.

In v4.11.0, the Login UI applies the configured password complexity settings. [Password complexity handling](https://github.com/zitadel/zitadel/issues/11528)

### SMS OTP country-code selector in Login V1

Release context: `2026-01`.

Use v4.10.1 for the country-code selector in Login V1’s SMS OTP flow. A packaging issue affected the selector in v4.10.0. [Release note](https://github.com/zitadel/zitadel/releases/tag/v4.10.0)

### SMS OTP resend behavior

Release context: `2026-11-zitadel-zitadel-release-notes`.

v4.20.4 adds a resend countdown to the SMS OTP page and prevents duplicate code sends. [SMS resend change](https://github.com/zitadel/zitadel/issues/13009)

## Notifications, email, and verification

### Case-insensitive email addresses

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.1, treat email addresses that differ only by letter case as equivalent. [Email address change](https://github.com/zitadel/zitadel/issues/12571)

### Duplicate email-code verification in Login

v4.14.0 fixes duplicate email-code verification in Login. [Email-code verification fix](https://github.com/zitadel/zitadel/issues/11893)

### Duplicate verification emails

v4.16.0 prevents the same verification email from being triggered twice. [Verification email fix](https://github.com/zitadel/zitadel/issues/11995)

### Login request context during verification and resends

Release context: `2026-04`.

In v4.14.0, Login carries the OIDC or SAML `requestId` when resending an invite or email code. Email verification also preserves the OIDC request context. [Resend context](https://github.com/zitadel/zitadel/issues/11927) · [Verification context](https://github.com/zitadel/zitadel/issues/11990)

### Login V2 links in email notifications

Release context: `2026-03`.

v4.12.0 fixes email notification links for deployments configured to use Login V2. [Notification links](https://github.com/zitadel/zitadel/issues/10711)

### Password-change notification policy

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.2, password changes skip the notification email when its policy is missing. [Notification behavior](https://github.com/zitadel/zitadel/issues/13057)

### SMTPUTF8 email addresses

Release context: `2026-01`.

v4.8.1 accepts email addresses that require SMTPUTF8, including addresses with non-ASCII local parts. [Email address support](https://github.com/zitadel/zitadel/issues/11115)

## Login proxy, runtime, and browser behavior

### Custom headers in the Login proxy

Release context: `2026-06`.

In v4.15.1, the Login proxy applies custom request headers configured through the environment to proxied requests. [Header forwarding fix](https://github.com/zitadel/zitadel/issues/12144)

### Empty custom Login headers

Release context: `2026-01`.

Starting in v4.9.0, Login removes custom request headers whose configured value is empty. [Header handling change](https://github.com/zitadel/zitadel/issues/11263)

### Login compatibility with older Safari and iOS

Release context: `2026-11-zitadel-zitadel-release-notes`.

v4.20.4 restores Login support for Safari and iOS versions earlier than 16.4. [Compatibility fix](https://github.com/zitadel/zitadel/issues/13074)

### Login Connect error handling

Release context: `2026-04`.

In v4.14.0, Login’s `ClassifiedConnectError` passes `instanceof ConnectError` checks, so Connect error handlers also catch classified errors. [Connect error compatibility](https://github.com/zitadel/zitadel/issues/12022)

### Login header forwarding

Release context: `2025-12`.

Starting in v4.7.1, Login resolves the host header consistently and forwards request headers when calling backend APIs. [Header forwarding change](https://github.com/zitadel/zitadel/commit/4c879b47334e01d4fcab921ac1b44eda39acdb96)

### Multi-domain Login redirects

Release context: `2026-03`.

v4.12.0 adds redirect configuration options for multi-domain Login deployments. [Redirect configuration](https://github.com/zitadel/zitadel/issues/11527)

### React and Next.js security updates

Release context: `2025-12`.

v4.7.5 updates React and Next.js for CVE-2025-55182 and CVE-2025-66478. It also updates Next.js in Login for CVE-2025-55184 and CVE-2025-55183. [React and Next.js update](https://github.com/zitadel/zitadel/issues/11143) · [Login update](https://github.com/zitadel/zitadel/issues/11179)

### SAML POST payloads beyond cookie limits

Release context: `2026-02`.

v4.11.0 lets Login handle SAML POST payloads that exceed browser cookie limits and fixes the SAML service-provider POST flow. [SAML POST handling](https://github.com/zitadel/zitadel/issues/11170)

## Branding, images, and localization

### Additional languages

Release context: `2026-01`.

v4.9.0 adds Ukrainian language support, French localization, and a Dutch (`nl`) locale for Login. v4.10.0 adds Arabic language support. [Ukrainian](https://github.com/zitadel/zitadel/issues/10696) · [French](https://github.com/zitadel/zitadel/issues/11050) · [Dutch](https://github.com/zitadel/zitadel/issues/11139) · [Arabic](https://github.com/zitadel/zitadel/issues/11161)

### Allowed languages in the API

Release context: `2026-02`.

v4.11.0 exposes the allowed-language list in the API as `allowed_languages`. [API response change](https://github.com/zitadel/zitadel/issues/11553)

### Custom branding fonts in Login

Release context: `2026-06`.

v4.15.2 loads the custom font from the branding settings and permits it in Login’s Content Security Policy. [Custom font fix](https://github.com/zitadel/zitadel/issues/12279)

### Hosted Login localization

Release context: `4.0.0`.

Hosted Login gains a translation API, and the release adds Turkish language support. Login V2 also localizes required-input messages. [Translation API](https://github.com/zitadel/zitadel/issues/10011) · [Turkish support](https://github.com/zitadel/zitadel/issues/10198) · [Required-input messages](https://github.com/zitadel/zitadel/issues/10288)

### Hungarian in Login V2

Release context: `2026-08`.

v4.17.0 adds the Hungarian (`hu`) locale to Login V2.

### Italian two-factor email codes

Release context: `2025-10`.

v4.3.1 preserves the literal `{{:code}}` placeholder in the Italian two-factor email template so the generated code appears in the message. [Release change](https://github.com/zitadel/zitadel/issues/10805)

### Japanese Login locale

Release context: `2025-10`.

v4.5.0 adds Japanese localization to the Login frontend. [Release change](https://github.com/zitadel/zitadel/issues/10811)

### Localized legal links during sign-up

Release context: `2026-05`.

In v4.15.0, Login resolves legal links on the sign-up page for the active language. [Sign-up links](https://github.com/zitadel/zitadel/issues/11913)

### Login default colors

Release context: `2026-03`.

v4.13.0 changes the built-in color palette for deployments that rely on the Login theme defaults. [Default color change](https://github.com/zitadel/zitadel/issues/11629)

### Login image policy at runtime

Release context: `2026-03`.

v4.12.0 fixes build-time resolution of Login’s `img-src` Content Security Policy directive so image sources can follow runtime configuration. [Image policy fix](https://github.com/zitadel/zitadel/issues/11603)

### Login images

Release context: `2025-09`.

v4.1.0 allows instance assets under Login's Content Security Policy image directive and disables Login V2 image optimization. v4.3.0 removes Login's image optimizer. [Instance assets](https://github.com/zitadel/zitadel/issues/10579) · [Optimization disabled](https://github.com/zitadel/zitadel/issues/10508) · [Optimizer removal](https://github.com/zitadel/zitadel/issues/10702)

### Login languages and OIDC locale hints

Release context: `2026-03`.

v4.12.0 derives the languages offered in Login from settings. v4.13.0 makes Login V2 honor the OIDC `ui_locales` hint. [Language settings](https://github.com/zitadel/zitadel/issues/11372) · [OIDC locale hint](https://github.com/zitadel/zitadel/issues/11617)

### Login theme toggle

Release context: `2026-04`.

In v4.14.0, the Login theme toggle follows the branding `themeMode` setting. [Theme handling](https://github.com/zitadel/zitadel/issues/11903)

### Login theming

Release context: `2025-10`.

v4.4.0 adds a theme system for customizing the Login UI. [Release change](https://github.com/zitadel/zitadel/issues/10848)

### Login V2 input label translations

Release context: `2025-09`.

Starting in v4.1.0, Login V2 localizes form input labels. [Release change](https://github.com/zitadel/zitadel/issues/10233)

### Portuguese in Login V2

Release context: `2026-04`.

v4.14.0 adds the Portuguese (`pt`) locale to Login V2. [Portuguese translations](https://github.com/zitadel/zitadel/issues/11897)

### Registration language in new user profiles

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.6, Login saves the language used during registration in the new user's profile. [Profile language change](https://github.com/zitadel/zitadel/issues/13113)

### Restricted-language settings

Release context: `2025-06`.

v2.70.13, v2.71.12, and v3.2.3 fix updates to the restricted-language setting. [Release change](https://github.com/zitadel/zitadel/issues/9947)

### Romanian language support

Release context: `2025-05`.

Romanian is available as a supported language starting in v3.0.0.

## Metrics, tracing, and log exports

### ConnectRPC tracing

Release context: `2025-12`.

v4.7.2 adds a tracing interceptor to ConnectRPC services, so their calls appear in request traces when tracing is enabled. [Tracing change](https://github.com/zitadel/zitadel/issues/11147)

### Cross-application tracing for v2 APIs

Release context: `2026-02`.

Starting in v4.11.0, distributed traces for v2 API calls can span application boundaries. [Distributed tracing](https://github.com/zitadel/zitadel/issues/11453)

### Google attributes in telemetry

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.18.0, telemetry automatically detects Google attributes. [Attribute detection](https://github.com/zitadel/zitadel/issues/12694)

### gRPC status-code metrics

Release context: `2025-10`.

v4.6.0 corrects the gRPC status-code mapping in `grpc_server_grpc_status_code_total`. Dashboards and alerts grouped by status code can show different counts after the upgrade. [Release change](https://github.com/zitadel/zitadel/issues/10989)

### HTTP metric route labels

Release context: `2026-08`.

v4.16.3 records route patterns in HTTP metrics in place of concrete request paths. Update dashboards and alert rules that match concrete paths.

### Identity-provider template counts in telemetry

Starting in v4.13.0, telemetry counts identity-provider templates. [Telemetry count change](https://github.com/zitadel/zitadel/issues/11720)

### Log streams and error reporting

Release context: `2026-02`.

v4.11.0 adds log streams and GCP Error Reporting support. v4.11.1 corrects the log stream used during setup and applies `slog` masking to grouped attributes. [Log streams](https://github.com/zitadel/zitadel/issues/11435) · [Error Reporting](https://github.com/zitadel/zitadel/issues/11355) · [Setup logging](https://github.com/zitadel/zitadel/issues/11623) · [Grouped attribute masking](https://github.com/zitadel/zitadel/issues/11606)

### OpenTelemetry environment configuration

Release context: `2026-04`.

v4.14.0 supports standard OpenTelemetry exporter environment variables through `autoexport`. [Exporter configuration](https://github.com/zitadel/zitadel/issues/11864)

### OpenTelemetry export and service names

Release context: `2026-03`.

v4.13.0 adds push-based OpenTelemetry export of logs, metrics, and traces from Login. OpenTelemetry resources now use the configured service name. [Login export](https://github.com/zitadel/zitadel/issues/11429) · [Service name](https://github.com/zitadel/zitadel/issues/11818)

### OpenTelemetry log filtering and masking

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.1, OpenTelemetry log exports honor the configured log level and masking. [Log export change](https://github.com/zitadel/zitadel/issues/12997)

### OpenTelemetry scope information in metrics

Release context: `2025-08`.

v2.71.15, v3.3.6, and v4.0.2 omit the default OpenTelemetry instrumentation scope information from metrics. [Release change](https://github.com/zitadel/zitadel/issues/10306)

### PostgreSQL connection-pool metrics

Release context: `2026-09-zitadel-zitadel-release-notes`.

Starting in v4.18.0, metrics include PostgreSQL connection-pool statistics from `pgxpool`. [Pool metrics](https://github.com/zitadel/zitadel/issues/12737)

### Projection metrics and telemetry service names

Release context: `2025-05`.

v3.0.0 adds Prometheus metrics for projection handlers and makes the service name reported in metrics and traces configurable.

### River metric units

Release context: `2025-09`.

v2.71.17, v3.4.2, and v4.1.0 correct the OpenTelemetry units reported for River queue metrics. Dashboards and alert rules that use the old units may need adjustment after an upgrade. [Release change](https://github.com/zitadel/zitadel/issues/10425)

### River queue OpenTelemetry metrics

Release context: `2025-07`.

v3.3.1 enables OpenTelemetry metrics for the River job queue. [Release change](https://github.com/zitadel/zitadel/issues/10044)

### Tarpit delay telemetry

Release context: `2026-11-zitadel-zitadel-release-notes`.

Starting in v4.20.6, tarpit delays appear in a trace span and a log entry, so operators can identify intentional delays when investigating request latency. [Tarpit telemetry](https://github.com/zitadel/zitadel/issues/13114)
