# PKI and Cryptography

## PKI issuance constraints and validity

### PKI token display name constraint

Source batches: `deprecation-notices`.

The deprecated PKI role field `allow_token_displayname` is read-only and defaults to `false`. For roles that still have it enabled, use `allowed_domains` with `allow_bare_domains`, `allow_subdomains`, or `allow_glob_domains` as appropriate before the expected removal in April 2027.

### PKI intermediate CA constraints

Source batches: `1.19`.

Enterprise PKI can issue constrained intermediate CAs for delegated administration. Constraints can permit URI and IP names or exclude DNS names.

### PKI issuer constraints

Source batches: `1.19-changelog`.

PKI applies the issuer's extended key usage, name constraints, and issuer-name constraints when issuing or signing leaf certificates. In 1.19.16, `root/sign-intermediate` also bounds the requested `max_path_length` by the signing CA's limit when it has one.

### PKI intermediate certificate expiry

Source batches: `change-tracker`.

Starting in 1.17.0, PKI `sign-intermediate` truncates a requested `notAfter` that exceeds the signing issuer's expiry. This behavior is enabled by default and supports an opt-out.

### PKI issuer expiry checks

Source batches: `1.19-changelog`.

Set an issuer's `leaf_not_after_behavior` to `always_enforce_err` to reject requests that would run past the issuer's expiration, including CA issuance and ACME requests.

### PKI CSR basic constraints

Source batches: `1.21-changelog`.

From 1.21.1, `sign-verbatim` uses the CSR's basic constraints when `isCA=false` and rejects `isCA=true`. From 1.21.4, `root/sign-intermediate` accepts CSRs with `isCA=true` in the basic constraints extension.

### PKI validity checks

Source batches: `1.21-changelog`.

Beginning in 1.21.1, PKI issue and sign requests fail if the requested expiration precedes the validity start or the requested validity lies outside the CA's. Enterprise 1.21.8 applies the maximum TTL to explicitly requested `not_after` values.

### PKI authority key identifiers

Source batches: `1.21-changelog`.

Beginning in 1.21.1, PKI issue, sign, and fetch responses include the certificate's authority key identifier.

### DNS patterns in PKI alternative names

Source batches: `1.20-changelog`.

Enterprise 1.20.9 accepts glob-style DNS names in PKI `alt_names`.

### CIEPS certificate chains

Source batches: `1.20-changelog`.

In Enterprise 1.20.11, CIEPS responses include the root CA when it directly issued the certificate, unless `remove_roots_from_chain` is `true`.

### Batched PKI certificate retrieval

Source batches: `1.21-changelog`.

Enterprise PKI exposes `batch/certs` under the mount to fetch multiple certificates in a single request.

### PKI Guardium integration

Source batches: `1.21-changelog`.

Configure Enterprise PKI's Guardium integration at `integrations/guardium` under the PKI mount.

## Revocation, ACME, and device enrollment

### CRL entry cap

Source batches: `1.19-changelog`.

PKI caps the number of entries in a CRL to guard against runaway revocation volume. Set `max_crl_entries` in the CRL configuration to change the cap.

### Delta CRL distribution information

Source batches: `1.20-changelog`.

Configure Freshest CRL URLs at the PKI mount or issuer level. Enterprise 1.20.10 also includes the Freshest CRL distribution-points extension in base CRLs.

### PKI OCSP redirects

Source batches: `change-tracker`.

In 1.16.x and 1.17.x, PKI OCSP GET requests can return an HTTP redirect. Account for redirects in clients that query OCSP over GET.

### ACME challenge IP ranges

Source batches: `1.19-changelog`.

In 1.19.16, use `challenge_permitted_ip_ranges` and `challenge_excluded_ip_ranges` in the PKI ACME configuration to restrict the IPs Vault can contact for challenge validation.

### ACME account administration

Source batches: `1.19-changelog`.

PKI provides APIs to list ACME account key IDs, inspect an account and its orders and certificates, and update the account's status.

### SCEP enrollment and integrations

Source batches: `1.20`, `1.20-changelog`.

**1.20:** The PKI secrets engine supports SCEP enrollment for end-user and network devices in Community as well as Enterprise. The release includes validated integrations with Intune and Jamf MDM.

Enterprise 1.20.1 supports separately configured SCEP enrollment logging and enforces `token_bound_cidrs` on SCEP roles.

In Enterprise 1.20.9, SCEP `GetCACaps` advertises `POSTPKIOperation` and reflects the configured encryption and digest algorithms.

In Enterprise 1.20.11, SCEP can use a PKI issuer backed by an RSA PKCS#11 managed key.

### PKI enrollment without server authentication usage

Source batches: `1.21-changelog`.

In 1.21.4, SCEP, EST, and CMPv2 can issue certificates from PKI roles with `server_flag=false`.

## Public certificates through PKI External CA

### Public CA certificate issuance

Source batches: `2.0`.

Use the Enterprise PKI External CA secrets engine to issue certificates through a public CA.

### External CA PEM bundles

Source batches: `2.0.4`.

For Enterprise PKI External CA responses with `certificate_format=pem_bundle`, the `certificate` response field includes the private key in the PEM bundle.

### Revoked certificate retention for PKI External CA

Source batches: `2026-11-hashicorp-vault-release-notes`.

