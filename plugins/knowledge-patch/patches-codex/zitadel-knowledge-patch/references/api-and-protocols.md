# API and protocols

## Resource migration and service stability

### Incremental migration by resource

Use v2 where it provides the required resource and keep using v1 for capabilities that have yet to migrate. [Migration guide](https://zitadel.com/docs/apis/migration_v1_to_v2)

### Resource-based APIs and stability

*Source batch: `4.0.0`.*

Core instance, organization, project, application, and user operations move to resource-based APIs, including application keys and user profiles. Actions V2 and Caches V2 are generally available. Instance Service V2, Project V2, App V2, Authorization V2, Permission V2, and Settings V3 are beta. [Release notes](https://github.com/zitadel/zitadel/releases/tag/v4.0.0) · [API v2](https://zitadel.com/docs/apis/v2)

### ConnectRPC for new API endpoints

*Source batch: `4.0.0`.*

New v2 endpoints use gRPC with ConnectRPC and ship without OpenAPI 2.0 definitions. Existing APIs retain their interfaces. The server supports CORS for ConnectRPC and gRPC-Web clients. [Release notes](https://github.com/zitadel/zitadel/releases/tag/v4.0.0) · [CORS change](https://github.com/zitadel/zitadel/issues/10227)

### Deprecated V1 endpoints

*Source batch: `4.0.0`.*

Review these calls when migrating a V1 client. [Migration guide](https://zitadel.com/docs/apis/migration_v1_to_v2)

- Organization lookup and validation — `GetOrgByDomainGlobal`, `GetOrgByID`, `IsOrgUnique`, `GetDefaultOrg`.
- Machine users, secrets, and keys — `AddMachineUser`, `UpdateMachine`, `GenerateMachineSecret`, `RemoveMachineSecret`, `GetMachineKeyByIDs`, `ListMachineKeys`, `AddMachineKey`, `RemoveMachineKey`.
- User profile, metadata, and personal access tokens — `UpdateUserName`, `SetUserMetadata`, `BulkSetUserMetadata`, `ListUserMetadata`, `GetUserMetadata`, `RemoveUserMetadata`, `BulkRemoveUserMetadata`, `UpdateHumanPhone`, `GetPersonalAccessTokenByIDs`, `ListPersonalAccessTokens`, `AddPersonalAccessToken`, `RemovePersonalAccessToken`.
- Application keys — `ListAppKeys`.
- Projects and roles — `GetProjectByID`, `GetGrantedProjectByID`, `ListProjects`, `ListGrantedProjects`, `ListGrantedProjectRoles`, `AddProject`, `UpdateProject`, `DeactivateProject`, `ReactivateProject`, `RemoveProject`, `ListProjectRoles`, `AddProjectRole`, `BulkAddProjectRoles`, `UpdateProjectRole`, `RemoveProjectRole`.
- Project grants — `GetProjectGrantByID`, `ListProjectGrants`, `ListAllProjectGrants`, `AddProjectGrant`, `UpdateProjectGrant`, `DeactivateProjectGrant`, `ReactivateProjectGrant`, `RemoveProjectGrant`.
- Memberships — `ListUserMemberships`, `ListOrgMembers`, `AddOrgMember`, `UpdateOrgMember`, `RemoveOrgMember`, `ListProjectMembers`, `AddProjectMember`, `UpdateProjectMember`, `RemoveProjectMember`, `ListProjectGrantMembers`, `AddProjectGrantMember`, `UpdateProjectGrantMember`, `RemoveProjectGrantMember`, `ListIAMMembers`, `AddIAMMember`, `UpdateIAMMember`, `RemoveIAMMember`.
- System Service instance and domain calls — `GetMyInstance`, `ListInstanceDomains`, `ListInstanceTrustedDomains`, `AddInstanceTrustedDomain`, `RemoveInstanceTrustedDomain`.

### Application and Permission services reach v2 GA

*Source batch: `2025-10`.*

v4.5.0 promotes the Application and internal Permission services to GA and deprecates their v2beta endpoints. Move callers to the v2 services. [Application](https://github.com/zitadel/zitadel/issues/10846) · [Permission](https://github.com/zitadel/zitadel/issues/10898)

### Authorization, Instance, and Project services move to v2

*Source batch: `2025-10`.*

v4.6.0 moves Authorization and Instance to v2 and promotes Project to GA. Project's v2beta endpoints are deprecated. [Authorization](https://github.com/zitadel/zitadel/issues/10914) · [Instance](https://github.com/zitadel/zitadel/issues/10919) · [Project](https://github.com/zitadel/zitadel/issues/10844)

### Additional v2beta endpoint deprecations

*Source batch: `2025-10`.*

v4.5.0 deprecates the Settings v2beta endpoints and beta endpoints for services that already have a v2 counterpart. [Settings](https://github.com/zitadel/zitadel/issues/10909) · [Services already on v2](https://github.com/zitadel/zitadel/issues/10841)

### Organization API moves to v2

*Source batch: `2025-11`.*

v4.7.0 moves the Organization API from v2beta to v2. Use the v2 service when updating Organization API clients. [API change](https://github.com/zitadel/zitadel/issues/11045)

### Improved-performance feature enum removed

*Source batch: `2025-05`.*

v3.0.0 removes the improved-performance feature enum. Update callers that refer to the removed enum.

## Routing, authorization, errors, and limits

### API routing on the instance domain

Use the instance domain as the OIDC issuer and API base URL. Route HTTP/JSON bindings under `/v2/` and compatibility bindings under `/v2beta/`. Route RPCs under `/zitadel.<package>.v2.<Service>/`, for example `/zitadel.org.v2.OrganizationService/` and `/zitadel.idp.v2.IdentityProviderService/`. Legacy REST uses `/auth/v1/`, `/management/v1/`, `/admin/v1/`, `/system/v1/`, and `/assets/v1/`. On a shared domain, also reserve `/device`, `/idps/callback`, and `/openapi/` alongside the protocol and UI routes.

### Organization context in v2 requests

Legacy Management calls select the organization through `x-zitadel-orgid` and default to the caller's organization. For v2 requests that take organization context, send it in the request body, for example `{"organization_id":"1234567890"}`. The same user listing returns instance-wide results for an instance administrator and organization-scoped results for an organization administrator, subject to caller permissions.

### Stable v2 error slugs

Decode `zitadel.error.v2.ErrorDetail` from `zitadel/error/v2/error.proto` when present. Branch on `slug` (for example `user.already_exists`), map it to your own user-facing text, and keep `message` for diagnostics. Expect these details on stable v2 paths backed by relational storage and fall back to the API status when the detail is absent.

### API binding for URLs with a type

*Source batch: `2025-11`.*

v4.6.5 adds an HTTP API binding for a URL form that includes a type. [Binding change](https://github.com/zitadel/zitadel/commit/41543725dbef34d5b2354a9641d6ce9f87918b31)

### HTTP status for unauthenticated v1 requests

*Source batch: `2026-04`.*

The v1 gRPC gateway returns HTTP 401 for unauthenticated requests in v4.14.0. [Gateway status](https://github.com/zitadel/zitadel/issues/11786)

### Instance lookup errors

*Source batch: `2026-04`.*

In v4.14.0, the instance interceptor propagates lookup errors other than `NotFound`, allowing clients to distinguish a lookup failure from a missing instance. [Error propagation](https://github.com/zitadel/zitadel/issues/12019)

### gRPC response size

*Source batch: `2026-04`.*

v4.14.0 raises the gRPC server’s outbound message size limit (`MaxSendMsgSize`). [gRPC message limit](https://github.com/zitadel/zitadel/issues/12066)

### Security settings API route

*Source batch: `2026-08`.*

Starting in v4.17.0, `SetSecuritySettings` accepts requests on `/v2/settings/security`.

### API list query limits

*Source batch: `2026-10-zitadel-zitadel-release-notes`.*

v4.19.5 enforces the default and maximum query limits on v1 and v2 list endpoints. Paginate clients that need more results than one request can return. [List limits advisory](https://zitadel.com/docs/support/advisory/a10018)

### Organization v2beta permissions

*Source batch: `2025-11`.*

v4.6.3 corrects permission enforcement in the Organization v2beta service. [Permission check change](https://github.com/zitadel/zitadel/commit/8dcfff97ed52a8b9fc77ecb1f972744f42cff3ed)

### Management API authorization and organization scopes

*Source batch: `2026-03`.*

v4.12.2 and v3.4.8 add permission checks to affected Management API endpoints and correct authentication middleware handling of encoded paths. v4.12.3 and v3.4.9 enforce organization scopes. [v4.12.2](https://github.com/zitadel/zitadel/releases/tag/v4.12.2) · [v3.4.8](https://github.com/zitadel/zitadel/releases/tag/v3.4.8) · [v4.12.3](https://github.com/zitadel/zitadel/releases/tag/v4.12.3) · [v3.4.9](https://github.com/zitadel/zitadel/releases/tag/v3.4.9)

### System users in permission checks

*Source batch: `2025-05`.*

The permission-check framework introduced in v3.0.0 supports system users as callers.

## Users, organizations, projects, and applications

### User creation and verification in v2

Use `UserService.CreateUser` for both humans and service accounts, selecting the user type in the payload. New users are active immediately. For human onboarding, use an invitation code to let the user set up authentication methods. At creation, choose automatic delivery of the email verification code or ask the API to return the code for custom delivery.

### Project listing in v2

Use one `ListProjects` call for owned projects and projects granted by another organization. Filter by project type when the caller needs only one category, and use the caller's permissions to determine which projects they can administer.

### Application creation and updates in v2

Use the same application operations for OIDC, SAML, and API applications. For `CreateApplication`, supply the project ID and common fields such as `name`, then provide the type-specific settings object, such as `oidc`.

### Organization creation request and response

*Source batch: `4.0.0`.*

`AddOrganizationRequest` accepts a caller-supplied organization ID, and `AddOrganization` returns all administrators created for the organization. [Custom organization IDs](https://github.com/zitadel/zitadel/issues/9720) · [Administrator response](https://github.com/zitadel/zitadel/issues/9900)

### Organization ID on creation

*Source batch: `2026-01`.*

v4.10.0 fixes how the API applies a supplied `organization_id` during creation. [Organization ID handling](https://github.com/zitadel/zitadel/issues/11396)

### Organization validation on user creation

Starting in v4.13.0, user creation checks that the target organization exists before creating the user. [Organization validation](https://github.com/zitadel/zitadel/issues/11647)

### Trusted-domain sorting

*Source batch: `4.0.0`.*

The gRPC `ListInstanceTrustedDomains` method accepts sorting options. [Release change](https://github.com/zitadel/zitadel/issues/10172)

### API user-state filters

*Source batch: `2025-05`.*

v3.2.1 and v2.71.11 correct the mapping of requested user states in API queries.

### Initial project members

*Source batch: `2025-09`.*

Starting in v4.2.0, project creation can include an initial set of project members. [Release change](https://github.com/zitadel/zitadel/issues/10654)

### Organization scope for user grants

*Source batch: `2025-09`.*

v4.1.0 corrects user grants on projects granted to their own organization. In v4.3.0, user-grant queries use the user's organization for scoping. [Same-organization grants](https://github.com/zitadel/zitadel/issues/10568) · [Query scope](https://github.com/zitadel/zitadel/issues/10732)

### User-list metadata filters and sorting

*Source batch: `2025-09`.*

v4.2.0 adds filtering by metadata when listing users. v4.2.2 corrects sorting on the user-list endpoints. [Metadata filtering](https://github.com/zitadel/zitadel/issues/10415) · [Sorting](https://github.com/zitadel/zitadel/issues/10750)

### User-grant queries by user ID

*Source batch: `2025-10`.*

v4.3.1 adds the `InUserIDs` query for user grants, allowing one query to match grants for a set of user IDs. [Release change](https://github.com/zitadel/zitadel/issues/10741)

### Distinct user-list totals

*Source batch: `2025-10`.*

v4.4.0 counts distinct users in user-list query totals, so a user contributes only once to the total. [Release change](https://github.com/zitadel/zitadel/issues/10840)

### User-list permissions and upgrade regression

*Source batch: `2025-12`.*

v3.4.5 and v4.7.2 enforce v2 permission checks for user listing. Some users lost the ability to list users after upgrading to those releases, and the regression was fixed in v3.4.6 and v4.7.4, respectively. [v3.4.5 release notes](https://github.com/zitadel/zitadel/releases/tag/v3.4.5) · [v4.7.2 release notes](https://github.com/zitadel/zitadel/releases/tag/v4.7.2)

### Administrator list filters

*Source batch: `2026-01`.*

v4.9.1 applies previously ignored filters on the `ListAdministrators` endpoint. [Administrator filtering change](https://github.com/zitadel/zitadel/issues/11319)

### Application filters by protocol identifier

*Source batch: `2026-01`.*

Starting in v4.10.0, the application API can filter by OIDC client ID or SAML entity ID. [Application filtering](https://github.com/zitadel/zitadel/issues/11385)

### Caller-supplied OIDC application IDs

*Source batch: `2026-02`.*

Starting in v4.11.0, OIDC application creation honors the application ID supplied in the request. [Application ID handling](https://github.com/zitadel/zitadel/issues/11506)

### User-update permissions

*Source batch: `2026-02`.*

In v4.11.1 and v3.4.7, the user-update API checks permissions based on the fields supplied in the request. [v4.11.1 permission check](https://github.com/zitadel/zitadel/commit/288f064e3ca990fde195e9a7ab363616e4fccdf1) · [v3.4.7 permission check](https://github.com/zitadel/zitadel/commit/61baf06b01af9d6aaa452ecacffb4f49765e762c)

### Machine-user access-token type

*Source batch: `2026-03`.*

Starting in v4.12.0, the API accepts an explicit access-token type for machine users. [Machine-user token type](https://github.com/zitadel/zitadel/issues/11599)

### User metadata on creation and update

*Source batch: `2026-03`.*

In v4.13.0, `CreateUser` accepts metadata at the user level of the request, and `UpdateUser` accepts a metadata field. [CreateUser](https://github.com/zitadel/zitadel/issues/11719) · [UpdateUser](https://github.com/zitadel/zitadel/issues/11747)

### Metadata deletion in set operations

*Source batch: `2026-03`.*

v4.13.0 supports deleting metadata through `SetUserMetadata` and `SetOrganizationMetadata`. [SetUserMetadata](https://github.com/zitadel/zitadel/issues/11776) · [SetOrganizationMetadata](https://github.com/zitadel/zitadel/issues/11790)

### Adjacent roles on user grants

*Source batch: `2026-08`.*

v4.16.0 correctly removes consecutive roles from a user grant in one update.

### User self-deletion

*Source batch: `4.0.0`.*

Users can delete their own accounts. [Release change](https://github.com/zitadel/zitadel/issues/9828)

### User self-management permissions

*Source batch: `2025-09`.*

v4.3.0 corrects how user self-management applies to metadata operations and account deletion. [Release change](https://github.com/zitadel/zitadel/issues/10666)

### SMTPUTF8 email addresses

*Source batch: `2026-01`.*

v4.8.1 accepts email addresses that require SMTPUTF8, including addresses with non-ASCII local parts. [Email address support](https://github.com/zitadel/zitadel/issues/11115)

### Case-insensitive email addresses

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

Starting in v4.20.1, treat email addresses that differ only by letter case as equivalent. [Email address change](https://github.com/zitadel/zitadel/issues/12571)

## OAuth endpoints, registration, and client authentication

### OAuth and OIDC endpoint paths

Use `/.well-known/openid-configuration` for discovery, including for OAuth-only clients. Authorization, token issuance, introspection, revocation, and JWKS use `/oauth/v2/authorize`, `/oauth/v2/token`, `/oauth/v2/introspect`, `/oauth/v2/revoke`, and `/oauth/v2/keys`. UserInfo and browser logout use `/oidc/v1/userinfo` and `/oidc/v1/end_session`.

### Registration and authorization response modes

Send `prompt=create` to `/oauth/v2/authorize` to open registration directly. In a granted project, use the client ID from the organization that owns the project. Authorization accepts `response_mode=query`, `fragment`, or `form_post`. Unsupported values fall back to the configured response type's default, such as query for code and fragment for implicit ID tokens. With `form_post`, the browser runs JavaScript to POST the result to the registered callback.

### Client authentication at OAuth endpoints

For `client_secret_basic`, form-encode the client ID and secret separately before joining them with a colon and Base64-encoding the result. Code exchange also accepts `client_secret_post` or a public client's `client_id` and `code_verifier`. Public clients set `code_challenge_method=S256` in the authorization request.

### Private-key JWT client authentication

Sign an `RS256` JWT with the downloaded application key, set `kid` to its `keyId`, and use its `clientId` for both `iss` and `sub`. Include the issuer origin in `aud` (for example `https://login.example.com`), an `iat` at most one hour old, and an `exp`. Submit the signed JWT as `client_assertion` with `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer`.

### JWT bearer grant for service accounts

For the JWT bearer grant, sign with the service-account key and use its `userId` for `iss` and `sub`. Use the same `RS256`, `kid`, issuer-audience, and time requirements as the application assertion, then submit it in the `assertion` field.

```sh
curl "https://${DOMAIN}/oauth/v2/token" \
  --data-urlencode 'grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer' \
  --data-urlencode "assertion=${SIGNED_JWT}" \
  --data-urlencode 'scope=openid urn:zitadel:iam:org:project:id:zitadel:aud'
```

### Supported grant boundaries

Device authorization and implicit flows are available. The grant list excludes Resource Owner Password Credentials and the SAML 2.0 bearer assertion grant.

### Dynamic OIDC client registration and management

*Source batch: `2026-08`.*

v4.17.0 supports RFC 7591 for dynamic client registration and RFC 7592 for managing the resulting client registration.

### HTTPS loopback redirects for native apps

*Source batch: `2025-05`.*

Starting in v3.0.0, native applications can register HTTPS loopback redirect URIs such as `https://127.0.0.1:49152/callback`.

### OIDC redirects to bare localhost

*Source batch: `2025-10`.*

v4.5.0 accepts localhost redirect URIs with no explicit path or port, such as `http://localhost`. [Release change](https://github.com/zitadel/zitadel/issues/10836)

### Client-credentials ID-token expiration

*Source batch: `2026-01`.*

Starting in v4.9.0, an ID token issued in a client-credentials flow has an expiration. [ID-token lifetime change](https://github.com/zitadel/zitadel/issues/11204)

### OAuth client binding for authorization codes and refresh tokens

*Source batch: `2026-06`.*

v4.15.2 and v3.4.12 verify `client_id` during authorization-code exchange and token refresh. Use the client to which the code or refresh token was issued. [v4.15.2 fix](https://github.com/zitadel/zitadel/commit/562403079a98cf2059cdac11865a45e2f285be71) · [v3.4.12 fix](https://github.com/zitadel/zitadel/commit/5b1708e0e650398f0ebc3341714f0798b0118917)

### Login V1 authorization-code exchange

*Source batch: `2026-11-zitadel-zitadel-release-notes`.*

In v4.20.3, `/oauth/v2/token` returns `invalid_grant` for a Login V1 code if the user is unauthenticated or differs from the user authenticated at issuance. Users with codes still outstanding at the upgrade must sign in again. [v4.20.3 upgrade notes](https://github.com/zitadel/zitadel/releases/tag/v4.20.3)

## Claims, audiences, and token exchange

### Profile claims and token-exchange actors

When an access token is issued, read requested `profile`, `email`, `phone`, and `address` claims from UserInfo or introspection by default. To include those claims in the ID token, enable `id_token_userinfo_assertion` (User Info inside ID Token). After an exchange with `actor_token`, read the `act` claim in introspection, the ID token, or a JWT access token.

### Organization and identity-provider scopes

Use `urn:zitadel:iam:org:id:<org-id>` to enforce organization membership, apply its login policies and branding, and assert the user's resource-owner claims. The domain form `urn:zitadel:iam:org:domain:primary:<domain>` also applies the domain suffix to the login name. Use `urn:zitadel:iam:org:idp:id:<idp-id>` to redirect directly to an identity provider, and include the organization-domain scope when resolving it under a custom login policy.

### Access-token audiences and project roles

Request `urn:zitadel:iam:org:project:id:<project-id>:aud` to add a project to the access-token audience. Use `urn:zitadel:iam:org:project:id:zitadel:aud` for calls to the core APIs.

- `urn:zitadel:iam:org:project:role:<role-key>` requests the current project's `urn:zitadel:iam:org:project:roles` claim. Alternatively, configure the project to assert its roles.
- `urn:zitadel:iam:org:projects:roles` requests `urn:zitadel:iam:org:project:<project-id>:roles` for each audience selected by a project-audience scope. The role entries map organization IDs to primary domains. Repeat `urn:zitadel:iam:org:roles:id:<org-id>` to limit which organizations appear in those entries. Unknown organization IDs are ignored.

### User metadata and resource-owner claims

Request `urn:zitadel:iam:user:metadata` to get user metadata with base64-encoded values. Request `urn:zitadel:iam:user:resourceowner` to get the `id`, `name`, and `primary_domain` claims under the `urn:zitadel:iam:user:resourceowner:` prefix.

### OIDC UserInfo requested-audience roles claim removed

*Source batch: `2025-09`, `2025-10`.*

v4.3.2 removes the claim introduced in v4.3.0 that returned roles for all requested audiences in UserInfo. Update clients that read that claim before upgrading. [Release change](https://github.com/zitadel/zitadel/issues/10874) [Original addition](https://github.com/zitadel/zitadel/issues/9861)

### Token exchange membership checks

*Source batch: `2025-05`.*

In v3.0.0, token exchange returns an error when a required membership is missing.

### OAuth/OIDC token exchange reaches GA

*Source batch: `2026-02`.*

Token exchange graduates from beta to general availability in v4.11.0. [Token exchange release](https://github.com/zitadel/zitadel/issues/11475)

### Client and scope checks in token exchange

*Source batch: `2026-06`.*

In v4.15.3, OAuth token exchange validates the requesting client and the requested scopes. [Token-exchange validation](https://github.com/zitadel/zitadel/commit/e2886a61670ca8fd41c9434f87036546e5620bcc)

### Token exchange scope validation

v4.16.0 corrects how OAuth token exchange validates requested scopes. [Scope validation fix](https://github.com/zitadel/zitadel/issues/12312)

### Organization-role downscoping in token exchange

Starting in v4.17.2, an OIDC token exchange can use `OrgRoleIDScope` to narrow the organization IDs represented in the exchanged token's role claims. [Token exchange downscoping](https://github.com/zitadel/zitadel/issues/12563)

### OIDC administrator impersonation permission

*Source batch: `2026-09-zitadel-zitadel-release-notes`.*

Starting in v4.19.2, OIDC impersonation of an administrator requires the `admin.impersonation` permission. [Impersonation permission](https://github.com/zitadel/zitadel/commit/2c37c4176ad51c3db0354122e06af53a88d30d4e)

## Token validation, renewal, and signing keys

### Introspection and revocation

Authenticate to introspection with `client_secret_basic` or `private_key_jwt`. For both opaque and JWT access tokens, `active: true` requires a live token and audience membership for the introspecting client. Failed client authentication returns HTTP 401 with `invalid_client`. Revoking a refresh token also revokes the associated access token. Revoking an access token affects that token alone.

### Refresh token replacement

Store the new opaque refresh token returned by each successful refresh. Omit `scope` to reuse the original authorization request's scopes, or provide a subset of those scopes for the new access token.

### Signing key rotation

Cache JWKS from `/oauth/v2/keys` by `kid` and refresh the cache regularly. Automatic and on-demand rotation can happen without notice, so allow a refresh when an unfamiliar key ID is encountered.

### V2 token subject checks

*Source batch: `2026-02`.*

In v4.11.0 and v3.4.7, the v2 token implementation checks the token subject against the user ID. [v4.11.0 subject check](https://github.com/zitadel/zitadel/commit/d2a6af8e075513109c949c6e2f76a256dd4d6864) · [v3.4.7 subject check](https://github.com/zitadel/zitadel/commit/f1b88484c98c5f84e414388d424fb5193d395679)

### OIDC opaque token integrity

*Source batch: `2026-04`.*

v4.14.0 uses authenticated encryption for opaque OIDC tokens, allowing the server to detect tampering. [Opaque token encryption](https://github.com/zitadel/zitadel/issues/12017)

## OIDC logout

### Logout redirects

Open `/oidc/v1/end_session` in the browser. To honor an exact registered `post_logout_redirect_uri`, provide `client_id` or an `id_token_hint` containing the client's `azp`. When both are supplied, they must identify the same client. Login V2 also accepts a user's login name in `logout_hint` to select the session user.

### OIDC back-channel logout with a custom UI

*Source batch: `2025-05`.*

v3.0.0 supports OIDC back-channel logout for flows that use a custom Login UI.

### OIDC logout hints

*Source batch: `4.0.0`.*

The OIDC end-session endpoint handles logout hints. [Release change](https://github.com/zitadel/zitadel/issues/10039)

### Invalid OIDC ID-token hints

*Source batch: `2025-09`.*

v3.4.2 and v4.1.4 ignore an invalid `id_token_hint` and continue processing without it. [Release change](https://github.com/zitadel/zitadel/issues/10682)

### OIDC back-channel logout reaches GA

*Source batch: `2026-02`.*

OIDC back-channel logout graduates from beta to general availability in v4.11.0. Administrators can set the back-channel logout URI in the Console, and notifications are delivered asynchronously through a worker queue. [Logout release](https://github.com/zitadel/zitadel/issues/11493) · [Console URI setting](https://github.com/zitadel/zitadel/issues/11446) · [Notification queue](https://github.com/zitadel/zitadel/issues/11441)

## SAML endpoints and authentication events

### SAML endpoints and error status

Configure the service provider with `/saml/v2/metadata` and use `/saml/v2/certificate` if it needs the signing certificate separately. Send browser authentication requests to `/saml/v2/SSO` using HTTP-Redirect or HTTP-POST. Read the `StatusCode` and message in `SAMLResponse`, since SAML errors can arrive with HTTP 200.

### SAML authentication milestone

*Source batch: `4.0.0`.*

SAML sessions now emit `AuthenticationSucceededOnApplication`, allowing milestone consumers to observe successful SAML authentication. [Release change](https://github.com/zitadel/zitadel/issues/10263)

### SAML service-provider certificate common name

*Source batch: `2025-10`.*

Starting in v4.5.0, the SAML service-provider certificate includes a subject `CommonName`. [Release change](https://github.com/zitadel/zitadel/issues/10700)

## SCIM preview and provisioning

### SCIM v2 preview routes

Use `https://<instance-domain>/scim/v2/<org-id>` with standard service-account bearer authentication and `application/scim+json`. User provisioning supports `GET` and `POST` on `/Users`, `GET`, `PUT`, `PATCH`, and `DELETE` on `/Users/{id}`, and `POST` on `/Users/.search` and `/Bulk`. Discover the supported resources through `GET /ServiceProviderConfig`, `/Schemas[/{id}]`, and `/ResourceTypes[/{name}]`.

### SCIM user creation and deactivation

A minimal `POST /Users` body uses the core User schema, a login name, given and family names, a primary email, and a password. To deactivate an existing user, send a `PATCH /Users/{id}` with the PatchOp schema and `"Operations":[{"op":"replace","path":"active","value":false}]`. The patch returns HTTP 204.

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "userName": "alex.reader",
  "name": {"givenName": "Alex", "familyName": "Reader"},
  "emails": [{"value": "alex.reader@example.com", "primary": true}],
  "password": "<initial-password>"
}
```

### SCIM query and bulk limits

Both user search methods default to up to 100 results and cap `count` at 100. Filters allow up to 1,000 characters, and `/Bulk` allows 100 operations and 1,000,000 bytes per request. Discovery reports `etag.supported: false`.

- Sort by `meta.created`, `meta.lastModified`, `id`, `username`, `name.familyName`, `name.givenName`, `emails`, or `emails.value`.
- Filter timestamps with `eq`, `gt`, `ge`, `lt`, or `le`. Filter `externalId` and `active` with `eq` or `ne`. The other sortable fields support `eq`, `ne`, `co`, `sw`, and `ew`.

```sh
curl -G "https://${DOMAIN}/scim/v2/${ORG_ID}/Users" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  --data-urlencode 'sortBy=meta.created' \
  --data-urlencode 'sortOrder=descending' \
  --data-urlencode 'filter=meta.created gt "2025-01-24T09:22:35Z"'
```

### SCIM error details

Alongside the standard SCIM error, look for `urn:ietf:params:scim:api:zitadel:messages:2.0:ErrorDetail` to obtain the untranslated error message and error ID for diagnostics.

### SCIM email type

*Source batch: `2025-07`.*

v3.3.1 adds the `type` attribute to SCIM email entries. [Release change](https://github.com/zitadel/zitadel/issues/9690)

```json
{"emails": [{"value": "user@example.com", "type": "work"}]}
```

### Ignoring generated SCIM passwords

*Source batch: `4.0.0`.*

A SCIM metadata setting allows user creation to ignore randomly generated passwords sent by the provisioning client. [Release change](https://github.com/zitadel/zitadel/issues/10296)

### SCIM provisioning domains

Set metadata `urn:zitadel:scim:provisioningDomain` on each provisioning service account to isolate its `externalId` values. SCIM reads and writes `urn:zitadel:scim:{provisioningDomain}:externalId` as user metadata, with `urn:zitadel:scim:externalId` as the fallback when the account has no domain.

### SCIM attribute mapping and verification defaults

SCIM stores only the primary email and phone, or the first of each when no entry is primary, and marks them verified unless `SCIM.EmailVerified` or `SCIM.PhoneVerified` is set to `false`. `displayName` wins over `name.formatted`, fields such as `title` are stored as `urn:zitadel:scim:title` metadata, and `active` can be updated only for users in the Active or Inactive state.

## Branding assets

### Branding and avatar assets

Use `POST` to upload or `GET` to fetch `/assets/v1/instance/policy/label/{font,icon,logo}` for instance branding or `/assets/v1/org/policy/label/{font,icon,logo}` for organization branding. Append `/dark` for dark icons and logos, and append `/_preview` to the asset path for preview reads, for example `GET /assets/v1/org/policy/label/logo/dark/_preview`. Use `GET` or `POST` on `/assets/v1/users/me/avatar` for the current user's avatar.
