# Organizations and enterprise

## Membership, creation, and deletion policies

### Required membership and Personal Accounts

Organizations are off by default, and **Membership required** is the default when enabling them on applications created on or after August 22, 2025, sending users without a membership through the organization session task. Older applications have optional membership, which enables Personal Accounts and starts users there.

### Membership and creation limits

Organizations start with a five-member limit, which you can raise in Organization Settings or on a specific organization to 20 without the B2B Authentication add-on or set to unlimited (`maxAllowedMemberships: 0`) with it. Users can join any number of organizations and can create up to 100 by default.

### First-organization creation and naming

Both **Create first organization automatically** and **Default naming rules** default to off. Enabling naming applies the rules to automatic creation or prefills the manual form, using the email domain to suggest a name, slug, and logo when available, then trying a member-name template such as `{{user.first_name}}'s organization` and finally falling back to **My organization**.

### Organization deletion policy

An eligible member needs `org:sys_profile:delete` and an organization that allows member deletion. The Dashboard's **Allow new members to delete organizations** toggle sets this policy at organization creation, so changing it affects only organizations created afterward.

## Active organization and tenant authorization

### Active organization across tabs

Each tab maintains its own active organization, while the browser shares a session cookie reflecting the active tab. For organization-scoped background fetches, call `getToken()` in the requesting tab and send the result in `Authorization: Bearer <token>` so the request uses that tab's organization context.

### URL-driven organization activation in Next.js

For applications created after October 7, 2025, enable slugs before using `organizationSyncOptions` to activate organizations by URL. If the slug is unknown or the user lacks membership, the previous organization stays active, so compare the route slug with `orgSlug` from `await auth()` before serving tenant data.

```ts
import { clerkMiddleware } from '@clerk/nextjs/server'

export default clerkMiddleware(() => {}, {
  organizationSyncOptions: {
    organizationPatterns: ['/orgs/:slug', '/orgs/:slug/(.*)'],
  },
})
```

### System permissions in server authorization

System permissions govern the Frontend API and prebuilt organization components. Session claims carry custom permissions only, so define a custom permission such as `org:invoices:read` for server-side `has({ permission: 'org:invoices:read' })` checks.

## Metadata and TypeScript interfaces

### Organization and membership metadata

Write metadata with `updateOrganizationMetadata()` or `updateOrganizationMembershipMetadata()` on the backend, then refresh the token if session claims need the change immediately. In the session Claims editor, select individual fields from `organization.public_metadata` or `organization_membership.public_metadata`, or add the organization name as shown below and read `sessionClaims.org_name` on the server.

```json
{ "org_name": "{{org.name}}" }
```

### TypeScript role and metadata interfaces

Augment the global `ClerkAuthorization` interface in a project declaration file. Its `role` union replaces the default roles, so list `org:admin` and `org:member` if you still use them. Its `permission` union is merged with system permissions. The same declaration pattern applies to `OrganizationPublicMetadata`, `OrganizationInvitationPublicMetadata`, `OrganizationMembershipPublicMetadata`, `SignUpUnsafeMetadata`, `UserPublicMetadata`, `UserPrivateMetadata`, and `UserUnsafeMetadata`.

```ts
export {}

declare global {
  interface ClerkAuthorization {
    role: 'org:admin' | 'org:teacher'
    permission: 'org:quiz:grade'
  }
}
```

## Roles and role sets

### Creator and new-member roles

The creator becomes the first member and gets the configured creator role, initially `org:admin`, which requires `org:sys_memberships:manage`, `org:sys_memberships:read`, and `org:sys_profile:delete`. The designated new-member role starts as `org:member` and supplies the invitation form's prefilled role and the Verified Domain enrollment role.

### Role Set defaults and remapping

New organizations receive the designated default Role Set, initially the editable Primary Role Set, and additional sets require Enhanced B2B Authentication. Edits apply to every assigned organization, so when a change displaces a role held by members, assign a replacement role and, when deleting an assigned set, choose its replacement set first.

### Member role changes during role-set migration

`organization.getRoles()` exposes the `has_role_set_migration` flag alongside the paginated roles. Disable membership role changes while the flag is true.

## Invitations and Verified Domains

### Organization invitation destinations

Frontend `organization.inviteMember()` sends invitees to the hosted Account Portal sign-in page. For an app-owned acceptance page, create the invitation through the Backend API with `redirect_url` and render `<SignIn />` or handle the invitation in a custom flow on that page.

### Invitation metadata and rate limits

When an invitee signs up through the link, the invitation's Backend API `public_metadata` becomes the new membership's public metadata. The per-instance limits are 250 single requests and 50 bulk requests per hour (`createOrganizationInvitationBulk()`), with `Retry-After` specifying when to retry an HTTP 429.

### Verified Domain enrollment

Enable Verified Domains and the available enrollment modes for the whole instance, then use `org:sys_domains:manage` to enable one mode per verified domain. Matching sign-ups can accept an automatic invitation or request membership after an automatic suggestion, which alerts members with `org:sys_memberships:manage` to review the request under **Members → Requests** in `<OrganizationSwitcher />`.

### Verified Domain ownership checks

Each organization can have up to 10 distinct domain names, and a given name can have only one verified owner per instance. A matching verified email on the acting member's account verifies the domain automatically, with an emailed affiliation code available for other cases.

