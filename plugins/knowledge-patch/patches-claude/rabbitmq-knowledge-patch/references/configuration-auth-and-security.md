# Configuration, Authentication, and Security

Batch attributions identify the source of each item; version-specific conditions remain in the guidance.

## TLS, certificates, and encrypted configuration

### Client certificate serial numbers

*Source batch: `4.3.1`.*

The management UI and selected CLI commands now show the TLS peer certificate serial number. [#16463](https://github.com/rabbitmq/rabbitmq-server/pull/16463)

### Encrypted definitions import URL

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

The `definitions.https.url` setting in `rabbitmq.conf` accepts an encrypted value for a boot-time HTTPS definitions import. [#16632](https://github.com/rabbitmq/rabbitmq-server/pull/16632)

### Encrypted LDAP bind passwords

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The LDAP backend accepts encrypted values for `auth_ldap.dn_lookup_bind.password` and `auth_ldap.other_bind.password` in `rabbitmq.conf`. [#17879](https://github.com/rabbitmq/rabbitmq-server/pull/17879)

### Encrypted password prefix

*Source batch: `4.1.4`.*

Prefix encrypted `default_password` and `ssl_options.password` values with `encrypted:`. A password containing a colon is treated as plaintext unless it starts with that prefix. [#14365](https://github.com/rabbitmq/rabbitmq-server/pull/14365)

```ini
ssl_options.password = encrypted:<ciphertext>
```

### Encrypted Prometheus TLS password

*Source batch: `4.3.2`.*

The Prometheus plugin now accepts an encrypted TLS password in `rabbitmq.conf`. [#16516](https://github.com/rabbitmq/rabbitmq-server/pull/16516) [#16521](https://github.com/rabbitmq/rabbitmq-server/pull/16521)

```ini
prometheus.ssl.password = encrypted:<ciphertext>
```

### Erlang AMQP 0-9-1 client TLS files

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The Erlang AMQP 0-9-1 client shipped with 4.4.1 requires its TLS certificate and key file paths to point to regular files. [#18109](https://github.com/rabbitmq/rabbitmq-server/pull/18109)

### HTTPS definition imports with client certificates

*Source batch: `4.3.5-update-2`.*

Boot-time definition imports from HTTPS endpoints now work with password-protected TLS client certificates. [#16973](https://github.com/rabbitmq/rabbitmq-server/pull/16973)

### Management TLS bind address

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.3.8 fixes a startup failure when `management.ssl.ip` is set for the management plugin's TLS listener. [#18288](https://github.com/rabbitmq/rabbitmq-server/issues/18288) [#18311](https://github.com/rabbitmq/rabbitmq-server/pull/18311)

### Peer verification for Web MQTT and Web STOMP

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

The `web_mqtt.ssl.*` and `web_stomp.ssl.*` namespaces now accept `verify` and `fail_if_no_peer_cert` in `rabbitmq.conf`. For example, require a verified client certificate on a TLS-enabled Web MQTT listener with `web_mqtt.ssl.verify = verify_peer` and `web_mqtt.ssl.fail_if_no_peer_cert = true`. [#17304](https://github.com/rabbitmq/rabbitmq-server/pull/17304)

### System CA certificates

*Source batch: `4.1.0`.*

When no CA certificate is configured explicitly, RabbitMQ uses the system CA certificate list if one is available.

*Source batch: `4.2.1`.*

The OAuth 2 plugin can now automatically load trusted system X.509 certificates for its TLS connections. [#14927](https://github.com/rabbitmq/rabbitmq-server/pull/14927)

*Source batch: `4.2.1`.*

When TLS is enabled for the LDAP client with no other TLS settings, the LDAP plugin automatically loads the system's trusted certificates. [#14937](https://github.com/rabbitmq/rabbitmq-server/pull/14937)

### Tagged values in broker configuration

*Source batch: `4.2.6`.*

Additional `rabbitmq.conf` keys now accept tagged values such as `encrypted:...`. [#15808](https://github.com/rabbitmq/rabbitmq-server/pull/15808)

### TLS 1.3 key exchange groups

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Use `ssl_options.supported_groups` in `rabbitmq.conf` to restrict the named groups offered for TLS 1.3 key exchange in 4.3.7. [#17555](https://github.com/rabbitmq/rabbitmq-server/pull/17555)

### TLS certificate revocation list cache

*Source batch: `4.2.3`.*

Configure the certificate revocation list (CRL) cache in `rabbitmq.conf` alongside the broker's other TLS settings. [#15160](https://github.com/rabbitmq/rabbitmq-server/pull/15160)

### TLS cipher suites for authentication and Trust Store plugins

*Source batch: `4.3.1`.*

Configure TLS cipher suites in `rabbitmq.conf` under `auth_ldap.ssl_options.ciphers.*`, `auth_http.ssl_options.ciphers.*`, or `trust_store.ssl_options.ciphers.*`. [#16226](https://github.com/rabbitmq/rabbitmq-server/pull/16226)

```ini
auth_ldap.ssl_options.ciphers.1 = TLS_AES_256_GCM_SHA384
```

### TLS hostname checks for the HTTP auth backend

*Source batch: `4.2.3`.*

The HTTP auth backend now honors the `customize_hostname_check` TLS option on outgoing HTTPS requests. [#15184](https://github.com/rabbitmq/rabbitmq-server/pull/15184)

### Trust Store for HTTP and WebSocket listeners

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

The Trust Store plugin now covers HTTP API, Web MQTT, and Web STOMP listeners. [#17303](https://github.com/rabbitmq/rabbitmq-server/pull/17303)

### Trust Store HTTPS timeout

*Source batch: `4.2.4`.*

The Trust Store plugin applies a configurable timeout to HTTPS requests to its provider. The default is 20 seconds. [#15310](https://github.com/rabbitmq/rabbitmq-server/pull/15310)

### Trust Store peer certificate requirement

*Source batch: `4.3.1`.*

The Trust Store plugin now honors an explicitly configured `fail_if_no_peer_cert` in its TLS options. An existing setting can take effect after upgrading. [#16201](https://github.com/rabbitmq/rabbitmq-server/pull/16201)

## OAuth 2 tokens, scopes, discovery, and login

### AMQP 1.0 OAuth token renewal

*Source batch: `4.1.0`.*

An AMQP 1.0 client can replace its JWT on an open connection. Renew it before expiry, when RabbitMQ closes connections whose tokens have expired.

### Complex OAuth 2 tokens

*Source batch: `4.1.0-update-2`.*

The OAuth 2 plugin accepts more complex JWT structures, including those used by some Keycloak configurations.

### Fractional OAuth 2 token expiry

*Source batch: `4.2.9`.*

The OAuth 2 backend now honors fractional values in a token's `exp` claim. [#16713](https://github.com/rabbitmq/rabbitmq-server/pull/16713)

### Management OAuth 2 mechanism validation

*Source batch: `4.2.3`.*

The management plugin validates `preferred_auth_mechanism` and `strict_auth_mechanism` only when they are configured, so deployments can leave unused mechanism settings unset. [#15148](https://github.com/rabbitmq/rabbitmq-server/pull/15148)

### Management UI OAuth 2 login in Safari

*Source batch: `4.2.9`.*

The management UI now uses a token endpoint proxy for the OAuth 2 authorization flow that could fail in Safari. [#16892](https://github.com/rabbitmq/rabbitmq-server/pull/16892)

### Management UI return page after OAuth 2 login

*Source batch: `4.3.4`.*

After an identity-provider-initiated OAuth 2 login, the management UI returns the user to the page they had open before signing in. [#16957](https://github.com/rabbitmq/rabbitmq-server/pull/16957) [#16961](https://github.com/rabbitmq/rabbitmq-server/pull/16961)

### OAuth 2 provider defaults

*Source batch: `4.1.0`.*

The OAuth 2 plugin no longer provides certain defaults for Entra ID and Auth0. Set the affected values explicitly when upgrading.

### OAuth 2 resource server selection

*Source batch: `4.2.2`.*

When multiple OAuth 2 resource servers are configured, the management UI lists them in `rabbitmq.conf` order. A resource server ID can be preselected before login in a service-provider-initiated flow. [#15044](https://github.com/rabbitmq/rabbitmq-server/pull/15044)

### OAuth 2 scope aliases

*Source batch: `4.1.0`.*

Define scope aliases in `rabbitmq.conf`. Use the alias as the key suffix for a simple name, or use indexed `.alias` and `.scope` entries for a URI-shaped alias.

```ini
auth_oauth2.scope_aliases.admin = tag:administrator configure:*/*
```

```ini
auth_oauth2.scope_aliases.1.alias = api://administrator
auth_oauth2.scope_aliases.1.scope = tag:administrator configure:*/*
```

### OAuth 2 scope extraction with regular expressions

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

The OAuth 2 authentication backend can extract scopes using regular expressions. [#16196](https://github.com/rabbitmq/rabbitmq-server/pull/16196)

### OAuth 2 usernames in management access logs

*Source batch: `4.3.3`.*

The management HTTP access log now records the username resolved by the OAuth 2 authentication backend, such as the value of `preferred_username`. Update log filters that previously matched on client ID. [#16879](https://github.com/rabbitmq/rabbitmq-server/pull/16879)

### OAuth 2 with a custom HTTP API prefix

*Source batch: `4.0.6`.*

From 4.0.8, management OAuth 2 login works with a custom HTTP API prefix.

### OpenID Connect discovery and validation

*Source batch: `4.1.0`.*

The OAuth 2 plugin lets you set the OpenID Connect discovery endpoint explicitly when the provider requires a particular discovery URL.

*Source batch: `4.3.5-update-2`.*

RabbitMQ honors `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Forwarded-Port` when rewriting the token endpoint URL in the OpenID discovery payload. Forward those headers from the TLS-terminating proxy. [#17153](https://github.com/rabbitmq/rabbitmq-server/pull/17153)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.0 validates the reported issuer against the discovery URL and requires HTTPS endpoints in the discovery response. Before upgrading an incompatible provider, set `auth_oauth2.discovery.verify_issuer = false` for an issuer mismatch, such as with Cloud Foundry UAA, or `auth_oauth2.discovery.verify_https_endpoints = false` for HTTP endpoints. [#17363](https://github.com/rabbitmq/rabbitmq-server/pull/17363) [Discovery payload validation](https://www.rabbitmq.com/docs/oauth2#discovery-payload-validation)

### Stream OAuth 2 token renewal

*Source batch: `4.1.4`.*

RabbitMQ immediately closes a Stream protocol connection if JWT renewal fails. A replacement token must still grant access to the virtual host the connection is using. [#14403](https://github.com/rabbitmq/rabbitmq-server/pull/14403) [#14406](https://github.com/rabbitmq/rabbitmq-server/pull/14406)

### User tags on credential refresh

*Source batch: `4.3.5-update-2`.*

Refreshing a connection's credentials, such as by renewing its OAuth 2 token, updates the connection's user tags to those from the refreshed credentials. [#17029](https://github.com/rabbitmq/rabbitmq-server/pull/17029)

### Variables in OAuth 2 scopes

*Source batch: `4.1.1`.*

OAuth 2 scope patterns can interpolate variables such as `{vhost}` for the virtual host and `{sub}` for the token subject. The scope `rabbitmq.write:*/x-{vhost}-*/u-{sub}-*` matches writes to exchanges and routing keys with the corresponding prefixes.

## Authentication, authorization, users, and password hashing

### Administrator tags for runtime parameter endpoints

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Several runtime parameter endpoints that accepted the `policymaker` tag in previous releases now require `administrator`. The 4.4.1 notes also report this requirement for other previously privileged endpoints. [#18065](https://github.com/rabbitmq/rabbitmq-server/pull/18065) [#18301](https://github.com/rabbitmq/rabbitmq-server/pull/18301) [#18206](https://github.com/rabbitmq/rabbitmq-server/pull/18206)

### Alternate-exchange permissions in AMQP 1.0 management

*Source batch: `4.2.9`.*

AMQP 1.0 management declarations that specify an alternate exchange now check permissions on that exchange, using the same requirements as AMQP 0-9-1. [#16785](https://github.com/rabbitmq/rabbitmq-server/pull/16785)

### AMQP 0-9-1 credential refresh

*Source batch: `4.3.0`.*

Refreshing a connection's credentials clears its permissions cache and immediately revalidates existing consumer permissions. [#16092](https://github.com/rabbitmq/rabbitmq-server/pull/16092)

### AMQP 0-9-1 passive declaration permissions

*Source batch: `4.3.0`.*

Grant `configure` permission to clients that passively declare queues or exchanges. RabbitMQ now checks it on passive declarations. [#16085](https://github.com/rabbitmq/rabbitmq-server/pull/16085)

*Source batch: `4.3.1`.*

A passive `queue.declare` or `exchange.declare` can now pass the permission check with `configure`, `write`, or `read` permission in the target virtual host. [#16272](https://github.com/rabbitmq/rabbitmq-server/pull/16272)

### AMQP 1.0 queue lookup permissions

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Queue lookups through AMQP 1.0 management require at least one of `configure`, `write`, or `read` on the queue. [#16272](https://github.com/rabbitmq/rabbitmq-server/pull/16272)

### Authentication and authorization cache invalidation

*Source batch: `4.0.6`.*

In 4.0.7, run `rabbitmqctl clear_auth_backend_cache` to clear the caching authentication and authorization plugin's cache.

### Authentication caching on reconnect

*Source batch: `4.3.1`.*

The authentication backend cache now serves cached results for reconnecting clients. [#16255](https://github.com/rabbitmq/rabbitmq-server/pull/16255) [#16258](https://github.com/rabbitmq/rabbitmq-server/pull/16258)

### Authentication for the HTTP API reference

*Source batch: `4.0.6`.*

In 4.0.9, the management API reference page at `/api` can require authentication. Enable it in `rabbitmq.conf`.

```ini
management.require_auth_for_api_reference = true
```

### Case-insensitive nested LDAP group matching

*Source batch: `4.0.6`.*

From 4.0.8, the LDAP backend's `in_group_nested` query matches case-insensitively.

### Credentials in Shovel direct URIs

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Non-administrators must supply a password or token in a Shovel direct URI, even when it uses their own username. Administrators may omit the password. [#18004](https://github.com/rabbitmq/rabbitmq-server/pull/18004)

### Encrypted management UI credentials

*Source batch: `4.3.5-update-2`.*

After upgrading every node, set `management.credential_encryption_secret = <shared-secret>` in `rabbitmq.conf` with the same secret cluster-wide. `POST /api/login` then returns an opaque `rmqe.` token encrypted with AES-256-GCM, and the browser sends it as `Authorization: Bearer rmqe.<token>` on subsequent requests. [#16705](https://github.com/rabbitmq/rabbitmq-server/pull/16705)

### HTTP authorization denial reasons

*Source batch: `4.3.0`.*

To disclose a custom authorization denial reason to AMQP clients, return a body such as `deny Order access is required` from the HTTP auth backend and enable disclosure in `rabbitmq.conf`. [#14641](https://github.com/rabbitmq/rabbitmq-server/pull/14641)

```ini
auth_http.authorization_failure_disclosure = true
```

### HTTP status for inaccessible virtual hosts

*Source batch: `4.3.4`.*

When an authenticated user lacks access to a virtual host, the management HTTP API changes the response from `401 Unauthorized` to `404 Not Found` to conceal the virtual host's existence. [#16709](https://github.com/rabbitmq/rabbitmq-server/pull/16709)

### LDAP distinguished names

*Source batch: `4.3.0-update-2`.*

The LDAP plugin now handles distinguished name values according to RFC 4514. [#16101](https://github.com/rabbitmq/rabbitmq-server/pull/16101)

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

LDAP escapes values substituted into DN templates and preserves full DNs supplied by clients, including backslashes. Active Directory down-level logon names such as `DOMAIN\username` also work again. [#17278](https://github.com/rabbitmq/rabbitmq-server/pull/17278) [#17220](https://github.com/rabbitmq/rabbitmq-server/pull/17220)

### LDAP queries in rabbitmq.conf

*Source batch: `4.3.0`.*

The LDAP plugin accepts query definitions in `rabbitmq.conf`, including multi-line queries. [#14868](https://github.com/rabbitmq/rabbitmq-server/pull/14868)

### Management user-limit permissions

*Source batch: `4.3.4`.*

Listing all user limits requires the `administrator` tag. A user can read their own limits, and reading another user's limits requires `administrator` or `monitoring`. [Tagged release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.3.4)

### Password hashing

*Source batch: `4.3.5`.*

`rabbitmqctl hash_password` supports additional password hashing functions. [#14215](https://github.com/rabbitmq/rabbitmq-server/issues/14215) [#17108](https://github.com/rabbitmq/rabbitmq-server/issues/17108)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Replace calls to `GET /api/auth/hash_password/{password}` with a POST that sends the password in a JSON body. [4.4.0 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0)

```http
POST /api/auth/hash_password
Content-Type: application/json

{"password":"example"}
```

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Select PBKDF2-HMAC-SHA256 for internal user password hashing in `rabbitmq.conf`. [#17316](https://github.com/rabbitmq/rabbitmq-server/pull/17316)

```ini
password_hashing_module = rabbit_password_hashing_pbkdf2_sha256
```

### Passwordless users in the management HTTP API

*Source batch: `4.3.2`.*

When creating a user through the management HTTP API, omit both the password and password hash to create a passwordless account, for example for X.509 authentication. RabbitMQ stores these users the same way it stores users whose password was removed with `rabbitmqctl clear_password`. [#16629](https://github.com/rabbitmq/rabbitmq-server/issues/16629) [#16633](https://github.com/rabbitmq/rabbitmq-server/pull/16633)

### Permissions for federation restarts and Shovel deletion

*Source batch: `4.3.0`.*

Restarting a federation link or deleting a shovel through the management plugin requires the `policymaker` tag. [#16051](https://github.com/rabbitmq/rabbitmq-server/pull/16051)

### Protected users in bulk deletion

*Source batch: `4.3.0`.*

`POST /api/users/bulk-delete` now honors `protected_users`, applying the same protection as single-user deletion. [#16143](https://github.com/rabbitmq/rabbitmq-server/pull/16143)

### Protecting users from HTTP API changes

*Source batch: `4.2.0`.*

The `protected` user tag prevents the management HTTP API from modifying or deleting the user. To lift protection, use `rabbitmqctl set_user_tags` with the tags to retain, omitting `protected`. [#14545](https://github.com/rabbitmq/rabbitmq-server/pull/14545)

```sh
rabbitmqctl set_user_tags "a-user" "protected"
```

### Separate HTTP API authentication and authorization backends

*Source batch: `4.0.6`.*

From 4.0.8, configure `http_dispatch.auth_backends` for management HTTP API access and `auth_backends` for messaging protocol connections.

```ini
auth_backends.1 = ldap
auth_backends.2 = internal
http_dispatch.auth_backends.1 = http
```

### Startup validation for authentication and authorization backends

*Source batch: `4.1.4`.*

A node refuses to start if a configured authentication or authorization backend belongs to a known plugin that is disabled. Enable the plugin on each node configured to use its backend. [#14408](https://github.com/rabbitmq/rabbitmq-server/pull/14408)

### STOMP credential expiry

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

STOMP and Web STOMP enforce credential expiry on existing connections, including OAuth 2 token expiry. [#17244](https://github.com/rabbitmq/rabbitmq-server/pull/17244)

### Stream publisher and consumer listing permissions

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

The Stream Management HTTP API requires access to the target virtual host when listing stream publishers or consumers. [#17236](https://github.com/rabbitmq/rabbitmq-server/pull/17236) [#17239](https://github.com/rabbitmq/rabbitmq-server/pull/17239)

### Super stream creation permissions

*Source batch: `4.2.6`.*

Creating a super stream through the management API now requires `configure` permission, as it does through the Stream protocol. [#16099](https://github.com/rabbitmq/rabbitmq-server/pull/16099)

### Token expiry with cached authentication

*Source batch: `4.3.0`.*

The authentication cache backend now passes through the wrapped backend's token expiry timestamp. Connections using cached authentication close when their tokens expire. [#16100](https://github.com/rabbitmq/rabbitmq-server/pull/16100)

### Topic permission target validation

*Source batch: `4.3.2`.*

`rabbitmqctl set_topic_permissions` now requires the target user and exchange to exist. Create both before assigning topic permissions in provisioning scripts. [#16590](https://github.com/rabbitmq/rabbitmq-server/pull/16590)

### Trust Store certificate management

*Source batch: `4.3.0`.*

The Trust Store plugin now provides CLI commands for managing its certificates. [#15746](https://github.com/rabbitmq/rabbitmq-server/pull/15746)

### Virtual host access for quorum queue status and stream tracking

*Source batch: `4.2.6`.*

Management API requests for quorum queue status or stream tracking now require access to the target virtual host. [#16104](https://github.com/rabbitmq/rabbitmq-server/pull/16104)

### Virtual host deletion protection

*Source batch: `4.0.6`.*

From 4.0.6, set deletion protection in a virtual host's metadata to prevent deletion of that virtual host.

## HTTP and WebSocket security headers

### Disabled HSTS and CSP warnings

*Source batch: `4.3.2`.*

The management plugin logs a one-time warning when the HSTS or CSP headers are disabled. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### HSTS for Web MQTT and Web STOMP

*Source batch: `4.2.9`.*

Web MQTT and Web STOMP listeners now support configuring the `Strict-Transport-Security` response header. [#16772](https://github.com/rabbitmq/rabbitmq-server/pull/16772)

### Management Allow header

*Source batch: `4.3.3`.*

The management plugin can be configured to omit the `Allow` header from HTTP API responses. [#16907](https://github.com/rabbitmq/rabbitmq-server/pull/16907)

*Source batch: `4.3.5-update-2`.*

Set `management.http.hide_allow_header = true` in `rabbitmq.conf` to send `Allow` only on `405 Method Not Allowed` responses. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

### Management Content Security Policy

*Source batch: `4.3.4`.*

The management UI's default Content Security Policy removes the `unsafe-eval` and `unsafe-inline` source expressions. [#16916](https://github.com/rabbitmq/rabbitmq-server/pull/16916)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

The default management `Content-Security-Policy` in 4.3.7 adds `base-uri 'none'`. [#17615](https://github.com/rabbitmq/rabbitmq-server/pull/17615)

### Management CORS validation

*Source batch: `4.3.2`.*

The management plugin validates `Access-Control-Request-Headers` values on CORS preflight requests and rejects `Origin: *`. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Management Referrer-Policy

*Source batch: `4.2.9`.*

The management plugin now sends a configurable `Referrer-Policy` HTTP response header. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

*Source batch: `4.3.5-update-2`.*

To select the `no-referrer` policy, set `management.headers.referrer_policy = no-referrer` in `rabbitmq.conf`. [#16893](https://github.com/rabbitmq/rabbitmq-server/pull/16893)

### WebSocket Origin validation

*Source batch: `4.3.0`.*

Configure allowed WebSocket `Origin` header values with `web_mqtt.allow_origins` for Web MQTT or `web_stomp.allow_origins` for Web STOMP. [#16158](https://github.com/rabbitmq/rabbitmq-server/pull/16158)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

When allowed origins are restricted, `strict_origin_validation` rejects WebSocket upgrades that omit `Origin`. Set `allow_origins` to `same_origin` to require the header to match the origin of the upgrade request. [#16813](https://github.com/rabbitmq/rabbitmq-server/pull/16813)

```ini
web_mqtt.allow_origins = same_origin
web_mqtt.strict_origin_validation = true
web_stomp.allow_origins = same_origin
web_stomp.strict_origin_validation = true
```

## Listeners, buffers, resource limits, and startup settings

### Additional `aten` settings

*Source batch: `4.2.5`.*

`rabbitmq.conf` now exposes additional `aten` settings alongside the existing poll interval. [#15564](https://github.com/rabbitmq/rabbitmq-server/pull/15564)

### AMQP 0-9-1 pre-authentication frame limit

*Source batch: `4.1-guides`.*

The pre-authentication limit rises from 4096 to 8192 bytes, so clients that override `frame_max` must request at least 8192 bytes (the server default is 131072). For `amqplib`, use version 0.10.7 or later or explicitly set a compatible `frame_max`.

### AMQP 0-9-1 transaction publish limit

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

A channel can buffer up to 10,000 publishes in an open transaction by default. Set `channel_tx_message_max = 10000` in `rabbitmq.conf` to select the limit explicitly. Exceeding it raises a `precondition_failed` channel exception. [#17331](https://github.com/rabbitmq/rabbitmq-server/pull/17331)

### AMQP channel and connection limits

*Source batch: `4.3.1`.*

Use `max_channels` and `max_connections` in `rabbitmq.conf`. The old names `channel_max` and `connection_max` remain aliases, and the per-node connection cap now includes AMQP 1.0 alongside AMQP 0-9-1. [#16347](https://github.com/rabbitmq/rabbitmq-server/pull/16347) [#16300](https://github.com/rabbitmq/rabbitmq-server/pull/16300)

```ini
max_channels = 512
max_connections = 2000
```

### AMQP listeners on Unix domain sockets

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Use the `listeners.tcp.*` settings in `rabbitmq.conf` to bind an AMQP listener to a Unix domain socket. [#16963](https://github.com/rabbitmq/rabbitmq-server/pull/16963)

```ini
listeners.tcp.1 = unix:/var/run/rabbitmq/rabbitmq.sock:0
```

### AMQP TCP buffer auto-tuning

*Source batch: `4.1-guides`.*

The AMQP 0-9-1 and 1.0 listeners auto-tune their user-space TCP buffers and ignore `tcp_listen_options.buffer`. The `recbuf` and `sndbuf` options configure kernel socket buffers.

### Authenticated MQTT maximum packet size

*Source batch: `4.1-guides`.*

The default drops from 256 MiB to 16 MiB. Set `mqtt.max_packet_size_authenticated` to override it, up to `max_message_size`, which also defaults to 16 MiB.

```ini
mqtt.max_packet_size_authenticated = 8388608
```

### Client listener startup delay

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

To delay opening client connection listeners by 10 seconds during node boot, set `listeners.startup_delay = 10` in `rabbitmq.conf`. [#17289](https://github.com/rabbitmq/rabbitmq-server/pull/17289)

### Cluster-wide exchange limit

*Source batch: `4.1.4`.*

Set `cluster_exchange_limit` to the same value in `rabbitmq.conf` on every cluster node. The limit applies across the cluster and counts protocol-standard predeclared exchanges. [#14339](https://github.com/rabbitmq/rabbitmq-server/pull/14339)

```ini
cluster_exchange_limit = 200
```

### Default operator policy scope

*Source batch: `4.2.2`.*

Set `default_policies.operator.$id.apply_to` in `rabbitmq.conf` to control which objects a preconfigured operator policy applies to. For example, add this line to scope the `orders` operator policy to classic queues. [#14988](https://github.com/rabbitmq/rabbitmq-server/pull/14988)

```ini
default_policies.operator.orders.apply_to = classic_queues
```

### Disabling local random exchanges

*Source batch: `4.1.4`.*

When clients cannot satisfy the local random exchange type's locality requirements, disable the type in `rabbitmq.conf`. RabbitMQ rejects attempts to declare an exchange of that type. [#14363](https://github.com/rabbitmq/rabbitmq-server/pull/14363)

```ini
exchange_types.local_random.enabled = false
```

### Disabling queue types

*Source batch: `4.2.0`.*

Administrators can disable individual queue types. RabbitMQ rejects new queue or stream declarations of a disabled type. [#14624](https://github.com/rabbitmq/rabbitmq-server/pull/14624)

### Management and Prometheus listener connection limits

*Source batch: `4.3.1`.*

Use the `.tcp.max_connections` and `.ssl.max_connections` settings in `rabbitmq.conf` to cap concurrent HTTP and HTTPS connections separately for the management API and Prometheus endpoints. [#16407](https://github.com/rabbitmq/rabbitmq-server/pull/16407)

```ini
management.tcp.max_connections = 100
management.ssl.max_connections = 100
prometheus.tcp.max_connections = 20
prometheus.ssl.max_connections = 20
```

### MQTT and STOMP message expiration

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.1 caps message expiration at 10 years for MQTT and STOMP. [#18141](https://github.com/rabbitmq/rabbitmq-server/pull/18141)

### MQTT per-packet limits

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

MQTT defaults to at most 512 topic filters and 512 user properties per packet. Adjust the limits independently in `rabbitmq.conf`. [#18025](https://github.com/rabbitmq/rabbitmq-server/pull/18025)

```ini
mqtt.max_topic_filters_per_packet = 512
mqtt.max_user_properties_per_packet = 512
```

### MQTT retained message store limits

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Each virtual host's MQTT retained message store defaults to a maximum of 100,000 messages and 1 GiB in total. Set the limits in `rabbitmq.conf`. [#17189](https://github.com/rabbitmq/rabbitmq-server/pull/17189)

```ini
mqtt.retained_message_store.max_messages = 100000
mqtt.retained_message_store.max_size_bytes = 1073741824
```

### MQTT TCP listener options

*Source batch: `4.3.2`.*

The MQTT plugin now applies `mqtt.tcp_listen_options.*` settings from `rabbitmq.conf`. Existing settings in this namespace can take effect after upgrading. [#16529](https://github.com/rabbitmq/rabbitmq-server/pull/16529)

### Multiple HTTP listeners

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.0 supports multiple listeners for the management HTTP API and all HTTP-based protocols, including Web MQTT and Web STOMP. [#17365](https://github.com/rabbitmq/rabbitmq-server/pull/17365)

### Open-file soft limit

*Source batch: `4.1.4`.*

On Linux, macOS, and BSD, set `RABBITMQ_MAX_OPEN_FILES` for the `rabbitmq-server` startup script to raise its soft open-file limit within the operating system's hard limit. [Release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.1.4)

```sh
RABBITMQ_MAX_OPEN_FILES=65536 rabbitmq-server
```

### Per-user channel limit errors

*Source batch: `4.2.6`.*

When a client exceeds its per-user channel limit, the channel limit error now identifies that limit as the cause. [#15750](https://github.com/rabbitmq/rabbitmq-server/pull/15750)

### Policy and global runtime parameter size limits

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

In 4.4.1, policy and global runtime parameter names default to a 1 KiB limit. Policy definitions default to 64 KiB and global parameter values to 128 KiB. Override these limits in `rabbitmq.conf`. [#18221](https://github.com/rabbitmq/rabbitmq-server/pull/18221) [#18261](https://github.com/rabbitmq/rabbitmq-server/pull/18261)

```ini
policies.max_name_length = 1024
policies.max_definition_size = 65536
runtime_parameters.global.max_name_length = 1024
runtime_parameters.global.max_value_size = 131072
```

### Sharding plugin limit

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

In 4.4.1, the Sharding plugin limits each node to 4096 shards. [#17927](https://github.com/rabbitmq/rabbitmq-server/pull/17927)

### Shovel and Federation channels count toward the node limit

*Source batch: `4.3.2`.*

The per-node `channel_max_per_node` limit now includes channels opened over direct Erlang client connections by Shovel and Federation. [#16616](https://github.com/rabbitmq/rabbitmq-server/pull/16616) [#16618](https://github.com/rabbitmq/rabbitmq-server/pull/16618)

### Startup validation for credit flow

*Source batch: `4.1.0`.*

If `rabbit.credit_flow_default_credit` specifies an incompatible pair of values in `advanced.config`, the node fails to start.

### STOMP connection limit

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Set `stomp.max_connections = 500` in `rabbitmq.conf` to cap concurrent STOMP client connections at 500. [#16368](https://github.com/rabbitmq/rabbitmq-server/pull/16368)

### Stream and MQTT connection limits

*Source batch: `4.3.1`.*

Set `stream.max_connections` and `mqtt.max_connections` in `rabbitmq.conf` to cap concurrent client connections for each protocol. [#16341](https://github.com/rabbitmq/rabbitmq-server/pull/16341) [#16367](https://github.com/rabbitmq/rabbitmq-server/pull/16367)

```ini
stream.max_connections = 500
mqtt.max_connections = 1000
```

### Stream frame size before Open

*Source batch: `4.3.5-update-2`.*

Stream connections have a frame limit of 8192 bytes until `open` succeeds. Set `stream.initial_frame_max = 8192` in `rabbitmq.conf` to select that limit explicitly. [#17053](https://github.com/rabbitmq/rabbitmq-server/pull/17053)

### Stream publisher and subscription limits

*Source batch: `4.3.5-update-2`.*

RabbitMQ rejects attempts to add more than 256 publishers or more than 256 subscriptions to a single Stream protocol connection. [#17123](https://github.com/rabbitmq/rabbitmq-server/pull/17123)

### Stream sub-entry batch size

*Source batch: `4.3.5-update-2`.*

The broker caps a published sub-entry batch's declared uncompressed size at 64 MiB by default. To set the cap explicitly, use `stream.max_uncompressed_sub_entry_batch_size = 67108864` in `rabbitmq.conf` and match it in publishing clients, such as with the Java client's `maxUncompressedSubEntryBatchSize`. [#17103](https://github.com/rabbitmq/rabbitmq-server/pull/17103)

### Super stream partition limit

*Source batch: `4.2.9`.*

Super streams are limited to 1,000 partitions by default. Raise the limit with `stream.max_super_stream_partitions` in `rabbitmq.conf`. [#16689](https://github.com/rabbitmq/rabbitmq-server/pull/16689) [#16706](https://github.com/rabbitmq/rabbitmq-server/pull/16706)

```ini
stream.max_super_stream_partitions = 2000
```
