# APIs and Integrations

[Authentication, authorization and request handling](#authentication-authorization-and-request-handling) | [Criteria, API visibility and generated schemas](#criteria-api-visibility-and-generated-schemas) | [Store API sessions, contexts and route extensions](#store-api-sessions-contexts-and-route-extensions) | [App lifecycle, scripts and webhook contracts](#app-lifecycle-scripts-and-webhook-contracts) | [MCP servers, SDK and capability registration](#mcp-servers-sdk-and-capability-registration) | [MCP discovery, allowlists and authorization](#mcp-discovery-allowlists-and-authorization) | [MCP results and entity operations](#mcp-results-and-entity-operations)

## Authentication, authorization and request handling

### Admin API action privileges

(2026-09-shopware-shopware-release-notes-1)

Add the privileges needed by integrations with explicitly assigned ACL roles. A missing action privilege can return HTTP 403 with `FRAMEWORK__MISSING_PRIVILEGE_ERROR`.

- `number_range:read` covers `GET /api/_action/number-range/reserve/{type}/{salesChannelId}`, `GET /api/_action/number-range/{numberRangeId}/preview-pattern`, and the deprecated `GET /api/_action/number-range/preview-pattern/{type}`. Set `preview=1` on the reservation route to avoid advancing the sequence.
- `order:update` covers `POST /api/_action/order/{orderId}/` actions `recalculate`, `product/{productId}`, `creditItem`, `lineItem`, `promotion-item`, `toggleAutomaticPromotions`, and `applyAutomaticPromotions`, plus `PATCH` on `modify-shipping-costs`, `disable-automatic-promotions`, and `enable-automatic-promotions` under `/api/_proxy/`. Use `order_address:update` for `POST /api/_action/order-address/{orderAddressId}/customer-address/{customerAddressId}` and `POST /api/_action/order/{orderId}/order-address`, and `order:read` for `POST /api/_action/order/{orderId}/convert-to-cart/`.
- `user:read` covers `POST /api/_action/user/check-email-unique` and `POST /api/_action/user/check-username-unique`.
- `system:queue:process` covers `POST /api/_action/message-queue/consume` and `POST /api/_action/scheduled-task/run`. `scheduled_task:read` covers `GET /api/_action/scheduled-task/min-run-interval`. Authenticated Administration users receive both at runtime. External workers can still use `bin/console messenger:consume` and `bin/console scheduled-task:run`.
- `increment:manage` covers `POST|GET /api/_action/increment/{pool}`, `POST /api/_action/decrement/{pool}`, `POST /api/_action/reset-increment/{pool}`, and `DELETE /api/_action/delete-increment/{pool}`. `message_queue_stats:read` covers `GET /api/_info/queue.json` and `GET /api/_info/message-stats.json`. Authenticated Administration users receive both at runtime.
- `seo_url:update` covers `PATCH /api/_action/seo-url/canonical`. `seo_url:create` covers `POST /api/_action/seo-url/create-custom-url`. `seo_url_template:read` covers `POST /api/_action/seo-url-template/context` and `GET /api/_action/seo-url-template/default/{routeName}`.
- Use `media:create` for new media uploads, URL imports, and external media links, `media:update` for uploading content to existing media or renaming it, `media_thumbnail:create` and `media_thumbnail:delete` for adding and removing external thumbnails, and `media:read` for filename lookup.
- `product_export:update` covers `POST /api/_action/product-export/preview` and `POST /api/_action/product-export/validate`. `mail_template:update` covers `POST /api/_action/mail-template/simulate`.
- `user:create` covers `POST /api/_action/sso/invite-user`. `system:app:change` covers `POST /api/app-system/shop-id/change`. `flow:dispatch` covers `POST /api/_action/trigger-event/{eventName}`. `POST /api/_action/extension-sdk/run-action` requires `app.all` or `app.{appName}`.
- Upgrade migrations grant `number_range:read` to existing Orders editor and Customers creator roles, `seo_url:update` to Products, Categories, and Landing pages editor roles, `system:app:change` to Plugin maintain roles, and `flow:dispatch` to Flow editor roles.

### App target validation in development

(2026-10-shopware-shopware-release-notes)

`shopware.app_system.enable_url_validation` defaults to `true` and is shipped as `false` in `dev`. Turning it off disables app and webhook target checks, including HTTPS, private-network checks and DNS pinning. In that mode, `shopware.app_system.allow_unencrypted_traffic` and `shopware.app_system.allowed_private_ip_addresses` have no effect.

### Extensible API CORS headers

(2026-10-shopware-shopware-release-notes)

Implement `Shopware\Core\Framework\Api\Cors\CorsHeaderProviderInterface` and autoconfigure the service or tag it `shopware.api.cors_header_provider`. Providers share a `CorsHeaders` object and can add or remove `Access-Control-Allow-Headers` and `Access-Control-Expose-Headers` entries case-insensitively. A provider with lower priority than `CoreCorsHeaderProvider` can remove core entries.

### HTTP method overrides

(2026-11-shopware-shopware-release-notes-1)

HTTP method overrides apply only to form actions. Send the intended HTTP method directly when calling other endpoints.

### JWT signing secret

(upgrade-guide-6.7)

JWTs now use `APP_SECRET`, which must be at least 32 characters. Generate one with `bin/console system:generate-app-secret`. Remove `shopware.api.jwt_key.use_app_secret` and uses of `system:generate-jwt-secret`.

### Nested ACL role writes

(2026-09-shopware-shopware-release-notes-2)

6.6.10.26 validates nested ACL role writes against the caller's permissions. This applies when a role write is part of a write to another record.

### OAuth request migration and browser authorization with PKCE

(upgrade-guide-6.7)

Integrations that used Shopware's plural `scopes` array must send a space-delimited `scope` string to `POST /api/oauth/token`. `AuthController::authorize()` was removed.

(2026-10-shopware-shopware-release-notes)

The Admin API supports authorization code with PKCE for registered public clients. Open `GET /api/oauth/authorize` in the browser with `response_type=code`, `client_id`, `redirect_uri`, `code_challenge` and `code_challenge_method=S256`. The user signs in and approves access in the Administration. Exchange the single-use code at `POST /api/oauth/token` with `grant_type=authorization_code`, `client_id`, `code`, `redirect_uri` and `code_verifier`. Refresh with `grant_type=refresh_token` and the same client ID. Refresh tokens rotate and reuse of an old token revokes the token family.

Configure additional clients as shown below. The built-in `shopware-cli` client uses `/callback` on IPv4 and IPv6 loopback. Loopback redirects accept any port and other redirect URIs require an exact match. An unregistered redirect returns HTTP 400 with `FRAMEWORK__OAUTH_INVALID_REDIRECT_URI`. Authorization codes last `PT5M` by default, configurable via `shopware.api.auth_code_ttl`.

```yaml
shopware:
    api:
        oauth_clients:
            my-tool:
                name: 'My Tool'
                redirect_uris: ['http://127.0.0.1/callback']
```

Decorators of `ClientRepository` and `ScopeRepository` must account for the `authorization_code` grant. Public clients support only the `authorization_code` and `refresh_token` grants and can receive the `write` scope. `ApiClient` takes optional `$redirectUris` and `$grantTypes` arguments, exposes `supportsGrantType()`, and returns `[]` from `getRedirectUri()` when none are configured.

The Administration consent page (`#/oauth/authorize`) uses authenticated `GET /api/oauth/authorize/info` and `POST /api/oauth/authorize`. Approval requires an access token tied to an admin user. The POST returns `redirectUri` containing the code or `error=access_denied`.

### Package expectation header

(2026-09-shopware-shopware-release-notes-1)

Send `sw-expect-packages` only with authenticated Admin API requests. Unauthenticated routes such as `POST /api/oauth/token` now return HTTP 417 with `FRAMEWORK__API_EXPECTATION_NOT_SUPPORTED` when the header is present. A failed constraint on an authenticated route still returns HTTP 417 with `FRAMEWORK__API_EXPECTATION_FAILED`.

### Plugin metadata writes

(2026-09-shopware-shopware-release-notes-1)

Omit `plugin.path` and `plugin.managedByComposer` from generic Admin API writes. Plugin discovery and extension management own both fields.

### Routes for the signed-in Administration user

(2026-11-shopware-shopware-release-notes-3)

These routes require direct user authentication. Integrations receive HTTP 403 with `FRAMEWORK__API_EXPECTED_USER`, including app integrations that name a user. Use `GET /api/user/{id}` with `user:read` for lookup. `PATCH /api/user/{id}` requires `user:update` and a directly authenticated user or admin integration, with non-admin users limited to their own record.

### Sales channel file permissions

(2026-10-shopware-shopware-release-notes)

List, detail and preview routes under `/api/_action/sales-channel-file/{fileFamily}/{salesChannelId}` require `sales_channel_file:read`. Passing unsaved `templateOverrides` to preview also requires `sales_channel_file:update`.

### Self-service avatar updates

(2026-09-shopware-shopware-release-notes-2)

In 6.7.14.1, send an existing media ID when including `avatarMedia` in `PATCH /api/_info/me`, for example `{"avatarMedia":{"id":"<media-id>"}}`. Any other `avatarMedia` value returns HTTP 403 with `FRAMEWORK__MISSING_PRIVILEGE_ERROR`.

### Standard integration permissions and identity with `sw-app-user-id`

(6.7.13.0)

With standard integration access-key authentication, send `sw-app-user-id` on Admin API requests to restrict permissions to the intersection of the integration and the given user's ACL privileges.

(2026-11-shopware-shopware-release-notes-3)

A standard integration using `sw-app-user-id` keeps its own identity. For its writes, `created_by_id` stays empty and the existing `updated_by_id` is preserved. An unknown or inactive user yields HTTP 403 with `FRAMEWORK__APP_USER_NOT_FOUND`. Requests from deactivated apps are rejected. An app integration still acts for the named user and treats an inactive user as lacking the app privilege.

### Sync API delete permissions

(2026-09-shopware-shopware-release-notes-2)

6.6.10.24 validates caller permissions for criteria used in Sync API deletes.

### System configuration schema authorization

(2026-11-shopware-shopware-release-notes-2)

Both `GET /api/_action/system-config/schema` and its successor `GET /api/_action/system-config/get-schema` require `system_config:read`. Add it to the calling integration's ACL role.

### User and integration clone endpoints

(2026-09-shopware-shopware-release-notes-2)

In 6.7.14.1, `POST /api/_action/clone/user/{id}` and `POST /api/_action/clone/integration/{id}` return HTTP 403. Create new user and integration records through their respective creation endpoints.

### User, access key and integration writes

(2026-11-shopware-shopware-release-notes-3)

Non-admin callers may update or delete only their own Admin API user and access keys (HTTP 403, `USER__USER_CHANGE_NOT_ALLOWED` otherwise). For non-admin callers, updating or deleting an admin integration returns HTTP 403 with `INTEGRATION__ADMIN_INTEGRATION_CHANGE_NOT_ALLOWED`. An access key's owner is immutable, including for administrators.

## Criteria, API visibility and generated schemas

### Aggregation identifiers and JSON path validation

(2026-09-shopware-shopware-release-notes-2)

In 6.7.14.1, keep backticks, question marks, colons, and control characters out of aggregation names and range aggregation keys. These characters cause HTTP 400 with `FRAMEWORK__INVALID_AGGREGATION_QUERY`.

(2026-11-shopware-shopware-release-notes-3)

6.7.16.1 also rejects single and double quotes, double-hyphen and block-comment markers, backslashes and semicolons in aggregation names and range keys with `FRAMEWORK__INVALID_AGGREGATION_QUERY` (HTTP 400). JSON paths in filters, sorting and aggregations reject block-comment markers and control characters. Clients see `InvalidArgumentException` (HTTP 500) in 6.7 and `FRAMEWORK__DBAL_INVALID_IDENTIFIER` (HTTP 400) in 6.8.

### API association and field visibility

(2026-11-shopware-shopware-release-notes-3)

In 6.7.16.1, Admin API and Store API criteria and App Scripts using `services.repository` or `services.store` apply the caller's API scope. In 6.7, an invisible association and its nested criteria are ignored, as are `fields` selections that traverse it. Valid selections and server-added fields are kept. If every selection is discarded, the read uses normal behavior subject to API visibility. Debug mode emits deprecation notices. Remove these paths before 6.8, when the request fails with HTTP 400 and `FRAMEWORK__ACCESSOR_NOT_ALLOWED`. Existing validation errors with that code also return HTTP 400 starting in 6.7.16.1.

### Cart total types in generated Store API clients

(2026-09-shopware-shopware-release-notes-1)

Regenerate Store API clients to use `CartPrice` for `cart.price` and `order.price`, with `gross` included in the `taxStatus` enum. `CalculatedPrice` now describes item prices without the cart-only fields `netPrice`, `positionPrice`, `rawTotal`, and `taxStatus`. The wire format stays the same.

### Compressed Store API query parameters

(2026-11-shopware-shopware-release-notes-2)

On Store API GET routes, `_criteria` supplies query fields such as `limit`, `includes`, `slots` and `depth`. A compressed field takes precedence over a duplicate query parameter, and unrelated parameters and `sw-include-search-info` still apply. The inputs use query-string semantics, so values are read as strings and null is treated as absent. Body-only listing flags still require POST. Invalid `_criteria` or non-array `includes` or `excludes` return HTTP 400.

### Entity aggregation read privileges

(2026-11-shopware-shopware-release-notes-3)

Grant read access to the aggregated entity for entity aggregations in the Admin API and App Scripts.

### Programmatic OpenAPI generation

(upgrade-guide-6.7)

Shopware 6.7.14.0 uses `zircote/swagger-php` 6.4 to generate OpenAPI 3.2. Extensions using its programmatic API should declare their own Composer dependency and replace `Generator::scan($sources, ['logger' => $logger])` with `(new OpenApi\Generator($logger))->generate($sources)`, passing paths directly in place of `Util::finder()`.
For processors supporting multiple majors, test for `getProcessorPipeline()` and use the pipeline accessors on v5/v6 or `getProcessors()` and `setProcessors()` on v4. Use `Generator::isDefault($value)` to check for an unset value across versions.

### Store API criteria field paths

(2026-11-shopware-shopware-release-notes-3)

Use `extensions` as a complete field path segment when referring to an extension in a filter, sort or aggregation. A segment that merely contains that text is resolved literally and must be a real field.

### Store API line item payload schemas

(2026-11-shopware-shopware-release-notes-2)

`LineItem` and `OrderLineItem` accept extension-defined `type` values and apply `ProductLineItemPayload` or `PromotionLineItemPayload` conditionally for the corresponding core types. Branch on `type` before consuming a payload and use common fields for unrecognized types. Allow historical order payloads to omit newer keys. Order payloads can be empty arrays, their options are `{ group, option }` pairs, their dates use `Y-m-d H:i:s.v` and their ID lists can be null. To document an extension type, add an `if`/`then` entry to `allOf` on both schemas. For new fields on a core payload, extend that payload schema's `properties`.

### Store API OpenAPI schema precedence

(6.7.13.0)

A component in `Resources/Schema/StoreApi/components/schemas/` now supplies the whole schema when it matches a generated `EntityDefinition` component. Define all properties and required fields in the JSON file for every overridden component.

### Store API response schema corrections

(2026-11-shopware-shopware-release-notes-2)

Regenerate Store API clients or validators from the updated OpenAPI schema. `aggregations`, `Cart.errors`, `paymentChangeable`, `validationData` and `OrderLineItem.translated` allow empty arrays. Order price `calculatedTaxes` and `taxRules` and `CmsSlot.fieldConfig` are arrays. `Country.addressFormat` and `currentFilters.navigationId` are optional and `redirectUrl` is nullable. `PropertyGroupOption` drops `option` and makes `group` optional. Review submission and breadcrumb GET schemas now include HTTP 204.

### Term search field exposure

(2026-11-shopware-shopware-release-notes-1)

Term searches match only fields exposed through the API. Integrations that depend on those searches should use API-exposed fields.

## Store API sessions, contexts and route extensions

### Credential login extension

(2026-11-shopware-shopware-release-notes-2)

`AccountService::loginByCredentials()` publishes `LoginByCredentialsExtension`. To supply authentication from an external identity provider, subscribe to `onPre()`, assign the authenticated context token to `$extension->result` and call `stopPropagation()`.

### Default and selected currencies

(2026-11-shopware-shopware-release-notes-2)

`SalesChannelContext::getSalesChannel()->getCurrency()` again returns the sales channel's default currency. Use `SalesChannelContext::getCurrency()` for the currency currently selected by the shopper.

### Sales channel default language writes

(2026-09-shopware-shopware-release-notes-1)

A sales channel write can set a new `languageId` and remove the previous default from `languages` in the same request. The final language list must retain the new default or the write returns `SYSTEM__CANNOT_DELETE_DEFAULT_LANGUAGE_ID`.

### Sales channel measurement units

(upgrade-guide-6.7)

Read measurement units from the Store API context and product responses, which use the sales channel domain's configured system. For Admin API product writes and reads, pass `sw-measurement-weight-unit` and `sw-measurement-length-unit` to choose the units. Twig can convert custom measurements using `{{ product.customFields.widthCm|sw_convert_unit(from: 'cm', to: 'inch', precision: 1) }}`, with the destination defaulting to the domain unit when omitted.

### Store API access to the Storefront session

(2026-11-shopware-shopware-release-notes-2)

For an embedded client to share the shopper's cart and login, send the Storefront session cookie with `sw-access-key` and `sw-context-source: session`. A missing or unsuitable session or a simultaneous `sw-context-token` yields HTTP 400 with `FRAMEWORK__ROUTING_SESSION_CONTEXT_NOT_RESOLVABLE`. Session-based responses omit the token header and maintain Storefront cache cookies. Keep `sw-context-source` out of allowed CORS headers.

Session token handling now lives in `Shopware\Core\Framework\Routing\SessionContextTokenSubscriber`. Remove dependencies on the former `sw-sales-channel-id` session key. Login, registration, logout and password changes through the session-based Store API update the Storefront session.

### Store API context currency and language

(2026-10-shopware-shopware-release-notes)

Unavailable currencies supplied in `sw-currency-id` now produce an error. When a saved language or currency is no longer available, the Store API and Storefront drop the stale context option and use the channel default. An explicit request for an unavailable language or currency produces an error. As of 6.7.15.1, storefront and headless channels require the default currency in their currency lists, while feed and other non-storefront, non-headless channels can save without it.

### Store API context token response header

(2026-10-shopware-shopware-release-notes)

With `CACHE_REWORK` or `v6.8.0.0` active, cacheable reads omit `sw-context-token`. Keep the current token unless the response supplies a replacement. Endpoints that provide or bootstrap shopper state, such as login and adding a cart item, still return it.

### Store API requests skip PHP session initialization

(6.6.10.21)

Store API clients should avoid relying on a request to start a PHP session. Storefront sessions and customer imitation are supported.

### Store API route extension events

(2026-11-shopware-shopware-release-notes-2)

Core Store API routes expose a `<Route>Extension` in the domain's `Extension` namespace. Subscribe to `onPre()` to change inputs in place or supply a result, `onPost()` to modify the result, or `onError()` to supply a fallback. Existing decorators continue to work.

```php
use Shopware\Core\Content\Product\Extension\ProductListingRouteExtension;

public static function getSubscribedEvents(): array
{
    return [ProductListingRouteExtension::onPre() => 'addFilter'];
}
```

### Store API search limits

(upgrade-guide-6.7)

Pass `limit` in the request or query to `/store-api/product-listing/{categoryId}`, `/store-api/search` or `/store-api/search-suggest`. The cap is `shopware.api.store.max_limit`, which defaults to 100.

### Store API shop settings

(2026-09-shopware-shopware-release-notes-1)

`GET /store-api/shop-settings` returns storefront-facing system configuration resolved for the current sales channel under `general`, `loginRegistration`, `cart`, `listing`, and `newsletter`. Plugins can decorate `Shopware\Core\System\SystemConfig\SalesChannel\AbstractShopSettingsRoute` and return a `ShopSettingsRouteResponse` from the same namespace.

## App lifecycle, scripts and webhook contracts

### App endpoint redirects

(2026-11-shopware-shopware-release-notes-2)

A `301` or `302` from an app endpoint preserves the `POST` method, request body and `shopware-shop-signature` header on the request to the redirect target.

### App lifecycle webhook delivery

(2026-11-shopware-shopware-release-notes-2)

`app.installed`, `app.updated`, `app.activated`, `app.deactivated`, `app.deleted`, `app.permissions.updated` and `app.config.changed` are delivered only to webhooks declared by the app they concern. Admin API webhook subscriptions no longer receive these events.

### App package file locations

(2026-11-shopware-shopware-release-notes-3)

Keep app icons, payment, shipping and flow action icons, and rule condition scripts inside the app directory. Paths outside it are treated as missing. CMS blocks must resolve inside the app's `cms/blocks` directory or install and update fail. Catch `Shopware\Core\Framework\App\Exception\AppCmsExtensionException` on 6.7 and `Shopware\Core\Framework\App\AppException` starting with 6.8.

### App registration recovery

(2026-09-shopware-shopware-release-notes-1)

A new or rotated app secret becomes active after confirmation. Retry an interrupted registration or rotation with `bin/console app:install <app-name>`. Pending secrets are retained across uninstall so reinstall can recover when the app adopted an unconfirmed secret.

### App Script service contexts

(2026-11-shopware-shopware-release-notes-3)

Each call to the App Script `repository` or `writer` service uses a fresh context, so context changes are scoped to that call.

### App scripts for cookie consent

(2026-09-shopware-shopware-release-notes-1)

Put scripts under `Resources/scripts/cookie-group-collect/` to modify or remove collected consent groups and entries for the current sales channel. The hook runs after plugin and manifest cookies are collected and supplies `cookieGroups`, the sales channel context, and `services.repository`, `services.store`, and `services.config`, so an app can drop its manifest cookies when its payment method is inactive. Older versions ignore the hook.

### App Storefront snippet deployment

(2026-10-shopware-shopware-release-notes)

App Storefront snippets are snapshotted on install and update and removed on uninstall. Raise the manifest version and run `app:refresh` or `app:update` to publish changed snippets. Existing apps populate the snapshot on their first snippet read.

### App translation fallback

(2026-11-shopware-shopware-release-notes-2)

When an app lacks the shop's default locale, translated app texts fall back to the main region of the same language, another region of that language, `en-GB`, then the first supplied translation. This applies to flows, Administration modules, custom fields, rules and document types, so a missing default-language flow label no longer prevents installation.

### Customer confirmation hashes

(2026-09-shopware-shopware-release-notes-2)

From 6.7.14.1, API responses and webhook customer payloads omit registration confirmation hashes. Use the registration confirmation flow to confirm customers.

### Failed app activation

(2026-11-shopware-shopware-release-notes-2)

When activation fails, Shopware rolls back the app lifecycle handlers.

### Recovery and mail events in Flow Builder

(2026-09-shopware-shopware-release-notes-2)

From 6.7.14.1, `user.recovery.request`, `customer.recovery.request`, `mail.before.send`, and `mail.after.create.message` are available through Flow Builder and are excluded from webhook delivery and the generated webhook reference. App manifests that subscribe to these events validate with a deprecation in 6.7 and are rejected in 6.8. Mark a custom event class with `#[\Shopware\Core\Framework\Webhook\NotHookable]` to exclude it from webhooks.

### Script response factories by hook

(6.7.13.0)

`Shopware\Core\Framework\Script\Api\ScriptResponseFactoryFacade::render()` is deprecated for removal in 6.8. Type `services.response` as the core facade for Admin API and Store API hooks. Use `Shopware\Storefront\Framework\Script\Api\StorefrontScriptResponseFactoryFacade` for Storefront hooks that render Twig. The deprecated method requires the Storefront bundle and a `SalesChannelContext` in 6.7.

### Webhook payload fields

(2026-09-shopware-shopware-release-notes-2)

In 6.7.14.1, webhook payloads omit `contextToken` for `checkout.customer.login`, `confirmUrl` for `checkout.customer.double_opt_in_registration` and `checkout.customer.double_opt_in_guest_order`, and `url` for `newsletter.register`. These variables remain available in Flow Builder and its mail templates.

To keep a custom flow event field available in Flow Builder while excluding it from webhooks, pass `[EventDataCollection::HIDDEN_FROM_WEBHOOK => true]` as the options argument to `EventDataCollection::add()`.

### Webhook signatures after secret rotation

(6.7.13.0)

Webhook deliveries, including queued messages and retries, resolve the app's HMAC secret at delivery time. Verify them with the current app secret even when the webhook was queued before a rotation.

## MCP servers, SDK and capability registration

### Experimental MCP endpoints

(upgrade-guide-6.7)

Remove `MCP_SERVER` when upgrading to 6.7.14.0. Both `/api/_mcp` and `/store-api/_mcp` are reachable whenever `symfony/mcp-bundle` is installed, and the MCP classes remain experimental until 6.8.

### Inspecting Store API MCP capabilities

(2026-09-shopware-shopware-release-notes-1)

`bin/console debug:mcp` now lists both servers, including tools tagged `shopware.store_api_mcp.tool`, and resolves named capabilities across them. Use `--scope=store-api` or `--scope=api` to select one server. The `--integration` filter applies to the Admin API server only.

```sh
bin/console debug:mcp --scope=store-api
```

### MCP bundle metadata escaping

(2026-11-shopware-shopware-release-notes-2)

Shopware requires `symfony/mcp-bundle` 0.14.1. Remove `%%` escaping used to protect literal percent signs in tagged MCP tool, prompt or resource metadata. The bundle now preserves the text as written, including a literal range such as `5%-10%`.

### MCP SDK and bundle upgrade

(2026-11-shopware-shopware-release-notes-3)

With `mcp/sdk` 0.9 and `symfony/mcp-bundle` 0.15, tool registration requires `inputSchema.properties` to be an object and `inputSchema.required` to be a list when present. A declared `outputSchema` validates `structuredContent`, producing `isError: true` on a mismatch. Return `new \stdClass()` for an empty object, and use `#[CompletionProvider(provider: MyProvider::class)]` in place of the old `providerClass` argument. The SDK's OAuth proxy, client registration and OIDC discovery classes were removed.

### MCP service and configuration migration

(2026-10-shopware-shopware-release-notes)

With `symfony/mcp-bundle` 0.13 and `mcp/sdk` 0.8, use `mcp.server.admin` or `mcp.server.store_api` in place of `mcp.server`, and append `.builder`, `.registry` or `.session.store` for the corresponding service. Admin protocol handlers use `mcp.admin.request_handler` and `mcp.admin.notification_handler` in place of `mcp.request_handler` and `mcp.notification_handler`. Store API handlers keep their `mcp.store_api.*` tags. Per-server session storage defaults to `%kernel.cache_dir%/mcp-sessions/<server>`. Use `shopware.mcp.pagination_limit` (default `50`) in place of `mcp.pagination_limit`. The `discovery.scan_dirs` option was removed. Server namespace prefixes are configured under `mcp.servers.<name>.registry`. Run `bin/console debug:mcp --native` to inspect capabilities assigned to neither server. Existing Store API MCP sessions must initialize again after the update.

### Re-registering app MCP capabilities after upgrade

(2026-11-shopware-shopware-release-notes-2)

Update or reinstall apps with MCP tools, prompts or resources after upgrading. The declarations in `mcp.xml` stay the same, but existing capabilities are skipped by the migration to generic app feature storage. Move integrations off the removed experimental `app_mcp_tool`, `app_mcp_prompt` and `app_mcp_resource` DAL aggregates and their entity accessors.

### Required privileges in app MCP manifests

(2026-11-shopware-shopware-release-notes-2)

Privileges declared in `mcp.xml` under `<required-privileges>` must also appear in the app manifest's `<permissions>`. This check now runs when the manifest omits the entire permissions block, so affected app installs and updates fail until the declarations agree.

## MCP discovery, allowlists and authorization

### MCP allowlists must be explicit

(2026-11-shopware-shopware-release-notes-2)

Unset `user.mcp_allowlist` and `integration.mcp_allowlist` now grant zero capabilities. Assign an allowlist on each affected integration or non-admin user in the Administration. Only administrator users bypass the allowlist.

### MCP association privileges

(2026-09-shopware-shopware-release-notes-1)

`shopware-entity-read`, `shopware-entity-search`, and `shopware-entity-aggregate` now require read access to any association used by the criteria, including for filtering, sorting, or aggregation. Reading `order` with `orderCustomer` requires both `order:read` and `order_customer:read`.

### MCP browser origins

(2026-11-shopware-shopware-release-notes-3)

Browser `Origin` checks match the scheme, host and port of `APP_URL` and sales channel domains. Loopback origins are accepted by default only for shops on loopback hosts. Configure extra origins with `shopware.mcp.allowed_origins`, using an exact origin, `:*` for any port, or `*` for any origin. Requests without `Origin` skip this check, and rejected origins log a warning on the `mcp` channel.

```yaml
shopware:
    mcp:
        allowed_origins:
            - 'https://chat.example.com'
            - 'http://localhost:*'
```

To supply the list through the environment, set `allowed_origins: '%env(csv:MCP_ALLOWED_ORIGINS)%'`.

### MCP capability change notifications across servers

(2026-09-shopware-shopware-release-notes-1)

When an app's MCP tools, resources, or prompts change during install, update, activation, deactivation, or deletion, active sessions receive the corresponding `notifications/*/list_changed` message and can fetch the revised list.

(2026-11-shopware-shopware-release-notes-2)

Existing Admin API MCP sessions receive capability list changes on their next request regardless of the server handling it. Remove overrides of `McpSessionRegistry`, `mcp.store_api.session_registry`, `shopware.mcp.session_registry_cache` and `mcp.store_api.session_registry_cache`. MCP notifications no longer need a shared `framework.lock`.

### MCP pagination with allowlists

(2026-09-shopware-shopware-release-notes-1)

`tools/list`, `resources/list`, and `prompts/list` filter by the integration allowlist before calculating pages and `nextCursor`. Clients can page through the visible capabilities directly.

### MCP sliding-window rate limits

(2026-11-shopware-shopware-release-notes-2)

`shopware.api.rate_limiter.mcp_admin_api` defaults to 300 requests per minute per OAuth token and `mcp_store_api` defaults to 120 per minute per sales-channel context and per IP. For `sliding_window` overrides use `policy`, `limit` and `interval`. The old `reset` and `limits` options belong to `time_backoff`.

### MCP tool discovery, session toolsets and reserved groups

(2026-09-shopware-shopware-release-notes-1)

A fresh session advertises `shopware-tool-search`, `shopware-toolsets-list`, and `shopware-toolset-enable` by default. Search returns tool definitions inline, and enabling a toolset advertises its allowlisted tools for the session and emits `notifications/tools/list_changed`, after which clients can refresh `tools/list`. The integration allowlist still governs search results and execution.

The `/_action/mcp/tools` and `/_action/mcp/capabilities` responses expose a `group` value used by the Administration and `debug:mcp`. Ungrouped tools derive their group from the longest shared hyphen-delimited tool-name prefix.

(2026-11-shopware-shopware-release-notes-2)

`discovery` is now reserved for the three core discovery tools and extensions registered under it move to `other`. Give extension tools their own group and select it in the connection URL. Upgrade `agentic-commerce` to at least 1.4.0 so `/ucp/mcp` pins the `ucp` toolset.

`McpToolsetRegistry::QUERY_PARAMETER` names the `toolsets` parameter starting in 6.7.16.0. For 6.7.15 compatibility, detect `McpToolsetRegistry::ALL_TOOLSETS` with `defined()` and use the literal `toolsets`. The toolset listing reports connect-time selections as enabled, and extension groups named `all` move to `other`.

### MCP toolsets at connection time

(2026-10-shopware-shopware-release-notes)

Connect to `/api/_mcp?toolsets=order,media` or `/api/_mcp?toolsets=all` to advertise the selected toolsets on the first `tools/list`. The integration allowlist and assigned role still govern execution.

## MCP results and entity operations

### Deleting MCP association links

(2026-11-shopware-shopware-release-notes-2)

`shopware-entity-schema` reports `mappingEntity` for each many-to-many association. Pass all key fields for each link in `ids` to `shopware-entity-delete` with that mapping entity, for example `[{"productId":"…","categoryId":"…"}]` for `product_category`. If every requested row is missing the call errors, and a partial miss is listed in `_meta.notFound`.

### Large MCP results and expiration

(2026-11-shopware-shopware-release-notes-2)

Results over 100 KB, including from extensions using `McpToolResponse`, can be retrieved through `resources/read` on either endpoint without keeping an MCP session. Use `_meta.resourceUri` or the `resource_link` block on protocol 2025-06-18 or later. Signed links expire after one hour (`_meta.expiresAt`) and are bound to the Admin API caller or to the Store API sales channel and `sw-context-token`. Send that same token on the read. Store API requests without a token receive inline results.

The hourly `mcp_tool_result_cache.cleanup` task deletes stored results after 24 hours by default. To shorten storage retention, set `shopware.mcp.tool_result_cache_ttl` in seconds with a minimum of 60 and run scheduled tasks.

### MCP tool result envelopes

(2026-11-shopware-shopware-release-notes-2)

Tools on both MCP endpoints expose the result as `structuredContent` when the negotiated protocol is at least 2025-06-18. Failures set `isError: true`, put a stable code in `structuredContent.error.code` and add it to the text error envelope. All results carry `_meta["shopware/generatedAt"]`. Plugin tools using `McpToolResponse::error()` can pass the code as the second argument. With `v6.8.0.0` enabled, the first text block contains plain data or the error message, with separate blocks for the summary and metadata.
