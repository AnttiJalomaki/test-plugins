# CEL and Policy Exceptions

## CEL libraries and evaluation

### Extended CEL libraries (1.14.0)

- Read Kubernetes objects with `resource.Get("v1", "configmaps", "default", "my-config")` or `resource.List("apps/v1", "deployments", "default").items`.
- Call external APIs with `http.Send("GET", "https://api.example.com/data", {}).body` or `http.Post("https://audit.api/log", {"kind": object.kind}, {"Content-Type": "application/json"})`.
- Parse admission service account identities with `parseServiceAccount(request.userInfo.username)`.
- Read cached `GlobalContextEntry` data with `globalcontext.Get("allowed-registries", "").registries`.
- Parse image references with `image("nginx:latest").registry` or test for a digest with `image("ghcr.io/company/app:v1.2.3").containsDigest()`.
- Inspect OCI registry metadata with `imagedata.Get("nginx:1.21").config.architecture` or `imagedata.Get("my-image:latest").manifest.layers`.

### CEL utility functions (1.17.0)

- Hash values with `md5('example')`, `sha1('example')`, or `sha256('example')`.
- Round to a given precision with `math.round(3.14159, 2)`.
- Decode a PEM certificate for inspection with `x509.decode(pem)`.
- Generate a random string with `random()` or supply a regex pattern such as `random('[a-z]{8}')`.
- Merge two object lists into a map with `listObjToMap(list1, list2, 'name', 'value')`, using `name` and `value` as the key and value fields.
- Parse structured strings, including metadata embedded in attestations, with `json.unmarshal('{"enabled":true}').enabled` or `yaml.parse('enabled: true').enabled`.
- Read the current time with `time.now()`, truncate it with `time.truncate(time.now(), duration('1h'))`, or convert a timestamp to a cron expression with `time.toCron(timestamp)`.

### Gzip CEL library (1.18.0)

Policy expressions can use the gzip CEL library to work with gzip-compressed data.

### Kyverno CEL libraries in policy match conditions (1.16.0)

Use Kyverno CEL libraries such as `resource` in a policy's `spec.matchConditions` to control when it runs. For admission requests, Kyverno evaluates these expressions after the request reaches its webhook.

### Policy evaluation limits (2026-10-kyverno-kyverno-release-notes)

Kyverno now caps CEL expression evaluation cost and bounds wildcard matching and variable substitution. Policies that exceed the new limits can fail evaluation.

## Global context access and projections

### Global context access in namespaced policies (2026-09-kyverno-kyverno-release-notes)

Namespaced policies can no longer read global context entries. Review policies that depend on those entries before upgrading.

### CEL projections for global context (2026-11-kyverno-kyverno-release-notes)

`GlobalContextEntry` projections accept CEL expressions. The `jmesPath` projection field is deprecated, and Kyverno records its use.

## Exception selection, allowed values, and reporting

### CEL `PolicyException` (1.14.0)

Use `policies.kyverno.io/v1alpha1` `PolicyException` to exempt resources from a `ValidatingPolicy` or `ImageValidatingPolicy`. Identify the policy by `kind` and `name` in `spec.policyRefs` and scope the exception with CEL in `spec.matchConditions`.

```yaml
apiVersion: policies.kyverno.io/v1alpha1
kind: PolicyException
metadata:
  name: exempt-approved-pod
spec:
  policyRefs:
    - kind: ImageValidatingPolicy
      name: verify-ghcr-images
  matchConditions:
    - name: pod-name
      expression: "object.metadata.name == 'approved-pod'"
```

### Image-specific policy exceptions (1.16.0)

Provide image references or patterns in `PolicyException.spec.images`. A `ValidatingPolicy` can use `exceptions.allowedImages` to exempt individual images from a check for an explicit `:latest` tag.

```yaml
spec:
  images:
    - ghcr.io/example/worker:latest
```

```yaml
spec:
  validations:
    - expression: >-
        object.spec.containers.all(c,
          !c.image.endsWith(':latest') ||
          string(c.image) in exceptions.allowedImages)
      message: An explicit latest tag requires an image exception
```

### Policy exceptions for specific values (1.16.0)

A matching `PolicyException` supplies `spec.allowedValues` to the policy as `exceptions.allowedValues`. This Pod validation allows the container name `app` and any additional names from the exception.

```yaml
spec:
  allowedValues: [metrics-sidecar]
```

```yaml
spec:
  validations:
    - expression: >-
        object.spec.containers.all(c,
          c.name == 'app' || c.name in exceptions.allowedValues)
      message: Container name is outside the allowlist
```

### Policy exception report status (1.16.0)

A matching exception defaults to `skip` in policy reports. Set `spec.reportResult` on the `PolicyException` to report it as a pass.

```yaml
spec:
  reportResult: pass
```

### CEL validation for policy exceptions (2026-09-kyverno-kyverno-release-notes)

Kyverno now validates CEL expressions in `PolicyException.spec.matchConditions`.

### Exception namespace enforcement for CEL policies (2026-10-kyverno-kyverno-release-notes)

The admission webhook now applies the configured `exceptionNamespace` restriction to CEL `PolicyException` resources. Keep exceptions in the configured namespace when that restriction is set.

### Exceptions in generated admission policies (2026-10-kyverno-kyverno-release-notes)

Generated Kubernetes `ValidatingAdmissionPolicy` resources now honor the same `PolicyException` eligibility checks as Kyverno's runtime.

### Compensating controls in policy exceptions (2026-11-kyverno-kyverno-release-notes)

A CEL `PolicyException` can specify compensating controls for the resources it exempts.

### Kubernetes resource lookups in exceptions (2026-11-kyverno-kyverno-release-notes)

CEL expressions in `PolicyException` can use the `resource` library to look up Kubernetes objects when deciding whether the exception applies.

### Exceptions on autogenerated rules (2026-11-kyverno-kyverno-release-notes)

Pod-controller autogeneration rewrites Pod field paths in `PolicyException` match conditions so the exception can match the embedded Pod template. Conditions targeting controller metadata keep their original paths.

## Service authorization and Go integration

### Service request authorization (1.16.0)

The Kyverno Authz Server evaluates policies to return allow or deny decisions for Envoy's External Authorization filter. It can also run as a standalone authorization server for HTTP services.

### Go SDK for service authorization (1.16.0)

Use the Kyverno SDK in Go middleware, gateways, or sidecars to load and compile policies and evaluate service requests. The SDK returns structured authorization results and supports optional metrics and hooks.

### Go API and SDK repositories (1.17.0)

The CEL policy API types and the Go SDK now have dedicated repositories. [kyverno/api](https://github.com/kyverno/api) · [kyverno/sdk](https://github.com/kyverno/sdk)
