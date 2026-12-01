# Testing, Build Tooling, and Migrations

Parenthetical labels identify source batches; version conditions in the text govern the guidance.

## Removals, deprecations, and migrations

### Protractor builder removal (19.0.0)

Angular CLI 19 removes the Protractor builder, so projects using it need a different end-to-end test target when upgrading.

### Experimental Jest and Web Test Runner support deprecated (21.0.0)

Angular CLI deprecates its experimental Jest and Web Test Runner integrations in v21, with removal planned for v22.

### Webpack deprecation (22)

Angular v22 deprecates its Webpack support, including the Webpack-based `@angular-devkit/build-angular` builders and `@ngtools/webpack`.

### ChangeDetectorRef checking API removal (22.0.0)

`ChangeDetectorRef.checkNoChanges()` has been removed. Use `fixture.detectChanges()` in component tests that called it. [Core breaking changes](https://github.com/angular/angular/releases/tag/v22.0.0-next.4)

### Most recent TestBed fixture (22.0.0)

Replace `TestBed.getFixture()` with `TestBed.getLastFixture()` to retrieve the most recently created fixture. [TestBed change](https://github.com/angular/angular/commit/dc3131c639542ad6a463bff3da5ca84c6f8ecb6f)

### Template checking in the update migration (22.0.0)

`ng update` adds an explicit `angularCompilerOptions.strictTemplates` setting to `tsconfig.json`. Check the migrated setting if the project previously relied on implicit template-checking defaults. [Migration change](https://github.com/angular/angular/commit/682aaf943fea3d99f9f834b0bad4d165b4b28071)

### Signal migration entry points (19.0.0)

Run `ng generate @angular/core:signals` to migrate decorator-based inputs, outputs, and queries together. The v19 Angular Language Service also exposes migrations for inputs and queries as editor actions.

### Modernization schematics and literal NgClass bindings

**Modernization schematics (21.0.0).**

The standalone migration now handles `CommonModule`. Dedicated migrations replace deprecated `RouterTestingModule` usage and convert `NgClass` and `NgStyle` to native class and style bindings. [Router testing migration](https://angular.dev/reference/migrations/router-testing-module-migration) · [NgClass migration](https://angular.dev/reference/migrations/ngclass-to-class) · [NgStyle migration](https://angular.dev/reference/migrations/ngstyle-to-style)

**NgClass migration for literal values (2026-10-angular-core-release-notes).**

The 22.2.4 migration also converts `[ngClass]` with a static string or array to a native class binding, such as `[class]="['card', 'compact']"`. [Migration change](https://github.com/angular/angular/commit/6c631a5359b600f877171c628a7d84c3fafd102a)

## Vitest and application-builder tests

### Experimental Vitest runner (20.0.0)

For Node-based tests, install `vitest` and `jsdom` as dev dependencies and set the project's `test` target in `angular.json` as shown below. Import test functions from `vitest` and run `ng test`.

```json
{
  "builder": "@angular/build:unit-test",
  "options": {
    "tsConfig": "tsconfig.spec.json",
    "buildTarget": "::development",
    "runner": "vitest"
  }
}
```

### DOM emulation in the default Vitest setup (21-platform-guides)

New CLI projects use Vitest with `jsdom`. To switch to the other supported DOM emulator, install `happy-dom` as a dev dependency and uninstall `jsdom`.

### Global Vitest setup and Angular test providers (21-platform-guides)

In `angular.json`, `setupFiles` on the `@angular/build:unit-test` target lists pre-test scripts, and `providersFile` points to a file that default-exports providers for the Angular test environment. Include those TypeScript files in `tsconfig.spec.json`. The default test globs match both `**/*.spec.ts` and `**/*.test.ts`.

Set `"providersFile": "src/test-providers.ts"` in the target's `options` for this shared HTTP testing setup.

```ts
import {provideHttpClient} from '@angular/common/http';
import {provideHttpClientTesting} from '@angular/common/http/testing';

export default [provideHttpClient(), provideHttpClientTesting()];
```

### Custom Vitest configuration (21-platform-guides)

Run `ng generate config vitest` to generate `vitest-base.config.ts` and reference it with `"runnerConfig": "vitest-base.config.ts"` in the test target's `options`. Use the target's `include` and `exclude` options to select test files because the CLI overrides `test.projects` and `test.include` in the custom config.

### Real-browser Vitest runs (21-platform-guides)

Install `@vitest/browser-playwright` with `playwright`, or `@vitest/browser-webdriverio` with `webdriverio`. Set the test target's `browsers` array or pass `--browsers`. Browsers run headed by default and headless in CI, and a `Headless` suffix explicitly selects headless mode.

```sh
ng test --browsers=chromiumHeadless
```

### Jasmine-to-Vitest test migration (21.0.0)

After the test runner setup steps, run the experimental schematic to refactor Jasmine tests for Vitest. [Migration guide](https://angular.dev/guide/testing/migrating-to-vitest)

```sh
ng generate @schematics/angular:refactor-jasmine-vitest
```

### Vitest report output path (21.0.0)

Set `outputFile` in the Vitest test target's `options` to write the report to a file. For example, with the JSON reporter, set `"outputFile": "test-results.json"`.

### Karma with the application builder (19.0.0)

Set `"builderMode": "application"` in the Karma test target’s `options` in `angular.json` to use application-builder features such as file loaders in tests. This configuration is in developer preview.

## Component, HTTP, and Router tests

### Direct bindings in component tests (20.0.0)

The v20 minor updates let `TestBed.createComponent()` accept `bindings` in its second argument. Bind a writable signal to exercise input changes through Angular's binding system.

```ts
const checked = signal(false);
const fixture = TestBed.createComponent(MyCheckbox, {
  bindings: [inputBinding('isChecked', checked)],
});
checked.set(true);
fixture.detectChanges();
```

### Testing an HTTP resource (19-guides)

In versions with `TestBed.tick()`, configure `provideHttpClient()` followed by `provideHttpClientTesting()`, then call `TestBed.tick()` to issue the `httpResource` request before matching it with `HttpTestingController.expectOne()`. Flush the response and await `TestBed.inject(ApplicationRef).whenStable()` before asserting on `value()`.

### Navigation through RouterTestingHarness (2026-11-angular-core-release-notes)

In 22.3.0, `RouterTestingHarness` adds a `navigate()` method for routing tests. [Harness method](https://github.com/angular/angular/commit/e7f04bd20c5a1aaa323f43628f2e0342f4ac5372)

## CLI generation and build configuration

### Generated filename suffixes (20.0.0)

The Angular 20 CLI omits conventional component, directive, and service suffixes in new projects, and `ng update` preserves the existing generation conventions through configuration. Under the project's `schematics` in `angular.json`, set `"@schematics/angular:component": {"type": "component"}` to generate names like `card.component.ts`, or set `"typeSeparator": "."` on schematics such as guards and pipes to restore dotted suffixes.

### Generating a zoneless application (19.0.0)

Run `ng new my-app --experimental-zoneless` to generate a v19 application configured for experimental zoneless change detection.

### Style and template hot module replacement (19.0.0)

Style HMR is on by default in v19.0, and `NG_HMR_TEMPLATES=1 ng serve` enables experimental template HMR. Use `ng serve --no-hmr` to disable HMR.

### Build-time identifier substitution (19.0.0)

Use `ng build --define` to substitute an identifier with a JavaScript expression at build time. For a string, pass the quotes as part of the expression and declare the identifier for TypeScript.

```sh
ng build --define "buildLabel='$BUILD_LABEL'"
```

```ts
declare const buildLabel: string;
console.log(buildLabel);
```

### Rspack build integration (strategy-ai-and-news)

Use the community package `@ng-rspack/build` to integrate Angular into an existing Rspack build pipeline. [Rspack package](https://www.npmjs.com/package/@ng-rspack/build)

## MCP tools and browser tool integration

### Stable Angular CLI MCP server (21.0.0)

Use `search_documentation` to query the Angular docs and `find_examples` to look up code patterns. `onpush_zoneless_migration` analyzes an app and returns a migration plan, the experimental `modernize` tool runs existing schematics, and `ai_tutor` starts an interactive tutorial intended for a new app.

### Angular CLI MCP development server tools (22)

The stable `devserver.start` and `devserver.stop` tools control the dev server. Use `devserver.wait_for_build` to collect build output and inspect diagnostics. [MCP tools](https://angular.dev/ai/mcp)

### Experimental WebMCP integration and annotations

**Experimental WebMCP (22).**

Angular's WebMCP integration can expose structured browser tools at app, route, or service scope. It can also generate tools from dynamic Signal Forms. [WebMCP integration](https://angular.dev/ai/webmcp)

**WebMCP tool annotations (2026-09-angular-core-release-notes).**

WebMCP tool declarations support annotations. Implicit tools generated from Signal Forms have fixed `readOnlyHint` and `untrustedContentHint` annotations. [Tool declarations](https://github.com/angular/angular/commit/91a2bf84250f9b0a28a8a68e1eded6e9506bc5e9) · [Signal Forms tool annotations](https://github.com/angular/angular/commit/6e299da8cfc7df49029d5d8bb7d5739560e1aaa4)
