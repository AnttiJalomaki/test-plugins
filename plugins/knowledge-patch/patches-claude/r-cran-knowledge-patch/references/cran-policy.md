# CRAN Package Policy

## Submitting and updating packages

### R versions for submission checks
Version boundary: unversioned, documented as of 2026-12-20

Run `R CMD check --as-cran` on the exact tarball you will upload. Use current R-devel if possible, or use current R-patched or the current R release and explain in the submission why you could not use R-devel.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Maintainer confirmation
Version boundary: unversioned, documented as of 2026-12-20

If someone else submits a package, explain why and have the designated maintainer confirm the submission. Explain any maintainer email change and, if possible, send confirmation from the previous address in a separate email to `CRAN-submissions@R-project.org`, or explain why confirmation from that address is unavailable.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Package names and maintainer transfers
Version boundary: unversioned, documented as of 2026-12-20

A proposed name should avoid case-insensitive collisions with all current and past CRAN packages and with current Bioconductor packages. CRAN generally does not permit renaming, and a takeover should have the previous maintainer's written agreement unless CRAN has formally orphaned the package.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Reverse-dependency checks
Version boundary: unversioned, documented as of 2026-12-20

For updates, check that dependent packages still pass `R CMD check`, especially your own packages. If possible, cover reverse strong dependencies, reverse suggests, and the recursive strong dependencies of these.

```r
tools::package_dependencies("ggplot2", reverse = TRUE, which = "most", recursive = "strong")
```

Source: <https://cran.r-project.org/web/packages/policies.html>

### Disruptive updates and API changes
Version boundary: unversioned, documented as of 2026-12-20

Significantly disruptive changes must be agreed with CRAN maintainers well before publicity, and CRAN prohibits new packages that provide compatibility versions of existing packages. For an API change that affects dependents, CRAN expects you to contact affected maintainers, suggest changes, allow at least two weeks and ideally longer before submitting, and identify the affected packages in the submission email and confirm their maintainers were informed.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Timing of resubmissions
Version boundary: unversioned, documented as of 2026-12-20

While an upload is pending and you are awaiting a CRAN maintainer's reply, you should hold off on further uploads for that package. After publication, the package's CRAN check page can take at least 48 hours to finish updating, and you should wait for it to finish before submitting corrections.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Apple Silicon resubmission checks
Version boundary: unversioned, documented as of 2026-12-20

If the CRAN check page reports a `macos-arm64` issue or lists an `M1mac` additional issue, the package should be checked with macbuilder before resubmission.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Archival at an R release
Version boundary: unversioned, documented as of 2026-12-20

When a new R `x.y.0` release arrives, CRAN will archive packages with a check error or exceptionally update them itself, unless the maintainer sets and meets a firm deadline for an update. For packages archived since February 2018, CRAN provides a snapshot of the check results at archival under `https://cran-archive.r-project.org/web/checks/`.

Source: <https://cran.r-project.org/web/packages/policies.html>

## Preparing package sources and dependencies

### Source for generated files
Version boundary: unversioned, documented as of 2026-12-20

Under CRAN policy, open-source packages must supply source or an easily reversible form for all components, including generated PDFs and `configure` scripts. Sources for Java `.class` and `.jar` files should be in a top-level `java` directory, which may instead explain how to obtain them.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Licenses and required software
Version boundary: unversioned, documented as of 2026-12-20

An open-source package on CRAN must grant CRAN distribution rights in perpetuity, and a license change must be highlighted on submission. Such a package must avoid even indirect requirements on packages or external software that restrict users or usage.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Dependency repositories
Version boundary: unversioned, documented as of 2026-12-20

Strong dependencies should be available on CRAN or in Bioconductor's software repository. For `Suggests` or `Enhances` dependencies outside those repositories and Bioconductor's annotation and experiment data repositories, specify repository URLs as a comma-separated list in `Additional_repositories` or describe other means of access in `Description`.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Orphaned dependencies
Version boundary: unversioned, documented as of 2026-12-20

Orphaned CRAN packages should be avoided as direct or indirect requirements in `Depends`, `Imports`, or `LinkingTo`. CRAN allows them in `Suggests` when used conditionally and discourages even this use.

Source: <https://cran.r-project.org/web/packages/policies.html>

### External libraries
Version boundary: unversioned, documented as of 2026-12-20

Installation should first look for a suitable installed version of a third-party library, and bundling its source for compilation is preferred when needed. If the source is too large to bundle, installation may download a fixed version, but downloading precompiled software should be a last resort agreed with CRAN, and Windows and macOS require static libraries.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Tarball size when bundling third-party source
Version boundary: unversioned, documented as of 2026-12-20

Source tarballs should stay within 10 MB if possible. CRAN prefers bundling third-party source to downloading it at installation, and you can request a modestly higher limit at submission if bundling requires it.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Binary package eligibility
Version boundary: unversioned, documented as of 2026-12-20

For Windows and macOS binaries, all CRAN package dependencies must be available on the platform, and CRAN installs dependencies from other repositories at its discretion. External software must be easy to install on all sub-architectures without pinning a specific version, the installed binary should avoid a dependency on a specific version, and `R CMD check` must pass without errors on all available sub-architectures unless CRAN accepts the most important ones.

Source: <https://cran.r-project.org/web/packages/policies.html>

## Package behavior

### Persistent per-user files
Version boundary: unversioned, documented as of 2026-12-20

On R 4.0 or later, CRAN packages may store per-user data, configuration, and caches in the corresponding directories returned by `tools::R_user_dir()`. Declare the R version dependency or use the directories conditionally, keep default sizes as small as possible, and actively manage the contents, including removing outdated material.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Unavailable Internet resources
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages that use Internet resources, including ports on `localhost`, should fail gracefully with an informative message if a resource is unavailable or has changed, without triggering a check warning or error.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Website rate limits
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages must minimize use of external resources and avoid website rate-limit errors such as HTTP 429 and 403. Account for other packages that may use the same resource.

Source: <https://cran.r-project.org/web/packages/policies.html>

### User confirmation before sending session information
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages should obtain user confirmation before sending information about the R session to the maintainer’s site or a third-party site.

Source: <https://cran.r-project.org/web/packages/policies.html>

### External software in examples and tests
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages should start external software such as a browser or PDF viewer during examples or tests only if they explicitly close that specific instance afterward.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Package content and output
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages should neither contain nor display material that could be considered divisive or cause offense, such as political slogans.

Source: <https://cran.r-project.org/web/packages/policies.html>

## Native code in CRAN packages

### Public API use in packages
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages should use only the public API, avoiding native entry points that installed headers do not declare as API, `.Internal()`, and `.Call()` or similar calls into base packages. They should avoid accessing undocumented or internal objects in base packages through `:::` or any other means, since these uses can break even in patched versions of R.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Stack checking
Version boundary: unversioned, documented as of 2026-12-21

CRAN packages must not disable stack checking in the R process that loads them.

Source: <https://cran.r-project.org/web/packages/policies.html>

### Compiler diagnostics
Version boundary: unversioned, documented as of 2026-12-20

CRAN packages should avoid attempts to suppress compiler diagnostics or remove diagnostic information such as symbols in shared objects.

Source: <https://cran.r-project.org/web/packages/policies.html>
