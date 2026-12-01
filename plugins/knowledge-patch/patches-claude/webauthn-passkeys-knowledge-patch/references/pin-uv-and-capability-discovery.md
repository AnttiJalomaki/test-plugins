# PIN/UV Authorization and Capability Discovery

Source batch: `ctap-2.2`.

## Capability discovery

Detect CTAP 2.2 features through the relevant `authenticatorGetInfo`
fields and extensions, since the version list omits `FIDO_2_2`.
CTAP 2.3 is the backward-compatible certification target.

## Persistent and session-scoped authorization

Native CTAP clients can use persistent PIN/UV auth tokens across power
cycles for these operations only:

- `enumerateRPs`
- `enumerateCredentials`
- `getCredentialMetadata`

Use a session-scoped `cm` token for credential-management writes.

## PIN complexity and length limits

Read `authenticatorGetInfo.pinComplexityPolicy` each session to see
whether authenticator-specific rules are active.

Use `maxPINLength` alongside `minPINLength` to constrain PIN input.

On a complexity rejection, link to the device's rules using
`pinComplexityPolicyURL` when available.

## User verifications since PIN entry

Use `authenticatorGetInfo.uvCountSinceLastPinEntry` to count user
verifications since the last PIN entry when deciding whether to defer
a PIN prompt.
