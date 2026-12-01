# State and Plan Encryption

## Configure encryption and supply inputs

### Environment overrides and early evaluation

Batch attribution: `1.7-state-encryption`.

`TF_ENCRYPTION` takes the contents of the `encryption` block directly and overrides file settings on merge. Keep `enforced = true` in the file for each of `state` and `plan` you require to be encrypted, so omitting the environment variable fails closed. Variables and locals used for encryption must resolve during `tofu init`, before OpenTofu has state or provider-defined functions.

```hcl
terraform {
  encryption {
    state { enforced = true }
    plan  { enforced = true }
  }
}
```

### Blank encryption environment overrides

Batch attribution: `1.12.0-update-2`.

Use 1.12.3 or later if automation may set `TF_ENCRYPTION` to a string containing only spaces. On earlier 1.12 releases, unset the variable when there is no override. [Environment variable fix](https://github.com/opentofu/opentofu/pull/4265)

### Initialization without encryption keys

Batch attribution: `1.9.0`.

`tofu init -backend=false` skips reading encryption keys, so initialization for configuration validation can run without supplying those keys.

### Operation-specific encryption loading

Batch attribution: `1.10.0`.

With multiple encryption methods and key providers configured, OpenTofu loads only those that the current operation needs. A `terraform_remote_state` read can use its assigned keys without initializing providers used solely for unrelated encryption methods.

### Apply-time encryption inputs

Batch attribution: `1.11.0`.

Supply variables needed by state or plan encryption when applying a saved plan, for example `tofu apply -var-file=encryption.tfvars run.tfplan`. Any non-ephemeral values supplied at apply must match their values during planning.

### JSON encryption references

Batch attribution: `1.11.0`.

Starting in 1.11.4, an encryption method's JSON `keys` property accepts a reference such as `"key_provider.pbkdf2.state"` as well as `"${key_provider.pbkdf2.state}"`.

Batch attribution: `1.12.0`.

In JSON configuration, a `key_provider` expression can use a directly quoted reference such as `"key_provider.external.secret"` in place of template interpolation.

## Migrate encryption and preserve readable state

### Encryption compatibility window

Batch attribution: `1.7-state-encryption`.

The encryption compatibility guarantee covers the next minor version for documented key providers and methods. If `tofu plan` or `tofu apply` reports a deprecation, switch before upgrading to the subsequent minor version.

### Key and method rollover

Batch attribution: `state-encryption`.

To rotate a PBKDF2 passphrase or switch key management systems, keep the old key provider and method blocks alongside their replacements. Reference the old method from `fallback` in `state` or `plan` so OpenTofu can read existing files, while writing with the primary method. [Key and method rollover](https://opentofu.org/docs/language/state/encryption/#key-and-method-rollover)

```hcl
# Inside terraform.encryption, with both methods defined.
state {
  method = method.aes_gcm.current
  fallback {
    method = method.aes_gcm.previous
  }
}
```

### Rollback to plaintext

Batch attribution: `1.7-state-encryption`.

To remove encryption from existing state, keep its original method and key provider, disable `enforced`, make `unencrypted` the primary method, and put the original method in `fallback`. Run `tofu apply` to rewrite the state, then remove the `state` block. Use the same primary and fallback arrangement in `plan` when migrating plan encryption.

```hcl
# Inside terraform.encryption, alongside the existing aes_gcm.current method.
method "unencrypted" "rollback" {}
state {
  enforced = false
  method   = method.unencrypted.rollback
  fallback { method = method.aes_gcm.current }
}
```

### Automatic state encryption migration

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.7, `tofu apply` persists a state encryption migration even when the plan has no infrastructure changes.

### Encryption metadata aliases

Batch attribution: `1.7-state-encryption`.

Stored metadata depends on the configured names. Use rollover for existing names, or set a unique `encrypted_metadata_alias` on a key provider before writing encrypted files so you can rename its label while retaining the alias. Use the same alias on both sides when projects share encrypted state with different key-provider labels.

### Remote state decryption

Batch attribution: `1.7-state-encryption`.

Configure `remote_state_data_sources` inside `terraform.encryption` to select methods for `terraform_remote_state`, independently of the project's own `state` method. `default` covers readers without an override. A `remote_state_data_source` label can select a root reader (`vpc`), a reader in a module (`network.vpc`), or an indexed reader (`network.vpc[0]`).

```hcl
remote_state_data_sources {
  default { method = method.aes_gcm.shared }
  remote_state_data_source "network.vpc[0]" {
    method = method.aes_gcm.network
  }
}
```

## Choose and configure key providers

### PBKDF2 key chaining and defaults

Batch attribution: `1.7-state-encryption`.

Set `chain = key_provider.external.secret` in a `key_provider "pbkdf2"` block to derive keys from another key provider's output in place of `passphrase`. Direct passphrases require at least 16 characters. The defaults are `iterations = 600000` (minimum 200000), `salt_length = 32` and `key_length = 32` in bytes, and `hash_function = "sha512"`, with `sha256` also supported.

### Cloud KMS key providers and AWS user agent compatibility

Batch attribution: `1.7-state-encryption`.

`aws_kms` uses the nondeprecated S3 backend authentication options and requires `kms_key_id` and `key_spec`. `gcp_kms` uses the nondeprecated GCS backend authentication options and requires `kms_encryption_key` and `key_length` (1–1024 bytes). These provider blocks go inside `terraform.encryption`.

```hcl
key_provider "aws_kms" "state" {
  kms_key_id = "a4f791e1-0d46-4c8e-b489-917e0bec05ef"
  region     = "us-east-1"
  key_spec   = "AES_256"
}
key_provider "gcp_kms" "state" {
  kms_encryption_key = "projects/my-project/locations/global/keyRings/my-ring/cryptoKeys/state"
  key_length         = 32
}
```

Batch attribution: `1.11.0-update-2`.

The `aws_kms` state and plan encryption key provider can initialize with `TF_APPEND_USER_AGENT` set starting in 1.11.0. [AWS KMS fix](https://github.com/opentofu/opentofu/pull/3390)

### Azure Key Vault configuration, rollover, and authentication settings

Batch attribution: `1.7-state-encryption`.

`azure_vault` always uses Entra ID. Set `vault_uri`, `vault_key_name`, and the data key length in bytes. For a symmetric Managed HSM key, set `symmetric = true` and `symmetric_key_size` to the actual wrapping key size (128, 192, or 256 bits). When a new version of the same Vault key changes its type or symmetric size, update the existing provider block in place. OpenTofu uses the stored algorithm for decryption, and a fallback with the old settings can fail when it tries to produce an encryption key against the current version.

```hcl
key_provider "azure_vault" "state" {
  vault_uri          = "https://example.managedhsm.azure.net/"
  vault_key_name     = "state-key"
  symmetric          = true
  symmetric_key_size = 256
  key_length         = 32
}
```

Batch attribution: `1.11.0-update-2`.

Starting in 1.11.8, set `tenant_id`, `subscription_id`, `environment`, and `metadata_host` directly in the `key_provider "azure_vault"` block. Earlier 1.11 patches required environment variables for these settings. [Azure key provider fix](https://github.com/opentofu/opentofu/issues/4091)

Batch attribution: `1.12.0-update-2`.

Use 1.12.1 or later to set the Azure Key Vault authentication and environment options directly in the `azure_vault` key provider block. On 1.12.0, supply those settings through environment variables. [Key provider fix](https://github.com/opentofu/opentofu/issues/4091)

### OpenBao Transit, endpoint defaults, and Vault compatibility

Batch attribution: `1.7-state-encryption`.

`openbao` requires the name of a preconfigured Transit key. It reads `BAO_ADDR` and `BAO_TOKEN` when the corresponding options are omitted. `transit_engine_path` defaults to `/transit` and `key_length` defaults to 32 bytes. It also supports 16 and 64 bytes, of which 16 and 32 are suitable for `aes_gcm`.

```hcl
key_provider "openbao" "state" {
  key_name            = "state-key"
  transit_engine_path = "/team/transit"
}
```

Batch attribution: `state-encryption`.

The `openbao` key provider defaults to `https://127.0.0.1:8200` when neither `address` nor `BAO_ADDR` is set. Vault compatibility extends through the MPL-licensed 1.14 release. [OpenBao key provider](https://opentofu.org/docs/language/state/encryption/#openbao)

## Implement experimental external protocols

### Experimental external key provider

Batch attribution: `1.7-state-encryption`.

Configure `command` as an argument list. The executable first prints `{"magic":"OpenTofu-External-Key-Provider","version":1}` on its own stdout line, then reads JSON from stdin. `null` requests an encryption key only. An object containing `external_data` also requests a decryption key. Return a JSON object with base64 `keys.encryption_key` and, on a metadata-bearing request, base64 `keys.decryption_key`. Optional `meta.external_data` is stored for the next decryption.

```hcl
key_provider "external" "secret" {
  command = ["./get-state-key"]
}
```

Batch attribution: `state-encryption`.

The executable examples for `key_provider "external"` use a top-level `keys` object in the response. For either external encryption protocol, flush buffered stdout after emitting the header and before reading stdin. [External key provider protocol](https://opentofu.org/docs/language/state/encryption/#writing-an-external-key-provider) · [External method protocol](https://opentofu.org/docs/language/state/encryption/#writing-an-external-method)

Consult the linked protocol documentation for the complete response schema.

### Experimental external encryption method

Batch attribution: `1.7-state-encryption`.

Configure separate command argument lists and supply `keys` if the commands need a key provider. Each command first prints `{"magic":"OpenTofu-External-Encryption-Method","version":1}` on its own stdout line. It reads a JSON object with a base64 `payload` and optional base64 `key`, and returns a JSON object with the transformed payload in `payload`, also base64 encoded.

```hcl
method "external" "custom" {
  encrypt_command = ["./state-crypt", "--encrypt"]
  decrypt_command = ["./state-crypt", "--decrypt"]
}
```
