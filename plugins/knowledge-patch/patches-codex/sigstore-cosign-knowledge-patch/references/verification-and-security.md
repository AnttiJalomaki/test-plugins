# Verification and security

## Legacy bundle verification upgrades

Use v3.0.4 or newer in the v3 series when verifying legacy bundles.
v3.0.4 fixes the legacy bundle verification path affected by
GHSA-whqx-f9j3-ch6m. (Batch `3.1.2`.)

Use v2.6.5 or later on the v2.6 line and v3.1.3 or later on the v3.1 line
when verifying legacy bundles. These releases fix GHSA-fx35-mq7g-6g98.
Verification commands in v3.1.x try to detect the bundle format
automatically. (Batch `2.6.5-3.1.3`.)

## Signing predicate required by verification

In v3.1.6, a signing attestation checked by `cosign verify` must use
`https://sigstore.dev/cosign/sign/v1` as its `predicateType`.
(Batch `2026-11-sigstore-cosign-release-notes`.)

## Local manifest digest verification

Cosign v3.1.6 checks that each local manifest it reads matches its claimed
digest. A digest mismatch causes verification to fail.
(Batch `2026-11-sigstore-cosign-release-notes`.)

## Attestation timestamp verification

In v3.1.6, Cosign gets the bytes for timestamp verification from the
attestation payload. (Batch `2026-11-sigstore-cosign-release-notes`.)

## Case-sensitive JSON fields in legacy verification

The legacy verifier in v3.1.6 matches JSON field names case-sensitively.
Use the exact field names when supplying JSON to that verifier.
(Batch `2026-11-sigstore-cosign-release-notes`.)

## Verification key selection and identity validation

Choose either a supplied verification key or a hardware security key.
Verification rejects commands that specify both.
(Batch `2026-10-sigstore-cosign-release-notes`.)

Verification with a hardware security key skips certificate identity
validation. (Batch `3.1.2`.)

## Offline verification

Since v3.0.4, an explicit verification key makes the trusted root file
optional for offline verification. The `--offline` flag was deprecated in
v3.0.3. (Batch `3.1.2`.)

Offline verification includes annotations when reconstructing the implied
signature payload. (Batch `2026-10-sigstore-cosign-release-notes`.)

## Public-key digests and blob checksums

Cosign v3.1.3 auto-detects the default digest algorithm for public keys when
the algorithm is left unspecified. (Batch `2.6.5-3.1.3`.)

`cosign verify-blob` honors a key's non-default hash algorithm when
verifying a blob. (Batch `2026-10-sigstore-cosign-release-notes`.)

Blob checksum comparisons in v3.1.3 treat checksum strings that differ
only in letter case as equal. (Batch `2.6.5-3.1.3`.)

## Multi-stage Dockerfile verification

Dockerfile verification skips `FROM` references to earlier build stages,
such as `FROM build AS final` when `build` is a stage in the same Dockerfile.
(Batch `3.1.2`.)
