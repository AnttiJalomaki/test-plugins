# Signing and service configuration

## Default signing services

Cosign v3 gets signing service URLs from the signing configuration
distributed via TUF by default. Supply `--signing-config` for custom signing
services and `--trusted-root` for custom verification roots. (Batch `3.1.2`.)

## Signing configuration overrides

When creating a signing configuration, pass `--base-config base.json` to
start from an existing configuration and override selected services.
Services you leave unspecified are inherited from the base. (Batch `3.1.2`.)

## Rekor v2 timestamps

Verification automatically requires a signed timestamp for Rekor v2 entries.
Configure a timestamp authority when signing with Fulcio and Rekor v2.
(Batch `3.1.2`.)

## Mutual TLS for timestamping

Signing with a signing configuration supports mutual TLS connections to
the timestamp authority. (Batch `3.1.2`.)

## Signing certificates and certificate chains

`cosign sign-blob` can use a supplied signing certificate as of v3.0.3.
(Batch `3.1.2`.)

Cosign v3.1.3 supports supplying an X.509 certificate chain when signing
OCI artifacts. (Batch `2.6.5-3.1.3`.)

## PKCS#11 key selection errors

In v3.1.3, selecting a PKCS#11 key with no matching key pair returns an
error that callers can handle. (Batch `2.6.5-3.1.3`.)

## One artifact per bundle operation

Pass one artifact per invocation when signing or attesting in bundle mode.
Run a separate invocation for each artifact.
(Batch `2026-10-sigstore-cosign-release-notes`.)

## Rekor privacy prompt

Cosign limits the public-instance privacy prompt to default public Rekor
endpoints. (Batch `2026-10-sigstore-cosign-release-notes`.)
