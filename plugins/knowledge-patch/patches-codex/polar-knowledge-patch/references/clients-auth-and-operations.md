# Clients, Authentication, and Operations

## Versioned preview SDKs

The `2026-04` SDKs require an explicit prerelease install. The clients default to production. Set `environment` to `"sandbox"` and use a token issued in the sandbox, which has its own users, organizations, and data.

```sh
npm install @polar-sh/sdk@next
```

```ts
import { createPolar } from "@polar-sh/sdk/2026-04";

const polar = createPolar({
  accessToken: process.env.POLAR_ACCESS_TOKEN!,
  environment: "sandbox",
});
const state = await polar.customers.getStateExternal("customer_external_id");
```

```sh
pip install --pre polar-sdk
# With uv: uv add polar-sdk --prerelease allow
```

```python
import os

from polar.v2026_04 import Polar

polar = Polar(os.environ["POLAR_ACCESS_TOKEN"], environment="sandbox")
state = polar.customers.get_state_external("customer_external_id")
```

## Customer Portal API authentication

Keep the organization access token on the server and use it to create a Customer Session through `POST /v1/customer-sessions/`. Send the returned customer access token as a bearer token to access the signed-in customer's own data.

```sh
curl https://api.polar.sh/v1/customer-portal/orders/ \
  -H "Authorization: Bearer $POLAR_CUSTOMER_TOKEN"
```

## List pagination

List endpoints use one-based `page` and a `limit` that defaults to 10 and caps at 100. Read records from `items` and advance through `pagination.max_page`. The `pagination.total_count` field counts all matches for the query.

```sh
curl 'https://api.polar.sh/v1/products/?page=1&limit=100' \
  -H "Authorization: Bearer $POLAR_OAT"
```

## Request quotas

Production allows 500 requests/minute and sandbox allows 100 requests/minute per organization, customer, or OAuth2 client. Unauthenticated license-key validation, activation, and deactivation are limited to 3 requests/second in both environments. On HTTP 429, use `Retry-After` to time the retry.

## OAuth2 default scope and trusted clients

An authorization request that omits `scope` uses the client's default scope. First-party clients automatically save grants, and trusted apps skip the authorization prompt.

## Organization SSO

On the Scale plan, connect an OpenID Connect provider under **Settings → SSO**. Successful sign-in automatically makes the user an organization member. Enforcing SSO makes the identity provider the only sign-in route, so revoking access there removes access to the organization.

## Verified domains for SSO (2026-11-polar-release-notes)

SSO setup now requires a verified domain. Add a domain you own under **Settings → Domains** and verify it with a DNS TXT record.

## Chat plugin and MCP server (2026-11-polar-release-notes)

Use the official ChatGPT plugin or connect the MCP server through an MCP-capable app or client such as Cursor or OpenCode. The integration supports account setup, pricing, meters, credits, and customer support. [MCP integration](https://polar.sh/docs/integrate/mcp)

## Agent account signup and handoff (2026-11-polar-release-notes)

An agent can create an account and obtain API access before you sign up. Use the claim code from the agent to take over the account, after which the agent can continue working on your behalf.

## Zapier triggers

The Zapier integration exposes webhook-backed triggers that can start workflows in other apps. [Zapier integration](https://zapier.com/apps/polar/integrations)