```ts
const domain = await organization.createDomain('example.com')
await domain.prepareAffiliationVerification({ affiliationEmailAddress: 'admin@example.com' })
// Collect the emailed code before continuing.
await domain.attemptAffiliationVerification({ code })
await domain.updateEnrollmentMode({ enrollmentMode: 'automatic_invitation' })
```

## Enterprise SSO and account lifecycle

### Unified enterprise connection endpoints

Migrate SAML integrations from `/v1/saml_connections` to `/v1/enterprise_connections`, which manages both SAML and OIDC. Use `POST` on the collection with fields including `provider`, `domains`, `name`, and `organization_id`, or list with `GET`, pagination, and an optional `organization_id` filter. Append the connection ID for `GET`, `PATCH`, and `DELETE` on one connection.

### Enterprise SSO domain scope

Select the organization in the Dashboard when setting up the enterprise connection, since leaving it unset makes the connection application-wide. A domain configured for Enterprise SSO in an organization is unavailable for Verified Domain enrollment in that organization.

### Enterprise SSO membership lifecycle

Remove SSO-enrolled members through the Dashboard, the Backend API, or a member with `org:sys_memberships:manage`. Users with IdP access automatically join the connected organization at their next sign-in, so removal alone is temporary and moving the connection adds membership at the destination while retaining membership at the original organization.

### SAML connection settings

SAML matches the exact email domain by default. **Advanced → Allow subdomains** requires a registrable domain (eTLD+1) and admits its subdomains. The same tab lets you opt into IdP-initiated sign-in for SAML or disable the default **Sync user attributes during Sign in** behavior.

### Enterprise identifiers and account linking

Enable **Allow additional identifiers** on individual SAML or OIDC connections to accept additional authentication identifiers. EASIE accepts a single identifier. Enterprise sign-in links to an existing account with a matching verified email. If **Verify at sign-up** is disabled, a match to an unverified email also links and verifies the address. With verification required, an unverified match results in a separate account.

### EASIE deprovisioning

Detection can take up to 10 minutes. Once the upstream account is detected as deprovisioned, existing sessions are revoked and new session-token requests return HTTP 401.

### Self-serve OIDC for Organizations

*Attribution: `2026-07-31-2026-08-17`.*

Enable **Allow this organization to set up enterprise SSO** under the organization's **Settings → Organization permissions** so admins with `org:sys_entconns:manage` can select **OIDC Provider** in the **Security** tab of `<OrganizationProfile />`. Once activated, the connection serves users with matching email domains in that organization.

1. Add domains and verify each with a DNS TXT record.
2. Register the displayed redirect URI with the identity provider. Supply the client ID and secret and either the discovery endpoint or the authorization, token, and user info URLs. The ID token supplies `sub` and `email`, plus `given_name` and `family_name` when available.
3. Run a test sign-in and activate the connection once the test passes.

## Directory synchronization

### SCIM lifecycle and webhooks

The Dashboard beta requires an existing SAML or OIDC enterprise connection. Enable **Directory Sync** on the connection and configure the IdP with the generated SCIM base URL and bearer token. Synced attributes are read-only in the Dashboard and profile. SCIM creates emit `user.created`, while updates and deactivations emit `user.updated`. Deactivation revokes active sessions as soon as the IdP change syncs.

### Google Workspace Directory Sync

*Attribution: `2026-07-31-2026-08-17`.*

On a Google SAML connection, open the **Directory sync** tab and upload a service account key with domain-wide delegation, specifying the Workspace admin to impersonate. Directory Sync pulls users, groups, and memberships, supports mapping groups to roles, and retains credentials when disabled so you can re-enable it.

Map fields such as `organizations.title` or `customSchemas.EmployeeInfo.costCenter` to custom attributes. For an array path, map it to a multi-valued attribute to sync every item.

## Frontend collections, branding, and activity

### Organization hook collections and refresh

Opt in to each collection with `true` or pagination options. `useOrganization()` offers `memberships`, `invitations`, `membershipRequests`, and `domains`, while `useOrganizationList()` offers `userMemberships`, `userInvitations`, and `userSuggestions`.

With `useOrganizationList({ userMemberships: { infinite: true } })`, call `userMemberships.fetchNext()` when `userMemberships.hasNextPage` is true to append the next page. Use `fetchNext()` and `fetchPrevious()` for ordinary page navigation.

`useOrganization()` refreshes its requested collections on `setActive({ organization })` and on changes to memberships or invitations, so components can render the updated results directly.

### Frontend organization collection filters

Raw resource list methods take `initialPage` and `pageSize`. Use `getMemberships({ role: ['org:admin'] })` for a role filter, `getInvitations({ status: 'pending' })` for invitation status (`pending`, `accepted`, or `revoked`), or `getDomains({ enrollmentMode: 'manual_invitation' })` to filter domains by enrollment mode.

### Removing a custom organization logo

Call `organization.setLogo({ file: null })` to remove the uploaded logo, or pass a replacement `File` or `Blob` up to 10 MB. `hasImage` distinguishes an uploaded logo from the default avatar.

### Organization activity report

Open an organization's profile under **Organizations** in the Dashboard to see the percentage of its members active each day. The report has a year selector and contains data from January 2026 onward.
