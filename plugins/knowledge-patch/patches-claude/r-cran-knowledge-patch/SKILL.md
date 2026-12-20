---
name: r-cran-knowledge-patch
description: Use for CRAN package policy and R 4.6.0–4.6.2 changes when building, checking, submitting, or documenting packages or updating R code.
---

# R and CRAN

## References

- [CRAN Package Policy](references/cran-policy.md)
- [Documentation and Weaving](references/documentation-and-weaving.md)
- [Language and Runtime](references/language-and-runtime.md)
- [Package Builds and Native Code](references/package-build-and-native-code.md)
- [Statistics and Graphics](references/statistics-and-graphics.md)

## Breaking changes and deprecations

- R 4.6.0 package builds and native code. [C++ defaults and retired settings](references/package-build-and-native-code.md#default-c-standard-and-retired-c1114-settings), [C API removals and header changes](references/package-build-and-native-code.md#c-api-removals-and-header-changes), [warnings for non-API C entry points](references/package-build-and-native-code.md#warnings-for-non-api-c-entry-points), and [graphics device API version](references/statistics-and-graphics.md#graphics-device-api-version).
- R 4.6.0 runtime changes. [Attributes on `NULL` and primitive functions](references/language-and-runtime.md#attributes-on-null-and-primitive-functions) and [namespace argument and version validation](references/language-and-runtime.md#namespace-argument-and-version-validation).
- R 4.6.0 Tcl/Tk deprecations. [Tcl/Tk child commands](references/language-and-runtime.md#tcltk-child-commands).
- R 4.6.1 runtime changes. [Symbols passed to `all()`](references/language-and-runtime.md#symbols-passed-to-all).

## Common workflows

- Submit or resubmit a CRAN package. [Submission checks, maintainer confirmation, and resubmission](references/cran-policy.md#submission-and-resubmission).
- Update a CRAN package. [Reverse-dependency checks](references/cran-policy.md#reverse-dependency-checks) and [disruptive updates and API changes](references/cran-policy.md#disruptive-updates-and-api-changes).
- Build and verify packages. [Binary repositories and package verification](references/package-build-and-native-code.md#binary-repositories-and-package-verification).
- Write package documentation. [Rd links and citations](references/documentation-and-weaving.md#rd-links-and-citations) and [Sweave and tangle output](references/documentation-and-weaving.md#sweave-and-tangle-output).
- Run Wilcoxon tests. [Wilcoxon inference](references/statistics-and-graphics.md#wilcoxon-inference).
