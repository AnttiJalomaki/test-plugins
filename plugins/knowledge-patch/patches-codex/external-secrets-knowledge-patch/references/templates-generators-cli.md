# Templates, generators, and CLI

## Template compatibility and limits

### Removal of `getHostByName`

*Attribution: 2.3.0.*

The `getHostByName` function was removed from the template function set. Replace calls to it before upgrading.

### Custom template delimiters

*Attribution: 0.15.0.*

Templates support custom opening and closing delimiters, which helps when another renderer also interprets `{{ ... }}`.

### Native values in template value scope

*Attribution: 0.19.0.*

Templates in value scope receive original values with their types preserved.

### Template slice notation

*Attribution: 2.7.0.*

The template parser now resolves slice notation in template expressions.

### Template function size limits

*Attribution: 2026-11-external-secrets-external-secrets-release-notes.*

Some template functions now enforce size limits. The operator logs the template bounds, which can help diagnose size-related failures. [Template bounds](https://github.com/external-secrets/external-secrets/pull/7212)

## Decoding and certificate extraction

### Decoded secret values

*Attribution: 0.15.0.*

A metadata setting lets you serialize decoded secret values.

### Decoding values from `templateFrom`

*Attribution: 2.7.0.*

ExternalSecret templates support decoding values loaded through `templateFrom`.

### Hexadecimal decoding in templates

*Attribution: 2.7.0.*

Use `hexdec` to decode a hexadecimal value in a template.

```gotemplate
{{ hexdec .hexValue }}
```

### Certificate subject alternative names

*Attribution: 2.2.0.*

Use the `certSANs` template function to extract Subject Alternative Names (SANs) from a certificate.

### Certificate-only PKCS#12 input

*Attribution: 0.20.0.*

PKCS#12 archives containing certificates without a private key are supported for certificate extraction.

## AWS and registry credentials

### STSSessionToken JWT authentication removal

*Attribution: 0.19.0.*

JWT authentication was removed from the `STSSessionToken` generator. Migrate configurations that use JWT authentication to a supported AWS authentication method.

### ECR generator credential resolution

*Attribution: 0.19.0.*

The `ECRAuthorizationToken` generator again resolves credentials through the AWS credential provider chain.

### Custom AWS ECR endpoints

*Attribution: 0.18.0.*

The `ECRAuthorizationToken` generator supports custom AWS ECR endpoints for authorization token requests.

### Quay generator

*Attribution: 0.13.0.*

ExternalSecrets can use the Quay generator to obtain registry credentials for Quay.

### Cloudsmith registry generator

*Attribution: 0.20.0.*

Use the Cloudsmith generator as an ExternalSecret source for container registry credentials.

## Grafana service-account tokens

### Grafana service-account generator

*Attribution: 0.14.0.*

Use the Grafana service-account generator as an ExternalSecret source for Grafana service-account tokens.

### In-cluster Grafana

*Attribution: 0.15.0.*

The Grafana generator can target a Grafana instance running in the Kubernetes cluster.

### Grafana service-account roles

*Attribution: 0.15.0.*

The Grafana generator now passes the configured service-account role when it requests account creation.

### Optional Grafana token lifetime

*Attribution: 2.8.0.*

The Grafana service-account generator can omit its token lifetime (`SecondsToLive`).

## SSH keys, passwords, UUIDs, and MFA tokens

### SSH key generator

*Attribution: 0.19.0.*

Use the `SSHKey` generator as an ExternalSecret source to generate an SSH key pair.

### ECDSA SSH keys

*Attribution: 1.1.0.*

The `SSHKey` generator supports ECDSA key pairs.

### Multiple keys in the Password generator

*Attribution: 2.7.0.*

Set `secretKeys` on a `Password` generator to produce output under multiple keys.

### Password generator prefix and suffix

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.12.0, a Password generator can add fixed text before and after the generated password. [Password generator change](https://github.com/external-secrets/external-secrets/pull/7028)

```yaml
spec:
  prefix: "app-"
  suffix: "-prod"
```

### UUID generator output

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

The UUID generator emits lowercase version 4 UUIDs. [UUID generator documentation](https://github.com/external-secrets/external-secrets/pull/7027)

### MFA token generator

*Attribution: 0.18.0.*

An ExternalSecret can use the MFA token generator as a source. The token length is optional.

## GitLab and GitHub credentials

### GitLab deploy token generator

*Attribution: 2.8.0.*

An ExternalSecret can use the GitLab deploy token generator as a source of deploy token credentials.

### GitHub App IDs from Kubernetes Secrets

*Attribution: 2026-10-external-secrets-external-secrets-release-notes.*

Starting in v2.14.0, the `GithubAccessToken` generator can read the GitHub App ID and installation ID from Kubernetes Secrets. [Generator Secret references](https://github.com/external-secrets/external-secrets/pull/7038)

## Vault dynamic secrets

### Empty Vault dynamic secret responses

*Attribution: 0.13.0.*

Set `allowEmptyResponse: true` on a `VaultDynamicSecret` generator to accept empty responses from Vault.

### VaultDynamicSecret GET query parameters

*Attribution: 2.4.0.*

Configure query parameters in the `VaultDynamicSecret` spec to pass them to Vault when the generator uses `GET`.

## Command-line rendering and source builds

### Template and secret renderer

*Attribution: 0.13.0.*

The release publishes the template data and secret renderer as `esoctl`.

### Generator bootstrapping in esoctl

*Attribution: 1.0.0.*

Use `esoctl` to bootstrap generators from the command line.

### Provider build tags

*Attribution: 1.1.0.*

Use build tags to exclude individual providers when building the operator from source. All providers support exclusion this way.

### Providers in the default development build

*Attribution: 1.3.0.*

The default development build includes all providers.
