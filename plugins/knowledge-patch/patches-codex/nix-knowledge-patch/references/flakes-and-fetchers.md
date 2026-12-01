# Flakes and Fetchers

Read each entry with its release or state-version condition. Batch labels attribute the guidance; historical migrations retain their original release context.

## Input references, registries, and locking

### Channel URL migration

*Batch: 2.33.0.*

Nix now uses `https://channels.nixos.org/` in place of `https://nixos.org/channels/` throughout. The old URLs currently redirect to the new host.

### Custom hosts in locked flake references

*Batch: 2.29.0.*

The `host` attribute of `github:` and `gitlab:` references is preserved when serializing them to URLs for a lock file, so references to custom hosts remain valid.

### Lazy attributes in `builtins.flakeRefToString`

*Batch: 2.34.0-update-2.*

`builtins.flakeRefToString` accepts computed attribute values in a flake reference, such as a GitHub `owner` assembled from strings.

### Lock a NixOS channel tarball as a flake input

*Batch: nixos-25.05.*

The channel server now implements the Lockable HTTP Tarball Protocol, so a flake can pin the channel tarball in its lock file.

```nix
inputs.nixpkgs.url = "https://channels.nixos.org/nixos-25.05/nixexprs.tar.xz";
```

### Nested pins when changing a flake input

*Batch: 2.31.0.*

When a flake input's reference changes, Nix uses that input's own lock file for nested dependencies. Changing the reference for `a` now picks the revision of `a/b` pinned by the new `a` when it provides one.

### Path arguments to `builtins.getFlake`

*Batch: 2.35.2.*

Use `builtins.getFlake ./subflake` to load a relative subflake. The argument must resolve within the store's view of the source tree, which can include a flake input that has been hashed but has yet to be physically copied.

### Registries used to generate flake locks

*Batch: 2.26.0.*

When generating a lock file, Nix resolves indirect inputs through the global registry and command-line `--override-flake` mappings. User and system registry entries no longer affect that resolution, so declare an explicit input URL when the flake needs a specific source.

```nix
inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.11";
```

### Relative flake inputs within a repository

*Batch: 2.26.0.*

A flake can refer to another flake in the same repository via a path relative to the referring flake. Lock files that record relative path inputs require Nix 2.26 or newer.

```nix
inputs.foo.url = "path:./foo";
```

### Resolve a flake registry entry

*Batch: 2.33.0.*

`nix registry resolve` prints the flake reference to which a registry input name resolves.

```sh
nix registry resolve nixpkgs
```

### Reuse of flakes already in the store

*Batch: 2.29.0.*

A flake reference such as `path:/nix/store/...` now reuses the existing store path. This avoids duplicate store entries when a system registry pins a flake to a store path.

### Source information for non-flake inputs

*Batch: 2.30.0.*

Inputs with `flake = false` now expose `sourceInfo` and accept `?dir=subdir`, so their `outPath` can point inside the source at `sourceInfo.outPath`. Relative non-flake inputs inherit their parent's `sourceInfo`, restoring nested relative inputs affected by the 2.28 regression.

```nix
inputs.nixpkgsLib = {
  url = "github:NixOS/nixpkgs?dir=lib";
  flake = false;
};
```

## Git repositories, submodules, and LFS

### Explicit `HEAD` in `builtins.fetchGit`

*Batch: 2.32.0-update-2.*

Passing `ref = "HEAD"` to `builtins.fetchGit` works again in the 2.32 series.

```nix
builtins.fetchGit {
  url = "https://github.com/NixOS/nix.git";
  ref = "HEAD";
}
```

### Flake-declared Git submodules

*Batch: 2.27.0.*

A Git-backed flake can declare that it needs submodules, so callers can fetch it without supplying the `submodules` option themselves.

```nix
{
  inputs.self.submodules = true;
}
```

### Git fetch metadata

*Batch: 2.35.2.*

The Git fetcher accepts explicit `revCount` and `lastModified` without eagerly validating them. If omitted, `revCount` is computed when read.

### Git LFS fetching and SSH settings

*Batch: 2.27.0.*

