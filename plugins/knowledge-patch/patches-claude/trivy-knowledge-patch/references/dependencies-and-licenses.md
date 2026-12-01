# Dependencies and Licenses

## Package identity and client/server metadata

### Package deduplication by path (0.65.0)

Package deduplication takes the file path into account, so copies found at different paths can be reported separately.

### Package relationship metadata (0.63.0)

Julia package analysis populates the `Relationship` field. Client/server scans preserve package `Relationship` values across RPC.

### Package analyzer provenance (0.69.0)

Package metadata includes `AnalyzedBy`, which identifies the analyzer that detected the package.

### Package build information (0.68.0)

Client/server scans preserve `buildInfo` in `BlobInfo`. Trivy includes build information as properties in SBOM output.

### Package repository class in client/server scans (0.72.0)

Client/server scans preserve a package's repository class when sending its metadata to the server.

## Maven repositories, settings, and resolution

### Maven snapshots

Trivy 0.53.0 uses `maven-metadata.xml` when resolving dependencies from remote Maven snapshot repositories.

### Maven remote repositories (0.68.0)

Java dependency resolution uses remote repositories declared in Maven `settings.xml`. For repositories in both `settings.xml` and `pom.xml`, releases and snapshots default to enabled when the corresponding `<enabled>` setting is omitted.

### Maven settings environment placeholders (0.64.0)

Java dependency analysis expands environment-variable placeholders throughout Maven `settings.xml`.

### Maven repository proxies (0.70.0)

Trivy uses the proxy configuration in Maven's `settings.xml` when resolving Java dependencies.

```xml
<settings>
  <proxies>
    <proxy>
      <id>repository-proxy</id>
      <active>true</active>
      <protocol>http</protocol>
      <host>proxy.example.com</host>
      <port>8080</port>
    </proxy>
  </proxies>
</settings>
```

### Maven repository mirrors (0.71.0)

Trivy honors the `<mirrors>` block in Maven's `settings.xml` when resolving Java dependencies.

### Maven mirrors in Trivy configuration (0.74.0)

Define Maven repository mirrors in `trivy.yaml` to direct Trivy's Java dependency resolution through those mirrors.

### Maven repository rate limits (0.71.0)

An HTTP 429 response from a remote Maven repository causes a fatal scan error when Trivy resolves dependencies from `pom.xml`.

### Maven managed versions (0.59.0)

Java dependency analysis applies versions from Maven `<dependencyManagement>` when a dependency uses `project.*` properties.

### Maven parent properties and repositories (0.69.0)

Maven dependency resolution inherits properties from parent POM fields and propagates repositories declared in upper POMs to dependencies.

### Maven dependency exclusions (0.70.0)

Java dependency resolution preserves declared exclusions during dependency processing.

### Unresolved Maven versions

Trivy 0.56.0 can report dependencies from `pom.xml` with an empty version when it cannot determine the version.

### Maven package IDs (0.69.0)

Package IDs for dependencies found through `pom.xml` incorporate the group, artifact, version, and root POM path. The same dependency can have distinct package IDs under different root POMs.

## JARs, Jenkins, Gradle, and sbt

### JAR manifest artifact properties (0.74.0)

Trivy reads artifact properties exclusively from the main section of `MANIFEST.MF`.

### Nested JAR digests (0.74.0)

Trivy records a file digest for each nested JAR, so consumers can identify the individual archives.

### JAR license discovery (0.72.0)

Trivy can identify licenses from `LICENSE` files packaged in a JAR and from license declarations in its embedded `pom.xml`.

### SPDX identifiers from JAR license URLs (0.74.0)

Trivy resolves license URLs to SPDX identifiers from the `Bundle-License` manifest header and from license `<url>` elements in Maven POMs.

### Jenkins plugin licenses (0.74.0)

Java license scans read license declarations from Jenkins plugin manifests.

### Gradle development dependencies (0.63.0)

Gradle lockfile analysis excludes development dependencies.

### sbt dependency lockfiles

Trivy 0.53.0 can scan sbt projects that use the `sbt-dependency-lock` plugin.

## JavaScript dependency graphs and manifests

### Node.js peer dependencies (0.59.0)

The Node.js dependency tree accounts for peer dependency relationships.

### Yarn root and workspace packages (0.62.0)

Yarn dependency analysis includes the root project and workspace packages in the package graph.

### npm workspace objects (0.67.0)

Trivy accepts object-form `workspaces` declarations when reading npm's `package-lock.json`.

### npm constraint comparison (0.65.0)

npm version constraint comparisons no longer apply prerelease-specific comparison logic.

### Invalid names in nested npm manifests (0.71.0)

Trivy silently skips subdirectory `package.json` files whose package names are invalid.

### Bun lockfiles (0.63.0)

JavaScript dependency scanning reads Bun's `bun.lock` file.

### Bun package arrays (0.64.0)

Dependency scanning correctly reads package arrays in `bun.lock`.

### pnpm package IDs (0.67.0)

Trivy uses the lockfile snapshot string as `Package.ID` for pnpm packages, so separate snapshots can have distinct package IDs.

