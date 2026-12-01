# Platform Products and Operations

## Pipes account connections and data integration

### Pipes connection ownership and multiplicity

v11.0.0 adds support for organization-owned connections and multiple connections as a breaking change in Pipes. When upgrading, review code that assumes connections are always user-owned or that only one connection is available. [Release change](https://github.com/workos/workos-node/issues/1712) [^sdk-sep]

### Pipes account connections

Use Pipes to let users connect third-party accounts to your app. Supported providers include Asana, Box, Dropbox, Front, HelpScout, HubSpot, Intercom, Jira, and Sentry.

### Managed GitLab OAuth for project sync

Use managed OAuth to obtain a fresh GitLab access token for syncing a user's projects into your app. [GitLab integration guide](https://workos.com/blog/connect-your-app-to-gitlab-without-building-oauth)

### API-key installations in Pipes (10.10.0)

Pipes supports API-key installations through the SDK.

### Pipes Data Integration API (10.10.0)

The Pipes SDK exposes Data Integration operations and models.

### Completing Pipes connections

v12.1.0 adds `finishConnection()` to the Pipes SDK to complete a connection. [Release change](https://github.com/workos/workos-node/issues/1745) [^sdk-oct]

### Pipes authorization state

Starting in v12.2.0, read `state` from the result of Pipes `authorizeDataIntegration()`. [Release change](https://github.com/workos/workos-node/issues/1750) [^sdk-nov]

### Pipes connected-account events

From v10.12.0, use the SDK's event types for Pipes connected-account events when writing typed event handlers.

### Pipes MCP

Deploy Pipes MCP to give agents time-limited access to third-party data connections.

## Connect and MCP authorization

### Connect module

The Connect module ships in v10.0.0. Use v10.1.0 or later to have Connect auto-pagination serialize pagination options.

### Connect token exchange

Starting in v12.2.0, use `connect.exchangeToken()` for RFC 8693 OAuth token exchange. [Release change](https://github.com/workos/workos-node/issues/1741) [^sdk-nov]

### JWT templates for Connect

AuthKit supports JWT templates, and Connect also accepts JWT templates for MCP and OAuth applications.

### Organization selection during Connect authorization

Users can select one of their organizations when authorizing a Connect application.

### MCP OAuth and client metadata

Use AuthKit to authorize MCP servers or add standalone OAuth to an MCP server while keeping the existing authentication system. Connect supports Client ID Metadata Documents (CIMD) for MCP clients.

## Agent APIs and events

### Agent claims, registrations, and credentials (10.10.0)

The Agents module can read agent registrations, validate agent credentials, and link a claim attempt to an external user with `linkClaimAttemptToExternalUser`. API-key validation can return the agent registration ID.

### Agent Blueprints API

Use SDK v10.13.0 or later to call the Agent Blueprints API from Node. [Release change](https://github.com/workos/workos-node/issues/1687)

### Agent lifecycle event types

v12.0.0 types agent blueprint, instance, and registration events for SDK consumers. [Release change](https://github.com/workos/workos-node/issues/1729) [^sdk-oct]

## Vault objects and customer-managed keys

### Vault listing and response types

Vault's `listObjects()` forwards `order` and `before` from v8.10.0. In v10, consume its auto-paginatable object summary collection and use camelCase fields on Vault key and object responses.

### Vault rekeying and version checks

v10 adds rekey support, object list filters, and version checks for Vault object deletion.

### Vault object interfaces

v12.0.0 removes duplicate Vault object interfaces. Update affected imports to use the remaining Vault object types. [Release change](https://github.com/workos/workos-node/issues/1738) [^sdk-oct]

### Vault customer-managed keys

Vault supports customer-managed keys through AWS KMS or Azure Key Vault.

### Vault event types

The SDK adds Vault event support in v8.10.0 and adds the `vault.byok_key.verification_completed` event interface in v8.12.0.

## Audit Logs

### Audit Log schema listing

From v9.0.0, call `await sdk.auditLogs.listSchemas()` to list Audit Log schemas.

### Audit Log Retention methods

From v10.14.0, use the Audit Logs module to manage Audit Log Retention through the SDK. [Release change](https://github.com/workos/workos-node/issues/1705) [^sdk-sep]

### Microsoft Sentinel audit log streaming

Audit Logs can stream events to Microsoft Sentinel.

## Dashboard, delivery, and application operations

### Waitlists API

Use SDK v10.13.0 or later to call the Waitlists API from Node. [Release change](https://github.com/workos/workos-node/issues/1689)

### Dashboard metadata editing

Edit user and organization metadata, including external IDs, directly in the Dashboard.

### Email suppression management

Look up whether an address is on the email suppression list and remove it when delivery should resume.

### Custom email delivery

Configure AuthKit to send through your own Amazon SES, Postmark, Resend, SendGrid, or Mailgun account.

### AuthKit branding

Use custom CSS and Google Fonts to style the hosted AuthKit interface. Preview AuthKit emails in the branding editor.

### AuthKit analytics integrations

Connect Google Analytics or Segment to AuthKit to receive sign-up, sign-in, and other events.

### Stripe seat synchronization

Use Stripe Seat Sync to automatically send active organization member counts to Stripe.

[^sdk-sep]: Source batch `2026-09-workos-workos-node-release-notes`.

[^sdk-oct]: Source batch `2026-10-workos-workos-node-release-notes`.

[^sdk-nov]: Source batch `2026-11-workos-workos-node-release-notes`.