Enable Git LFS when fetching a repository with `lfs = true` on the fetcher or `lfs=1` in a Git flake URL. A flake can also request LFS for its own repository with `inputs.self.lfs = true;` in `flake.nix`.

```sh
nix flake prefetch 'git+ssh://git@github.com/Apress/repo-with-large-file-storage.git?lfs=1'
```

*Batch: 2.31.0.*

Git LFS fetching over SSH now honors `NIX_SSHOPTS` and the port in the Git URL. Nix uses the `git-lfs-authenticate` response to locate the LFS API when it runs on a port other than 443.

### GitHub fetcher query validation

*Batch: 2.35.2.*

The `github:` fetcher now errors on invalid URL parameters such as `tag`. Check query parameters in existing flake references when upgrading.

### SCP-style Git URLs

*Batch: 2.35.2.*

`builtins.fetchGit` and Git-type inputs also accept SCP-style URLs. Nix passes `~` through for remote home directory paths and accepts bracketed IPv6 addresses.

```nix
builtins.fetchGit "user@[::1]:~/repo"
builtins.fetchTree { type = "git"; url = "host:/path/to/repo"; }
```

## Source realization, tarballs, and URL fetching

### Absolute paths for local tarball URLs

*Batch: 2.34.0.*

Use an absolute path for tarball references with the `file:` scheme, such as `file:///srv/nix/source.tar.gz`. Nix rejects relative `file:` tarball paths.

### Clone tarball flakes

*Batch: 2.33.0.*

`nix flake clone` accepts all flake input types, including tarball flakes.

### Empty archives in `nix-prefetch-url`

*Batch: 2.34.0-update-2.*

`nix-prefetch-url --unpack` checks for empty archives during prefetching, avoiding a crash on empty input.

### Lazy copies of source trees

*Batch: 2.35.2.*

Flakes and `builtins.fetchTarball` can return a store path before its contents are physically copied into the store. Evaluation can read from the flake's `outPath`, and passing that path with its string context as a derivation input causes Nix to realize the source. `builtins.storePath` can also defer substitution for these paths.

### Substitution for hash-pinned fetches

*Batch: 2.32.0.*

The legacy `builtins.fetchTarball` and `builtins.fetchurl` can again fetch a matching store path from a substituter when given an expected hash.

### TLS verification for build-time URL fetches

*Batch: 2.25.0.*

The build-time fetcher `builtin:fetchurl`, exposed as `<nix/fetchurl.nix>`, now verifies TLS certificates. Fetches from HTTPS servers with invalid certificates fail.

## Prefetching, archiving, checking, and development

### Build a flake formatter

*Batch: 2.29.0.*

`nix formatter build` builds and links the current flake's formatter, then prints the full path to its executable.

```sh
nix formatter build
```

### Development shells with a non-flake Nixpkgs input

*Batch: 2.34.0.*

`nix develop` can run when the flake sets `inputs.nixpkgs.flake = false`.

### Flake check output realization and links

*Batch: 2.32.0.*

`nix flake check` skips downloading check outputs that a substituter can provide. If a later CI step needs those outputs in the store, build the checks explicitly.

*Batch: 2.35.2.*

Use `--print-out-paths` to print check outputs and `--out-link` to create links. Links are opt-in.

```sh
nix flake check --print-out-paths --out-link ./check-result
```

### Output links from `nix flake prefetch`

*Batch: 2.27.0.*

Pass `--out-link` to create a symlink to the prefetched flake source in the store.

```sh
nix flake prefetch --out-link ./source .
```

### Partial output from `nix flake show`

*Batch: 2.29.0.*

`nix flake show` skips outputs that require import from derivation during evaluation and continues displaying the other outputs.

### Prefetch all flake inputs

*Batch: 2.31.0.*

`nix flake prefetch-inputs` fetches every input in parallel, including inputs that normal evaluation might leave unfetched.

```sh
nix flake prefetch-inputs .
```

### Signature checks when archiving flakes

*Batch: 2.30.0.*

`nix flake archive` now accepts `--no-check-sigs` when copying flake sources to a store.

```sh
nix flake archive --to ssh://builder --no-check-sigs .
```