### Multi-document pnpm lockfiles (0.72.0)

Trivy reads project dependencies from `pnpm-lock.yaml` files that contain multiple YAML documents.

### Overlapping pnpm workspace packages (0.74.0)

Dependency scanning supports pnpm workspaces with overlapping packages.

### pnpm license matching (0.68.0)

Trivy uses the default package ID format for pnpm license matching, including for packages with snapshot-specific IDs.

### npm lockfile licenses (0.69.0)

Trivy reads license metadata from `package-lock.json`.

### Legacy npm lockfile licenses (0.71.0)

Trivy reads license metadata in legacy formats when parsing npm lockfiles.

## Python dependency declarations and metadata

### uv dependency scanning (0.59.0)

Python scanning supports uv projects, including development and optional dependencies.

### Poetry v2 (0.60.0)

Python dependency scanning supports Poetry v2 projects.

### Poetry development dependencies (0.59.0)

Poetry analysis recognizes dependencies in the `dev` group so they can be excluded when scans omit development dependencies.

### Empty optional Poetry groups (0.70.0)

Poetry dependency scans handle optional groups that contain no dependencies.

### PEP 751 Python lockfiles (0.70.0)

Trivy reads `pylock.toml` for Python dependency scanning.

### Minimum versions for pip requirements

Starting in 0.55.0, Trivy uses the minimum version from a pip requirement range. For example, it evaluates `requests>=2.31.0` using version `2.31.0`.

### Python requirements with multiple version specifiers (0.70.0)

Trivy reads comma-separated version specifiers in a single `requirements.txt` entry, such as `requests>=2.31,<3`.

### License and line metadata for requirements files

Trivy 0.52.0 can report licenses and source line numbers for packages identified from `requirements.txt`.

### Python egg metadata (0.65.0)

Python package analysis reads package metadata from `.egg-info/METADATA`.

### PEP 621 dependency names (0.74.0)

Trivy normalizes dependency names when reading PEP 621 declarations in `pyproject.toml`.

## Go modules, binaries, and licenses

### Go 1.17 module manifests

Starting in Trivy 0.26.0, dependency scans can read `go.mod` for modules targeting Go 1.17 or later.

### Go standard library version from go.mod

When a `go.mod` file has a `toolchain` directive, Trivy 0.55.0 uses that directive to determine the `stdlib` package version for vulnerability matching.

```go
module example.com/app

go 1.22.0
toolchain go1.22.6
```

### Go 1.24 main-module versions (0.60.0)

Go binary scans can read the main module version from binaries built with Go 1.24 or later.

### Go binary pseudo-versions (0.69.0)

When a Go binary reports a pseudo-version, Trivy uses the version supplied through linker flags when available.

### Versions in Go binaries built with `-trimpath` (0.70.0)

Trivy can read version information from the ELF symbol table of Go binaries built with `-trimpath`.

### Go 1.26 experiment builds (0.70.0)

Go binary scans recognize the version format produced by Go 1.26 builds that use `GOEXPERIMENT`.

### Go dependency licenses (0.63.0)

Go license scanning searches both `GOPATH` and the project's `vendor/` directory, including vendored dependencies identified through `go.mod`.

## Cargo, Composer, and .NET projects

### Cargo root and workspace packages (0.62.0)

`Cargo.lock` analysis represents the root and workspace packages and their dependency relationships.

### Cargo workspace metadata (0.69.0)

Cargo scanning supports glob patterns in workspace member lists and resolves package versions inherited from the workspace.

### Composer development dependencies (0.69.0)

Composer scans can include development dependencies in the package inventory.

### .NET dependency graphs (0.68.0)

Trivy builds dependency graphs from `.deps.json` files, so scans can show dependency relationships for published .NET applications.

### .NET root project detection (0.74.0)

Trivy identifies the root project of a `.deps.json` file from its dependency graph.

### Self-contained .NET runtimes (0.72.0)

Trivy detects the runtime bundled with a self-contained .NET deployment.

## License selection, classification, and expressions

### Package types in license scans (0.65.0)

License scans honor the package types selected with `--pkg-types`, so you can scope license findings to the selected package types.

### Custom license classification (0.63.0)

License scanning applies custom classifications supplied in configuration, including to licenses identified from their text.

### Compound SPDX licenses (0.63.0)

License scanning supports SPDX license expressions such as `MIT OR Apache-2.0`.

### SPDX license exceptions (0.65.0)

Trivy's license parsing handles the SPDX `WITH` operator in expressions that attach an exception to a license.

### SPDX license expressions (0.68.0)

To ignore licenses in an SPDX expression, list their SPDX IDs individually. License category detection treats an expression joined by `WITH` as a single license.

### Canonical SPDX license IDs (0.69.0)

License normalization uses canonical SPDX identifiers for recognized licenses.

### Unlicensed package labels (0.68.0)

License normalization preserves the `unlicensed` label.

### GFDL license identifiers (0.65.0)

License analysis recognizes `GFDL-NIV-1.1` and `GFDL-NIV-1.2`.

### Debian package licenses (0.61.0)

License results omit empty license entries for `dpkg` packages.
