# Compiler and Hooks Lint

## Configure the Hooks ESLint plugin

### React Hooks ESLint preset for legacy config
Version boundary: Changed in eslint-plugin-react-hooks v6

The `recommended` preset uses flat config by default, with opt-in support for new React Compiler-powered rules. To keep using legacy ESLint config, switch to `plugin:react-hooks/recommended-legacy`.

```json
{
  "extends": ["plugin:react-hooks/recommended-legacy"]
}
```

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Compiler rules in the Hooks ESLint plugin
Version boundary: Changed in React Compiler 1.0

If you use `eslint-plugin-react-compiler`, you can remove it and use `eslint-plugin-react-hooks@latest`. The Hooks plugin ships the compiler rules in its `recommended` and `recommended-latest` presets and can run them on its own.

Source: <https://react.dev/blog/2025/10/07/react-compiler-1>

## Adopt and upgrade React Compiler

### Compiler defaults in new projects
Version boundary: Changed in React Compiler 1.0

Expo SDK 54 and later enable the compiler by default in new apps. With `create-vite` and `create-next-app`, you can choose a compiler-enabled template.

Source: <https://react.dev/blog/2025/10/07/react-compiler-1>

### Exact version pins for compiler upgrades
Version boundary: Changed in React Compiler 1.0

An upgrade can change memoization and cause Effects that depend on those values to run more or less often. If test coverage is limited, the release recommends pinning the compiler to an exact version and checking that the app still works with each manual upgrade.

```sh
npm install --save-dev --save-exact babel-plugin-react-compiler@1.0.0
```

Source: <https://react.dev/blog/2025/10/07/react-compiler-1>

### Optional chains and indexed array reads
Version boundary: Added in React Compiler 1.0

The compiler can use optional chains such as `item?.details?.name` and array reads such as `items[0]` as dependencies for automatic memoization.

Source: <https://react.dev/blog/2025/10/07/react-compiler-1>
