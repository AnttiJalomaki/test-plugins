# Installed Application Detection

## Query limits

### Limits on installed-app queries

Source: `pwa-installation-detection`.

`navigator.getInstalledRelatedApps()` considers only the first three `related_applications` entries in the checking page’s manifest. Browsers ignore `min_version` and `fingerprints`, so a verified app can still be returned with an older version or a different signing certificate. [API documentation](https://developer.chrome.com/docs/capabilities/get-installed-related-apps?hl=en)

## Verifying native applications

### Android app verification

Source: `pwa-installation-detection`.

On Chrome 80+ for Android, reference `asset_statements` inside `<application>` in `AndroidManifest.xml` and grant the checking origin `delegate_permission/common.handle_all_urls` in `strings.xml`. In the checking page’s web manifest, declare the Android package ID as a `play` related application.

```xml
<meta-data android:name="asset_statements" android:resource="@string/asset_statements" />
```

```xml
<string name="asset_statements">[{\"relation\":[\"delegate_permission/common.handle_all_urls\"],\"target\":{\"namespace\":\"web\",\"site\":\"https://example.com\"}}]</string>
```

```json
{
  "related_applications": [{"platform": "play", "id": "com.example.twa"}]
}
```

### Windows UWP app verification

Source: `pwa-installation-detection`.

On Windows with Chrome or Edge 85+, register the website’s host under `windows.appUriHandler` in the app package manifest and publish an extensionless `windows-app-web-link` file at the site root or under `/.well-known/`. Give that file the Package Family Name, then use the same name with an `!App` suffix as the `windows` entry’s `id` in the web manifest.

```xml
<uap3:Extension Category="windows.appUriHandler">
  <uap3:AppUriHandler>
    <uap3:Host Name="example.com" />
  </uap3:AppUriHandler>
</uap3:Extension>
```

```json
[{"packageFamilyName": "MyApp_9jmtgj1pbbz6e", "paths": ["*"]}]
```

```json
{
  "related_applications": [{"platform": "windows", "id": "MyApp_9jmtgj1pbbz6e!App"}]
}
```

## Detecting installed PWAs

### In-scope PWA detection on desktop

Source: `pwa-installation-detection`.

A same-origin page within the PWA’s manifest scope can detect the installed app on desktop Chrome and Edge 140+ and on Android Chrome 84+. Add a `webapp` entry pointing to the PWA’s own manifest, with the declared or browser-computed web app ID required on desktop and optional on Android.

```json
{
  "id": "/app",
  "related_applications": [
    {"platform": "webapp", "url": "/manifest.json", "id": "https://example.com/app"}
  ]
}
```

### PWA detection outside the app’s scope

Source: `pwa-installation-detection`.

On Chrome 84+ for Android, a page outside the PWA’s scope can detect it even across origins. Serve `/.well-known/assetlinks.json` from the PWA’s origin with `delegate_permission/common.query_webapk` targeting the full URL of the checking page’s manifest, and declare the PWA’s absolute manifest URL as a `webapp` entry in that checking manifest.

```json
[
  {
    "relation": ["delegate_permission/common.query_webapk"],
    "target": {"namespace": "web", "site": "https://www.example.com/manifest.json"}
  }
]
```

```json
{
  "related_applications": [{"platform": "webapp", "url": "https://app.example.com/manifest.json"}]
}
```
