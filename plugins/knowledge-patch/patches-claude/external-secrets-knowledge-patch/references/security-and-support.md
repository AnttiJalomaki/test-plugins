# Security and Support Policy

## Upgrade support and compatibility policy

### Current-minor support and upgrade cadence

Source batch: `operations-and-security`.

External Secrets Operator supports only its current minor release, with OS image rebuilds and Go dependency updates during that window, and guarantees Kubernetes support only for versions exercised by its test suite. Upgrade one minor at a time and check the tested Kubernetes version for each step.

### Compatibility guarantees

Source batch: `deprecation-policy`.

External Secrets Operator applies the nine Kubernetes deprecation rules to API objects and fields (including `.spec`, `.status`, and `.status.conditions[]`), enums and constants, controller CLI flags and environment variables, metrics, and `ExternalSecret` update mechanics. See the [Kubernetes deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) and its [rules for metrics](https://kubernetes.io/docs/reference/using-api/deprecation-policy/#deprecating-a-metric).

### Helm, imports, and release artifacts

Source batch: `deprecation-policy`.

Breaking changes can occur at any time in Helm charts, source-code imports, the release process, container images (including multi-architecture builds), image signatures (including provenance, signing providers, and keys), OLM-specific builds, and other features or behavior outside the listed scope. These changes still follow the project's [deprecation process](https://github.com/external-secrets/external-secrets/blob/main/DEPRECATING.md).

### Deprecation notices and removal releases

Source batch: `operations-and-security`.

The component policy calls for announcing deprecations in the next release, using a minor bump in 0.x and a major bump from 1.x onward. The release notes give the expected removal timeline when applicable, and the release that removes the feature records its removal.

### Restricted pod defaults and chart support

Source batch: `operations-and-security`.

The chart has targeted the restricted Pod Security profile since v0.8.2, with non-root containers, all capabilities dropped, and the `RuntimeDefault` seccomp profile. The chart is provided as-is, and the support policy excludes misconfiguration, including misconfiguration that causes a security incident.

### Kubernetes versions tested by operator release

Source batch: `stability-support`.

The support matrix lists Kubernetes 1.36 for ESO 2.9, 1.35–1.36 for 2.8, 1.35 for 2.7, and 1.34–1.35 for 2.0 through 2.6. For earlier upgrade steps, it lists 1.34 for 0.20.x through 1.3, 1.33 for 0.17.x through 0.19.x, 1.32 for 0.14.x through 0.16.x, and 1.19–1.31 for 0.10.x through 0.13.x. [Supported versions](https://external-secrets.io/latest/introduction/stability-support/#supported-versions)

### Technical support channels

Source batch: `stability-support`.

The project offers deployment and upgrade assistance on a best-effort basis and provides security and bug fixes for supported versions. [Kubernetes Slack #external-secrets](https://kubernetes.slack.com/messages/external-secrets) · [GitHub Issues](https://github.com/external-secrets/external-secrets/issues) · [GitHub Discussions](https://github.com/external-secrets/external-secrets/discussions)

## Provider maintenance and operation support

### Warnings for unmaintained providers

Source batch: `api-v1`.

Both the controller and admission webhook warn about unmaintained providers. Add this annotation to a SecretStore or ClusterSecretStore to suppress the controller's warning events.

```yaml
metadata:
  annotations:
    external-secrets.io/ignore-maintenance-checks: "true"
```

### Provider stability and maintainers

Source batch: `stability-support`.

The project maintains the Kubernetes provider at beta and the AWS Certificate Manager provider at alpha. SecretServer is also listed as beta, OpenBao as alpha, and Akeyless, CyberArk Secrets Manager, IBM Cloud Secrets Manager, Oracle Vault, and Previder as stable. The stability matrix names the maintainers for each provider. [Stability and Support](https://external-secrets.io/latest/introduction/stability-support/)

### Provider feature support

Source batch: `stability-support`.

Check the support matrix for the specific operations a store needs. Its feature entries include the following combinations. [Stability and Support](https://external-secrets.io/latest/introduction/stability-support/)

- Discovery by both name and tags is listed for Akeyless, BeyondTrust Workload Credentials, Cloud.ru, CyberArk Secrets Manager, GitLab Variables, Oracle Vault, Scaleway, and 1Password. Tag discovery is also listed for the 1Password SDK.
- Discovery by name is listed for Bitwarden Secrets Manager, Doppler, IBM Cloud Secrets Manager, Infisical, Keeper Security, Onboardbase, OpenBao, OVHcloud, and Passbolt.
- `metadataPolicy: Fetch` is listed for AWS Secrets Manager, AWS Parameter Store, Azure Key Vault, Google Secret Manager, HashiCorp Vault, IBM Cloud Secrets Manager, and Kubernetes.
- Referent authentication is listed for Akeyless, AWS Certificate Manager, Cloud.ru, CyberArk Secrets Manager, Fortanix, GitHub Actions and Dependabot Secrets, Infisical, OpenBao, OVHcloud, Passbolt, Previder, Pulumi ESC, SecretServer, Yandex Certificate Manager, and Yandex Lockbox.
- Store validation is listed for Chef, Delinea, Fortanix, Nebius MysteryBox, Ngrok, Onboardbase, Previder, and Pulumi ESC.
- `PushSecret` destinations include AWS Certificate Manager, Bitwarden Secrets Manager, Devolutions Server, Keeper Security, Ngrok, Oracle Vault, OVHcloud, and Scaleway.
- `ExternalSecret` deletion policies `Merge` and `Delete` are listed for Akeyless, AWS Certificate Manager, Bitwarden Secrets Manager, Cloud.ru, Generic Webhook, Infisical, Nebius MysteryBox, Oracle Vault, OVHcloud, Scaleway, SecretServer, Senhasegura DSM, 1Password, and 1Password SDK.

## Network policies and component ingress

### Component-specific network policies

Source batches: `2.8.0`, `operations-and-security`.

The controller, webhook, and certificate controller each have an opt-in Helm policy under `networkPolicy`, `webhook.networkPolicy`, and `certController.networkPolicy` respectively. Populate their empty-by-default `egress` lists for DNS and the Kubernetes API server, and allow the core controller to reach the configured providers.

### Webhook, probe, and metrics ingress

Source batch: `operations-and-security`.

With restrictive ingress, allow the API server to reach the webhook on TCP 10250. For enabled endpoints, allow monitoring on TCP 8080 for each component and health probes on TCP 8082 for the core controller or TCP 8081 for the webhook and certificate controller.

## Image signatures, provenance, and SBOMs

### Keyless image verification

Source batch: `operations-and-security`.

Verify the image by digest and match both the issuer and workflow subject. This uses the Cosign interface and signing identity documented for the `v0.8.1` image.

```sh
repository=ghcr.io/external-secrets/external-secrets
digest=$(crane digest "$repository:v0.8.1")
image="$repository@$digest"
issuer=https://token.actions.githubusercontent.com
subject=https://github.com/external-secrets/external-secrets/.github/workflows/release.yml@refs/heads/main

COSIGN_EXPERIMENTAL=1 cosign verify "$image" |
  jq -e --arg issuer "$issuer" --arg subject "$subject"     'any(.[]; .optional.Issuer == $issuer and .optional.Subject == $subject)'
```

### SLSA provenance attestation

Source batch: `operations-and-security`.

For the same image digest, verify the `slsaprovenance` attestation, check its reported signer against the release identity, and decode the payload to inspect the build inputs and image digest.

```sh
COSIGN_EXPERIMENTAL=1 cosign verify-attestation --type slsaprovenance "$image" |
  jq '.payload | @base64d | fromjson'
```

### SPDX image SBOM

Source batch: `operations-and-security`.

The image SBOM is published as an `spdx` attestation. After verification and checking the signer, decode the attestation payload and parse its `predicate.Data` string as SPDX JSON.

```sh
COSIGN_EXPERIMENTAL=1 cosign verify-attestation --type spdx "$image" |
  jq '.payload | @base64d | fromjson | .predicate.Data | fromjson'
```
