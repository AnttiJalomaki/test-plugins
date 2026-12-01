# Plugin and Framework APIs

## Environment creation and builds

### Experimental Environment API

*Source batch: `6.0.0`.*

Framework authors can use the experimental Environment API to make development environments more closely match production runtimes. Adoption is optional for existing custom SSR apps.

### Runnable development environments

Use `createRunnableDevEnvironment` to give a custom environment a module runner. Configure the factory on the named environment under `dev.createEnvironment`. The top-level factory setting applies to the client.

```js
import { createRunnableDevEnvironment } from 'vite'

export default {
  environments: {
    custom: {
      dev: {
        createEnvironment(name, config) {
          return createRunnableDevEnvironment(name, config)
        },
      },
    },
  },
}
```

### Fetchable dev environments

*Source batch: `6.3.0`.*

Framework integrations can implement the experimental fetchable environment interface to dispatch web requests to a Vite dev environment.

### Coordinated environment builds

*Source batch: `7`.*

Plugins can use the experimental `buildApp` hook to coordinate builds across environments.

## Plugin hooks and lifecycle

### Worker build plugin selection

*Source batch: `6.0.1`.*

Worker builds now honor plugin `applyToEnvironment` hooks, so plugins can opt in or out based on the worker environment.

### Per-environment plugin hook warnings

In 8.3.0-beta.0, Vite warns if a plugin returned by `applyToEnvironment` defines hooks that Vite does not support on that returned plugin.

### Per-environment build lifecycle hooks in development

Set `server.perEnvironmentStartEndDuringDev: true` to run plugin `buildStart` and `buildEnd` hooks for each development environment.

### Per-environment file change hooks

Starting in 7.2.0-beta.0, a plugin can set `perEnvironmentWatchChangeDuringDev: true` to receive `watchChange` calls per environment during development.

### Web Worker SSR detection in plugins

The `configEnvironment` hook receives an `isSsrTargetWebWorker` flag in its third argument. Plugins can use it when selecting settings for an SSR build that targets a Web Worker.

### Environment access in build hooks

Vite 6 plugins can read `this.environment` in the `options` and `onLog` hooks to identify the environment being built.

### Plugin re-entry during resolution

Vite 6.0.4 scopes `this.resolve(id, importer, { skipSelf: true })` to the matching ID and importer. A resolution with a different ID or importer can still invoke the same plugin.

### Plugin logging

*Source batch: `6.1.0`.*

Plugin context logging is supported in dev. Build-time plugin logs go through Vite's logger, so they also reach a configured `customLogger`.

### Plugin filesystem access in development

*Source batch: `7.1.0`.*

Development plugin hooks can use the plugin context's filesystem API through `this.fs`.

### Server shutdown hooks

Plugins in 8.3.0-beta.0 can use `closeServer` to clean up resources when the dev server shuts down and `closePreviewServer` to do the same for the preview server.

### Rolldown asset URL references

Vite 8.3.0-beta.0 uses `import.meta.ROLLDOWN_FILE_URL_<referenceId>` for generated asset references in JavaScript. Plugin transforms that inspect these references should recognize the Rolldown prefix.

## Plugin configuration types

### Extending the resolved config type

*Source batch: `6.1.0`.*

`ResolvedConfig` is now an interface. Plugins can extend its type through TypeScript module augmentation of `vite`.

### Vite-specific plugin option types

*Source batch: `6.3.0`.*

Plugin authors can import `CustomPluginOptionsVite` from `vite` to type Vite-specific custom plugin options.

## Module runner integration

### Server module runner transport

*Source batch: `6.1.0`.*

Frameworks that create their own module runner can import `createServerModuleRunnerTransport` from `vite` to connect it to a Vite dev environment.

### Module runner lifecycle

The Vite 6 `ModuleRunner` constructor accepts an omitted evaluator, and HMR is enabled by default. Use `await runner.close()` to dispose of a runner.

### Resolved module runner entries

*Source batch: `6.3.0`.*

`ModuleRunner#import()` accepts an already resolved module ID as its entry point.

### Module runner built-ins over JSON

*Source batch: `7.2.0`.*

The module runner's `getBuiltins` response is JSON-serializable, so custom transports can carry it over JSON.

### Stack trace handling

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.1.5, the module runner can map stack traces in runtimes where `globalThis.Buffer` is absent.

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.2.0, module runner stack trace interception works when `Object.prototype` is frozen.
