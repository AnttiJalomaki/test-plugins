# Platforms, devices, and reporting

## Authentication and account access

### JWT access tokens (connect-api-2026)

Include `"use_jwt": true` in an OAuth token request to obtain a JWT access token. Use it for authentication the same way as a standard access token. [JWT access tokens](https://developer.squareup.com/docs/oauth-api/receive-and-manage-tokens#jwt-access-tokens)

### Account access through MCP (connect-api-2025)

An MCP client can use the MCP Server to interact with a seller account. [MCP Server setup](https://developer.squareup.com/docs/mcp)

## Webhook delivery

### Webhook retries (connect-api-2025)

The April release caps delivery at 11 retry attempts within 24 hours of the event. The schedule applies to subscriptions on every API version. [Notification retries](https://developer.squareup.com/docs/webhooks/overview#notification-retries)

## Locations and devices

### Location address validation (connect-api-2025)

`Location` address fields reject emojis, control characters, and special symbols. [Address validation](https://developer.squareup.com/docs/build-basics/common-data-types/working-with-addresses#address-validation)

### Location receipt text (Beta) (connect-api-2026)

Read `Location.custom_receipt_text` and `Location.return_policy` with `RetrieveLocation` or `ListLocations`, and set or clear them with `UpdateLocation`. Each field accepts up to 1,000 characters. [Receipt fields](https://developer.squareup.com/docs/locations-api#receipt-fields)

### Device discovery and hardware fields (connect-api-2025)

Use the GraphQL `devices` entry point to retrieve a seller's POS and peripheral devices. The Devices API recognizes `DeviceType.HANDHELD` and exposes `mac_address` on both `WifiDetails` and `EthernetDetails`.

## Mobile wallets

### In-app wallets in Japan (connect-api-2025)

The In-App Payments SDK supports Apple Pay and Google Pay for sellers in Japan, extending both wallet methods to every supported seller region. [Digital wallet support](https://developer.squareup.com/docs/payment-card-support-by-country#digital-wallet-payments)

## Team scheduling

### Labor scheduling (connect-api-2025)

The beta `ScheduledShift` endpoints and webhook events manage draft and published team schedules. Use `CreateScheduledShift`, `UpdateScheduledShift`, `RetrieveScheduledShift`, and `SearchScheduledShifts` to manage shifts, `PublishScheduledShift` or `BulkPublishScheduledShifts` to publish them, and GraphQL `scheduledShifts` to query drafts and scheduled shifts. [Labor scheduling](https://developer.squareup.com/docs/labor-api/scheduling)

## Analytics, channels, and distribution

### Reporting API (Beta) (connect-api-2026)

Use `GET /v1/meta` to discover available cubes, views, measures, dimensions, and segments, then send analytical queries to `POST /v1/load` with a personal access token or an OAuth access token with `REPORTING_READ`. Views such as `Sales`, `ItemSales`, and `ModifierSales` pre-join data and filter to closed orders, while queries can combine measures from multiple cubes with automatic joins. [Reporting API](https://developer.squareup.com/docs/reporting-api)

### Channels API (connect-api-2025)

Use the Channels API to look up the marketing, sales, and fulfillment channels through which a seller's catalog items are sold and delivered. [Channels API reference](https://developer.squareup.com/reference/square/channels-api)

### App Marketplace eligibility (connect-api-2025)

As of March 27, 2025, an application needs at least five active sellers to qualify for listing in the App Marketplace. [App Marketplace](https://developer.squareup.com/docs/app-marketplace)
