# Application examples

## Tenant discovery and sign-in policy

### Domain discovery for tenant sign-in

Enable **Domain discovery allowed** under the instance's **Login Behavior and Security** settings and verify each customer's domain under that organization's **Organization Domains**. Login uses the domain in the sign-in name to select the organization's login policy. Configure the instance login policy and default organization for users without a domain match.

### Automatic redirect to a tenant's identity provider

In the tenant organization's login policy, turn off **Username Password Allowed** and turn on **External IDP Allowed**. When the authorization request selects that organization or domain discovery identifies it, Login redirects directly to its sole configured provider. With multiple providers, Login shows a provider chooser.

### Email and phone sign-in settings

To use a literal email address or phone number as a username, disable **User Loginname must contain orgdomain** in the instance or organization domain policy. Unsuffixed usernames must be unique across the instance. To keep existing usernames and also accept the user's email or phone field at sign-in, use the separate options under **Login Behavior and Security → Advanced**, where these alternatives are allowed by default.

### Optional MFA enrollment reminder

Set **Multifactor Init Lifetime** to `0` in the login behavior settings to turn off the periodic prompt to set up an additional factor. A nonzero value controls when users are prompted again, including users for whom MFA is optional.

### Login and Console in an iframe

Under **Default Settings → Security Policy**, enable **Allow IFrame** and list the embedding hosts. This sets CSP `frame-ancestors` to those hosts, removes `X-Frame-Options`, and uses `SameSite=None` cookies, which require HTTPS outside localhost.

## Project access, branding, and administration

### Project grants and per-user access

The project owner can grant a customer organization a subset of the project's roles. The customer assigns those roles to its users under **Projects → Granted Projects → Role Assignments**. Enable **Only authorized users can authenticate** on the project to require a project role assignment at sign-in.

### Project branding during login

By default, login starts with the instance branding and applies the user's organization branding once the user is identified, if configured. Set **Ensure Project Resource Owner Setting** to keep the project owner's branding throughout login, or **Allow User Resource Owner Setting** to start with the project owner's branding and switch to the user's organization after identification.

### Management Console access by organization

First create and verify an active Project Grant on the default project for the administrators' organization. The Console hides the default project's organization-access checkbox, so enable the check through the API. In `PUT /management/v1/projects/<default-project-id>`, send `"hasProjectCheck": true` alongside the existing values for the other project settings. The v2 `ProjectService.UpdateProject` also supports the check.

### Next.js B2B portal permissions

For the portal template, enable **User roles inside ID Token** in the OIDC application's Token Settings along with the project's role assertion. Give the service account **Project Owner Viewer** on the portal project to read role assignments and **Org Project Permission Editor** on the vendor organization to list granted projects. For self-service role changes, call the Management API with the acting user's PAT and grant that user an administrator role such as **Org Owner** on the customer organization so the audit log identifies the actor.

## Application frameworks and proxies

### OAuth2 Proxy group checks

Use a **Web** application with **Basic** authentication. To filter by project role, use a Complement Token Action to emit a list of role keys and point `oidc_groups_claim` at the custom claim. [Role Action example](https://github.com/zitadel/actions/blob/main/examples/custom_roles.js)

```toml
oidc_groups_claim = "groups"
allowed_groups = ["reader", "admin"]
```

### Flutter native and web callbacks

The Flutter example uses one **Native** application with PKCE and registers both a mobile custom-scheme callback and the web callback at `http://localhost:4444/auth.html`, served by `web/auth.html` with **Development Mode** enabled for local HTTP. Enable **Refresh Token** in Token Settings before requesting `offline_access`.

### Go SDK web login handlers

Mount the v3 SDK's authentication handler at `/auth/` to serve `/auth/login`, `/auth/callback`, and `/auth/logout`. `RequireAuthentication` redirects unauthenticated users to login, while `CheckAuthentication` lets the request continue. Both expose authentication data through `mw.Context(req.Context())`.

```go
router.Handle("/auth/", z.Authentication)
router.Handle("/profile", mw.RequireAuthentication()(profileHandler))
```

### Pylon API authentication

Set `AUTH_ISSUER` to the instance origin and `AUTH_PROJECT_ID` to the API's project ID. Provide the API application's private-key JSON in `key.json` at the project root or as `AUTH_KEY`, then initialize the middleware and declare required project roles on protected routes.

```ts
app.use("*", auth.initialize())
app.get("/messages", auth.require({ roles: ["read:messages"] }), messagesHandler)
```

## Service-account testing and guest accounts

### Service-account PATs for API testing

Send a service account's PAT directly as `Authorization: Bearer <PAT>` to an API that uses token introspection. The Go and Spring examples show that assigning a project role to the service account changes what the same PAT can access.

### Guest identity upgrade

Provision a temporary user from the backend, tag its metadata for cleanup, and use a service account with impersonation permissions to obtain a guest token through OAuth token exchange. On registration, update that same user with permanent credentials and remove the guest tag to retain the original user ID. If the guest signs into an existing account, compare the tokens' `sub` values, merge the guest data into the existing account, and delete the temporary user with `DeleteUser`. [Guest account example](https://github.com/zitadel/zitadel-guest-accounts.git)
