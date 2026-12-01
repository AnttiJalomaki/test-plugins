# Data, Files, and Networking

## Contacts, calendar, and media objects

### Object-oriented contacts, calendar, and media APIs (SDK 55)

Import from `expo-contacts/next`, `expo-calendar/next`, or `expo-media-library/next` to use the new query APIs and edit contact, event, or media objects directly through `SharedObject` instances.

### Stable Calendar, Contacts, and MediaLibrary APIs (SDK 56)

The redesigned object APIs in `expo-calendar`, `expo-contacts`, and `expo-media-library` are stable. The original APIs are deprecated.

## File operations and transfers

### Async file and directory operations (SDK 56)

`File` and `Directory` now return a promise from `copy()` and `move()`. For example, use `await file.move(destination, { overwrite: true })` to replace an existing destination. Use `copySync()` or `moveSync()` when the operation must complete synchronously.

### File transfers, picking, and watching (SDK 56)

`File.downloadFileAsync()` now accepts an `AbortSignal` and reports progress. Use `file.createUploadTask()` for progress and cancellation, and `File.createDownloadTask()` for resumable downloads. `File.pickFileAsync()` supports selecting multiple files and multiple MIME types. `File.watch()` and `Directory.watch()` provide experimental change notifications.

## SQLite queries, inspection, and binary data

### SQLite queries and inspector (SDK 55)

`expo-sqlite` binds values interpolated in tagged queries, for example `` await db.sql`SELECT * FROM users WHERE age > ${age}` ``. The SQLite Inspector DevTools plugin can browse and query the database on the device.

### SQLite binary data (SDK 56)

On Android and iOS, use native `ArrayBuffer` for `expo-sqlite` blob columns, statement bind parameters, and session changesets in place of `JavaScriptArrayBuffer`.

## Networking, encryption, and authentication

### Expo fetch is the default (SDK 56)

`globalThis.fetch` now uses `expo/fetch`. Set `EXPO_PUBLIC_USE_RN_FETCH=1` in `.env` to restore React Native's fetch. Expo fetch supports `AbortSignal.timeout()` and `AbortSignal.any()`, plus Brotli, gzip, and zstd response decompression on Android.

### AES-GCM encryption (SDK 55)

`expo-crypto` now supports AES-GCM encryption and decryption.

### Universal link authentication callbacks (SDK 55)

`expo-web-browser` now supports universal link callbacks for authentication flows.
