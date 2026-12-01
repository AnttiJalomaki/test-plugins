# Actions

## Migration and runtime restrictions

### Actions V1 migration

V1 runs embedded JavaScript and is scheduled for API removal in v5. Move the code to an HTTP endpoint and translate registration and login hooks to V2 request or response executions on the relevant RPCs. Use `preaccesstoken` and `preuserinfo` for token and OIDC UserInfo changes, `presamlresponse` for SAML attributes, and the `user.human.added` event for post-creation tasks such as assigning default roles through the API.

### Actions V1 and V2 coexistence

V1 hooks and V2 executions can both run for the same operation during a migration. Disable the corresponding V1 hook when its V2 execution takes over to avoid duplicate side effects. [Actions migration guide](https://zitadel.com/docs/guides/integrate/actions/migrate-from-v1)

### Filesystem access from Actions

*Source batch: `2026-08`.*

In v4.16.1 and v3.4.13, the Actions runtime blocks filesystem access through `require`. Scripts that load local files through `require` need to remove that dependency before upgrading.

### Action target URL denylist

*Source batch: `2026-02`.*

Starting in v4.11.1, Actions block denylisted target URLs. [Target URL check](https://github.com/zitadel/zitadel/commit/d9df998adbc96e5e28fb0a0819118b15b64f4440)

## Target registration and execution selection

### V2 target modes

Create a target with `POST /v2/actions/targets` and save its returned `id`. Each invocation sends an HTTP POST to the target endpoint. `restWebhook` checks the HTTP status and discards the response body. `restCall` also consumes the response body. Async targets can run in parallel and discard both status and body. For synchronous targets, `interruptOnError: true` stops subsequent targets on failure.

```json
{
  "name": "Enrich user data",
  "endpoint": "https://hooks.example.com/enrich",
  "timeout": "10s",
  "restCall": {"interruptOnError": true}
}
```

### V2 execution matching and order

Use `PUT /v2/actions/executions` with a `condition` and an ordered `targets` array of target IDs. Request and response conditions select the most specific match: full gRPC `method`, then `service`, then `all`. Put every required target in the winning execution. Discover the supported selectors through `ActionService.ListExecutionMethods`, `ListExecutionServices`, and `ListExecutionFunctions`.

```json
{
  "condition": {"request": {"method": "/zitadel.user.v2.UserService/CreateUser"}},
  "targets": ["<first-target-id>", "<second-target-id>"]
}
```

### Actions management moves to API v2 beta

*Source batch: `2025-05`.*

v3.0.0 removes the API v3 alpha Action management requests and moves Action management to API v2 beta. The management Console can manage Actions V2, and Actions V2 supports function executions.

### Actions feature flag removal

*Source batch: `2025-05`.*

v3.0.0 removes the previous Action feature flag and includes execution support.

### Actions list ordering

*Source batch: `2025-05`.*

In v3.0.0, the default Actions sort column is creation date, and Actions V2 lists executions in ID order.

### Action execution without feature settings

*Source batch: `2026-01`.*

Starting in v4.9.0, configured Actions execute even when feature settings are absent. [Action execution change](https://github.com/zitadel/zitadel/issues/11271)

### Actions V2 `all` condition

*Source batch: `2025-12`.*

Starting in v4.7.1, Actions V2 invokes targets for request and response executions configured with the `all` condition. [Execution change](https://github.com/zitadel/zitadel/issues/11071)

## Request, response, and identity-provider mapping

### V2 request and response mutation

Request targets run before the API processes the message. Response targets run before the result is sent to the caller. The webhook envelope includes `fullMethod`, `instanceID`, `orgID`, `projectID`, `userID`, and `request`. Response executions add `response`, and incoming `headers` are represented as arrays of values. With a `restCall` target, return the modified request or response message itself at the top level. Use protobuf JSON encoding for these messages, such as `protojson` in Go.

### V2 external identity-provider profile mapping

Set `condition.response.method` to `/zitadel.user.v2.UserService/RetrieveIdentityProviderIntent` to map attributes for automatic account creation. Read the upstream values under `response.idpInformation.rawInformation`, update the proposed profile under `response.addHumanUser.profile`, and return the updated intent response. For example, copy a provider-specific first-name field into `addHumanUser.profile.givenName`.

### Actions execution context

*Source batch: `4.0.0`.*

Actions V2 exposes the client ID in the execution context. [Release change](https://github.com/zitadel/zitadel/issues/10339)

### User information in Action metadata context

*Source batch: `2025-08`.*

v4.0.1 supplies user information in the Action context used when setting user metadata. [Release change](https://github.com/zitadel/zitadel/issues/10426)

### Actions V2 request headers

*Source batch: `2025-09`.*

v4.2.0 makes incoming request headers available to Actions V2 targets. [Release change](https://github.com/zitadel/zitadel/issues/10632)

### Metadata updates through an identity-provider Action

*Source batch: `2026-03`.*

In v4.13.0, Actions V2 can update metadata through `RetrieveIdentityProviderIntent`. [Actions V2 metadata updates](https://github.com/zitadel/zitadel/issues/11810)

## OIDC and SAML function results

### V2 OIDC function results

Use `condition.function.name` with `preuserinfo` or `preaccesstoken` and a `restCall` target. Both functions receive `function`, `userinfo`, `user`, `user_metadata`, `org`, and `user_grants`. Return `append_claims` entries with JSON values, `set_user_metadata` entries with base64-encoded bytes, or `append_log_claims` as an array of strings.

```json
{
  "append_claims": [{"key": "tier", "value": "standard"}],
  "set_user_metadata": [{"key": "tier", "value": "c3RhbmRhcmQ="}]
}
```

### V2 SAML function result

The `presamlresponse` function receives `userinfo`, `user`, and `user_grants`. Return SAML attributes in the singular `append_attribute` field as an array of entries with `name`, `name_format`, and `value`. It also accepts `set_user_metadata` with base64-encoded values.

```json
{
  "append_attribute": [
    {"name": "tier", "name_format": "urn:oasis:names:tc:SAML:2.0:attrname-format:basic", "value": "standard"}
  ]
}
```

### Raw metadata in Actions

*Source batch: `2026-08`.*

Starting in v4.17.0, Actions can append raw metadata values with `appendMetadataRaw`.

### Actor information in UserInfo Actions

*Source batch: `2026-08`.*

Starting in v4.17.0, Actions running during OIDC UserInfo processing receive actor information.

## Event processing

### V2 event execution

Event executions run after the event has been stored. Select a specific event with `condition.event.event`, or select a group or all events. The payload identifies the affected aggregate with `aggregateID` and `aggregateType`, its owner with `resourceOwner`, and the event creator with `userID`. Event details also include `instanceID`, `version`, `sequence`, `event_type`, and `created_at`.

```json
{"condition": {"event": {"event": "user.human.added"}}, "targets": ["<target-id>"]}
```

### Actions V2 event payloads

*Source batch: `2025-09`.*

Event-triggered Actions V2 targets receive the `event_payload` field again in v3.4.2 and v4.1.3. [v3.4.2 change](https://github.com/zitadel/zitadel/issues/10651) · [v4.1.3 change](https://github.com/zitadel/zitadel/issues/10669)

## Payload signing, encryption, and errors

### V2 JSON request signing

JSON is the default `payloadType` (`PAYLOAD_TYPE_JSON`). Store the `signingKey` returned on target creation and use it to verify the `ZITADEL-Signature` HMAC over the timestamp and request body. Verify against the original body bytes and check timestamp freshness. A target update can regenerate the signing key.

### V2 JWT verification and JWE key activation

For `PAYLOAD_TYPE_JWT`, verify the body against the instance's web keys. For `PAYLOAD_TYPE_JWE`, decrypt with the target's private key and then verify the inner JWT against the instance's web keys. Upload the base64-encoded public RSA PEM as `{"publicKey":"<base64-encoded PEM>"}` with `POST /v2/actions/targets/<target-id>/publickeys`, then activate the returned key with `PUT /v2/actions/targets/<target-id>/publickeys/<key-id>/activate`.

### Actions V2 JWT and JWE payloads

*Source batch: `2025-12`.*

v4.8.0 adds JWT and encrypted JWE as outbound payload types for Actions V2 targets. The receiving endpoint needs to handle the configured format. [Payload type change](https://github.com/zitadel/zitadel/issues/11196)

### V2 forwarding a client error

To return a deliberate client error from a `restCall` target, enable `interruptOnError` and return HTTP 200 with a `forwardedStatusCode` in the range 400–499 and a `forwardedErrorMessage`. Other forwarded status codes produce a failed-precondition error.

```json
{"forwardedStatusCode": 403, "forwardedErrorMessage": "Registration is restricted"}
```

## Embedded V1 hooks and context

### V1 flow and trigger IDs

External Authentication is flow `1` and Internal Authentication is flow `3`. Both use trigger `1` for Post Authentication, `2` for Pre Creation, and `3` for Post Creation. Complement Token is flow `2`, with trigger `4` for Pre Userinfo and `5` for Pre Access Token. Customize SAML Response is flow `4`, with trigger `6` for Pre SAMLResponse.

### V1 token claim and metadata APIs

Pre Userinfo supplies claims for ID tokens, UserInfo, and introspection. Pre Access Token runs for JWT access tokens. Read claims from `ctx.v1.claims`, user and organization metadata through `ctx.v1.user.getMetadata().metadata` and `ctx.v1.org.getMetadata().metadata`, and role assignments through `ctx.v1.user.grants.grants`. Write through `api.v1.claims.setClaim` and `api.v1.user.setMetadata`. Claim writes preserve existing claims, log duplicate keys, and ignore keys starting with `urn:zitadel:iam`.

```js
function setTier(ctx, api) {
  api.v1.claims.setClaim("tier", "standard")
}
```

### V1 SAML attribute API

Pre SAMLResponse adds an attribute if its name is unused. Call `api.v1.attributes.setCustomAttribute(name, nameFormat, ...values)` and pass each attribute value as a separate string argument, such as `api.v1.attributes.setCustomAttribute("tier", "urn:oasis:names:tc:SAML:2.0:attrname-format:basic", "standard")`.

### V1 authentication context

Internal Post Authentication runs on each credential validation step. `ctx.v1.authMethod` is `password`, `OTP`, `U2F`, or `passwordless`. In either flow's Post Authentication hook, `ctx.v1.authError` is the string `"none"` on success. Use `ctx.v1.authRequest.applicationId` to scope a hook to an application. External Post Authentication exposes mapped values through `ctx.v1.externalUser` and provider data through `ctx.v1.providerInfo` (`rawInfo` for generic OAuth). Read ID-token claims through `ctx.getClaim(key)` or `ctx.claimsJSON()`.

### V1 user creation hooks

In Pre Creation, read the pending human with `ctx.v1.user`, change profile fields through setters such as `api.setFirstName`, and attach metadata with `api.v1.user.appendMetadata(key, value)`. In Post Creation, read the created user with `ctx.v1.getUser()` and assign roles through `api.v1.appendUserGrant`. Include `projectGrantID` when assigning a role through a project grant.

```js
function grantReader(ctx, api) {
  api.v1.appendUserGrant({projectID: "<project-id>", roles: ["reader"]})
}
```

### Post Authentication Action context and triggers

*Source batch: `2025-05`.*

In v3.0.0, the Post Authentication Action context can include the external provider's refresh token. Linking an external account during the first login now also fires Post Authentication in the External Authentication flow.

### Actions V1 permissions for post-creation grants

*Source batch: `2025-09`.*

In v4.1.1, user grants made by Actions V1 during post-creation processing are subject to permission checks. [Release change](https://github.com/zitadel/zitadel/issues/10638)

### Actions V1 organization metadata

*Source batch: `2025-11`.*

v4.6.4 restores organization metadata in Actions V1 so scripts can read it again. [Organization metadata change](https://github.com/zitadel/zitadel/issues/11040)

## Embedded V1 utilities

### V1 built-in HTTP client

`require("zitadel/http").fetch(url, options)` returns a response with `status`, `body`, `json()`, and `text()`. It accepts `GET`, `POST`, `PUT`, and `DELETE`, an object as the JSON body, and header values as strings or arrays. The default `Accept` and `Content-Type` are `application/json`.

```js
const http = require("zitadel/http")
const response = http.fetch("https://api.example.com/profile", {method: "GET"})
```

### V1 built-in logging and UUIDs

Use `require("zitadel/log")` for `log`, `warn`, and `error` on stdout. `require("zitadel/uuid")` exposes `v1()` and `v4()` and takes `(namespace, data)` for `v3` and `v5`, for example `uuid.v5(uuid.namespaceDNS, "example.com")`.
