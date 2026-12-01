# Apollo Router Migration, Configuration, and Security

## Configuration migration and validation

### Configuration upgrade and schema commands — router-v2-migration

Router 2 no longer applies major-version configuration migrations at startup. Preview and write the upgrade explicitly, and replace the old `--schema` flag with `router config schema`.

```bash
router config upgrade --diff router.yaml
router config upgrade router.yaml > router.next.yaml
mv router.next.yaml router.yaml
router config schema
```

### Automatic minor-version configuration migrations — 2.2.0

The Router now applies YAML configuration migrations automatically within the same major version. Use `router config upgrade` to write the migrated configuration ahead of the next major upgrade.

### Configuration validation — 2.1.0

Validate a configuration file without starting the Router by passing the file as a positional argument.

```sh
router config validate router.yaml
```

### Supergraph endpoint parameters and wildcards — router-v2-migration

In `supergraph.path`, write `{name}` for named parameters and `{*name}` for wildcards. For example, migrate `/api/:tenant/*` to the following.

```yaml
supergraph:
  path: /api/{tenant}/{*rest}
```

### Trailing slashes on the supergraph endpoint — 2.14.0

The Router strips trailing slashes from both `supergraph.path` and the incoming request path when matching the endpoint. Either `/graphql` or `/graphql/` in configuration accepts requests to both forms.

### Disabling the health-check endpoint — 2.3.0

Disabling the health check now prevents the Router from creating its HTTP endpoint.

### MCP default port — 2.8.0

The MCP server now defaults to port `8000`. Update clients or deployment settings that relied on the previous default of `5000`.

### Variable deduplication configuration — 2.16.0

Remove `traffic_shaping.deduplicate_variables` from Router YAML. Variable deduplication is always enabled and setting the deprecated key emits a startup warning.

### Local manifest key deprecation — 2.16.0

Rename `persisted_queries.experimental_local_manifests` to `persisted_queries.local_manifests`. Router 2.x still migrates the old key and warns at startup, and 3.x removes it.

### Hosted Router retirement — 2.16.0

The hosted serverless and dedicated Router services have been retired.

## CORS and CSRF

### CORS validation at startup — 2.0.0

Invalid CORS values such as a malformed regular expression or an unknown entry in `allow_methods` now prevent the Router from starting.

### Per-origin CORS policies — 2.5.0

Use `cors.policies` to configure CORS rules per origin. Match literal origins with `origins`, regular expressions with `match_origins`, and set `origins: ["*"]` for a fallback policy.

```yaml
cors:
  policies:
    - origins: ["https://app.example.com"]
    - match_origins: ['^https://(dev|staging)\.example\.com$']
      allow_credentials: true
      allow_headers: ["content-type", "authorization"]
    - origins: ["*"]
      allow_credentials: false
      allow_headers: ["content-type"]
```

### Private Network Access for CORS — 2.9.0

Enable Private Network Access on a `cors.policies` entry with `private_network_access`. The `access_id` and `access_name` fields are optional.

```yaml
cors:
  policies:
    - origins: ["https://app.example.com"]
      private_network_access:
        access_id: "01:23:45:67:89:0A"
        access_name: "Example device"
```

### Empty Content-Type response — router-v2-migration

An empty `Content-Type` header now triggers CSRF validation earlier and returns HTTP 400 where v1 returned 415. Clients can send `Content-Type: application/json` or supply `x-apollo-operation-name` or `apollo-require-preflight` as appropriate.

## JWT validation and authentication

### JWT failure handling — 2.1.0

Set `authentication.router.jwt.on_error` to `Continue` to let requests proceed without JWT claims after a JWT error. The default `Error` returns the failure to the client. Whenever JWT processing runs, the Router records the result in `apollo::authentication::jwt_status`.

Starting in 2.1.3, malformed JWT header errors identify the header and the missing prefix or token without exposing the header value.

### Multiple JWT issuers per JWKS — 2.2.0

