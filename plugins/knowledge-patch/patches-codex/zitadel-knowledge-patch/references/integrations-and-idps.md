# Service integration and identity providers

## Organization bootstrap and service credentials

### Bootstrap an organization with its first owner

The hosted organization registration form grants the first registrant `ORG_OWNER`. For a custom onboarding form using the legacy Admin API, `POST /admin/v1/orgs/_setup` creates an organization and its first password-based human administrator in one request. Supply `org` and `human` and omit `roles` to grant `ORG_OWNER`.

```json
{
  "org": {"name": "Acme", "domain": "acme.example"},
  "human": {
    "userName": "owner",
    "profile": {"firstName": "Avery", "lastName": "Ng"},
    "email": {"email": "owner@acme.example"},
    "password": "<initial-password>"
  }
}
```

### Service-account secrets and PAT expiry

In **Service Accounts → Actions → Generate Client Secret**, copy the returned client ID and secret for the `client_credentials` grant. The secret is shown once and must be regenerated if lost. Under **Personal Access Token → New**, leaving the expiry empty creates a non-expiring token, and the token value is shown once.

### Registering service-account public keys

Upload your own public key with `zitadel.user.v2.UserService.AddKey`, or generate a key from the service account's **Keys** tab and download the one-time JSON containing `type: "serviceaccount"`, `keyId`, `key`, and `userId`. A generated key with an expiry date expires at midnight on that date.

### Resource-server registration for introspection

Register a backend that introspects incoming tokens as an **API** application in the receiving project, with **Basic** or **JWT** as its authentication method. A downloaded JWT key for this application has `type: "application"`, `keyId`, `key`, `appId`, and `clientId`.

### Direct authentication to the self-hosted System API

Define a lowercase system user ID under runtime `SystemAPIUsers`. Supply its public key with `Path` or base64-encoded `KeyData`. With `Memberships` omitted the user gets the `System` membership with `SYSTEM_OWNER`. Use `MemberType: IAM` or `MemberType: Organization` with `AggregateID` and `Roles` to scope memberships to a specific instance or organization.

Sign a JWT with the corresponding RSA private key. Set both `iss` and `sub` to the system user ID, `aud` to the System API origin including its scheme and any non-default port, and include `iat` and `exp`. Send the signed JWT itself as the bearer credential.

```sh
TOKEN=$(zitadel-tools key2jwt --audience="$SYSTEM_ORIGIN" --key=system-user-1.pem --issuer=system-user-1)
curl -X POST "$SYSTEM_ORIGIN/system/v1/instances/_search" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"
```

### System API certificate tokens

*Source batch: `2026-04`.*

