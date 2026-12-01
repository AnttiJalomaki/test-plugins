# Security, Identity, and Admission

## Pod security, SELinux, and node authorization

### Strict supplemental groups and runtime support

*Attribution: 1.33-guide.*

The `SupplementalGroupsPolicy` beta is enabled by default. Set Pod `spec.securityContext.supplementalGroupsPolicy: Strict` to use explicitly assigned groups, while the default `Merge` includes group memberships from the image's `/etc/group`.

*Attribution: 1.35-guide.*

The stable `Strict` policy requires runtime support such as containerd 2.0+ or CRI-O 1.31+, reported in `Node.status.features.supplementalGroupsPolicy`. Read `status.containerStatuses[].user.linux` for the first process's initial UID, GID, and supplemental groups, which a sufficiently privileged process can later change.

### Pod Security restricts probe and hook hosts

*Attribution: 1.34-guide.*

Leave `host` unset in network probes and lifecycle handlers to meet the v1.34 Restricted standard. The kubelet then targets the Pod IP.

### SELinux volume labels and upgrade preparation

*Attribution: 1.36.*

Stable mount-time SELinux labeling applies to eligible volumes beyond `ReadWriteOncePod`, including CSI volumes whose `CSIDriver.spec.seLinuxMount` is `true`. When Pods on the same node share a volume and require different SELinux labels, use this Pod spec setting to opt back into recursive relabeling.

```yaml
spec:
  securityContext:
    seLinuxChangePolicy: Recursive
```

*Attribution: 2026-08-kubernetes-release-notes-1.*

