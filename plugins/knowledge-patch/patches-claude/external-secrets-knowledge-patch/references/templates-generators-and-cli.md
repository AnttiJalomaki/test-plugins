# Templates, Generators, and CLI

## Removed template and authentication features

### Removal of `getHostByName`

Source batch: `2.3.0`.

The `getHostByName` function was removed from the template function set. Replace calls to it before upgrading.

### STSSessionToken JWT authentication removal

Source batch: `0.19.0`.

JWT authentication was removed from the `STSSessionToken` generator. Migrate configurations that use JWT authentication to a supported AWS authentication method.

## Template values, parsing, and metadata

### Decoded secret values

Source batch: `0.15.0`.

A metadata setting lets you serialize decoded secret values.

### Custom template delimiters

Source batch: `0.15.0`.

Templates support custom opening and closing delimiters, which helps when another renderer also interprets `{{ ... }}`.

### Native values in template value scope

Source batch: `0.19.0`.

Templates in value scope receive original values with their types preserved.

### Finalizers on templated Secrets

Source batch: `0.20.0`.

Define finalizers in the ExternalSecret target template to apply them to the generated Secret.

### Template labels and annotations

Source batch: `api-v1`.

By default, the operator copies labels and annotations from the ExternalSecret to its target Secret. A target template supplies its own metadata, so set empty maps under `spec.target.template.metadata` to suppress the copy.

```yaml
spec:
  target:
    template:
      metadata:
        labels: {}
        annotations: {}
```

### Case-sensitive paths in generic targets

Source batch: `2.7.0`.

Templates for generic targets now preserve capitalization in field paths, so mixed-case resource fields can be addressed as declared.

### Template slice notation

Source batch: `2.7.0`.

The template parser now resolves slice notation in template expressions.

### Decoding values from `templateFrom`

Source batch: `2.7.0`.

ExternalSecret templates support decoding values loaded through `templateFrom`.

### Template function size limits

Source batch: `2026-11-external-secrets-external-secrets-release-notes`.

Some template functions now enforce size limits. The operator logs the template bounds, which can help diagnose size-related failures. [Template bounds](https://github.com/external-secrets/external-secrets/pull/7212)

## Certificate and hexadecimal extraction

### Certificate-only PKCS#12 input

Source batch: `0.20.0`.

PKCS#12 archives containing certificates without a private key are supported for certificate extraction.

### Certificate subject alternative names

Source batch: `2.2.0`.

Use the `certSANs` template function to extract Subject Alternative Names (SANs) from a certificate.

### Hexadecimal decoding in templates

Source batch: `2.7.0`.

Use `hexdec` to decode a hexadecimal value in a template.

```gotemplate
{{ hexdec .hexValue }}
```

## Vault dynamic secrets

### Empty Vault dynamic secret responses

Source batch: `0.13.0`.

Set `allowEmptyResponse: true` on a `VaultDynamicSecret` generator to accept empty responses from Vault.

### VaultDynamicSecret GET query parameters

Source batch: `2.4.0`.

Configure query parameters in the `VaultDynamicSecret` spec to pass them to Vault when the generator uses `GET`.

## Registry credentials

### Quay generator

Source batch: `0.13.0`.

ExternalSecrets can use the Quay generator to obtain registry credentials for Quay.

### Custom AWS ECR endpoints

Source batch: `0.18.0`.

The `ECRAuthorizationToken` generator supports custom AWS ECR endpoints for authorization token requests.

### ECR generator credential resolution

Source batch: `0.19.0`.

The `ECRAuthorizationToken` generator again resolves credentials through the AWS credential provider chain.

### Cloudsmith registry generator

Source batch: `0.20.0`.

Use the Cloudsmith generator as an ExternalSecret source for container registry credentials.

## Grafana service-account tokens

### Grafana service-account generator configuration

Source batches: `0.14.0`, `0.15.0`, `2.8.0`.

Use the Grafana service-account generator as an ExternalSecret source for Grafana service-account tokens.

The Grafana generator can target a Grafana instance running in the Kubernetes cluster.

The Grafana generator now passes the configured service-account role when it requests account creation.

The Grafana service-account generator can omit its token lifetime (`SecondsToLive`).

## Keys, passwords, UUIDs, and MFA

### SSH key pairs and ECDSA

Source batches: `0.19.0`, `1.1.0`.

Use the `SSHKey` generator as an ExternalSecret source to generate an SSH key pair.

The `SSHKey` generator supports ECDSA key pairs.

### Multiple keys in the Password generator

Source batch: `2.7.0`.

Set `secretKeys` on a `Password` generator to produce output under multiple keys.

### Password generator prefix and suffix

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.12.0, a Password generator can add fixed text before and after the generated password. [Password generator change](https://github.com/external-secrets/external-secrets/pull/7028)

```yaml
spec:
  prefix: "app-"
  suffix: "-prod"
```

### UUID generator output

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

The UUID generator emits lowercase version 4 UUIDs. [UUID generator documentation](https://github.com/external-secrets/external-secrets/pull/7027)

### MFA token generator

Source batch: `0.18.0`.

An ExternalSecret can use the MFA token generator as a source. The token length is optional.

## GitLab and GitHub token generators

### GitLab deploy token generator

Source batch: `2.8.0`.

An ExternalSecret can use the GitLab deploy token generator as a source of deploy token credentials.

### GitHub App IDs from Kubernetes Secrets

Source batch: `2026-10-external-secrets-external-secrets-release-notes`.

Starting in v2.14.0, the `GithubAccessToken` generator can read the GitHub App ID and installation ID from Kubernetes Secrets. [Generator Secret references](https://github.com/external-secrets/external-secrets/pull/7038)

## Command-line tools and source builds

### Template rendering and generator bootstrapping with esoctl

Source batches: `0.13.0`, `1.0.0`.

The template data and secret renderer is published as `esoctl` (0.13.0). Use `esoctl` to bootstrap generators from the command line (1.0.0).

### Native Apple Silicon releases

Source batch: `1.1.0`.

Use the `darwin_arm64` release artifacts to run natively on Apple Silicon Macs.

### Provider build tags

Source batch: `1.1.0`.

Use build tags to exclude individual providers when building the operator from source. All providers support exclusion this way.

### Providers in the default development build

Source batch: `1.3.0`.

The default development build includes all providers.
