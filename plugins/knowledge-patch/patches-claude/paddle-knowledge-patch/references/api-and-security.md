# API and Security

## Account default and upgrades

New accounts default to the latest API version at signup, currently `1`. Existing accounts keep their default when a breaking change introduces a new version and can opt in to an upgrade in the dashboard.

## Per-request version pinning

Requests without a `Paddle-Version` header use the account default. The default is the earliest version the account can request, so the header can pin that version or test a later available version before upgrading.

```sh
curl https://api.paddle.com/event-types \
  -H "Authorization: Bearer $PADDLE_API_KEY" \
  -H "Paddle-Version: 1"
```

## Webhook destination versions

Set the API version when creating a notification destination. Webhook payloads follow that destination's version independently of the account default.

## OAuth apps

Third-party apps can connect to an account through OAuth. Manage authorized apps from the dashboard's Apps page.

## Remote MCP server authentication

The account MCP server is hosted and exposes the full API through three tools. Authorize the live server with browser-based OAuth and authenticate to the sandbox server with an API key.

## API key lifecycle

API keys use a standardized format and support permissions, expiry dates, and usage tracking. Keys exposed in public repositories can trigger alerts or be disabled automatically.

## Scheduled API key rotation

Use the Secrets Manager integration to rotate API keys on a schedule without interrupting service.

## API key inspection and rotation (2026-11-paddle-release-notes)

Use the API to list and check account API keys and rotate a key's secret directly from your own tooling.

## Client-side token automation

Manage client-side tokens through the API and subscribe to token lifecycle webhooks. The same client-side tokens can authenticate Billing and Retain.

## Integration CLI (2026-10-paddle-release-notes)

Use the CLI to work with integrations from the terminal, in scripts and CI/CD pipelines, or through AI agents.

## Account settings API (2026-10-paddle-release-notes)

Read and update account settings through the API or an AI agent. Configurable settings include the default payment link, payment methods, and tax settings.
