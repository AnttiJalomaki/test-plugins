# Documentation and Weaving

## Rd links, references, and rendering

### Rd links to S4 help and R manuals (r-4.6.0)

Use `\linkS4class[methods]{classRepresentation}` for class help in another package and `\linkS4methods` for method documentation. The cross-package class syntax requires a formal dependency such as `Depends: R (>= 4.6.0)`. Use `\manual{R-exts}{}` to link to the top of a manual or fill in the second argument with a specific node.

### Rd bibliographies (r-4.6.0)

Rd citations and references can be generated from R or BibTeX bibliographic databases. The default `bibstyle` now renders `$...$` math in `bibentry()` fields via Rd `\eqn` markup. See `RShowDoc("R-exts#Bibliographic-citations-and-references")` for the markup.

### Rd equation operators (r-4.6.1)

R's plain-text and legacy HTML Rd renderers recognize `\geq`, `\leq`, `\neq`, and `\ne` in simple equations such as `\eqn{x \leq y}`.

### Paragraphs in plain-text Rd help (2026-12-r-and-cran-documentation)

R 4.6.2 restores paragraph recognition in plain-text help (`Rd2txt`) when a paragraph starts with an unindented Rd comment.

## Vignettes, Sweave, and LaTeX

### Self-provided vignette engines (r-4.6.0)

`R CMD build` installs a package that provides its own vignette engine so the engine is available during the build.

### Sweave options from earlier chunks (r-4.6.0)

`RweaveLatex` accepts a variable from an earlier evaluated chunk as the value of a logical or numeric chunk option. `Rtangle` warns and uses the option's default when it encounters a weaving option set this way.

```text
<<setup, echo=FALSE>>=
show_code <- TRUE
@
<<example, echo=show_code>>=
1 + 1
@
```

### Independent Sweave weaving and tangling (r-4.6.0)

Set `ignore.on.weave = TRUE` to skip even parsing a chunk during weaving and still tangle it verbatim, or `ignore.on.tangle = TRUE` to leave a chunk out of tangled output. The aliases `weave = FALSE` and `tangle = FALSE` do the same, and `ignore = TRUE` skips both.

### Tangled Sweave files (r-4.6.0)

`Rtangle` accepts `chunk.sep` to set the separator between chunks and drops trailing blank lines in tangled scripts. With `split = TRUE`, set `extension` to a suffix without the dot, `TRUE` for the default extension, or `FALSE` for no extension.

### JSS LaTeX compatibility (r-4.6.1)

R's bundled `jss.cls` now works with `hyperref` 7.01q when typesetting articles with the `jss` class.
