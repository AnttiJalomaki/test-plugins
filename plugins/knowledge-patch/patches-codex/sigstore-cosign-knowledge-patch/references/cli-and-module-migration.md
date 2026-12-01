# CLI and module migration

## Custom payload deprecation

The `--payload` flag is deprecated on `cosign sign` and `cosign verify`.
Migrate scripts that pass a custom payload before upgrading to v4, where
deprecated functionality is slated for removal. (Batch `3.1.2`.)

## Attestation output deprecation

The `--output-attestation` flag is deprecated. Use `--bundle` when migrating
an attestation workflow to write a Sigstore bundle. (Batch `3.1.2`.)

## Other deprecated flags and commands

The `--use-signing-config` flag is deprecated in v3.1.4.
(Batch `2026-10-sigstore-cosign-release-notes`.)

The `--offline` flag was deprecated in v3.0.3. The `--tlog-upload` and
`--rekor-entry-type` flags and the `cosign copy` and `cosign triangulate`
commands were deprecated in the v3.0 series. Check scripts for these
options and commands before a v4 migration. (Batch `3.1.2`.)

## Staging initialization

Use `cosign initialize --staging` to initialize with staging TUF metadata.
The `--out` option on `cosign initialize` was removed in v3.0.3.
(Batch `3.1.2`.)

## Equals signs in annotations

Annotation values may contain `=`. For example, `-a 'query=mode=release'`
sets `query` to `mode=release`. (Batch `3.1.2`.)

## Slot argument completion

Shell completion offers values for the `--slot` option.
(Batch `2026-10-sigstore-cosign-release-notes`.)