`SELinuxMount` is stable and enabled by default in v1.37. Before upgrading an SELinux-enabled cluster, identify and fix affected workloads or opt out while still on v1.36. [SELinux upgrade guidance](https://kubernetes.io/blog/2026/04/22/breaking-changes-in-selinux-volume-labeling/)

*Attribution: 1.35.0.*

The SELinux warning controller in v1.35.1 stops emitting events for completed Pods.

### AppArmor profile consumers

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Read the AppArmor profile from the Pod or container `securityContext.appArmorProfile`. Kubernetes no longer copies those profiles into `container.apparmor.security.beta.kubernetes.io/` annotations.

### Node owner references are protected by admission

*Attribution: 1.33.0.*

Starting with kube-apiserver v1.33.4, NodeRestriction rejects changes a node identity makes to `metadata.ownerReferences` on its own Node object. Upgrade API servers on v1.33.0 through v1.33.3 for the CVE-2025-5187 fix.

### Selector-aware authorization

*Attribution: 1.34-guide.*

The node authorizer and authorization webhooks can evaluate field and label selectors on list, watch, and delete-collection requests. If your policy requires listing only Pods on a specific node, the client must supply the required selector, such as `--field-selector=spec.nodeName=worker-1` for `kubectl get pods`.

### Fine-grained kubelet authorization

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The beta `KubeletFineGrainedAuthz` gate is enabled by default. Kubelet API requests are subject to endpoint-specific authorization checks.

### Kubelet reloads its client CA list

*Attribution: changelog-1.36-part-001.*

With the default-enabled `ReloadKubeletClientCAFile` gate, replacing the file configured by `--client-ca-file` updates the certificate authorities that the running kubelet advertises to TLS clients.

## Authentication, ServiceAccount identity, and impersonation

### External ServiceAccount signers

*Attribution: 1.34-guide.*

The API server's support for the `ExternalJWTSigner` gRPC service is enabled by default. Configure an external signer to integrate ServiceAccount token signing with a separate key-management system.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Kube-apiserver accepts `--service-account-max-token-expiration` together with `--service-account-signing-endpoint`. Keep the configured expiration at or below the external signer's maximum.

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Set `--service-account-signing-endpoint=/run/token-signer.sock` to use a filesystem Unix socket, or `--service-account-signing-endpoint=@token-signer` to use a socket in the abstract Unix socket namespace.

### User UIDs in client certificates

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

Kubernetes reads the authenticated user UID from the X.509 subject RDN with OID `1.3.6.1.4.1.57683.2`, which must occur at most once and contain a string. Set `AllowParsingUserUIDFromCertAuth=false` to disable this behavior in v1.33.

### User UIDs in aggregated API requests

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

With beta `RemoteRequestHeaderUID` enabled by default, kube-apiserver sends the authenticated UID to aggregated API servers in `X-Remote-Uid`. A server accepting the UID from its trusted request-header proxy must explicitly configure `--requestheader-uid-headers=X-Remote-Uid`.

### ServiceAccount token audiences requested by kubelets

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

With `ServiceAccountNodeAudienceRestriction` enabled by default, NodeRestriction checks the audience requested by a kubelet against the Pod's volume configuration.

### Node-bound ServiceAccount tokens

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The API server locks the stable `ServiceAccountTokenNodeBinding` gate to enabled. Token requests can bind a ServiceAccount token to a Node.

### ServiceAccount UID checks on token requests

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

The default-enabled beta `TokenRequestServiceAccountUIDValidation` gate makes kube-apiserver reject a TokenRequest whose supplied UID differs from the ServiceAccount's UID. The kubelet token cache also distinguishes ServiceAccounts that are recreated under the same name.

### Egress selectors for JWT issuers

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Use `apiserver.config.k8s.io/v1` for the `AuthenticationConfiguration` passed to `--authentication-config`. With the default-enabled `StructuredAuthenticationConfigurationEgressSelector` gate, set `egressSelectorType: controlplane` or `egressSelectorType: cluster` under the relevant `jwt[].issuer` to route that issuer's traffic.

### Structured authentication CEL lookups

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Use bracket indexing for claim and user-data keys that require escaping. For optional lookups, use expressions such as `claims[?"kubernetes.io"]` or `user.extra[?"domain.io/foo"]`.

### Authorization webhook caching

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

Under the authorizer's `webhook` configuration, set `cacheAuthorizedRequests: false` to disable caching of allow decisions or `cacheUnauthorizedRequests: false` to disable caching of deny decisions.

### Constrained impersonation

*Attribution: 1.35-guide.*

With `ConstrainedImpersonation` enabled, use verbs of the form `impersonate-on:<mode>:<verb>` to authorize the original caller to perform specific actions while impersonating another identity.

*Attribution: 1.36.*

With `ConstrainedImpersonation` enabled, the API server first checks whether the original caller may impersonate the target identity and perform the requested action on its behalf. Existing impersonation rules serve as a fallback.

### Overlapping API server client CAs

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

When `--requestheader-client-ca-file` and `--client-ca-file` contain overlapping certificates, kube-apiserver requires `--requestheader-allowed-names`. List the certificate names of the trusted authenticating proxies.

### RBAC for WebSocket Pod streaming

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Before upgrading, add `create` on `pods/exec`, `pods/attach`, and `pods/portforward` to the custom Roles or ClusterRoles that grant those operations. The default-enabled `AuthorizePodWebsocketUpgradeCreatePermission` gate enforces the `create` check for WebSocket requests as well as SPDY.

### Removed API server cloud flags

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Remove `--cloud-provider` and `--cloud-config` from kube-apiserver arguments. Remove the retired `DisableCloudProviders` and `DisableKubeletCloudCredentialProviders` gates from component configuration.

### Egress selector TLS server name

*Attribution: changelog-1.36-part-001.*

Set `tlsServerName` in the `TLSConfig` of an `EgressSelectorConfiguration` when the proxy address differs from the name that kube-apiserver should verify in the proxy's certificate.

## Pod certificates and trust bundles

### Pod certificates, signer input, and admission

*Attribution: 1.34-guide.*

The kubelet can use `PodCertificateRequest` resources to obtain and manage X.509 certificates for a Pod's mutual TLS authentication.

*Attribution: 1.35-guide.*

The kubelet generates the private key and writes a rotating credential bundle to the Pod filesystem. The API server enforces node isolation for `PodCertificateRequest` admission, including requests handled by third-party signers.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

Enable the `v1beta1` certificates API and the default-off `PodCertificateRequest` gate to use beta Pod certificates. `PodCertificateProjection.userAnnotations` reaches the signer as `PodCertificateRequest.spec.unverifiedUserAnnotations`.

*Attribution: 1.36.0.*

Use `spec.stubPKCS10Request` on a `PodCertificateRequest` to supply a PKCS#10 request to a signer. The beta API deprecates `spec.pkixPublicKey` and `spec.proofOfPossession` in its favor.

*Attribution: 2026-08-kubernetes-release-notes-1.*

Update clients using PodCertificateRequest to the stable `certificates.k8s.io/v1` API, enabled by default, and use `spec.stubPKCS10Request` in place of `spec.pkixPublicKey` and `spec.proofOfPossession`. `NodeRestriction` permits a node to request a signer named in the Pod's `podCertificate` projection or one authorized by a `request-podcertificate-signer` check on the signer name.

### ClusterTrustBundle projection enablement

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

ClusterTrustBundle projection needs the `v1beta1` API to be available and the `ClusterTrustBundleProjection` gate enabled. Restart kubelets that started before the API became available.

*Attribution: 2026-08-kubernetes-release-notes-1.*

`ClusterTrustBundle` and `ClusterTrustBundleProjection` are stable and enabled by default, so bundle projections no longer require explicit feature-gate enablement.

## Mutating admission policies and webhooks

### Mutating admission policies (beta, opt-in)

*Attribution: 1.34-guide.*

Enable the `MutatingAdmissionPolicy` feature gate and set `--runtime-config=admissionregistration.k8s.io/v1beta1=true` on kube-apiserver. A policy needs a nonempty `spec.mutations` list and a matching binding. This pair adds a label to a newly created Pod named `policy-demo`.

```yaml
apiVersion: admissionregistration.k8s.io/v1beta1
kind: MutatingAdmissionPolicy
metadata:
  name: label-demo-pods.example.com
spec:
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE"]
      resources: ["pods"]
  matchConditions:
  - name: demo-pod
    expression: 'object.metadata.name == "policy-demo"'
  failurePolicy: Fail
  reinvocationPolicy: IfNeeded
  mutations:
  - patchType: ApplyConfiguration
    applyConfiguration:
      expression: 'Object{metadata: Object.metadata{labels: {"example.com/managed": "true"}}}'
---
apiVersion: admissionregistration.k8s.io/v1beta1
kind: MutatingAdmissionPolicyBinding
metadata:
  name: label-demo-pods.example.com
spec:
  policyName: label-demo-pods.example.com
```

### Mutating policy patch types

*Attribution: 1.34-guide.*

`ApplyConfiguration` uses the server-side apply merge strategy and rejects changes to atomic structs, maps, and lists. To apply a JSON Patch, return a list of `JSONPatch` values from `jsonPatch.expression`. Use `jsonpatch.escapeKey()` for any JSON Pointer key segment containing `/` or `~`.

```yaml
- patchType: JSONPatch
  jsonPatch:
    expression: '[JSONPatch{op: "add", path: "/spec/terminationGracePeriodSeconds", value: 60}]'
```

### Mutating policy parameters and CEL context

*Attribution: 1.34-guide.*

Set the policy's `spec.paramKind` and the binding's `spec.paramRef` to expose a built-in or custom resource as `params`. CEL can also use `request`, `namespaceObject`, `variables`, and `authorizer.requestResource`. Accessible root object metadata consists of `name`, `generateName`, and `labels`.

### Resources exempt from mutating admission policies

*Attribution: 1.34-guide.*

The exemptions cover mutating and validating admission policies and their bindings, `TokenReview`, `LocalSubjectAccessReview`, `SelfSubjectAccessReview`, and `SelfSubjectReview`.

### Stable mutating admission policy API

*Attribution: 1.36.*

Use `apiVersion: admissionregistration.k8s.io/v1` for `MutatingAdmissionPolicy` and `MutatingAdmissionPolicyBinding`. The stable API is served by default.

### Mutating admission policy storage migrations

*Attribution: kubernetes-1.34.0-changelog-1.34-part-001.*

The v1.34 API server still stores mutating admission policies in the alpha version when the beta API is enabled. Run a storage migration once a newer storage version is available so the objects can be read after alpha storage support is removed.

*Attribution: kubernetes-1.35.0-changelog-1.35-part-001.*

V1.35 stores `MutatingAdmissionPolicy` objects as `v1beta1`. Migrate objects written by older API servers to rewrite their stored representations.

*Attribution: 2026-08-kubernetes-release-notes-2.*

Kube-apiserver now stores `MutatingAdmissionPolicy` and `MutatingAdmissionPolicyBinding` objects in etcd as `admissionregistration.k8s.io/v1`.

### Admission policies in new namespaces

*Attribution: 1.34.0.*

Kube-apiserver v1.34.3 fixes spurious `namespace not found` errors when a `ValidatingAdmissionPolicy` or `MutatingAdmissionPolicy` intercepts a request for an object in a newly created namespace.

### Removed webhook admission configuration version

*Attribution: changelog-1.36-part-001.*

Convert `v1alpha1` `WebhookAdmissionConfiguration` files to `apiserver.config.k8s.io/v1` before upgrading. The API server no longer accepts the alpha version.

### Mutating webhook patch failures

> **Prerelease (`kubernetes-1.34.0-changelog-1.34-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.34.0-changelog-1.34-part-002.*

Kube-apiserver applies the webhook's `failurePolicy` when it cannot decode a returned patch. With `failurePolicy: Ignore`, the request can proceed and the failure counts toward `webhook_fail_open_count`.

### Admission webhooks can use scoped ServiceAccount tokens

*Attribution: 2026-08-kubernetes-release-notes-1.*

Enable the alpha `APIServerWebhookAuthenticationToken` gate to let the API server authenticate to admission webhooks using ServiceAccount tokens bound to webhook configurations with attestations.

### Admission webhook endpoint balancing

*Attribution: 2026-08-kubernetes-release-notes-1.*

With `--enable-aggregator-routing=true`, kube-apiserver distributes requests across admission webhook endpoints. Set the default-on beta `WebhookRoundTripLoadBalancing` gate to `false` to restore the previous connection reuse behavior.

### Admission webhook virtual-resource opt-out

*Attribution: 2026-08-kubernetes-release-notes-1.*

Set `ExcludeAdmissionWebhookVirtualResources=false` on kube-apiserver to restore webhook matching for virtual authentication and authorization review resources.

## Validating admission policy and CEL evaluation

### Removed alpha admission policy API

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

Migrate `ValidatingAdmissionPolicy` and `ValidatingAdmissionPolicyBinding` manifests from `admissionregistration.k8s.io/v1alpha1` to `admissionregistration.k8s.io/v1`. The API server no longer serves those alpha kinds.

### Binding actions for CEL validation errors

*Attribution: kubernetes-validating-admission-policy-docs-current.*

When a CEL validation expression errors, `failurePolicy: Fail` (the default) applies the binding's `validationActions`. A binding with `[Warn, Audit]` reports the error in a client warning and the request's audit event. `failurePolicy: Ignore` skips the error.

### Missing parameter matches

*Attribution: kubernetes-validating-admission-policy-docs-current.*

A binding that sets `spec.paramRef` must set `parameterNotFoundAction`. If the reference matches no parameters, `Allow` treats the binding's validation as successful and `Deny` handles the miss according to the policy's `failurePolicy`.

```yaml
spec:
  policyName: replicalimit-policy.example.com
  validationActions: [Deny]
  paramRef:
    selector:
      matchLabels:
        environment: prod
    parameterNotFoundAction: Deny
```

### Authorization to reference policy parameters

*Attribution: kubernetes-validating-admission-policy-docs-current.*

Creating a policy or binding that references parameters requires read access to the parameter resources referenced by `paramKind` or `paramRef`, respectively. An unresolved `paramKind` can require wildcard resource read access.

### Audit annotation keys and collisions

*Attribution: kubernetes-validating-admission-policy-docs-current.*

Set `spec.auditAnnotations` entries with a `key` and a CEL `valueExpression`. A `null` result omits the annotation. Kubernetes prefixes the key with the policy name and `/`, and the first admission controller to set a given full key supplies the value recorded in the audit event.

```yaml
spec:
  auditAnnotations:
  - key: replica-count
    valueExpression: 'string(object.spec.replicas)'
```

### Validation message fallback

*Attribution: kubernetes-validating-admission-policy-docs-current.*

A validation's `messageExpression` takes precedence over its static `message`. An evaluation error or a multiline result falls back to the static message if provided.

### Type-checking coverage

*Attribution: kubernetes-validating-admission-policy-docs-current.*

Read schema warnings in `status.typeChecking.expressionWarnings`. The checker covers up to ten explicitly listed group, version, and resource combinations in ascending order. It skips wildcard matches and CRD-backed target and parameter kinds. Warnings leave the policy active, with runtime errors handled by `failurePolicy`.

### Lazy evaluation of CEL variables

*Attribution: kubernetes-validating-admission-policy-docs-current.*

A variable is evaluated on first reference. Kubernetes caches its value or error for that evaluation and charges the runtime cost once. Errors surface in the expression that references the variable.

### Disk-loaded policies can validate admission configuration

*Attribution: kubernetes-validating-admission-policy-docs-current.*

Use a manifest-based `ValidatingAdmissionPolicy` to validate changes to validating and mutating admission policies and their bindings. Kubernetes exempts these four resource kinds from validating policies created through the REST API.

### Virtual review resources are exempt

*Attribution: kubernetes-validating-admission-policy-docs-current.*

Admission policies, including policies loaded from disk, exempt `TokenReview`, `SelfSubjectReview`, `LocalSubjectAccessReview`, `SelfSubjectAccessReview`, `SelfSubjectRulesReview`, and `SubjectAccessReview`. Starting in Kubernetes v1.37, admission webhooks also exclude those kinds by default.

## Disk admission, audit, and built-in validation

### Disk-loaded admission configuration

*Attribution: 1.36.0.*

Enable `ManifestBasedAdmissionControlConfig` and set `staticManifestsDir` in the admission configuration to load admission webhooks and CEL policies from local manifests. They take effect at API server startup and remain active when etcd is unavailable.

*Attribution: 2026-08-kubernetes-release-notes-1.*

The beta `ManifestBasedAdmissionControlConfig` gate is enabled by default. An admission configuration that sets `staticManifestsDir` can load policies and webhooks without an explicit gate override.

### Audit policies can match all API groups

*Attribution: changelog-1.36-part-001.*

In the policy supplied to kube-apiserver with `--audit-policy-file`, set `group: "*"` to match resources across API groups. This policy records metadata for Secret requests and for requests to any resource named `secrets` in another API group.

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  - level: Metadata
    resources:
      - group: "*"
        resources: ["secrets"]
```

### Strict IP and CIDR validation

*Attribution: 1.36.*

With beta `StrictIPCIDRValidation` enabled, the API server rejects malformed IP addresses and CIDR prefixes in built-in resource fields. Controllers canonicalize IP addresses they write and warn about invalid values already stored.

### Declarative validation rollout and locked override

*Attribution: kubernetes-1.33.0-changelog-1.33-part-001.*

`DeclarativeValidation` defaults to enabled and records validation mismatches in metrics. Set `DeclarativeValidationTakeover=true` to use declarative validation errors for migrated fields.

*Attribution: 2026-08-kubernetes-release-notes-1.*

Remove overrides of `DeclarativeValidationTakeover`, which is locked to its default.

### Quota scope changes on update

> **Prerelease (`kubernetes-1.33.0-changelog-1.33-part-002`):** This guidance may change before stable release.

*Attribution: kubernetes-1.33.0-changelog-1.33-part-002.*

The `ResourceQuota` admission plugin rechecks scope membership when an update changes it. An update that moves an object into a scope can now be rejected if the quota for that scope is exhausted.
