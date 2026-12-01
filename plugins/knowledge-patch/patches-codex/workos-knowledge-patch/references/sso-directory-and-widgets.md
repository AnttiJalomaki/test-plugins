# SSO, Directory Sync, Domains, and Widgets

SDK release numbers in this reference refer to the WorkOS Node SDK.

## SSO connections, attributes, and session lifecycle

### SSO connection types

SSO supports Clever connections and OIDC connection types for Okta, Microsoft Entra ID, and Google.

### Identity-provider attribute mapping

AuthKit can use custom attributes sourced from identity providers. OIDC connections support mapping claims to standard and custom profile attributes, and SAML SSO supports mapping custom attributes from SAML responses.

### SSO sign-in consent

SSO can present a consent screen during sign-in as a safeguard against login CSRF and phishing.

### SSO session lifecycle

Account for the SSO session lifecycle's new Timed-out state and the additional events for monitoring SSO sessions.

### RP-initiated Single Logout

Starting in v12.4.0, use `sso.authorizeLogout()` to initiate Single Logout from the relying party. [Release change](https://github.com/workos/workos-node/issues/1769)

### SSO connection state filter

Starting in v12.4.0, filter connections by state with `sso.listConnections({ state })`. [Release change](https://github.com/workos/workos-node/issues/1763)

### Standalone SSO upstream OAuth tokens

Supply `provider_scopes` in the standalone SSO authorization URL to request upstream scopes. Read `oauth_tokens` from the SSO token response.

### SSO context on authentication events

From v8.9.0, authentication event deserialization preserves the SSO context.

### SAML certificate-renewal webhooks

Subscribe to certificate-renewal events to monitor SAML certificate renewals.

## Directory Sync contracts and provisioning

### Directory Sync SDK contracts

v12.0.0 moves Directory Sync to SDK code generated from the API spec as a breaking change. Check existing Directory Sync calls and response types against the v12 definitions. [Release change](https://github.com/workos/workos-node/issues/1626)

### Directory user names

Directory Sync's `DirectoryUser` exposes a `name` field starting in v12.0.0. [Release change](https://github.com/workos/workos-node/issues/1731)

### Directory-scoped user and group reads

From v12.3.0, the Directory Sync SDK can retrieve users and groups within a specified directory. [Release change](https://github.com/workos/workos-node/issues/1759)

### Predefined directory attributes

Directory profiles can supply `display_name`, `employee_number`, `organization`, `phone_numbers`, `manager_name`, and `manager_id` as predefined attributes.

### Azure Entra ID nested groups in Directory Sync

Azure Entra ID's SCIM provisioning does not expand deeply nested group memberships. If Directory Sync must pick up those memberships, provision them through groups that expose the required members directly. [Azure Entra nested groups guide](https://workos.com/blog/azure-entra-nested-groups-directory-sync)

### Directory-managed organization memberships

From v8.9.0, read `OrganizationMembership.directoryManaged` to identify memberships managed by Directory Sync.

## Admin Portal, IT contacts, and verified domains

### Admin Portal namespace

Change `sdk.portal` to `sdk.adminPortal` when upgrading to v9.

### Admin Portal IT contact emails

When upgrading to v12.0.0, replace the Admin Portal option `adminEmails` with `itContactEmails`. [Release change](https://github.com/workos/workos-node/issues/1730)

### Admin Portal link revocation and external user IDs

From v12.3.0, pass `externalUserId` in `adminPortal.generateLink()` options to associate a link with an external user. Use `adminPortal.revokeLink()` to invalidate a generated link. [Release change](https://github.com/workos/workos-node/issues/1727)

### IT Contacts API

Use SDK v10.12.0 or later to call the IT Contacts API from Node. [Release change](https://github.com/workos/workos-node/issues/1681)

### Admin Portal BYOK intent

From v8.6.0, use the Admin Portal's BYOK intent when sending an administrator to set up a customer-managed key.

### Domain verification during SSO setup

The Admin Portal prompts customers to verify their domains before configuring an SSO connection.

### SSO connection issue notifications

Configure an organization's IT admin email addresses so the admins receive direct notifications when its SSO connection has issues.

### Organization domain verification prefix

From v8.9.0, organization domain deserialization preserves the API's `verification_prefix` value.

### Domain verification failures

From v8.12.1, SDK event handlers can receive deserialized domain verification failures.

## Embedded widgets and localization

### Embedded administration widgets

Embed Directory Sync and log streaming administration in your app. The SSO Status widget lets users set up SSO and view connection status, and the Domain Verification widget lets them view and manage verified domains.

### User profile and organization switching widgets

Embed the User Profile and Organization Switcher widgets to give users profile management and organization switching inside your app.

### AuthKit and widget localization

AuthKit is available in 90 languages. Embedded widgets support the same number of languages and can automatically display text in the user's preferred language.

### Pipes widget token scope

From v12.0.0, `WidgetScope` includes `widgets:pipes:manage` for issuing a token with Pipes management access. [Release change](https://github.com/workos/workos-node/issues/1609)

### Additional widget token scopes

v12.1.0 expands the SDK's widget token scopes. Upgrade if an integration needs one of the scopes missing from earlier versions. [Release change](https://github.com/workos/workos-node/issues/1742)

Source batches: `product-changelog`, `2026-11-workos-workos-node-release-notes`, `node-sdk-releases`, `2026-10-workos-workos-node-release-notes`, `engineering-and-product-blog`.
