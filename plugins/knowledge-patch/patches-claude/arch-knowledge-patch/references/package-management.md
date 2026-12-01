# Package Management

## Pacman configuration and diagnostics

### Remove retired repositories from pacman.conf (`2025-h1-platform`)

Arch removed the empty `[community]`, `[community-testing]`, `[testing]`, `[testing-debug]`, `[staging]`, and `[staging-debug]` repositories on 2025-03-01. Remove their entries from `/etc/pacman.conf` to avoid database sync errors, using the `.pacnew` shipped with `pacman>=6.0.2-7` as a reference.

### Require signatures by default (`7.1.0`)

Pacman now defaults to `SigLevel = Required` for both repository databases and packages. If you leave `SigLevel` unset, both must have valid signatures.

### See dependency cycles in debug output (`7.1.0`)

Pacman now logs dependency-cycle messages at debug level. Add `--debug` to the affected command to see them.

### Detect unknown sync groups (`7.1.0`)

`pacman -Sg group-name` now prints an error when the requested group is unknown.

## Download permissions, sandboxing, and signatures

### Give the download user access to local repositories (`7.0.0`)

Pacman can drop privileges for downloads using the `DownloadUser` setting and places downloads in a temporary directory owned by that account. Merge the pacman configuration `.pacnew` to apply Arch's new default. For local repositories, set the repository tree's group to `alpm` and ensure the download user can read the repository files and traverse every directory in the path (`+x`).

```sh
chown -R :alpm /path/to/local/repo
```

### Control the Linux download sandbox (`7.0.0`)

On Linux, pacman confines downloader writes to the download directory. Set `DisableSandbox` in the `[options]` section of `pacman.conf` or pass `--disable-sandbox` to pacman to disable this write restriction.

### Control the downloader sandbox more precisely (`7.1.0`)

The download sandbox now restricts system calls, and pacman exposes finer-grained sandbox controls in `pacman.conf` and on the command line.

### Fetch repository databases and signatures from the same location (`7.0.0`)

Pacman now downloads a repository database and its signature from the same location. This also fixes database signature downloads when using `XferCommand`.

## Maintain repository databases

### Initialize an empty repository database (`7.0.0`)

Run `repo-add` with only the database filename to create a repository database before you have packages to add.

```sh
repo-add local.db.tar.gz
```

### Wait for the repository database lock (`7.1.0`)

Pass `--wait-for-lock` to `repo-add` to wait for the repository database lock before updating the database.

```sh
repo-add --wait-for-lock local.db.tar.gz example-1.0-1-x86_64.pkg.tar.zst
```

## Makepkg configuration and source handling

### Remove reliance on GITFLAGS (`7.0.0`)

Makepkg 7.0 removes `GITFLAGS` support. Review packaging workflows that rely on it to pass flags to Git when fetching sources.

### Set BUILDENV in makepkg configuration (`7.0.0`)

Makepkg prevents PKGBUILDs from overriding `BUILDENV`. Set it in `makepkg.conf`.

### Update packages that use !buildenv (`7.0.0`)

`options=(!buildenv)` in a PKGBUILD now leaves `MAKEFLAGS` and `CHOST` active. Review builds that relied on this option to suppress either setting.

### Set OPTIONS in makepkg configuration (`7.1.0`)

Set global `OPTIONS` in `makepkg.conf`. Makepkg now prevents a PKGBUILD from changing that variable.

### Configure Git for makepkg (`7.1.0`)

Put Git settings that makepkg needs in `/etc/makepkg.d/gitconfig`, the only Git configuration file it now uses.

### Refresh affected Git source checksums (`7.0.0`)

Makepkg stabilizes Git source checksums for repositories that use `.gitattributes` and removes dependence on the user's Git configuration. If an existing PKGBUILD's Git source checksum changes, regenerate and verify the checksum once.

### Use the drop-in for PYTHON_HASHSEED handling (`7.1.0`)

Makepkg's handling of `PYTHON_HASHSEED` moves to the `libmakepkg-dropins` project. If your build relies on that handling, use the corresponding drop-in.

### Set makepkg parallelism with NPROC (`7.1.0`)

Set `NPROC` in `makepkg.conf` to control parallel operations performed by makepkg itself, such as stripping package files.

```bash
NPROC=4
```

## Package metadata and architecture-specific builds

### Attach generic package metadata (`7.1.0`)

Use the `xdata` field in a PKGBUILD to attach generic package metadata.

### Set architecture-specific packaging options (`7.1.0`)

Use `options_$arch` in a PKGBUILD to set packaging options for a specific architecture. For example, disable stripping on x86-64.

```bash
options_x86_64=(!strip)
```

### Define architecture-specific split packages (`7.1.0`)

A split PKGBUILD can now build different subpackages for different architectures.

### Keep PKGBUILD architecture values unique (`7.1.0`)

List each architecture only once in the PKGBUILD's `arch` array. Makepkg now prevents repeated values.

## Package-source licensing

### 0BSD licensing for Arch package sources (`2024-11`)

Under RFC 40, Arch Linux announced plans to license all of its package sources, including `PKGBUILD` files, under `0BSD`. Starting 2024-11-19, Arch planned to send each contributor one email listing all their contributions over the course of a week.

- If you agree to the change, no action is required.
- To object, reply to the notification email.
- If you contributed and missed the notification, contact `package-sources-licensing@archlinux.org`.
