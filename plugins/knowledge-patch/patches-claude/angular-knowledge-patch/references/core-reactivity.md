# Core Reactivity, Components, and Change Detection

## Change detection and render timing

### OnPush change detection default

*Source: `22`.*

New v22 applications use `OnPush` when a component omits `changeDetection`. Set `changeDetection: ChangeDetectionStrategy.Eager` for the strategy previously named `Default`.

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, JIT-compiled components from libraries built before Angular 22 default to `ChangeDetectionStrategy.Eager` when they omit a change detection strategy. [JIT compatibility fix](https://github.com/angular/angular/commit/1a7ebad7a580496e2b8f120924cc68cc6d35fc7f)

### Zoneless defaults in applications and TestBed

*Source: `21-platform-guides`.*

Angular 21 applications are zoneless by default unless configured with `provideZoneChangeDetection()`. TestBed still defaults to zone-based change detection if the test polyfills load `zone.js`. Add `provideZonelessChangeDetection()` to the testing module's providers to force zoneless mode in that case, and await `fixture.whenStable()` so the test exercises the application's change notifications. Forcing a check with `fixture.detectChanges()` can hide a missing notification.

### Zoneless error handling

*Source: `20.0.0`.*

`provideZonelessChangeDetection()` is in developer preview in 20.0 and becomes stable in 20.2. When removing the `zone.js` polyfill from `angular.json`, add `provideBrowserGlobalErrorListeners()` to the bootstrap providers to forward uncaught browser errors and unhandled promise rejections to Angular's error handler.

### Change detection in dynamic component hosts

*Source: `21-platform-guides`.*

In zoneless mode, attaching an already-dirty view can schedule change detection. A library host that creates user components with `ViewContainerRef.createComponent()` may need `ChangeDetectionStrategy.Default` to support children that rely on ZoneJS. This constraint applies to dynamic creation, while ordinary content projection can use `OnPush`.

### Replacing NgZone render timing hooks

*Source: `21-platform-guides`.*

In zoneless mode, `NgZone.onMicrotaskEmpty`, `onUnstable`, and `onStable` never emit, and `NgZone.isStable` is always `true`. Use `afterNextRender()` for a one-time callback after a render or `afterEveryRender()` when the condition can span multiple renders. `NgZone.run()` and `runOutsideAngular()` remain compatible with zoneless mode.

### Detecting missed zoneless updates

*Source: `21-platform-guides`.*

Add `provideCheckNoChangesConfig({exhaustive: true, interval: 1000})` to the application providers during debugging. Angular checks for missed updates at the interval in milliseconds and throws `ExpressionChangedAfterItHasBeenCheckedError` when a binding changed without a notification.

### Effect timing around change detection

*Source: `19-guides`.*

In v19, view effects run before their component is checked, including effects created by services provided by that component, so `toObservable()` of an input signal can emit earlier. If an effect reads layout or depends on a non-signal view query, move it to `afterRenderEffect()` to run after Angular has updated the DOM.

### Passing values between render phases

*Source: `19-guides`.*

A later `afterRenderEffect` phase receives the preceding phase's result as a signal, so call it to get the value. The callback runs only in the browser, and its component can still be dehydrated when it runs.

```ts
afterRenderEffect({
  write: () => {
    const element = this.panel().nativeElement;
    element.style.width = `${this.width()}px`;
    return element;
  },
  read: (panel) => console.log(panel().getBoundingClientRect().width),
});
```

### Effects registered during after-render hooks

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.2, an `afterRenderEffect()` registered while after-render hooks are running waits for a later after-render pass. [Effect scheduling](https://github.com/angular/angular/commit/095644168e856a643c44074555103c645ed28e24)

### Naming after-render effects

*Source: `2026-09-angular-core-release-notes`.*

Pass `debugName` in the options to label an `afterRenderEffect` for debugging, for example `afterRenderEffect(() => this.updateLayout(), {debugName: 'updateLayout'})`. [Core change](https://github.com/angular/angular/commit/21851fc3a38258a68d62d966bf5202d6f4e23df1)

## Signals and asynchronous resources

### Checking whether a signal is writable

*Source: `signals-and-control-flow`.*

Use `isWritableSignal()` from `@angular/core` to narrow a value to `WritableSignal` before calling `.set()` or `.update()`.

```ts
import { computed, isWritableSignal, signal } from '@angular/core';

const count = signal(0);
const doubled = computed(() => count() * 2);
isWritableSignal(count);   // true
isWritableSignal(doubled); // false
```

### Preserving a selection with linkedSignal

*Source: `19-guides`.*

When using the `previous` argument, supply both generic types as `linkedSignal<Source, Value>`. `previous.source` is the prior source and `previous.value` is the prior linked value, including a manual selection.

```ts
const methods = signal(['ground', 'air']);
const selected = linkedSignal<string[], string | undefined>({
  source: methods,
  computation: (options, previous) =>
    options.find(option => option === previous?.value) ?? options[0],
});
```

### Stable async resources

*Source: `22`.*

`resource` and `httpResource` are stable in v22.

### Resource reloads and value reads

*Source: `19-guides`.*

A parameter change starts a fresh load and clears the old result, and `reload()` keeps the prior result available during loading. Guard `value()` reads with `hasValue()` to narrow away `undefined` and avoid a runtime exception in the error state.

### Request triggers and request context in `resource`

*Source: `strategy-ai-and-news`.*

Read the submitted prompt in `params` to trigger the load. Read auxiliary signals such as a session ID inside `loader` to use their current values when a load runs. Changes to those auxiliary signals alone leave the current request in place.

```ts
import {resource, signal} from '@angular/core';

// Inside a component or service.
readonly submittedPrompt = signal<string | undefined>(undefined);
readonly sessionId = signal('guest');

readonly answer = resource({
  params: () => this.submittedPrompt(),
  loader: async ({params: prompt, abortSignal}) => {
    const query = new URLSearchParams({prompt, sessionId: this.sessionId()});
    const response = await fetch(`/api/answer?${query}`, {signal: abortSignal});
    if (!response.ok) {
      throw new Error(`Request failed (${response.status})`);
    }
    return response.text();
  },
});
```

### Resource parameters with unchanged values

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, a change to a signal read by `resource`'s `params` callback triggers a load only if the returned parameter value changes. [Resource loading change](https://github.com/angular/angular/commit/fe02c34c3ce22784e1eb2afb2b8d842df6ffbeb4)

### Canceling resource loads when parameters disappear

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, when a `resource` parameter callback starts returning `undefined`, Angular cancels the in-flight load. Pass the loader's `abortSignal` to the underlying operation to let it respond to cancellation. [Resource cancellation](https://github.com/angular/angular/commit/efbab16e56734d7121d9dd29c2761dec6e787807)

### Resource composition with snapshots

*Source: `19-guides`.*

In versions exposing `Resource.snapshot`, pass a derived snapshot signal to `resourceFromSnapshots()` to expose it as a resource. Each snapshot carries a status and a value or error, so a derived resource can keep its previous value when a new load starts.

```ts
import {linkedSignal, resourceFromSnapshots, Resource, ResourceSnapshot} from '@angular/core';

function keepPreviousValue<T>(resource: Resource<T>): Resource<T> {
  const snapshots = linkedSignal<ResourceSnapshot<T>, ResourceSnapshot<T>>({
    source: resource.snapshot,
    computation: (next, previous) => {
      const prior = previous?.value;
      if (next.status === 'loading' && prior && prior.status !== 'error') {
        return {status: 'loading', value: prior.value};
      }
      return next;
    },
  });
  return resourceFromSnapshots(snapshots);
}
```

### Signal-backed resource streams

*Source: `20.0.0`.*

An experimental `resource` can take a `stream` callback that resolves to a signal of `ResourceStreamItem<T>`. Set that signal to `{value: nextValue}` for each new result or to `{error: cause}` to report a failure.

```ts
import {resource, signal, type ResourceStreamItem} from '@angular/core';

// In a component
readonly latest = signal<ResourceStreamItem<number>>({value: 0});
readonly readings = resource({stream: async () => this.latest});
```

### Observable resources can stream in v19.2

*Source: `19.0.0`.*

The experimental `rxResource` updates `value()` on each emission from the observable returned by its v19.2 `loader`.

```ts
import {rxResource} from '@angular/core/rxjs-interop';
import {interval} from 'rxjs';

// In a component
readonly count = rxResource({loader: () => interval(1000)});
```

### Naming RxJS resources

*Source: `2026-11-angular-core-release-notes`.*

Starting in 22.2.5, set `debugName` in the options passed to `rxResource()` to label the resource for debugging. [Resource option](https://github.com/angular/angular/commit/6f06af76c931a6924993e9f061fe99c5128a3ceb)

### Download progress in httpResource

*Source: `2026-09-angular-core-release-notes`.*

Set `reportProgress: true` on an `httpResource` request, for example `httpResource(() => ({url: '/api/catalog', reportProgress: true}))`. In 22.2.1 the resource forwards the flag to the HTTP request as `reportDownloadProgress`. [HTTP change](https://github.com/angular/angular/commit/6dee7fe91c95fc0de80bde547f5c904c4bb3391b)

## Components, directives, queries, and dependency injection

### Enforcing standalone declarations

*Source: `19-guides`.*

Set `"angularCompilerOptions": { "strictStandalone": true }` in `tsconfig.json` to enforce standalone declarations in your application. Standalone components can still import NgModules such as `FormsModule`.

### Bindings and directives for dynamic components

*Source: `20.0.0`.*

Pass `bindings` and `directives` to `createComponent()` to connect inputs and outputs and apply directives to the component's host. `inputBinding` takes a signal or getter, and `twoWayBinding` takes a writable signal.

```ts
createComponent(Dialog, {
  environmentInjector,
  bindings: [
    inputBinding('canClose', canClose),
    outputBinding('closed', onClosed),
    twoWayBinding('title', title),
  ],
  directives: [{type: HasColor, bindings: [inputBinding('color', () => 'red')]}],
});
```

### Environment injectors for component outlets

*Source: `20.0.0`.*

The v20 minor updates add an `environmentInjector` input to `NgComponentOutlet`. Pass an `EnvironmentInjector` with `<ng-container *ngComponentOutlet="panel; environmentInjector: panelInjector" />` to supply providers to the dynamic component.

### Typed input changes

*Source: `21.0.0`.*

Declare `ngOnChanges(changes: SimpleChanges<ProductList>)` to type change entries from the component. For an input named `pageSize`, `changes.pageSize?.currentValue` has the input's value type when a change is present.

### Host directive deduplication

*Source: `22`.*

Angular applies a directive only once per element when it matches multiple times. A direct template match takes precedence over a host directive match. Host directive input and output maps merge, and exposing the same input or output under multiple names throws an error.

### Reading an injector from a query

*Source: `2026-09-angular-core-release-notes`.*

Pass `{read: Injector}` to a view or content query to retrieve the injector at the matched node. With `Injector` and `viewChild` imported from `@angular/core`, use `readonly panelInjector = viewChild('panel', {read: Injector})` to read the injector for `#panel`. [Query change](https://github.com/angular/angular/commit/bd9b45b5cc1dd904cc4a5de45f6de8e1564b70b6)

### Host injection boundaries in embedded views

*Source: `2026-11-angular-core-release-notes`.*

In 22.3.0, dependency injection with `@Host` respects the host boundary for lookups from embedded views. A dependency requested with `@Host` must be available within that boundary. [Host lookup](https://github.com/angular/angular/commit/41ec8aa571b325b9a7574ab8ca16c7ede34d1600)

### Root-provided services

*Source: `22`.*

`@Service()` from `@angular/core` registers an application-wide singleton. Use `@Injectable` for constructor injection or custom provider configuration.

```ts
// report-exporter.ts
import {Service} from '@angular/core';

@Service()
export default class ReportExporter {
  export() { return 'report'; }
}
```

### Lazy service injection

*Source: `22`.*

Call `injectAsync()` in an injection context with a dynamic import of an auto-provided service. Await the returned getter when the service is first needed, or pass `{prefetch: onIdle}` as the second argument to prefetch it. [Lazy-loading services](https://angular.dev/guide/di/lazy-loading-services)

```ts
import {Component, injectAsync} from '@angular/core';

@Component({template: `<button (click)="export()">Export</button>`})
export class Report {
  private readonly exporter = injectAsync(() => import('./report-exporter'));

  async export() {
    (await this.exporter()).export();
  }
}
```

### AngularJS compilation of downgraded components

*Source: `2026-10-angular-core-release-notes`.*

In 22.2.4, AngularJS compilation for a downgraded component is limited to the template contents inside the component element. [Downgrade integration change](https://github.com/angular/angular/commit/ecaec13db4fde7ceb0104105ee356bf00596f3d6)
