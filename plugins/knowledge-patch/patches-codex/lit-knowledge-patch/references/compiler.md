# Template Compiler

## Build integration

### Register the template compiler as a TypeScript pre-transform

Call `compileLitTemplates()` from `@lit-labs/compiler` in the TypeScript transformer's `before` list. JavaScript files can be compiled too when the build runs the transformer over them.

```js
import typescript from '@rollup/plugin-typescript';
import {compileLitTemplates} from '@lit-labs/compiler';

export default {
  input: 'src/index.ts',
  output: {file: 'dist/index.js', format: 'es'},
  plugins: [typescript({transformers: {before: [compileLitTemplates()]}})],
};
```

### Track TypeScript dependency changes

Compiler 1.1.0 updated its TypeScript dependency to 5.5.0, and 1.1.2 updated it to 5.8.

## Template eligibility and compiled results

### Use template tags the compiler can resolve

Use well-formed `html` templates with the tag imported directly from `lit` or `lit-html`. Named imports, aliases such as `import {html as litHtml} from 'lit'`, and namespace access such as `litModule.html` work. Keep dynamic bindings out of `textarea`, `title`, `style`, and `script` to make the template eligible for compilation.

### Check whether a template was compiled

In the emitted JavaScript, the `html` tag call for a compiled template is replaced by a result object with a precompiled template descriptor in `_$litType$` and the evaluated expressions in `values`.

### Preserve values in adjacent attribute and element parts

Use compiler 1.0.1 or later for templates with adjacent attribute and element parts, such as `<div class=${className} ${ref(elementRef)}></div>`. Compiler 1.0.0 could mix up their values during compilation.

### Type compiled and uncompiled template results

Lit 3.1 exports `MaybeCompiledTemplateResult` for APIs that accept either form and `UncompiledTemplateResult` for APIs that accept only the form represented by `TemplateResult`. Since Lit 2.8, `isTemplateResult()` recognizes both forms, `isCompiledTemplateResult()` identifies compiled results, and `cache()` accepts compiled templates.

```ts
import type {MaybeCompiledTemplateResult} from 'lit';
import {isTemplateResult} from 'lit/directive-helpers.js';

const asTemplate = (value: unknown): MaybeCompiledTemplateResult | undefined =>
  isTemplateResult(value) ? value : undefined;
```