A JWKS entry now accepts an `issuers` list. The automatic configuration migration turns an existing `issuer` value into a one-element list.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          issuers:
            - https://issuer-one.example.com
            - https://issuer-two.example.com
```

### JWT issuer requirement (2.16.1) — 2.16.0

When a JWKS entry specifies an `issuers` allowlist, the Router requires a matching, non-null `iss` claim.

### JWT audience validation — 2.4.0

Set the optional `audiences` list on a JWKS entry to require the JWT's `aud` claim to match at least one listed value. With the default JWT error policy, an audience mismatch rejects the request.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          audiences:
            - https://api.example.com
            - https://partner-api.example.com
```

### JWT audience arrays and claim types — 2.11.0

A present `aud` claim must be a string or an array of strings, and a present `iss` claim must be a string or `null`. For an array of audiences, any element matching the JWKS entry's configured `audiences` list satisfies the audience check.

### JWTs with no expiration claim — 2.14.0

Set `allow_missing_exp: true` on a JWKS entry to accept otherwise valid tokens that omit `exp`. The Router still checks the expiration of tokens carrying `exp`.

```yaml
authentication:
  router:
    jwt:
      jwks:
        - url: https://auth.example.com/.well-known/jwks.json
          allow_missing_exp: true
```

### JWKS entries with shared signing keys — 2.14.0

If a JWKS entry verifies a token's signature but its configured issuer or audience fails to match, the Router continues validation against the other matching JWKS candidates. This supports configurations where issuers or policies share signing keys.

### JWKS key-ID matching (2.16.1) — 2.16.0

When a JWT's `kid` matches one or more JWKS entries, the Router validates only those entries. It still tries all entries with that `kid`, including entries that share signing material but impose different issuer or audience constraints.

### JWT authentication failure log level — 2.3.0

JWT authentication failures are logged at `info` again.

### Subgraph SigV4 request scope — 2.15.0

An `aws_sig_v4` entry under `authentication.subgraph.subgraphs` now signs only HTTP requests to that configured subgraph, preventing its credentials from overwriting authorization on other requests in the operation.

## Authorization and schema security

### Authorization on federated operation roots — 2.15.0

Applying `@authenticated`, `@requiresScopes`, or `@policy` to a root operation type in one subgraph applies that directive to every field on the merged supergraph root, including fields from other subgraphs. Apply directives to individual root fields to scope their effect.

### Fully unauthorized requests return null data — 2.13.0

When all requested fields are unauthorized, the Router returns `data: null` and honors `errors.response` (`errors`, `extensions`, or `disabled`) and `errors.log`.

### Warning-state license restrictions — 2.11.0

The Router enforces feature entitlements even when the license is in a warning state. Deployments using restricted features return an error.

### Query resource exhaustion — 2.1.0

Upgrade to 2.1.1 or later for the query resource-exhaustion fixes. On affected releases, the documented mitigation is to set `persisted_queries.enabled`, `persisted_queries.safelist.enabled`, and `persisted_queries.safelist.require_id` all to `true`.

### Query validation error redaction — 2.12.0

Enable `supergraph.redact_query_validation_errors` to replace all query validation errors in the client response with a single `invalid query` error whose `extensions.code` is `UNKNOWN_ERROR`.

```yaml
supergraph:
  redact_query_validation_errors: true
```

### Required supergraph link specifications — 2.4.0

The native query planner now rejects supergraph schemas with an unknown `@link` specification when its `for` argument is `EXECUTION` or `SECURITY`.

## Introspection, variables, and schema validation

### Introspection depth limit and validation rule — router-v2-migration, router-v2-migration-update-2

(router-v2-migration) With schema introspection enabled, the Router rejects introspection queries that nest list fields beyond its depth limit. The override `limits.introspection_max_depth: false` disables the limit.

(router-v2-migration-update-2) To predict which introspection queries the Router rejects for list nesting, use the same criteria as GraphQL.js’s `MaxIntrospectionDepthRule`.

### Variables in introspection queries — 2.12.0

The Router now passes variables to introspection queries, so variable-driven `@include` and `@skip` work during introspection.