v4.14.0 adds the option to use X.509 certificate-based tokens for System API users. [Certificate token support](https://github.com/zitadel/zitadel/issues/11876)

### Public-key algorithms

*Source batch: `2026-04`.*

v4.14.0 accepts ECDSA and Ed25519 public keys. [Public-key support](https://github.com/zitadel/zitadel/issues/11819)

## Audit integration and API clients

### Admin Event API filters

Grant the caller `IAM_OWNER_VIEWER` or `IAM_OWNER` and use `POST /admin/v1/events/_search`. Discover the filter names with `POST /admin/v1/events/types/_search` and `POST /admin/v1/aggregates/types/_search`. Searches can also restrict sequence, editor user ID, aggregate ID, resource owner, and creation date.

```json
{"asc": true, "limit": 1000, "aggregateTypes": ["saml_session"], "eventTypes": ["saml_session.saml_response.added"]}
```

For OIDC audit queries, `oidc_session.added` catches ID-token-only sessions. Use `oidc_session.access_token.added` for access-token issuance and `oidc_session.refresh_token.added` and `oidc_session.refresh_token.renewed` to distinguish refresh-token issuance from renewal. Failed credential checks include `user.human.password.check.failed`, `user.mfa.otp.check.failed`, `user.human.mfa.u2f.token.check.failed`, and `user.human.passwordless.token.check.failed`.

### .NET API client authentication

Install `Zitadel.Api`. Use `ITokenProvider.Static(pat)` for a PAT or `ITokenProvider.ServiceAccount` with a downloaded key. Passing `"zitadel"` as the API project requests the core API audience.

```csharp
using System.IO;
using Zitadel.Api;
using Zitadel.Credentials;

var issuer = "https://login.example.com";
var account = ServiceAccount.LoadFromJsonString(File.ReadAllText("service-account.json"));
var auth = Clients.AuthService(new(issuer, ITokenProvider.ServiceAccount(account, issuer, "zitadel")));
var me = await auth.GetMyUserAsync(new());
```

## Provider activation and profile matching

### External provider activation and account options

Create and activate a shared provider in the instance defaults, or create it in a tenant's organization settings for that organization alone. The applicable login policy must allow external providers. The template's manual account creation and linking switches control user-driven steps separately from automatic creation and automatic matching.

### Case-insensitive external identity checks

*Source batch: `2025-08`.*

External identity provider ID checks ignore letter case in v3.3.6 and v4.0.2. [Release change](https://github.com/zitadel/zitadel/issues/10460)

### Verified email for automatic account linking

*Source batch: `2026-06`.*

Starting in v4.15.3, automatic account linking requires the external identity provider to report the user’s email address as verified. [Account-linking change](https://github.com/zitadel/zitadel/commit/c97012f0c5dc2fe960ae6e940cbea23229f0557f)

### Dedicated identity provider for another instance

*Source batch: `2026-08`.*

v4.17.0 adds the `Sign in with Zitadel` provider, including sign-in through Login V1 and synchronization of instance roles. `ManagementService` exposes `AddZitadelProvider` and `UpdateZitadelProvider`, updates are also supported at instance scope, and the provider works with get, list, delete, active-provider discovery, and identity-provider intents.

## JWT identity providers

### JWT identity-provider relay

Set the provider's issuer, JWKS endpoint, and token header name. When the browser reaches the configured JWT endpoint on the upstream app's domain, retrieve its existing session JWT and proxy a GET to `/idps/jwt` for Login V2 or `/ui/login/idps/jwt` for Login V1. Preserve the incoming query parameters, send the JWT in the configured header, and relay the response and redirect headers back to the browser. The provider checks audience membership when **Audience** is configured.

### JWT identity-provider intents

*Source batch: `2025-06`.*

v3.3.0 adds support for using an identity-provider intent to start sign-in with a configured JWT identity provider. [Release change](https://github.com/zitadel/zitadel/issues/9966)

### JWT identity-provider claim validation

*Source batch: `2026-06`.*

v4.15.2 and v3.4.12 always validate the `exp` and `iat` claims on JWT identity-provider tokens. Both releases also support managing the expected audience and validating the token’s `aud` claim. [v4.15.2 release notes](https://github.com/zitadel/zitadel/releases/tag/v4.15.2) · [v3.4.12 release notes](https://github.com/zitadel/zitadel/releases/tag/v3.4.12)

## LDAP lookup and transport

### LDAP provider settings

Configure server URLs, `BaseDN`, and a `BindDn` and `BindPassword` with permission to search for users. Object classes are combined with AND, and an LDAP attribute mapping for the user's ID is required. An OpenLDAP `inetOrgPerson` example uses `Userbase: dn`, `uid` as the user filter, and `uid` as the ID attribute. Enable **StartTLS** to upgrade an LDAP connection, or use `ldaps://`. A timeout of `0s` uses 60 seconds.

### LDAP user-filter composition

*Source batch: `2025-05`.*

In v3.1.0 and v2.71.11, LDAP user filters are joined with OR, so matching any one of the configured user filters is sufficient for that part of the lookup.

### LDAP special-character handling

*Source batch: `2025-10`.*

v4.4.0 fixes LDAP binding for distinguished names containing non-ASCII characters. v4.5.0 allows LDAP sign-in with special characters. [Distinguished names](https://github.com/zitadel/zitadel/issues/10578) · [Sign-in](https://github.com/zitadel/zitadel/issues/10798)

### LDAP username filter escaping

*Source batch: `2026-05`.*

v4.15.0 and v3.4.10 escape usernames in LDAP search filters so filter metacharacters in a username are treated as literal characters during lookup. [v4.15.0 fix](https://github.com/zitadel/zitadel/commit/a56d4bf0bc9212a25f11ad073c0172d3124e5414) · [v3.4.10 fix](https://github.com/zitadel/zitadel/commit/59fa3018d68eb16c3b2ffe0c9d03dabfc3ab5749)

## OAuth and OIDC provider templates

### Migrate a Generic OIDC provider in place

Migrate a Generic OIDC provider to the Google or Microsoft Entra template with `AdminService.MigrateGenericOIDCProvider` at instance scope or `ManagementService.MigrateGenericOIDCProvider` at organization scope. These calls preserve the provider's ID and user links. For Terraform, remove the old resource from state, migrate by API, and import the new resource type before the next apply.

```sh
terraform state rm zitadel_idp_oidc.old
# Run MigrateGenericOIDCProvider before importing the migrated provider.
terraform import zitadel_idp_google.google "$IDP_ID:$CLIENT_SECRET"
```

### Sign in with Apple

Register a Services ID associated with the primary App ID and use the Services ID as the template's **Client ID**. Supply the Apple developer **Team ID**, **Key ID**, and downloaded private key. The template requests `name` and `email` by default, and Login V1 needs the form POST callback.

### Microsoft Entra OIDC template

Match **Tenant Type** to the app registration's supported accounts. Use **Common** for organizational and personal accounts, **Organizations** for organizational accounts, **Consumers** for personal accounts, or **Tenant ID** with the directory ID to target a tenant. Configure delegated Graph `User.Read` and the optional ID token claims `email`, `given_name`, `family_name`, and `preferred_username`. The template always requests `openid` and `User.Read`, and its **Email Verified** switch determines whether to accept the supplied address as already verified.

### LinkedIn via Generic OAuth

Enable **Sign In with LinkedIn using OpenID Connect** on the LinkedIn app, then use **Generic OAuth** and request `openid profile email`. Use `https://www.linkedin.com/oauth/v2/authorization`, `https://www.linkedin.com/oauth/v2/accessToken`, and `https://api.linkedin.com/v2/userinfo` for the authorization, token, and user endpoints, respectively. Set the user ID attribute to `sub`.

### GitHub identity-provider email lookup

*Source batch: `2025-10`.*

In v4.3.1, the GitHub identity provider performs a separate email lookup when the user profile contains no email address. [Release change](https://github.com/zitadel/zitadel/issues/10705)

### PKCE for external OAuth and OIDC providers

*Source batch: `2026-06`.*

v4.15.2 applies PKCE to upstream authorization flows in the OAuth and OIDC identity-provider integrations. [PKCE change](https://github.com/zitadel/zitadel/issues/12247)

### GitHub Enterprise Server in Login V1

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.4, Login V1 uses the GitHub Enterprise Server template for that identity provider. [Template change](https://github.com/zitadel/zitadel/issues/13100)

### PKCE defaults for built-in identity providers

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.4, the Google, GitHub, GitLab, and Azure AD identity providers use PKCE by default for upstream sign-in. [Provider defaults](https://github.com/zitadel/zitadel/issues/13086)

## Upstream SAML metadata and attribute mapping

### SAML provider metadata and ACS selection

For upstream SAML, import the IdP metadata into the **SAML** provider and use `/idps/<idp-id>/saml/metadata` as the SP metadata URL. Use that metadata URL for the upstream audience or SP entity ID. For hosted Login V2 with OneLogin or PingFederate, use the displayed **ACS Intent API URL** as the ACS, and as the recipient if OneLogin has a separate recipient field.

For the Entra SAML setup, select `SAML_POST_BINDING` and **Signed Request**, and use the displayed **ACS Login Form URL** as Entra's Reply URL. Okta needs the provider's URLs before it can generate its metadata, so save the SAML provider with placeholder metadata XML and replace it with Okta's generated metadata URL.

### SAML attribute arrays during account creation

The SAML profile-mapping examples read assertion values from `idpInformation.rawInformation.attributes`, where each named attribute holds an array. Map the first value of a single-valued email attribute into `addHumanUser.email.email` and update the proposed user only when `addHumanUser` is present.

### Federated logout for SAML identity providers

*Source batch: `2025-05`.*

v3.2.0 adds federated logout with upstream SAML identity providers.

### SAML form POST data in identity-provider intents

*Source batch: `4.0.0`.*

The identity-provider intent API returns typed SAML form POST data so callers can handle the form submission from the structured response. [Release change](https://github.com/zitadel/zitadel/issues/10136)

### SAML transient mapping fallback

*Source batch: `2025-08`.*

When an upstream SAML response omits `NameID`, v3.3.3 and v4.0.1 use the configured transient mapping attribute to identify the user. [Release change](https://github.com/zitadel/zitadel/issues/10353)

### Configurable SAML signature method

*Source batch: `2025-09`.*

v4.1.0 adds a `SignatureMethod` configuration option for SAML identity-provider signing, allowing deployments to select a signature algorithm for their SAML integration. [Release change](https://github.com/zitadel/zitadel/issues/10520)

### SAML provider binding for identity intents

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.19.2, SAML assertions are accepted only from the identity provider associated with the authentication intent. [Provider binding](https://github.com/zitadel/zitadel/commit/450c0560bc832760e58ac9b1dee21bec1ae1d4e7)

## Applications and external service integrations

### Minimal service-provider metadata for SAML applications

When the service provides an entity ID and ACS URL separately, as in the Atlassian and PingOne guides, create a **SAML** application and upload an SP metadata file with those values.

```xml
<md:EntityDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata" entityID="https://sp.example.com/saml">
  <md:SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <md:AssertionConsumerService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
      Location="https://sp.example.com/saml/acs" index="0"/>
  </md:SPSSODescriptor>
</md:EntityDescriptor>
```

### Auth0 enterprise connections

For an Auth0 OIDC enterprise connection, give its issuer URL field the `/.well-known/openid-configuration` URL and register Auth0's `/login/callback` on a Web Code application. For an Auth0 SAML connection, obtain the SP metadata for the SAML application from `https://<auth0-domain>/samlp/metadata?connection=<connection-name>`.

### GitLab single sign-on

For GitLab SaaS group SAML, import the group's metadata URL into a SAML application and give GitLab the SHA-1 fingerprint of the instance's SAML certificate. For self-managed GitLab OmniAuth OIDC, register the GitLab `/users/auth/openid_connect/callback` on a Web Code application and set `discovery: true` with the instance issuer as `issuer`.

### Cloudflare Zero Trust OIDC

Register `https://<team>.cloudflareaccess.com/cdn-cgi/access/callback` on a Web Code application and enable **User Info inside ID Token** so Cloudflare receives the email claim. Set Cloudflare's certificate URL to the discovery document's `jwks_uri`, request `openid email profile`, and disable its PKCE option for this client-secret setup.

### Google Cloud Workforce Identity Federation

For the ID-token-only setup, create a Web app with the **Implicit** grant, **ID Token** response type, and **None** for client authentication. Register `https://auth.cloud.google/signin-callback/locations/global/workforcePools/<pool-id>/providers/<provider-id>` and enable both user roles and user info inside the ID token. The guide prepares claims for Workforce attribute mapping by flattening role assignments into a `google.groups` array such as `["<project-id>:<role>"]` and putting the user's display name in `google.display_name`.

### Google Workspace SAML profiles

Verify the Workspace domain as an organization domain and match the user's Workspace address to the user's login name. For the organization-wide SSO profile, use SP entity ID `google.com/a/<domain>` and ACS `https://www.google.com/a/<domain>/acs`. For a third-party SAML profile, copy the per-profile entity ID and ACS from **SP details**, which use `accounts.google.com/samlrp/metadata?rpid=...` and `accounts.google.com/samlrp/acs?rpid=...`. Use a regular Workspace account to test SSO. Workspace can return HTTP 500 for a super admin.

### Apache mod_auth_openidc with PKCE

Use a PKCE application with `OIDCPKCEMethod S256`. Register the same callback URI in the application and `OIDCRedirectURI`. The callback must sit inside a location protected by the module without serving content itself.

```apache
OIDCProviderMetadataURL https://login.example.com/.well-known/openid-configuration
OIDCClientID YOUR_CLIENT_ID
OIDCRedirectURI https://app.example.com/secure/callback
OIDCCryptoPassphrase YOUR_RANDOM_PASSPHRASE
OIDCScope "openid profile"
OIDCPKCEMethod S256
<Location /secure/>
    AuthType openid-connect
    Require valid-user
</Location>
```
