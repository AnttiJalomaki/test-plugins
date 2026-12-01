# Signing and service configuration

## Default signing services and custom roots

Source batch: `3.1.2`.

Cosign v3 gets signing service URLs from the signing configuration distributed
via TUF by default. Supply `--signing-config` for custom signing services and
`--trusted-root` for custom verification roots.

## Starting from a base signing configuration

Source batch: `3.1.2`.

When creating a signing configuration, pass `--base-config base.json` to start
from an existing configuration and override selected services.
Services left unspecified are inherited from the base.

## Rekor v2 timestamps

Source batch: `3.1.2`.

Verification automatically requires a signed timestamp for Rekor v2 entries.
Configure a timestamp authority when signing with Fulcio and Rekor v2.

## Mutual TLS for timestamping

Source batch: `3.1.2`.

Signing with a signing configuration supports mutual TLS connections to the
timestamp authority.

## Supplied signing certificates

Source batch: `3.1.2`.

`cosign sign-blob` can use a supplied signing certificate as of v3.0.3.

Source batch: `2.6.5-3.1.3`.

Cosign v3.1.3 supports supplying an X.509 certificate chain when signing OCI
artifacts.

## PKCS#11 key selection errors

Source batch: `2.6.5-3.1.3`.

In v3.1.3, selecting a PKCS#11 key with no matching key pair returns an error
that callers can handle.

## Rekor privacy prompt

Source batch: `2026-10-sigstore-cosign-release-notes`.

Cosign limits the public-instance privacy prompt to default public Rekor
endpoints.
