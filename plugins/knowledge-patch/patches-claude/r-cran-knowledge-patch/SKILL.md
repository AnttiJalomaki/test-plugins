---
name: r-cran-knowledge-patch
description: Use for CRAN package policy and R 4.6.0 through R 4.6.2 changes in package builds, native code, documentation, language and runtime behavior, statistics, and graphics.
---

# R and CRAN Knowledge Patch

## Reference index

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
- [Attributes on `NULL` and primitive functions](references/language-and-runtime.md#attributes-on-null-and-primitive-functions)
- [Namespace argument and version validation](references/language-and-runtime.md#namespace-argument-and-version-validation)
- [Tcl/Tk child commands](references/language-and-runtime.md#tcltk-child-commands)
- [Graphics device API version](references/statistics-and-graphics.md#graphics-device-api-version)

## Common workflows

- Submit or update a CRAN package. [Submitting and updating packages](references/cran-policy.md#submitting-and-updating-packages)
- Prepare package sources and dependencies. [Preparing package sources and dependencies](references/cran-policy.md#preparing-package-sources-and-dependencies)
- Build, sign, or check packages. [Binary packages and tarballs](references/package-build-and-native-code.md#binary-packages-and-tarballs) and [Build and check tools](references/package-build-and-native-code.md#build-and-check-tools)
- Write Rd help or work with Sweave chunks. [Rd help, links, and citations](references/documentation-and-weaving.md#rd-help-links-and-citations) and [Sweave](references/documentation-and-weaving.md#sweave)
- Run Wilcoxon tests or review model diagnostics. [Tests and model diagnostics](references/statistics-and-graphics.md#tests-and-model-diagnostics)
