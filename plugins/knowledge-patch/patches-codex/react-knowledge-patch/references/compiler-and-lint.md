# Compiler and Hooks Lint

## Lint configuration and diagnostics

### Hooks ESLint v6 preset names

*Source batch: `19.2`.*

The `recommended` preset now uses ESLint flat config. Existing eslintrc projects can keep the legacy configuration with `recommended-legacy`.

```json
{
  "extends": ["plugin:react-hooks/recommended-legacy"]
}
```

### Compiler diagnostics in the Hooks ESLint plugin

*Source batch: `compiler-1.0`.*

Replace `eslint-plugin-react-compiler` with an updated `eslint-plugin-react-hooks`. Its `recommended` and `recommended-latest` presets include the compiler diagnostics and can run without `babel-plugin-react-compiler` installed.

## Compiler dependencies, setup, and upgrades

### Optional chains and indexed array reads

*Source batch: `compiler-1.0`.*

React Compiler 1.0 can track reads such as `item?.label` and `items[index]` as memoization dependencies.

### Compiler defaults in new projects

*Source batch: `compiler-1.0`.*

New Expo SDK 54 and later apps scaffolded with `create-expo-app` enable React Compiler by default. With `create-vite` or `create-next-app`, select a compiler-enabled template during setup.

### Exact version pins for compiler upgrades

*Source batch: `compiler-1.0`.*

A compiler upgrade can change the identity of memoized values and therefore when Effects that depend on them run. If test coverage is limited, pin the compiler to an exact version and check the app when upgrading it manually.

```sh
npm install --save-dev --save-exact babel-plugin-react-compiler@1.0.0
```
