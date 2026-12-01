# CLI and module migration

## Custom payload deprecation

Source batch: `3.1.2`.

The `--payload` flag is deprecated on `cosign sign` and `cosign verify`.
Migrate scripts that pass a custom payload before upgrading to v4, where
deprecated functionality is slated for removal.

## Attestation output migration

Source batch: `3.1.2`.

The `--output-attestation` flag is deprecated. Use `--bundle` when migrating
an attestation workflow to write a Sigstore bundle.

## Other deprecated flags and commands

Source batch: `3.1.2`.

The `--tlog-upload` and `--rekor-entry-type` flags and the `cosign copy` and
`cosign triangulate` commands were deprecated in the v3.0 series.
Check scripts for these options and commands before a v4 migration.
The `--offline` flag was deprecated in v3.0.3.

Source batch: `2026-10-sigstore-cosign-release-notes`.

The `--use-signing-config` flag is deprecated in v3.1.4.

## Staging initialization

Source batch: `3.1.2`.

Use `cosign initialize --staging` to initialize with staging TUF metadata.
The `--out` option on `cosign initialize` was removed in v3.0.3.

## Annotation values containing equals signs

Source batch: `3.1.2`.

Annotation values may contain `=`. For example, `-a 'query=mode=release'`
sets `query` to `mode=release`.

## Slot argument completion

Source batch: `2026-10-sigstore-cosign-release-notes`.

Shell completion offers values for the `--slot` option.
