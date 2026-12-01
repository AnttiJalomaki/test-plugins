# Security and authentication

## OAuth 2 tokens, scopes, discovery, and management login

### OAuth 2 with a custom HTTP API prefix

Source: `4.0.6`.

From 4.0.8, management OAuth 2 login works with a custom HTTP API prefix.

### AMQP 1.0 OAuth token renewal

Source: `4.1.0`.

An AMQP 1.0 client can replace its JWT on an open connection. Renew it before expiry, when RabbitMQ closes connections whose tokens have expired.

### OAuth 2 provider defaults

Source: `4.1.0`.

The OAuth 2 plugin no longer provides certain defaults for Entra ID and Auth0. Set the affected values explicitly when upgrading.

### OAuth 2 scope aliases

Source: `4.1.0`.

Define scope aliases in `rabbitmq.conf`. Use the alias as the key suffix for a simple name, or use indexed `.alias` and `.scope` entries for a URI-shaped alias.

```ini
auth_oauth2.scope_aliases.admin = tag:administrator configure:*/*
```

```ini
auth_oauth2.scope_aliases.1.alias = api://administrator
auth_oauth2.scope_aliases.1.scope = tag:administrator configure:*/*
```

### Configurable OpenID discovery endpoint

Source: `4.1.0`.

The OAuth 2 plugin lets you set the OpenID Connect discovery endpoint explicitly when the provider requires a particular discovery URL.

### Complex OAuth 2 tokens

Source: `4.1.0-update-2`.

The OAuth 2 plugin accepts more complex JWT structures, including those used by some Keycloak configurations.

### Variables in OAuth 2 scopes

Source: `4.1.1`.

OAuth 2 scope patterns can interpolate variables such as `{vhost}` for the virtual host and `{sub}` for the token subject. The scope `rabbitmq.write:*/x-{vhost}-*/u-{sub}-*` matches writes to exchanges and routing keys with the corresponding prefixes.

### Stream OAuth 2 token renewal

Source: `4.1.4`.

