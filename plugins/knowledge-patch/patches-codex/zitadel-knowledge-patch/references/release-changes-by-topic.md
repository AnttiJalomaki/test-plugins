# Release changes by topic

## Console APIs and feature configuration

### Console API v2 feature flag

*Source batch: `2025-05`.*

In v3.0.0, enable the Console API v2 feature flag to use API v2 for human-user creation and session listing in the Console. The Console also exposes all feature flags available in that release.

### Organization context for Console API v2 user creation

*Source batch: `2025-06`.*

With the Console API v2 feature enabled, v3.3.0 creates users in the organization selected in the Console. [Release change](https://github.com/zitadel/zitadel/issues/9971)

### Console user API default

*Source batch: `2025-09`.*

v4.1.2 enables `ConsoleUseV2UserApi` by default, so the Console uses the V2 user API without requiring administrators to enable the feature. [Release change](https://github.com/zitadel/zitadel/issues/10631)

### Console user API configuration key

*Source batch: `2026-04`.*

Use `ConsoleUseV2UserApi` in configuration. v4.13.1 restores this exact key for the Console’s V2 user API feature. [Configuration key](https://github.com/zitadel/zitadel/issues/11928)

### Individual feature updates in the Console

*Source batch: `2025-09`.*

In v3.4.1 and v4.1.0, changing a feature in the Console patches that feature individually. [Release change](https://github.com/zitadel/zitadel/issues/10476)

### Management Console feature flag

*Source batch: `2026-03`.*

v4.12.0 restores the previous name of the Management Console feature flag. [Flag name change](https://github.com/zitadel/zitadel/issues/11706)

### Console API origin

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

Starting in v4.20.0, the Console derives the `api` value in `environment.json` from the origin used to request the file. [Console origin change](https://github.com/zitadel/zitadel/issues/12893)

## Console administration and application settings

### Cross-organization metadata in the Console

*Source batch: `2025-05`.*

v3.0.0 restores management of user metadata for users in other organizations through the Console.

### Organization ID filter in the Console

*Source batch: `2025-05`.*

In v3.1.0, administrators can filter the Console's organization list by organization ID.

### Enabled authentication factors on user pages

*Source batch: `2025-06`.*

In v3.3.0, the Console user page only shows authentication factors that are enabled. [Release change](https://github.com/zitadel/zitadel/issues/9313)

### Application authentication method in the Console

*Source batch: `2025-06`.*

Starting in v3.3.0, the Console application page shows the name of the application's configured authentication method. [Release change](https://github.com/zitadel/zitadel/issues/9639)

### Read-only OIDC client ID

*Source batch: `2025-08`.*

The client ID field in the OIDC application configuration is read-only in v3.3.3 and v4.0.1. [Release change](https://github.com/zitadel/zitadel/issues/10177)

### Login policy creation in the Console

*Source batch: `2025-10`.*

In v4.5.0, adding an authentication factor in the Console creates the required login policy if it is missing. [Release change](https://github.com/zitadel/zitadel/issues/10202)

### Console application framework configuration

*Source batch: `2025-11`.*

v4.6.5 adds configuration for additional frameworks in the Console's application creation flow. [Console framework change](https://github.com/zitadel/zitadel/issues/11057)

### Console self-management

*Source batch: `2026-02`.*

In v4.11.0, users can perform permitted self-management operations in the Console even when they have no explicit role. [Console self-management fix](https://github.com/zitadel/zitadel/issues/11583)

### Administrator access to Console settings

*Source batch: `2026-04`.*

In v4.14.0, the Console consistently shows the Settings page to administrators. [Settings visibility](https://github.com/zitadel/zitadel/issues/11779)

### Duplicate SMTP creation in the Console

*Source batch: `2026-04`.*

In v4.14.0, the Console prevents duplicate SMTP configuration creation from the creation flow. [SMTP creation guard](https://github.com/zitadel/zitadel/issues/11868)

### JWT identity-provider callback URLs

*Source batch: `2026-04`.*

v4.14.0 corrects the JWT identity-provider callback URLs shown in the Console. [Callback URLs](https://github.com/zitadel/zitadel/issues/11966)

### Empty OIDC redirect URIs in the Console

*Source batch: `2026-04`.*

In v4.14.0, the Console normalizes empty redirect URI values when updating OIDC applications. [Redirect URI handling](https://github.com/zitadel/zitadel/issues/12067)

### Actions V1 visibility in the Console

*Source batch: `2026-05`.*

In v4.15.0, the Console shows Actions V1 to users with the permissions required to access it. [Console permissions](https://github.com/zitadel/zitadel/issues/12001)

### Role assignment removal from the admin profile

*Source batch: `2026-05`.*

In v4.15.0, administrators can remove a role assignment directly from the admin profile in the Console. [Role assignment removal](https://github.com/zitadel/zitadel/issues/10376)

### Support identity provider in the Console

v4.17.2 adds Console support for the dedicated Support identity provider. [Console support](https://github.com/zitadel/zitadel/issues/12619)

### Manager removal in the Console

v4.13.0 fixes removing managers through the Console. [Manager removal fix](https://github.com/zitadel/zitadel/issues/11627)

### Organization column in the Console grants list

v4.13.0 corrects the organization column in the Console's grants list. [Grants display fix](https://github.com/zitadel/zitadel/issues/11742)

### Role assignment changes in the Console

v4.13.0 fixes changing role assignments through the Console. [Role assignment fix](https://github.com/zitadel/zitadel/issues/11756)

### Sign in with Apple callback URL

v4.13.0 corrects the callback URL shown by the UI for Sign in with Apple. Use the corrected URL when configuring the provider. [Callback URL display fix](https://github.com/zitadel/zitadel/issues/11439)

## Language settings and localization

### Romanian language support

*Source batch: `2025-05`.*

Romanian is available as a supported language starting in v3.0.0.

### Restricted-language settings

*Source batch: `2025-06`.*

v2.70.13, v2.71.12, and v3.2.3 fix updates to the restricted-language setting. [Release change](https://github.com/zitadel/zitadel/issues/9947)

### Hosted Login localization

*Source batch: `4.0.0`.*

Hosted Login gains a translation API, and the release adds Turkish language support. Login V2 also localizes required-input messages. [Translation API](https://github.com/zitadel/zitadel/issues/10011) · [Turkish support](https://github.com/zitadel/zitadel/issues/10198) · [Required-input messages](https://github.com/zitadel/zitadel/issues/10288)

### Login V2 input label translations

*Source batch: `2025-09`.*

Starting in v4.1.0, Login V2 localizes form input labels. [Release change](https://github.com/zitadel/zitadel/issues/10233)

### Japanese Login locale

*Source batch: `2025-10`.*

v4.5.0 adds Japanese localization to the Login frontend. [Release change](https://github.com/zitadel/zitadel/issues/10811)

### Italian two-factor email codes

*Source batch: `2025-10`.*

v4.3.1 preserves the literal `{{:code}}` placeholder in the Italian two-factor email template so the generated code appears in the message. [Release change](https://github.com/zitadel/zitadel/issues/10805)

### Additional languages

*Source batch: `2026-01`.*

v4.9.0 adds Ukrainian language support, French localization, and a Dutch (`nl`) locale for Login. v4.10.0 adds Arabic language support. [Ukrainian](https://github.com/zitadel/zitadel/issues/10696) · [French](https://github.com/zitadel/zitadel/issues/11050) · [Dutch](https://github.com/zitadel/zitadel/issues/11139) · [Arabic](https://github.com/zitadel/zitadel/issues/11161)

### Allowed languages in the API

*Source batch: `2026-02`.*

v4.11.0 exposes the allowed-language list in the API as `allowed_languages`. [API response change](https://github.com/zitadel/zitadel/issues/11553)

### Login languages and OIDC locale hints

*Source batch: `2026-03`.*

v4.12.0 derives the languages offered in Login from settings. v4.13.0 makes Login V2 honor the OIDC `ui_locales` hint. [Language settings](https://github.com/zitadel/zitadel/issues/11372) · [OIDC locale hint](https://github.com/zitadel/zitadel/issues/11617)

### Localized API instance errors

*Source batch: `2026-03`.*

v4.12.0 fixes translation of instance errors returned by the API. [API error translations](https://github.com/zitadel/zitadel/issues/11708)

### Portuguese in Login V2

*Source batch: `2026-04`.*

v4.14.0 adds the Portuguese (`pt`) locale to Login V2. [Portuguese translations](https://github.com/zitadel/zitadel/issues/11897)

### Localized legal links during sign-up

*Source batch: `2026-05`.*

In v4.15.0, Login resolves legal links on the sign-up page for the active language. [Sign-up links](https://github.com/zitadel/zitadel/issues/11913)

### Hungarian in Login V2

*Source batch: `2026-08`.*

v4.17.0 adds the Hungarian (`hu`) locale to Login V2.

### Registration language in new user profiles

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.6, Login saves the language used during registration in the new user's profile. [Profile language change](https://github.com/zitadel/zitadel/issues/13113)

## Login presentation, branding, and input behavior

### Login images

*Source batch: `2025-09`.*

v4.1.0 allows instance assets under Login's Content Security Policy image directive and disables Login V2 image optimization. v4.3.0 removes Login's image optimizer. [Instance assets](https://github.com/zitadel/zitadel/issues/10579) · [Optimization disabled](https://github.com/zitadel/zitadel/issues/10508) · [Optimizer removal](https://github.com/zitadel/zitadel/issues/10702)

### Login theming

*Source batch: `2025-10`.*

v4.4.0 adds a theme system for customizing the Login UI. [Release change](https://github.com/zitadel/zitadel/issues/10848)

### Login image policy at runtime

*Source batch: `2026-03`.*

v4.12.0 fixes build-time resolution of Login’s `img-src` Content Security Policy directive so image sources can follow runtime configuration. [Image policy fix](https://github.com/zitadel/zitadel/issues/11603)

### Login default colors

*Source batch: `2026-03`.*

v4.13.0 changes the built-in color palette for deployments that rely on the Login theme defaults. [Default color change](https://github.com/zitadel/zitadel/issues/11629)

### Login theme toggle

*Source batch: `2026-04`.*

In v4.14.0, the Login theme toggle follows the branding `themeMode` setting. [Theme handling](https://github.com/zitadel/zitadel/issues/11903)

### Custom branding fonts in Login

*Source batch: `2026-06`.*

v4.15.2 loads the custom font from the branding settings and permits it in Login’s Content Security Policy. [Custom font fix](https://github.com/zitadel/zitadel/issues/12279)

### Browser text correction on Login usernames

Starting in v4.13.0, Login disables browser auto-capitalization, autocorrect, and spell check on username fields. [Username input change](https://github.com/zitadel/zitadel/issues/11129)

### Configurable external-user message in Login

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.20.0 adds configurable Login text for an external-user creation failure case. [Login text change](https://github.com/zitadel/zitadel/issues/12724)
