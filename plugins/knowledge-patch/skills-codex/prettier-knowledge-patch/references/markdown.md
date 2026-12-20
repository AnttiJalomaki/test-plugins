# Markdown, MDX, and front matter

## Lists, headings, and blockquotes

### Loose nested lists in Markdown and MDX
Version boundary: Changed in 3.8.4

Prettier preserves the blank line between a list item and its nested list, keeping loose lists loose.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Markdown ordered-list numbering cap
Version boundary: Changed in 3.9.5

Prettier caps ordered-list renumbering at 999,999,999 so the output remains a valid CommonMark list. Numerals already above the cap remain unchanged as text.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Indented code blocks in Markdown list items
Version boundary: Changed in 3.9.7

Prettier preserves the indentation of continuation lines in indented code blocks inside list items, including task-list items.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Markdown setext headings
Version boundary: Changed in 3.9.0

Prettier preserves headings underlined with `=` or `-`, including multiline headings. If it unindents a paragraph continuation that could become a setext underline, it escapes the marker.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Multiline setext headings in Markdown blockquotes
Version boundary: Changed in 3.9.7

Prettier preserves the line break and `>` marker on a continuation line of a quoted setext heading.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Escaped greater-than signs in Markdown blockquotes
Version boundary: Changed in 3.9.7

Prettier preserves a single escaped `\>` in quoted text, as in `> **test**\>`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Text, punctuation, and links

### Katakana punctuation in Markdown
Version boundary: Changed in 3.4.2

Prettier treats `゠` (U+30A0) and `・` (U+30FB) as CJK punctuation. With `proseWrap: "never"`, unwrapping text such as `C言語・C++・Go・Rust` keeps the middle dots adjacent to the terms.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Fullwidth tilde in Markdown
Version boundary: Changed in 3.5.0

Prettier treats `～` (U+FF5E FULLWIDTH TILDE) as CJK punctuation. With `proseWrap: "never"`, it no longer inserts a space after the tilde in ranges such as `60～100点`.

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### Single tildes in Markdown
Version boundary: Changed in 3.9.7

Prettier preserves single-tilde spans such as `H~2~O` for Markdown dialects that use them for subscripts. It treats only double tildes as strikethrough, matching GitHub.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Literal dollar signs in Markdown
Version boundary: Changed in 3.9.9

Prettier fixes cases where the Markdown parser interprets literal `$` in prose as math syntax.

Source: <https://github.com/prettier/prettier/releases/tag/3.9.9>

### Markdown wiki-link aliases
Version boundary: Changed in 3.9.5

Prettier preserves the alias in wiki links such as `[[Foo:Bar]]`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Markdown empty destinations with titles
Version boundary: Changed in 3.9.5

Prettier keeps the empty destination marker `<>` in inline links and images with a title, preserving the meaning of constructs such as `[link](<> "title")`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Liquid in Markdown

### Multiline Liquid expressions in Markdown
Version boundary: Changed in 3.9.3

Prettier preserves the closing `}}` when a Liquid expression such as `{{ page.title }}` spans two lines and text follows the delimiter.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Liquid blocks after Markdown tables
Version boundary: Changed in 3.9.7

A Liquid block that starts immediately after a Markdown table stays separate from the table. Prettier previously could format the opening line of a `{% ... %}` block as another table row.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Liquid objects in Markdown paragraphs
Version boundary: Changed in 3.9.8

When a Liquid object such as `{{jsxref("TypeError")}}` starts a continuation line, Prettier keeps it in the same Markdown paragraph.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Front matter and code fences

### Explicit language in Markdown front matter
Version boundary: Changed in 3.3.1

Prettier preserves the explicit language in a front matter opener such as `---yaml`.

```markdown
---yaml
title: Hello
---
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### TOML front matter parser inference
Version boundary: Added in 3.7.0

Prettier can infer a TOML parser for front matter in Markdown, HTML, and CSS files when an appropriate plugin is available.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Angular code fences in Markdown
Version boundary: Added in 3.8.0

Use `angular-html` for Angular templates and `angular-ts` for TypeScript with inline Angular templates. Prettier formats the Angular syntax in both kinds of fences.

````markdown
```angular-html
<p>Hello, {{ name }}!</p>
```
````

Source: <https://prettier.io/blog/2026/01/14/3.8.0>

### LWC code fences in Markdown
Version boundary: Added in 3.9.0

Use the `lwc` fence label to format Lightning Web Components templates inside Markdown.

````markdown
```lwc
<test-this attr={test}> Awesome </test-this>
```
````

Source: <https://prettier.io/blog/2026/06/27/3.9.0>
