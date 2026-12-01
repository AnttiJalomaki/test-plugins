# Platform integration and reporting

## JWT access tokens

Include `"use_jwt": true` in an OAuth token request to obtain a JWT access token.
Use it for authentication the same way as a standard access token.
(connect-api-2026)

[JWT access tokens](https://developer.squareup.com/docs/oauth-api/receive-and-manage-tokens#jwt-access-tokens)

## SDK webhook payload objects

SDKs released with API version 2025-06-18 provide an associated SDK object for
every webhook payload. (connect-api-2025)

## Webhook retries

The April release caps delivery at 11 retry attempts within 24 hours of the
event. The schedule applies to subscriptions on every API version.
(connect-api-2025)

[Notification retries](https://developer.squareup.com/docs/webhooks/overview#notification-retries)

## Reporting API (Beta)

Use `GET /v1/meta` to discover available cubes, views, measures, dimensions, and
segments. Send analytical queries to `POST /v1/load` with a personal access token
or an OAuth access token with `REPORTING_READ`. (connect-api-2026)

Views such as `Sales`, `ItemSales`, and `ModifierSales` pre-join data and filter to
closed orders. Queries can combine measures from multiple cubes with automatic
joins.

[Reporting API](https://developer.squareup.com/docs/reporting-api)

## App Marketplace eligibility

As of March 27, 2025, an application needs at least five active sellers to qualify
for listing in the App Marketplace. (connect-api-2025)

[App Marketplace](https://developer.squareup.com/docs/app-marketplace)

## Seller account access through MCP

An MCP client can use the MCP Server to interact with a seller account.
(connect-api-2025)

[MCP Server setup](https://developer.squareup.com/docs/mcp)