Tidy operations retain revoked orders until the certificate's `NotAfter` date, even if the ACME order expires earlier.

## Transit, SSH, and key compatibility

### RSA key size limits

Source batches: `1.19`, `upgrade-safety`, `2.0-changelog`.

Starting in 1.19.18, Vault enforces a maximum RSA modulus size of 8192 bits.

The 8192-bit modulus ceiling also applies in 1.20.12 and 1.21.7. Audit and replace larger RSA keys before upgrading because the limit applies when Vault uses or signs existing keys.

In 2.0.2, the SSH secrets engine limits RSA keys to a maximum of 8192 bits.

### Transit Ed25519 signatures

Source batches: `1.19`.

Transit adds Ed25519ph for prehashed signatures and Ed25519ctx for context-bound signatures in 1.19.0.

### Transit ML-DSA signatures

Source batches: `1.19-changelog`.

Transit adds experimental support for ML-DSA signatures.

### Transit SLH-DSA signatures

Source batches: `1.20-changelog`.

Transit adds experimental SLH-DSA signature support in 1.20.1.

### Transit RSA encryption padding

Source batches: `1.19-changelog`.

For an existing RSA Transit key, set `padding_scheme=pkcs1v15` on encryption requests that require PKCS #1 v1.5 padding.

```sh
vault write transit/encrypt/my-rsa-key plaintext=aGVsbG8= padding_scheme=pkcs1v15
```

### Transit AES-CMAC key size

Source batches: `1.20-changelog`.

Enterprise Transit supports 192-bit AES keys for CMAC.

### Transit batch verification responses

Source batches: `1.20-changelog`.

Batch verification returns `valid` in each `batch_results` entry for HMAC and, in Enterprise, CMAC.

### Transit AES-CBC

Source batches: `1.21-changelog`.

Enterprise Transit supports AES-CBC keys for encryption and decryption.

### Derived Transit data keys

Source batches: `1.21-changelog`.

Enterprise 1.21.5 adds `context` to the Transit data-key and derived-key endpoints so a derived key can encrypt a data encryption key.

### Managed-key Transit rewrap

Source batches: `1.21-changelog`.

Enterprise 1.21.8 supports managed keys on the Transit rewrap endpoint.

### Transit managed-key certificate operations

Source batches: `2.0.4`.

Enterprise Transit supports managed keys on the CSR signing and certificate-chain setting endpoints.

### Managed-key SSH signing

Source batches: `1.20-changelog`.

The Enterprise SSH secrets engine can use a managed key to sign SSH certificates.

### SQL Server EKM Transit key versions

Source batches: `1.21`.

The SQL Server external key management provider lets administrators select which Transit key versions to use when wrapping and unwrapping data encryption keys.

### Random-byte endpoints

Source batches: `2.0-changelog`.

The system and Transit random-byte APIs accept larger requests and can return pseudorandom bytes generated from a seed supplied by random sources.

## Managed keys and KMIP

### Managed-key usage response

Source batches: `2.0-changelog`.

In Enterprise, `GET sys/managed-keys/:type/:name` replaces numeric usage codes with the strings `encrypt`, `decrypt`, `sign`, `verify`, `wrap`, `unwrap`, `generate_random`, and `mac`. Update consumers of the API response to expect strings.

### PKCS#11 managed-key token selection

Source batches: `2.0.4`.

Enterprise PKCS#11 managed keys accept either `slot` or `token_label`, and slot numbers can exceed 32 bits. To switch selectors, send the old field as an empty string in the same request as the new value, for example `{"slot":"","token_label":"vault-hsm"}` when switching from a slot to a label.

### GCP managed keys with federated credentials

Source batches: `1.19-changelog`.

Starting in Enterprise 1.19.14, GCP managed keys can authenticate with workload identity federation credentials.

### Azure Managed Identity for managed keys

Source batches: `1.21-changelog`.

In Enterprise 1.21.4, an Azure managed key configured to use Azure Managed Identity can omit client credentials.

### AWS KMS multi-Region managed keys

Source batches: `2.0`.

The Enterprise key management secrets engine can create and replicate AWS KMS multi-Region keys across AWS Regions for encryption and disaster recovery.

### KMIP client verification CAs

Source batches: `2.0`.

Use the KMIP CA import endpoint to import external CAs and manage multiple CAs for client certificate verification.

### KMIP request forwarding

Source batches: `1.21-changelog`.

From Enterprise 1.21.4, forwarded KMIP requests respect `best_effort_wal_wait_duration`.

### KMIP request API

Source batches: `2.0-changelog`.

Enterprise provides an experimental API for executing KMIP requests.

## TLS, FIPS, and Common Criteria

### Post-quantum TLS key agreement

Source batches: `1.20-changelog`.

The server's Go TLS stack supports `X25519MLKEM768` key agreement.

### FIPS build crypto module

Source batches: `1.20-changelog`.

Enterprise FIPS builds use a FIPS 140-3 cryptographic module.

### Common Criteria mode

Source batches: `2.0-changelog`.

Enable `common_criteria_mode` in Enterprise `feature_flags` to restrict listener TLS cipher suites. In this mode, PKI requires a chain of trust for uploaded certificates, validates the full chain with configurable time checks, treats `NotBefore` as zero, and enforces RFC 5280 minimum key usages for each extended key usage when updating roles.
