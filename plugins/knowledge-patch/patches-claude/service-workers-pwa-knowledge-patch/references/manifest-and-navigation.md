# Manifest and Navigation

## Installation, identity, and manifest processing

### Any website is eligible for installation

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

The draft treats any website as installable, including sites without a manifest. The user agent decides whether to offer installation, and an installed app launches with the manifest's members or their defaults applied.

### Fragments in fallback app IDs

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

The draft strips the fragment from a valid explicit `id`. When `id` falls back to `start_url`, it inherits any fragment there, and the browser may ignore that fragment when matching an installed app. [App identity](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#id-member)

### Replacing a page’s manifest preserves its identity

> **Prerelease (`20260813`):** This guidance may change before stable release.

Once a document has a processed manifest, the draft stops processing a replacement whose resolved `id` differs. Use the same explicit `id` when swapping the manifest link on a page for a language-specific variant. [Manifest processing](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#processing)

### Manifest processing without a document

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

To process a manifest without an associated document, the draft recommends checking that a page on the app’s origin previously linked to that manifest URL. For a cross-origin manifest, the bytes being processed should come from a CORS request using the app’s origin and the link’s `crossorigin` credentials mode. [Manifest processing without a document](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#processing-the-manifest-without-a-document)

## Localized values and installed metadata updates

### Manifest and shortcut localization

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

The top-level `name_localized`, `short_name_localized`, and `icons_localized` members take language-tag maps. Shortcuts support those same maps plus `description_localized` and still require a base `name`. The user agent should select the best match for the user's language preferences and fall back to the base member when no entry matches.

Text entries can be strings or objects with a `value` string and optional `lang` and `dir` overrides. By default, the language comes from the map key and the direction comes from the manifest's `dir`. Each localized icon entry is an array of image resources.

```json
{
  "start_url": "/",
  "dir": "ltr",
  "name": "Field Notes",
  "name_localized": {
    "fr": "Carnet de terrain",
    "ar": {"value": "ملاحظات ميدانية", "dir": "rtl"}
  },
  "icons": [{"src": "/icons/app.png", "sizes": "192x192"}],
  "icons_localized": {
    "fr": [{"src": "/icons/app-fr.png", "sizes": "192x192"}]
  },
  "shortcuts": [
    {
      "name": "New note",
      "url": "/new",
      "name_localized": {"fr": "Nouvelle note"}
    }
  ]
}
```

### Invalid language tags discard localized entries

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

A localized text entry is discarded if its map key or its explicit `lang` string is structurally invalid. For example, `"fr": {"value": "Carnet", "lang": "fr_CA"}` loses the French entry until the override is corrected to `"fr-CA"` or removed. [Localized text](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#localizing-text-values)

### Consent for app name and icon updates

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

User agents should ask for express permission before applying changes to `name`, `short_name`, or `icons`, including their localized variants, and should apply non-sensitive changes immediately. Changing an icon's `src` signals an update. Checking for changes at the same URL is optional, and the user agent can treat visually insignificant changes as non-sensitive.

If the user's language preference changes, the user agent can switch launch surfaces to the corresponding localized names and icons automatically and should show the changes the next time the app opens.

### Timing of installed metadata language changes

> **Prerelease (`20260813`):** This guidance may change before stable release.

A browser can pass the whole language map to the operating system at install time, allowing installed app metadata to switch as soon as the system language changes. A browser that resolves the map itself can pick up the change on the next app visit or background update check. [Internationalization considerations](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#internationalization)

### Case and whitespace in manifest keywords

> **Prerelease (`20260813`):** This guidance may change before stable release.

The draft trims leading and trailing ASCII whitespace and lowercases ASCII letters in top-level `dir`, `display`, and `orientation` values before validation. Localized `dir` overrides and icon `purpose` tokens still use case-sensitive matching. [`dir`](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#dir-member) · [`display`](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#display-member) · [`orientation`](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#orientation-member) · [Localized text](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#localizing-text-values) · [Icon purposes](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#purpose-member)

```json
{
  "dir": " RTL ",
  "display": " Standalone ",
  "orientation": "PORTRAIT"
}
```

## Icons and colors

### Manifest image requests use the linking page’s policy

> **Prerelease (`20260813`):** This guidance may change before stable release.

Allow icon hosts in the linking document’s CSP `img-src` because the browser fetches manifest images with the `image` request destination and that document’s client. If the browser processes a manifest without an associated document, the draft’s image-fetch algorithm returns no image. [Image fetching](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#manifest-image-resources) · [CSP](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#content-security-policy)

### Icon purpose fallback

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

An omitted or non-string `purpose` defaults to `any`. A string such as `"any maskable"` allows both uses, and the browser discards the icon if the string contains no recognized tokens. [Icon purposes](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#purpose-member)

### Transparency in maskable icons

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

If a `maskable` icon contains transparency, the browser must composite it onto a solid color of its choosing. Use an opaque asset to control the background color. [Icon masks](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#icon-masks)

### Dark-scheme colors

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

When the operating system uses a dark theme, the user agent should apply each valid `color_scheme_dark` override for `theme_color` or `background_color`, subject to user preferences such as accessibility settings. Each omitted or invalid override leaves the corresponding top-level color in effect.

```json
{
  "theme_color": "#ffffff",
  "background_color": "#f8f8f8",
  "color_scheme_dark": {
    "theme_color": "#141414",
    "background_color": "#202020"
  }
}
```

### Manifest colors resolve to sRGB

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

The same CSS color parsing applies to top-level colors and dark overrides. The user agent converts colors such as `lab(…)` and `color(display-p3, …)` to sRGB and discards values that require outside information, such as a custom `@color-profile`.

### Page-level theme colors depend on scope

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

An in-scope page can override the manifest color with `<meta name="theme-color" content="#234567">`. The draft recommends keeping the manifest color if a page outside the app’s scope supplies its own tag. [Theme color](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#theme_color-member)

## Link capture, app windows, and shortcuts

### Installed PWAs capture in-scope links by default

Source: `chrome-139-pwa-navigation`.

From Chrome 139 on Windows, macOS, and Linux (with ChromeOS support pending), an eligible link opens in the installed PWA whose manifest `scope` covers its destination, or in a browser tab if no installed PWA matches or the user has opted out. A navigation is generally eligible when it creates a new frame without opening an auxiliary browsing context, and captured links follow the app's launch handling configuration.

### Applying a manifest to an open window and navigating out of scope

> **Prerelease (`20260813`):** This guidance may change before stable release.

Applying a manifest to an open top-level tab or window makes it an app context if the active page is in scope, with implementation-defined behavior if the page is already out of scope. When an app window navigates out of scope, the browser should prominently show the URL or origin and connection security, and it may switch the applied mode exposed by the `display-mode` media feature. [Applying the manifest](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#applying) · [Navigation scope](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#nav-scope) · [Display modes](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#display-modes)

### Orientation resets on navigation or unlock

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

When the browser honors manifest `orientation`, it restores that default on top-level navigation and when `screen.orientation.unlock()` releases a runtime lock. Support for a particular orientation can depend on the applied display mode. [Orientation](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#orientation-member)

### Shortcut launches use the app launch algorithm

> **Prerelease (`web-app-manifest-spec`):** This guidance may change before stable release.

An operating-system shortcut passes its `url` to the same app launch algorithm as the app icon. By default the algorithm opens a fresh app context at that URL, and an extension such as the experimental `launch_handler` can change how shortcuts launch. [Launching a shortcut](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#launching-a-shortcut) · [Launching a web application](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#launching-a-web-application)

### Users can edit shortcut URLs

> **Prerelease (`20260813`):** This guidance may change before stable release.

The draft recommends letting users inspect and edit a manifest shortcut’s `url` during installation or later. Treat launch-attribution parameters as optional and keep user identifiers out of shortcut URLs, since the stored URLs can survive clearing site data. [Shortcut privacy](https://www.w3.org/TR/2026/WD-appmanifest-20260813/#privacy-considerations)

## Storefront metadata

### Storefront metadata moved to Application Information

> **Prerelease (`web-app-manifest-wd-2026-05`):** This guidance may change before stable release.

The Application Information companion specification defines `categories`, `description`, `iarc_rating_id`, and `screenshots`. These members are still declared in the manifest JSON.
