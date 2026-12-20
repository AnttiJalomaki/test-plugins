---
name: r-cran-knowledge-patch
description: "R and CRAN"
---

# R and CRAN

Load the relevant reference when preparing or checking a CRAN submission, updating package builds or native code, or checking behavior across R 4.6.0–4.6.2.

## References

- [CRAN Package Policy](references/cran-policy.md)
- [Documentation and Weaving](references/documentation-and-weaving.md)
- [Language and Runtime](references/language-and-runtime.md)
- [Package Builds and Native Code](references/package-build-and-native-code.md)
- [Statistics and Graphics](references/statistics-and-graphics.md)

## Breaking changes and deprecations

- [Default C++ standard and retired C++11/14 settings](references/package-build-and-native-code.md#default-c-standard-and-retired-c1114-settings)
- [C API removals and header changes](references/package-build-and-native-code.md#c-api-removals-and-header-changes)
- [Warnings for non-API C entry points](references/package-build-and-native-code.md#warnings-for-non-api-c-entry-points)
- [Native access to character data and ALTREP](references/package-build-and-native-code.md#native-access-to-character-data-and-altrep)
- [Graphics device API version](references/statistics-and-graphics.md#graphics-device-api-version)
- [Attributes on `NULL` and primitive functions](references/language-and-runtime.md#attributes-on-null-and-primitive-functions)
- [Namespace argument and version validation](references/language-and-runtime.md#namespace-argument-and-version-validation)
- [Symbols passed to `all()`](references/language-and-runtime.md#symbols-passed-to-all)
- [Tcl/Tk child commands](references/language-and-runtime.md#tcltk-child-commands)

## Common workflows

- For a CRAN submission, see [R versions for submission checks](references/cran-policy.md#r-versions-for-submission-checks) and [maintainer confirmation](references/cran-policy.md#maintainer-confirmation).
- For a package update, see [reverse-dependency checks](references/cran-policy.md#reverse-dependency-checks) and [disruptive updates and API changes](references/cran-policy.md#disruptive-updates-and-api-changes).
- For binary packages, see [custom binary package types](references/package-build-and-native-code.md#custom-binary-package-types), [build timestamps](references/package-build-and-native-code.md#binary-package-build-timestamps), [integrity manifests](references/package-build-and-native-code.md#package-integrity-manifests), and [signatures](references/package-build-and-native-code.md#signatures-for-tar-based-packages).
- For documentation, see [S4 documentation links](references/documentation-and-weaving.md#links-to-s4-documentation-in-other-packages), [Rd links to R manuals](references/documentation-and-weaving.md#rd-links-to-r-manuals), and [Sweave](references/documentation-and-weaving.md#sweave-and-tangled-output).
