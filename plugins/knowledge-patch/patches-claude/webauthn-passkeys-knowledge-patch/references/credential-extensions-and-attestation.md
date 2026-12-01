# Credential Extensions and Attestation

Source batch: `ctap-2.2`.

## Third-party payment credentials

The `thirdPartyPayment` extension lets a Secure Payment Confirmation
client assert a credential when the transaction initiator differs from
the credential's relying party.

With `python-fido2` 2.0.0 or later, opt in to this extension and use a
client that supports the WebAuthn payment extension.

## Credential secrets at registration

Use `hmac-secret-mc` with `authenticatorMakeCredential` to derive a
credential-specific secret during registration and avoid a separate
assertion for secret derivation.

The corresponding WebAuthn PRF input on creation is `prf.eval`.

## Attestation format preferences

Read `authenticatorGetInfo.attestationFormats` to discover supported
attestation statement formats.

Pass an ordered `attestationFormatsPreference` list to
`authenticatorMakeCredential` so the authenticator can select the
highest-priority format it supports.
