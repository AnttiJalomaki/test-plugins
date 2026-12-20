---
name: r-cran-knowledge-patch
description: "R and CRAN"
---

# R and CRAN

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
- [Graphics device API version](references/package-build-and-native-code.md#graphics-device-api-version)
- [Attributes on `NULL` and primitive functions](references/language-and-runtime.md#attributes-on-null-and-primitive-functions)
- [Namespace argument and version validation](references/language-and-runtime.md#namespace-argument-and-version-validation)
- [Tcl/Tk child commands](references/language-and-runtime.md#tcltk-child-commands)
- [Symbols passed to `all()`](references/language-and-runtime.md#symbols-passed-to-all)

## Common workflows

- [Check a CRAN submission](references/cran-policy.md#r-versions-for-submission-checks) and [check reverse dependencies](references/cran-policy.md#reverse-dependency-checks).
- [Coordinate disruptive updates and API changes](references/cran-policy.md#disruptive-updates-and-api-changes).
- [Build and distribute binary packages](references/package-build-and-native-code.md#binary-packages-and-tarballs).
- [Write Rd help](references/documentation-and-weaving.md#rd-and-r-manuals) and [configure Sweave and LaTeX](references/documentation-and-weaving.md#sweave-and-latex).
- Review [date and time handling](references/language-and-runtime.md#dates-and-times) and [statistical tests and model diagnostics](references/statistics-and-graphics.md#tests-and-model-diagnostics).
