# Prettier parsers and plugin APIs

## Parser installation

### OXC parsers for JavaScript and TypeScript

Version boundary: Added in 3.6.0

Install `@prettier/plugin-oxc` separately and add it to `plugins` in `.prettierrc`. It provides `oxc` for JavaScript and `oxc-ts` for TypeScript.

```yaml
plugins: ["@prettier/plugin-oxc"]
```

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Hermes parser for Flow

Version boundary: Added in 3.6.0

Install `@prettier/plugin-hermes` separately and configure `plugins: ["@prettier/plugin-hermes"]` in `.prettierrc` to load the `hermes` parser for Flow. The release announced plans to make `hermes` the Flow default and remove `babel-flow` in v4.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Yuku plugin for JavaScript and TypeScript

Version boundary: Added in 3.9.6

Install the official `@prettier/plugin-yuku` package separately and add it to `plugins` in `.prettierrc`. It provides the `yuku` parser for JavaScript and `yuku-ts` for TypeScript.

```json
{ "plugins": ["@prettier/plugin-yuku"] }
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Parser inference and preprocessing

- [File URLs for plugins and explicit config files](configuration.md#file-urls-for-plugins-and-explicit-config-files)
- [Configured plugins in file information](cli-and-api.md#configured-plugins-in-file-information)

### Full-path language detection in plugins

Version boundary: Added in 3.6.0

A plugin language can define `isSupported({ filepath })` and return a boolean to match against the full path during parser inference. The file may not exist, and API callers may supply a path that is invalid.

```js
export const languages = [
  {
    name: "foo",
    parsers: ["foo"],
    isSupported: ({ filepath }) => filepath.includes(".foo"),
  },
];
```

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Plugin precedence during parser inference

Version boundary: Changed in 3.6.0

Parser inference checks plugin languages before built-in languages. A configured plugin that registers `.js` can therefore supply the inferred parser for a JavaScript file.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Asynchronous parser preprocessing

Version boundary: Changed in 3.7.0

A plugin parser’s `preprocess()` can return a `Promise`, matching the printer’s preprocessing hook. The release still recommends putting asynchronous work in the parser’s `parse()` because support for the parser’s `preprocess()` may be removed in the future.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

## Printers, AST paths, and comments

### Nullish paths in `AstPath.call()`

Version boundary: Changed in 3.7.0

`AstPath.call()` can traverse paths with nullish intermediate properties without throwing. For example, `path.call(() => path.node?.type === "Foo", "foo", "bar")` can check the node even when `foo` is absent.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Comment attachment with ancestors

Version boundary: Changed in 3.7.0

The printer hook `canAttachComment(node, ancestors)` receives the ancestor array as its second argument, with the direct parent first. A printer can return `false` for a child it does not print, such as the key of a shorthand property when it prints only the value.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Printer hook for ignored nodes

Version boundary: Added in 3.7.0

A plugin printer can implement `printPrettierIgnored()` with the same signature as `print()` to control how it emits nodes marked with `prettier-ignore`. The hook can supply necessary parentheses or a leading semicolon to avoid automatic semicolon insertion issues in `--no-semi` mode.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Printer-only ESTree plugins

Version boundary: Added in 3.7.0

A plugin can provide `printers.estree` on its own and use the built-in parsers.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Built-in plugin printer types

Version boundary: Added in 3.8.1

Built-in plugin declarations expose their available `printers`. The ESTree plugin’s `estree` and `estree-json` entries are both typed as `Printer`.

```ts
import { printers } from "prettier/plugins/estree";

printers.estree;
printers["estree-json"];
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Plugin recursive print callback

Version boundary: Changed in 3.9.0

The recursive `print` callback in the `Printer<T>` type accepts an optional selector of type `string | number | Array<string | number> | AstPath<T>` and an optional `args` argument of type `unknown`. A printer can call it with a property selector such as `print("body")`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Plugin comment placement

Version boundary: Changed in 3.9.5

Plugins can again read the undocumented `comment.placement` property after comment attachment. Prettier 3.9.0 removed it.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
