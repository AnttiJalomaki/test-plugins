# CRAN Package Policy

## Licensing, ownership, and source availability

### Third-party copyright and authorship (cran-policy)

Preserve copyright and license statements for copied or derived code, including code from R itself, and credit its authors as contributors, preferably with `ctb` in `Authors@R`. Identify copyright holders other than the package authors with `cph` or a `Copyright` field that can refer to `inst/COPYRIGHTS`, and account for components downloaded at installation or during use.

### Redistributable licenses (cran-policy)

The package license must allow CRAN to distribute it in perpetuity, and updates must flag any license change. Open-source packages must keep their direct and indirect requirements free of restrictions on users or usage, including requirements on external software.

### Source for generated files (cran-policy)

Open-source packages must supply source or material readily convertible back to source for all components, including generated PDFs and Autoconf-generated `configure` scripts. For Java `.class` and `.jar` files, put the sources or instructions for obtaining them in a top-level `java/` directory.

### SPDX license analysis (r-4.6.0)

`tools::analyze_license()` now computes SPDX license identifiers.

### Package names and transfers (cran-policy)

Check proposed names case-insensitively against current and archived CRAN packages and current Bioconductor packages. CRAN names are normally permanent, and transferring a package requires written agreement from the previous maintainer unless CRAN has formally orphaned it.

## Dependencies and external components

### Dependency repositories (cran-policy)

Strong dependencies (`Depends`, `Imports`, `LinkingTo`) should be available on CRAN or in Bioconductor's software repository. For `Suggests` or `Enhances` outside those repositories and Bioconductor's annotation and experiment data repositories, list repository URLs comma-separated in `Additional_repositories` or describe other access in `Description`, and use the dependency conditionally in examples and tests if it is difficult to install on the major R platforms.

### Orphaned dependencies (cran-policy)

Keep orphaned CRAN packages out of direct and transitive strong dependencies. CRAN permits conditional use via `Suggests` but discourages it.

### Data, documentation, and tarball sizes (cran-policy)

Keep data and documentation within 5 MB each as a general rule and aim for a source tarball of at most 10 MB. When bundling third-party source would push the tarball over 10 MB, request a modest increase at submission so the source can ship with the package.

### External library installation (cran-policy)

Look for a suitably versioned installed library first, then prefer compiling bundled source and use a fixed source version if it is too large to bundle and must be downloaded. Use static libraries on Windows and macOS, and obtain CRAN's agreement before downloading precompiled software as a last resort.

### Installation and startup downloads (cran-policy)

Use secure transport for software or data downloads during installation or startup and set a sufficiently long timeout for downloads larger than a few MB.

## Installed files, diagnostics, and binary eligibility

### Persistent per-user files (cran-policy)

On R 4.0 or later, store user-specific data, configuration, and cache files in their respective `tools::R_user_dir()` directories, with an R version requirement or conditional use. Keep default storage small and actively manage the files, including removing outdated material.

### Compiler diagnostics (cran-policy)

Preserve compiler diagnostics and diagnostic information such as shared-object symbols, and keep R's stack checking enabled.

### Binary platform eligibility (cran-policy)

Windows and macOS binaries require CRAN dependencies to be available for the target platform and external software to be readily installable across the sub-architectures without pinning specific versions at build time or runtime. Checks must pass without errors across the available sub-architectures unless CRAN accepts results for the most important subset.

## Submissions, updates, and maintenance

### R versions for submission checks (cran-policy)

Create the source tarball using current R-patched or the current R release, then run `R CMD check --as-cran` on that exact tarball with current R-devel. If R-devel is unavailable, use current R-patched or the current release and explain the fallback in the submission.

### Maintainer confirmation (cran-policy)

If someone else submits a package, explain why and have the designated maintainer confirm the submission. Explain changes to the maintainer's email address and send a separate confirmation from the prior address to `CRAN-submissions@R-project.org` when possible, or explain why that address cannot send it.

### Reverse-dependency coverage (cran-policy)

Before an update, check reverse strong dependencies and reverse suggests, plus the recursive strong dependencies of those packages where possible. Use `tools::check_packages_in_dir()` with `reverse = list()` to run reverse-dependency checks and `tools::check_packages_in_dir_changes()` to compare check status.

```r
tools::package_dependencies(
  "ggplot2", reverse = TRUE, which = "most", recursive = "strong"
)
```

### Breaking updates (cran-policy)

Agree on significantly disruptive changes with CRAN well before publicizing them. For an API change that affects dependent packages, suggest changes to their maintainers at least two weeks before submission and identify the affected packages and the outreach in the submission.

### Resubmission timing and Apple Silicon checks (cran-policy)

For established packages, aim to submit updates at most once every one to two months and wait until the CRAN check page is fully updated after publication before submitting corrections, which can take at least 48 hours. Use macbuilder before resubmission if the check page shows a `macos-arm64` issue or an `M1mac` additional issue. [macbuilder](https://mac.r-project.org/macbuilder/submit.html)

### Archival at an R release (cran-policy)

A package with `R CMD check` errors when a new R `x.y.0` is released is normally archived unless the maintainer commits to and meets a firm update deadline. Check-result snapshots are available for packages archived since February 2018, with working links typically limited to listed additional issues. [Archived CRAN check results](https://cran-archive.r-project.org/web/checks/)