### Strict input-object variable validation — 2.12.0

The Router validates fields inside input-object variables against their declared types by default, rejecting undeclared fields. Set `supergraph.strict_variable_validation` to `measure` to disable enforcement.

```yaml
supergraph:
  strict_variable_validation: measure
```

### API-schema variable coercion (2.16.1) — 2.16.0

Input-object and enum variables are validated against the client-facing API schema, so they reject `@inaccessible` fields and enum values. For an unknown input field, `VALIDATION_INVALID_TYPE_VARIABLE` now reports the type name alone.

### Schema and operation defaults (2.16.1) — 2.16.0

Defaults now reject null for non-null types, unknown input-object fields, and invalid enum values, and the Router no longer auto-expands default values. Only operations get non-list-to-list coercion for defaults, and schema validation rejects `@deprecated` on required arguments and required input fields.

### Unique defer labels (2.16.1) — 2.16.0

The Router rejects operations that reuse an explicit `@defer` label within the same operation.

### Subscription root directives — 2.2.0

Starting in 2.2.1, the Router rejects `@skip` and `@include` on subscription root fields during validation.

## Headers, masking, and metadata validation

### Header insertion paths — router-v2-migration

Start body selectors in header insertion rules with the JSONPath root `$`.

```yaml
headers:
  all:
    request:
      - insert:
          name: from_app_name
          path: $.extensions.metadata[0].app_name
```

### Sensitive header masking — 2.16.0

The Router masks header values as `***MASKED***` by default in logs, telemetry, coprocessor debug logs, and hosted trace reports, matching built-in names such as `authorization`, `cookie`, `set-cookie`, and `x-api-key` case-insensitively. Configure request and response masking independently under `headers.all` or `headers.subgraphs.<name>` with `enabled` and additive `sensitive_headers` lists, or set `replace_defaults: true` to replace the built-in list for that block.

```yaml
headers:
  all:
    request:
      masking:
        sensitive_headers: [x-custom-secret]
  subgraphs:
    products:
      response:
        masking:
          sensitive_headers: [x-internal-trace-id]
```

Connectors inherit their parent subgraph's rules, and the shared `http_client` layer uses the global rules. A subgraph that enables masking still gets the built-in list when global masking is disabled, and any values copied into a coprocessor body or context remain visible in its debug logs.

### Client library metadata validation — 2.13.0

The Router validates client library names and versions for client awareness and telemetry and rejects invalid values from both HTTP headers and operation extensions.

## Deployment, installation, and Helm

### Release download proxy — 2.1.0

The release installer accepts a remote proxy mirror for deployments without direct access to release downloads. [Installer change](https://github.com/apollographql/router/pull/6667)

### Linux binary compatibility — 2.2.0

The prebuilt Linux binaries for 2.2.1 require glibc 2.28 or newer, restoring support for distributions with older glibc releases.

### Docker image on Cloud Run — 2.2.0

The standard Router Docker image now starts on Cloud Run with its bundled entrypoint.

### Bookworm builders for DIY Docker images — 2.10.0

The DIY Dockerfile pins the Rust builder to Bookworm to match the runtime's glibc. For custom builds that also run on Bookworm, use a matching builder tag such as `rust:1.91.1-slim-bookworm`.

### Helm Deployment annotations — 2.7.0

Set `deploymentAnnotations` at the top level of the Helm values to annotate the Kubernetes Deployment. `podAnnotations` applies to the Pods.

```yaml
deploymentAnnotations:
  example.com/owner: platform
```

### Helm ServiceMonitor names — 2.13.0

The chart now names its `ServiceMonitor` with `router.fullname`, so a release named `my-release` can produce `my-release-router`. The resource also honors `nameOverride` and `fullnameOverride`.

### Zero-valued Helm disruption budgets — 2.14.0

The Helm chart renders `podDisruptionBudget.minAvailable: 0` and `podDisruptionBudget.maxUnavailable: 0` when explicitly set. If both fields are set, the chart renders `maxUnavailable`.
