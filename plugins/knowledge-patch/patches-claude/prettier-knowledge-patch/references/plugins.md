# Prettier parsers and plugin APIs

## Separately installed parsers

### OXC parsers for JavaScript and TypeScript (Prettier 3.6.0)

Install `@prettier/plugin-oxc` separately and load it as a plugin. It provides `oxc` for JavaScript and `oxc-ts` for TypeScript.

```sh
prettier --plugin @prettier/plugin-oxc --parser oxc-ts src/index.ts
```

### Hermes parser for Flow (Prettier 3.6.0)

Install `@prettier/plugin-hermes` separately to use the `hermes` parser for Flow.

```sh
prettier --plugin @prettier/plugin-hermes --parser hermes src/index.js
```

### Official Yuku plugin in 3.9.6

Install `@prettier/plugin-yuku` separately and load it to use the `yuku` parser for JavaScript or `yuku-ts` for TypeScript.

```sh
npm install --save-dev @prettier/plugin-yuku
prettier --plugin @prettier/plugin-yuku --parser yuku-ts src/index.ts
```

## Language and parser inference

### JavaScript fragment inference (Prettier 3.6.0)

Prettier infers JavaScript for `start.frag`, `end.frag`, `*.start.frag`, and `*.end.frag`. Set an override with `parser: "babel"` for any other `.frag` files that contain JavaScript.

### Full-path language detection in plugins (Prettier 3.6.0)

A plugin language can supply `isSupported({ filepath })` to decide whether its parser applies based on the full path. The path can be virtual or point to a file that does not exist.

```js
export const languages = [
  {
    name: "Template",
    parsers: ["template"],
    isSupported: ({ filepath }) => filepath.includes("/templates/"),
  },
];
```

### Plugin precedence in parser inference (Prettier 3.6.0)

When Prettier infers a parser, a configured plugin can take precedence over a built-in language match. A plugin that declares `.js` support can now supply the inferred parser for a JavaScript file.

### Configured plugins in file info (Prettier 3.6.0)

`prettier.getFileInfo()` loads plugins from the resolved configuration to infer parsers for custom languages. This also applies to the CLI's `--file-info` output.

### VS Code plugin loading in 3.7.3

Prettier 3.7.3 restores plugin loading for the VS Code extension after a regression in `prettier.getFileInfo()`.

### Visual Studio Code language IDs in 3.5.1

Prettier 3.5.1 recognizes the `dockercompose` and `github-actions-workflow` language IDs in Visual Studio Code.

## Parser preprocessing

### Asynchronous parser preprocessing (Prettier 3.7.0)

A plugin parser's `preprocess` hook can return a promise for the preprocessed text. The `parse` hook also supports asynchronous work.

## AST traversal and comment handling

### Nullish traversal in `AstPath.call()` (Prettier 3.7.0)

`AstPath.call()` can traverse a chain with a nullish intermediate node. For example, `path.call((child) => child.node?.type === "Foo", "foo", "bar")` can check the final node even when `foo` is absent.

### Ancestors in comment attachment (Prettier 3.7.0)

A printer's `canAttachComment(node, ancestors)` hook receives the ancestor array with the immediate parent first. Use it to reject comments on AST children the printer skips, such as the key of a shorthand property when the printer emits only its value.

### Plugin comment placement in 3.9.5

Prettier 3.9.5 restores `comment.placement` after comment attachment. Plugins that inspected this property lost access to it in 3.9.0.

### Printing ignored nodes (Prettier 3.7.0)

A plugin printer can implement `printPrettierIgnored(path, options, print)` to control how it emits nodes marked with `prettier-ignore`. The hook uses the same arguments as `print` and can supply required parentheses or a leading semicolon.

## ESTree printers and printer types

### Printer-only ESTree plugins (Prettier 3.7.0)

A plugin can provide `printers.estree` on its own and use a built-in parser that produces ESTree.

### Built-in plugin printer types in 3.8.1

Built-in plugin type declarations expose their available `printers`. The ESTree plugin exposes both `estree` and `estree-json` as `Printer` values.

```ts
import { printers } from "prettier/plugins/estree";

const printer = printers["estree-json"];
```

### Plugin recursive print callback (Prettier 3.9.0)

The recursive `print` callback in `Printer<T>` now types its first argument as an optional selector of type `string | number | (string | number)[] | AstPath<T>` and its second argument as optional `unknown`. It returns `Doc`.
