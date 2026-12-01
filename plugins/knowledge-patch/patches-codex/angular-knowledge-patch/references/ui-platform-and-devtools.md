# UI Libraries, Platform Data, and DevTools

Parenthetical labels identify source batches; version conditions in the text govern the guidance.

## Platform compatibility

### Hammer.js integration removal (22.0.0)

Angular removed its Hammer.js integration. Applications that depended on Angular's Hammer-backed gesture events need to handle those gestures themselves. [Platform browser breaking change](https://github.com/angular/angular/releases/tag/v22.0.0-next.5)

### Updated locale data (21.0.0)

Angular updates its CLDR data from v41 to v47, so locale-sensitive date and currency formatting can change after the upgrade.

### AngularJS compilation of downgraded components (2026-10-angular-core-release-notes)

In 22.2.4, AngularJS compilation for a downgraded component is limited to the template contents inside the component element. [Downgrade integration change](https://github.com/angular/angular/commit/ecaec13db4fde7ceb0104105ee356bf00596f3d6)

## Accessible controls with Angular Aria

### Angular Aria availability and patterns

**Angular Aria preview patterns (21.0.0).**

The developer preview of `@angular/aria` also includes directives for accordions, comboboxes, grids, listboxes, menus, tabs, and trees.

**Stable Angular Aria (22).**

`@angular/aria` is stable in v22 and supports Signal Forms. Test harnesses are available for the accessibility patterns. [Accordion testing](https://angular.dev/guide/aria/accordion#testing)

### Angular Aria toolbar directives (21-platform-guides)

Install `@angular/aria` and add `Toolbar`, `ToolbarWidget`, and `ToolbarWidgetGroup` from `@angular/aria/toolbar` to the component's `imports`. The directives handle keyboard navigation and focus in your markup. Export a widget as `ngToolbarWidget` and bind its `selected()` signal to `aria-pressed` for a toggle or `aria-checked` for a radio widget.

```html
<div ngToolbar aria-label="Text formatting">
  <button type="button" ngToolbarWidget value="bold" #bold="ngToolbarWidget"
          [aria-pressed]="bold.selected()">Bold</button>
  <div ngToolbarWidgetGroup role="radiogroup" aria-label="Alignment">
    <button type="button" ngToolbarWidget role="radio" value="left"
            #left="ngToolbarWidget" [aria-checked]="left.selected()">Left</button>
    <button type="button" ngToolbarWidget role="radio" value="center"
            #center="ngToolbarWidget" [aria-checked]="center.selected()">Center</button>
  </div>
</div>
```

## Material and CDK theming, menus, and overlays

### Scoped Material token overrides (19.0.0)

Include a component’s Sass override mixin in a selector to change specific tokens within that scope while inheriting the theme values for the rest.

```scss
@use '@angular/material' as mat;

.admin-shell {
  @include mat.sidenav-overrides((
    'content-background-color': purple,
    'container-divider-color': orange,
  ));
}
```

### Material system-token utility classes (21.0.0)

Apply Material Design system tokens directly in templates with the Material utility classes. [Theming guide](http://material.angular.dev/guide/theming-your-components)

### Material context menus (20.0.0)

The v20 minor updates let a right-click open a `mat-menu` through `matContextMenuTriggerFor`.

```html
<div [matContextMenuTriggerFor]="menu">Right-click for actions</div>
<mat-menu #menu="matMenu">
  <button mat-menu-item>Rename</button>
</mat-menu>
```

### Native popovers for CDK overlays (21.0.0)

CDK overlays use the browser's native popover API where supported, so those overlays can render in the browser's top layer.

### Per-side CDK overlay viewport margins (21.0.0)

Configure viewport margins independently for each side of a CDK overlay, for example to leave room for a fixed toolbar at the top.

### Custom injectors for Material bottom sheets (21.0.0)

Pass `injector` in the options to `MatBottomSheet.open()` to supply providers to the sheet component, for example `bottomSheet.open(DetailsSheet, {injector: detailsInjector})`.

## Images and developer inspection

### Custom srcset with NgOptimizedImage (2026-09-angular-core-release-notes)

With `disableOptimizedSrcset` set, `NgOptimizedImage` passes a bound `srcset` through to the image in 22.2.1. Use `<img ngSrc="hero.jpg" width="800" height="450" disableOptimizedSrcset [srcset]="heroSrcset">` to supply your own native srcset. [Image directive change](https://github.com/angular/angular/commit/ad2f291ba06a7d6807f1fde6641502f455f248e5)

### Angular track in Chrome DevTools (20.0.0)

Run `ng.enableProfiling()` in the DevTools console before recording in the Performance panel. The Angular track shows events such as component creation, change detection, and listener execution in the browser's timeline.

### Signal values in browser DevTools (21.0.0)

Enable custom formatters in Chrome or Firefox DevTools to see the current value when inspecting a signal.

### Transfer State inspection (21.0.0)

Open the Transfer State tab in Angular DevTools to inspect the data passed from the server to the client.