RabbitMQ immediately closes a Stream protocol connection if JWT renewal fails. A replacement token must still grant access to the virtual host the connection is using. [#14403](https://github.com/rabbitmq/rabbitmq-server/pull/14403) [#14406](https://github.com/rabbitmq/rabbitmq-server/pull/14406)

### OAuth 2 resource server selection

Source: `4.2.2`.

When multiple OAuth 2 resource servers are configured, the management UI lists them in `rabbitmq.conf` order. A resource server ID can be preselected before login in a service-provider-initiated flow. [#15044](https://github.com/rabbitmq/rabbitmq-server/pull/15044)

### Management OAuth 2 mechanism validation

Source: `4.2.3`.

The management plugin validates `preferred_auth_mechanism` and `strict_auth_mechanism` only when they are configured, so deployments can leave unused mechanism settings unset. [#15148](https://github.com/rabbitmq/rabbitmq-server/pull/15148)

### Management UI OAuth 2 login in Safari

Source: `4.2.9`.

The management UI now uses a token endpoint proxy for the OAuth 2 authorization flow that could fail in Safari. [#16892](https://github.com/rabbitmq/rabbitmq-server/pull/16892)

### Fractional OAuth 2 token expiry

Source: `4.2.9`.

The OAuth 2 backend now honors fractional values in a token's `exp` claim. [#16713](https://github.com/rabbitmq/rabbitmq-server/pull/16713)

### Management UI return page after OAuth 2 login

Source: `4.3.4`.

After an identity-provider-initiated OAuth 2 login, the management UI returns the user to the page they had open before signing in. [#16957](https://github.com/rabbitmq/rabbitmq-server/pull/16957) [#16961](https://github.com/rabbitmq/rabbitmq-server/pull/16961)

### User tags on credential refresh

Source: `4.3.5-update-2`.

Refreshing a connection's credentials, such as by renewing its OAuth 2 token, updates the connection's user tags to those from the refreshed credentials. [#17029](https://github.com/rabbitmq/rabbitmq-server/pull/17029)

### OAuth 2 discovery behind a TLS-terminating proxy

Source: `4.3.5-update-2`.

RabbitMQ honors `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port` when rewriting the token endpoint URL in the OpenID discovery payload. Forward those headers from the TLS-terminating proxy. [#17153](https://github.com/rabbitmq/rabbitmq-server/pull/17153)

### OpenID Connect discovery validation

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

RabbitMQ 4.4.0 validates the reported issuer against the discovery URL and requires HTTPS endpoints in the discovery response. Before upgrading an incompatible provider, set `auth_oauth2.discovery.verify_issuer = false` for an issuer mismatch, such as with Cloud Foundry UAA, or `auth_oauth2.discovery.verify_https_endpoints = false` for HTTP endpoints. [#17363](https://github.com/rabbitmq/rabbitmq-server/pull/17363) [Discovery payload validation](https://www.rabbitmq.com/docs/oauth2#discovery-payload-validation)

### OAuth 2 scope extraction with regular expressions

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

The OAuth 2 authentication backend can extract scopes using regular expressions. [#16196](https://github.com/rabbitmq/rabbitmq-server/pull/16196)

## Authentication backends, caching, and LDAP

### Authentication and authorization cache invalidation

Source: `4.0.6`.

In 4.0.7, run `rabbitmqctl clear_auth_backend_cache` to clear the caching authentication and authorization plugin's cache.

### Separate HTTP API authentication and authorization backends

Source: `4.0.6`.

From 4.0.8, configure `http_dispatch.auth_backends` for management HTTP API access and `auth_backends` for messaging protocol connections.

```ini
auth_backends.1 = ldap
auth_backends.2 = internal
http_dispatch.auth_backends.1 = http
```

### Case-insensitive nested LDAP group matching

Source: `4.0.6`.

From 4.0.8, the LDAP backend's `in_group_nested` query matches case-insensitively.

### Startup validation for authentication and authorization backends

Source: `4.1.4`.

A node refuses to start if a configured authentication or authorization backend belongs to a known plugin that is disabled. Enable the plugin on each node configured to use its backend. [#14408](https://github.com/rabbitmq/rabbitmq-server/pull/14408)

### Token expiry with cached authentication

Source: `4.3.0`.

The authentication cache backend now passes through the wrapped backend's token expiry timestamp. Connections using cached authentication close when their tokens expire. [#16100](https://github.com/rabbitmq/rabbitmq-server/pull/16100)

### LDAP queries in rabbitmq.conf

Source: `4.3.0`.

The LDAP plugin accepts query definitions in `rabbitmq.conf`, including multi-line queries. [#14868](https://github.com/rabbitmq/rabbitmq-server/pull/14868)

### HTTP authorization denial reasons

Source: `4.3.0`.

To disclose a custom authorization denial reason to AMQP clients, return a body such as `deny Order access is required` from the HTTP auth backend and enable disclosure in `rabbitmq.conf`. [#14641](https://github.com/rabbitmq/rabbitmq-server/pull/14641)

```ini
auth_http.authorization_failure_disclosure = true
```

### LDAP distinguished name handling

Source: `4.3.0-update-2`.

The LDAP plugin now handles distinguished name values according to RFC 4514. [#16101](https://github.com/rabbitmq/rabbitmq-server/pull/16101)

### Authentication caching on reconnect

Source: `4.3.1`.

The authentication backend cache now serves cached results for reconnecting clients. [#16255](https://github.com/rabbitmq/rabbitmq-server/pull/16255) [#16258](https://github.com/rabbitmq/rabbitmq-server/pull/16258)

### LDAP distinguished names and Active Directory logons

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

LDAP escapes values substituted into DN templates and preserves full DNs supplied by clients, including backslashes. Active Directory down-level logon names such as `DOMAIN\username` also work again. [#17278](https://github.com/rabbitmq/rabbitmq-server/pull/17278) [#17220](https://github.com/rabbitmq/rabbitmq-server/pull/17220)

### Encrypted LDAP bind passwords

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

The LDAP backend accepts encrypted values for `auth_ldap.dn_lookup_bind.password` and `auth_ldap.other_bind.password` in `rabbitmq.conf`. [#17879](https://github.com/rabbitmq/rabbitmq-server/pull/17879)

## TLS certificates, encrypted passwords, and Trust Store

### System CA fallback

Source: `4.1.0`.

When no CA certificate is configured explicitly, RabbitMQ uses the system CA certificate list if one is available.

### Encrypted password prefix

Source: `4.1.4`.

Prefix encrypted `default_password` and `ssl_options.password` values with `encrypted:`. A password containing a colon is treated as plaintext unless it starts with that prefix. [#14365](https://github.com/rabbitmq/rabbitmq-server/pull/14365)

```ini
ssl_options.password = encrypted:<ciphertext>
```

### System CA certificates for OAuth 2

Source: `4.2.1`.

The OAuth 2 plugin can now automatically load trusted system X.509 certificates for its TLS connections. [#14927](https://github.com/rabbitmq/rabbitmq-server/pull/14927)

### System CA certificates for LDAP

Source: `4.2.1`.

When TLS is enabled for the LDAP client with no other TLS settings, the LDAP plugin automatically loads the system's trusted certificates. [#14937](https://github.com/rabbitmq/rabbitmq-server/pull/14937)

### TLS certificate revocation list cache

Source: `4.2.3`.

Configure the certificate revocation list (CRL) cache in `rabbitmq.conf` alongside the broker's other TLS settings. [#15160](https://github.com/rabbitmq/rabbitmq-server/pull/15160)

### TLS hostname checks for the HTTP auth backend

Source: `4.2.3`.

The HTTP auth backend now honors the `customize_hostname_check` TLS option on outgoing HTTPS requests. [#15184](https://github.com/rabbitmq/rabbitmq-server/pull/15184)

### Trust Store HTTPS timeout

Source: `4.2.4`.

The Trust Store plugin applies a configurable timeout to HTTPS requests to its provider. The default is 20 seconds. [#15310](https://github.com/rabbitmq/rabbitmq-server/pull/15310)

### Trust Store certificate management

Source: `4.3.0`.

The Trust Store plugin now provides CLI commands for managing its certificates. [#15746](https://github.com/rabbitmq/rabbitmq-server/pull/15746)

### TLS cipher suites for authentication and Trust Store plugins

Source: `4.3.1`.

Configure TLS cipher suites in `rabbitmq.conf` under `auth_ldap.ssl_options.ciphers.*`, `auth_http.ssl_options.ciphers.*`, or `trust_store.ssl_options.ciphers.*`. [#16226](https://github.com/rabbitmq/rabbitmq-server/pull/16226)

```ini
auth_ldap.ssl_options.ciphers.1 = TLS_AES_256_GCM_SHA384
```

### Trust Store peer certificate requirement

Source: `4.3.1`.

The Trust Store plugin now honors an explicitly configured `fail_if_no_peer_cert` in its TLS options. An existing setting can take effect after upgrading. [#16201](https://github.com/rabbitmq/rabbitmq-server/pull/16201)

### Encrypted Prometheus TLS password

Source: `4.3.2`.

The Prometheus plugin now accepts an encrypted TLS password in `rabbitmq.conf`. [#16516](https://github.com/rabbitmq/rabbitmq-server/pull/16516) [#16521](https://github.com/rabbitmq/rabbitmq-server/pull/16521)

```ini
prometheus.ssl.password = encrypted:<ciphertext>
```

### Peer verification for Web MQTT and Web STOMP

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

The `web_mqtt.ssl.*` and `web_stomp.ssl.*` namespaces now accept `verify` and `fail_if_no_peer_cert` in `rabbitmq.conf`. For example, require a verified client certificate on a TLS-enabled Web MQTT listener with `web_mqtt.ssl.verify = verify_peer` and `web_mqtt.ssl.fail_if_no_peer_cert = true`. [#17304](https://github.com/rabbitmq/rabbitmq-server/pull/17304)

### Trust Store for HTTP and WebSocket listeners

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

The Trust Store plugin now covers HTTP API, Web MQTT, and Web STOMP listeners. [#17303](https://github.com/rabbitmq/rabbitmq-server/pull/17303)

### TLS 1.3 key exchange groups

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Use `ssl_options.supported_groups` in `rabbitmq.conf` to restrict the named groups offered for TLS 1.3 key exchange in 4.3.7. [#17555](https://github.com/rabbitmq/rabbitmq-server/pull/17555)

## Users, permissions, and credential lifetime

### Authentication for the HTTP API reference

Source: `4.0.6`.

In 4.0.9, the management API reference page at `/api` can require authentication. Enable it in `rabbitmq.conf`.

```ini
management.require_auth_for_api_reference = true
```

### Protecting users from HTTP API changes

Source: `4.2.0`.

The `protected` user tag prevents the management HTTP API from modifying or deleting the user. To lift protection, use `rabbitmqctl set_user_tags` with the tags to retain, omitting `protected`. [#14545](https://github.com/rabbitmq/rabbitmq-server/pull/14545)

```sh
rabbitmqctl set_user_tags "a-user" "protected"
```

### MQTT authorization failure handling

Source: `4.1.8`.

Set `mqtt.disconnect_on_unauthorized` to `false` in `rabbitmq.conf` to keep MQTT connections open and return a protocol-level response on authorization failure. The default `true` closes the connection. [#15201](https://github.com/rabbitmq/rabbitmq-server/pull/15201)

```ini
mqtt.disconnect_on_unauthorized = false
```

### MQTT topic permission variables

Source: `4.2.4`.

RabbitMQ escapes regular expression metacharacters in values substituted into MQTT topic permission patterns. Those characters in the substituted values match literally. [#15442](https://github.com/rabbitmq/rabbitmq-server/pull/15442)

### AMQP 0-9-1 passive declaration permissions

Source: `4.3.0`.

Grant `configure` permission to clients that passively declare queues or exchanges. RabbitMQ now checks it on passive declarations. [#16085](https://github.com/rabbitmq/rabbitmq-server/pull/16085)

Source: `4.3.1`.

A passive `queue.declare` or `exchange.declare` can now pass the permission check with `configure`, `write`, or `read` permission in the target virtual host. [#16272](https://github.com/rabbitmq/rabbitmq-server/pull/16272)

### AMQP 0-9-1 credential refresh

Source: `4.3.0`.

Refreshing a connection's credentials clears its permissions cache and immediately revalidates existing consumer permissions. [#16092](https://github.com/rabbitmq/rabbitmq-server/pull/16092)

### Protected users in bulk deletion

Source: `4.3.0`.

`POST /api/users/bulk-delete` now honors `protected_users`, applying the same protection as single-user deletion. [#16143](https://github.com/rabbitmq/rabbitmq-server/pull/16143)

### Permissions for federation restarts and Shovel deletion

Source: `4.3.0`.

Restarting a federation link or deleting a shovel through the management plugin requires the `policymaker` tag. [#16051](https://github.com/rabbitmq/rabbitmq-server/pull/16051)

### Virtual host access for quorum queue status and stream tracking

Source: `4.2.6`.

Management API requests for quorum queue status or stream tracking now require access to the target virtual host. [#16104](https://github.com/rabbitmq/rabbitmq-server/pull/16104)

### Super stream creation permissions

Source: `4.2.6`.

Creating a super stream through the management API now requires `configure` permission, as it does through the Stream protocol. [#16099](https://github.com/rabbitmq/rabbitmq-server/pull/16099)

### Passwordless users in the management HTTP API

Source: `4.3.2`.

When creating a user through the management HTTP API, omit both the password and password hash to create a passwordless account, for example for X.509 authentication. RabbitMQ stores these users the same way it stores users whose password was removed with `rabbitmqctl clear_password`. [#16629](https://github.com/rabbitmq/rabbitmq-server/issues/16629) [#16633](https://github.com/rabbitmq/rabbitmq-server/pull/16633)

### Topic permission target validation

Source: `4.3.2`.

`rabbitmqctl set_topic_permissions` now requires the target user and exchange to exist. Create both before assigning topic permissions in provisioning scripts. [#16590](https://github.com/rabbitmq/rabbitmq-server/pull/16590)

### Alternate-exchange permissions in AMQP 1.0 management

Source: `4.2.9`.

AMQP 1.0 management declarations that specify an alternate exchange now check permissions on that exchange, using the same requirements as AMQP 0-9-1. [#16785](https://github.com/rabbitmq/rabbitmq-server/pull/16785)

### HTTP status for inaccessible virtual hosts

Source: `4.3.4`.

When an authenticated user lacks access to a virtual host, the management HTTP API changes the response from `401 Unauthorized` to `404 Not Found` to conceal the virtual host's existence. [#16709](https://github.com/rabbitmq/rabbitmq-server/pull/16709)

### Management user-limit permissions

Source: `4.3.4`.

Listing all user limits requires the `administrator` tag. A user can read their own limits, and reading another user's limits requires `administrator` or `monitoring`. [Tagged release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.3.4)

### Password hashing from the CLI

Source: `4.3.5`.

`rabbitmqctl hash_password` supports additional password hashing functions. [#14215](https://github.com/rabbitmq/rabbitmq-server/issues/14215) [#17108](https://github.com/rabbitmq/rabbitmq-server/issues/17108)

### Stream publisher and consumer listing permissions

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

The Stream Management HTTP API requires access to the target virtual host when listing stream publishers or consumers. [#17236](https://github.com/rabbitmq/rabbitmq-server/pull/17236) [#17239](https://github.com/rabbitmq/rabbitmq-server/pull/17239)

### STOMP credential expiry

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

STOMP and Web STOMP enforce credential expiry on existing connections, including OAuth 2 token expiry. [#17244](https://github.com/rabbitmq/rabbitmq-server/pull/17244)

### Password hashing HTTP endpoint

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Replace calls to `GET /api/auth/hash_password/{password}` with a POST that sends the password in a JSON body. [4.4.0 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0)

```http
POST /api/auth/hash_password
Content-Type: application/json

{"password":"example"}
```

### AMQP 1.0 queue lookup permissions

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Queue lookups through AMQP 1.0 management require at least one of `configure`, `write`, or `read` on the queue. [#16272](https://github.com/rabbitmq/rabbitmq-server/pull/16272)

### PBKDF2-HMAC-SHA256 password hashing

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Select PBKDF2-HMAC-SHA256 for internal user password hashing in `rabbitmq.conf`. [#17316](https://github.com/rabbitmq/rabbitmq-server/pull/17316)

```ini
password_hashing_module = rabbit_password_hashing_pbkdf2_sha256
```

### Administrator tags for runtime parameter endpoints

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

Several runtime parameter endpoints that accepted the `policymaker` tag in previous releases now require `administrator`. The 4.4.1 notes also report this requirement for other previously privileged endpoints. [#18065](https://github.com/rabbitmq/rabbitmq-server/pull/18065) [#18301](https://github.com/rabbitmq/rabbitmq-server/pull/18301) [#18206](https://github.com/rabbitmq/rabbitmq-server/pull/18206)

## Management sessions and HTTP security headers

### WebSocket Origin validation

Source: `4.3.0`.

Configure allowed WebSocket `Origin` header values with `web_mqtt.allow_origins` for Web MQTT or `web_stomp.allow_origins` for Web STOMP. [#16158](https://github.com/rabbitmq/rabbitmq-server/pull/16158)

### Management UI preference cookie expiry

Source: `4.3.0-update-2`.

The configured management session timeout now controls when the management UI's preference cookie expires. [#15814](https://github.com/rabbitmq/rabbitmq-server/pull/15814)

### Management UI sessions after password changes

Source: `4.3.0-update-2`.

The management UI automatically refreshes the current session when users change their own password. [#15730](https://github.com/rabbitmq/rabbitmq-server/pull/15730)

### Management CORS validation

Source: `4.3.2`.

The management plugin validates `Access-Control-Request-Headers` values on CORS preflight requests and rejects `Origin: *`. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Disabled HSTS and CSP warnings

Source: `4.3.2`.

The management plugin logs a one-time warning when the HSTS or CSP headers are disabled. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Management Referrer-Policy header

Source: `4.2.9`.

The management plugin now sends a configurable `Referrer-Policy` HTTP response header. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

Source: `4.3.5-update-2`.

To select the `no-referrer` policy, set `management.headers.referrer_policy = no-referrer` in `rabbitmq.conf`. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

### HSTS for Web MQTT and Web STOMP

Source: `4.2.9`.

Web MQTT and Web STOMP listeners now support configuring the `Strict-Transport-Security` response header. [#16772](https://github.com/rabbitmq/rabbitmq-server/pull/16772)

### Management Allow header configuration

Source: `4.3.3`.

The management plugin can be configured to omit the `Allow` header from HTTP API responses. [#16907](https://github.com/rabbitmq/rabbitmq-server/pull/16907)

Source: `4.3.5-update-2`.

Set `management.http.hide_allow_header = true` in `rabbitmq.conf` to send `Allow` only on `405 Method Not Allowed` responses. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

### Management Content Security Policy

Source: `4.3.4`.

The management UI's default Content Security Policy removes the `unsafe-eval` and `unsafe-inline` source expressions. [#16916](https://github.com/rabbitmq/rabbitmq-server/pull/16916)

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

The default management `Content-Security-Policy` in 4.3.7 adds `base-uri 'none'`. [#17615](https://github.com/rabbitmq/rabbitmq-server/pull/17615)

### Encrypted management UI credentials

Source: `4.3.5-update-2`.

After upgrading every node, set `management.credential_encryption_secret = <shared-secret>` in `rabbitmq.conf` with the same secret cluster-wide. `POST /api/login` then returns an opaque `rmqe.` token encrypted with AES-256-GCM, and the browser sends it as `Authorization: Bearer rmqe.<token>` on subsequent requests. [#16705](https://github.com/rabbitmq/rabbitmq-server/pull/16705)

### Strict WebSocket Origin validation

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

When allowed origins are restricted, `strict_origin_validation` rejects WebSocket upgrades that omit `Origin`. Set `allow_origins` to `same_origin` to require the header to match the origin of the upgrade request. [#16813](https://github.com/rabbitmq/rabbitmq-server/pull/16813)

```ini
web_mqtt.allow_origins = same_origin
web_mqtt.strict_origin_validation = true
web_stomp.allow_origins = same_origin
web_stomp.strict_origin_validation = true
```
