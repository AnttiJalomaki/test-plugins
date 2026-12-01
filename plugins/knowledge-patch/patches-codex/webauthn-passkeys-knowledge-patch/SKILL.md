---
name: webauthn-passkeys-knowledge-patch
description: WebAuthn / Passkeys
version: null
license: MIT
metadata:
  author: Nevaberry
---


# WebAuthn and Passkeys

Use this skill for CTAP capability discovery, PIN/UV authorization,
credential extensions, attestation preferences, and hybrid transport.

## When to load this skill

Load the relevant reference when working on:

- Discovering authenticator capabilities or attestation formats.
- Choosing PIN/UV tokens for credential-management operations.
- Applying PIN complexity and length constraints or deferring PIN prompts.
- Using payment credentials or deriving secrets during registration.
- Handling hybrid transport or Digital Credentials API messages.

## Reference index

| Reference | Topics |
| --- | --- |
| [PIN/UV authorization and capability discovery](references/pin-uv-and-capability-discovery.md) | Feature discovery; persistent and session-scoped tokens; PIN complexity and length; user-verification counts. |
| [Credential extensions and attestation](references/credential-extensions-and-attestation.md) | Third-party payment credentials; registration-time secrets and PRF input; attestation format preferences. |
| [Hybrid transport and specification boundaries](references/hybrid-transport-and-specification-boundaries.md) | BLE proximity; WebSocket data transfer; BLE data-channel support; Digital Credentials handshake and encoding. |

## Compatibility boundaries

### Discover capabilities through fields and extensions

Detect CTAP 2.2 features through the relevant
`authenticatorGetInfo` fields and extensions.

The version list omits `FIDO_2_2`.
CTAP 2.3 is the backward-compatible certification target.

See [capability discovery](references/pin-uv-and-capability-discovery.md#capability-discovery).

### Limit persistent tokens to the specified operations

Native CTAP clients can use persistent PIN/UV auth tokens
across power cycles for these operations only:

- `enumerateRPs`
- `enumerateCredentials`
- `getCredentialMetadata`

Use a session-scoped `cm` token for credential-management writes.

See [PIN/UV token scope](references/pin-uv-and-capability-discovery.md#persistent-and-session-scoped-authorization).

### Distinguish hybrid proximity from data transfer

For QR-initiated hybrid transactions in CTAP 2.2:

- BLE provides proximity.
- An encrypted WebSocket tunnel provides data transfer.

BLE as an alternative data channel starts in CTAP 2.3.

See [hybrid transport boundaries](references/hybrid-transport-and-specification-boundaries.md#proximity-and-data-channels).

## Credential-management quick reference

### Read PIN complexity policy each session

Read `authenticatorGetInfo.pinComplexityPolicy` each session
to see whether authenticator-specific rules are active.

Use both length fields to constrain PIN input:

- `minPINLength`
- `maxPINLength`

On a complexity rejection, link to the device's rules
using `pinComplexityPolicyURL` when available.

See [PIN constraints](references/pin-uv-and-capability-discovery.md#pin-complexity-and-length-limits).

### Use verification counts when considering PIN deferral

Use `authenticatorGetInfo.uvCountSinceLastPinEntry`
to count user verifications since the last PIN entry
when deciding whether to defer a PIN prompt.

See [verification counts](references/pin-uv-and-capability-discovery.md#user-verifications-since-pin-entry).

## Credential-creation and payment quick reference

### Enable third-party payment credentials

The `thirdPartyPayment` extension lets a Secure Payment Confirmation
client assert a credential when the transaction initiator
differs from its relying party.

With `python-fido2` 2.0.0 or later:

- Opt in to the `thirdPartyPayment` extension.
- Use a client that supports the WebAuthn payment extension.

See [payment credentials](references/credential-extensions-and-attestation.md#third-party-payment-credentials).

### Derive a credential secret during registration

Use `hmac-secret-mc` with `authenticatorMakeCredential`
to derive a credential-specific secret during registration.

This avoids a separate assertion for secret derivation.
The corresponding WebAuthn PRF input on creation is `prf.eval`.

See [registration-time secrets](references/credential-extensions-and-attestation.md#credential-secrets-at-registration).

### Provide ordered attestation format preferences

Read `authenticatorGetInfo.attestationFormats`
to discover supported attestation statement formats.

Pass an ordered `attestationFormatsPreference` list
to `authenticatorMakeCredential`.
This lets the authenticator select the highest-priority
format it supports.

See [attestation preferences](references/credential-extensions-and-attestation.md#attestation-format-preferences).

## Digital Credentials quick reference

### Check the hybrid handshake before exchanging messages

Check for `dc` in the hybrid handshake before exchanging
Digital Credentials API messages in JSON.

Direct CTAP communication uses CBOR.

| Communication | Message encoding |
| --- | --- |
| Digital Credentials API messages over hybrid transport, after checking for `dc` | JSON |
| Direct CTAP communication | CBOR |

See [Digital Credentials messages](references/hybrid-transport-and-specification-boundaries.md#digital-credentials-messages).
