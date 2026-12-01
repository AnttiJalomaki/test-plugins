# CEL Libraries and Service Authorization

## Extended CEL libraries

(1.14.0)

- Read Kubernetes objects with `resource.Get("v1", "configmaps", "default", "my-config")` or `resource.List("apps/v1", "deployments", "default").items`.
- Call external APIs with `http.Send("GET", "https://api.example.com/data", {}).body` or `http.Post("https://audit.api/log", {"kind": object.kind}, {"Content-Type": "application/json"})`.
- Parse admission service account identities with `parseServiceAccount(request.userInfo.username)`.
- Read cached `GlobalContextEntry` data with `globalcontext.Get("allowed-registries", "").registries`.
- Parse image references with `image("nginx:latest").registry` or test for a digest with `image("ghcr.io/company/app:v1.2.3").containsDigest()`.
- Inspect OCI registry metadata with `imagedata.Get("nginx:1.21").config.architecture` or `imagedata.Get("my-image:latest").manifest.layers`.

## CEL utility functions

(1.17.0)

- Hash values with `md5('example')`, `sha1('example')`, or `sha256('example')`.
- Round to a given precision with `math.round(3.14159, 2)`.
- Decode a PEM certificate for inspection with `x509.decode(pem)`.
- Generate a random string with `random()` or supply a regex pattern such as `random('[a-z]{8}')`.
- Merge two object lists into a map with `listObjToMap(list1, list2, 'name', 'value')`, using `name` and `value` as the key and value fields.
- Parse structured strings, including metadata embedded in attestations, with `json.unmarshal('{"enabled":true}').enabled` or `yaml.parse('enabled: true').enabled`.
- Read the current time with `time.now()`, truncate it with `time.truncate(time.now(), duration('1h'))`, or convert a timestamp to a cron expression with `time.toCron(timestamp)`.

## Gzip CEL library

(1.18.0)

Policy expressions can use the gzip CEL library to work with gzip-compressed data.

## Kyverno CEL libraries in policy match conditions

(1.16.0)

Use Kyverno CEL libraries such as `resource` in a policy's `spec.matchConditions` to control when it runs. For admission requests, Kyverno evaluates these expressions after the request reaches its webhook.

## Global context access in namespaced policies

(2026-09-kyverno-kyverno-release-notes)

Namespaced policies can no longer read global context entries. Review policies that depend on those entries before upgrading.

## CEL projections for global context

(2026-11-kyverno-kyverno-release-notes)

`GlobalContextEntry` projections accept CEL expressions. The `jmesPath` projection field is deprecated, and Kyverno records its use.

## HTTP destinations, blocklists, and scoped tokens

(1.18.0)

HTTP calls from namespaced policies are disabled by default and require explicit opt-in through configuration flags. Loopback and metadata service addresses are blocked by default, and destination allowlists and blocklists are configurable for both cluster-scoped and namespaced policies.

(2026-09-kyverno-kyverno-release-notes)

The HTTP destination blocklist now also applies to legacy policy context calls made through `apiCall.service`.

(1.18.0)

Outbound HTTP CEL calls now carry a dedicated scoped token to prevent receiving services from impersonating controllers.

## Kubernetes API call paths

(2026-10-kyverno-kyverno-release-notes)

Kyverno now validates Kubernetes API paths and canonicalizes `apiCall` paths.

## Policy evaluation limits

(2026-10-kyverno-kyverno-release-notes)

Kyverno now caps CEL expression evaluation cost and bounds wildcard matching and variable substitution. Policies that exceed the new limits can fail evaluation.

## Service request authorization

(1.16.0)

The Kyverno Authz Server evaluates policies to return allow or deny decisions for Envoy's External Authorization filter. It can also run as a standalone authorization server for HTTP services.

## Go SDK for service authorization

(1.16.0)

Use the Kyverno SDK in Go middleware, gateways, or sidecars to load and compile policies and evaluate service requests. The SDK returns structured authorization results and supports optional metrics and hooks.

## Go API and SDK repositories

(1.17.0)

The CEL policy API types and the Go SDK now have dedicated repositories. [kyverno/api](https://github.com/kyverno/api) · [kyverno/sdk](https://github.com/kyverno/sdk)
