# Changelog

## [Unreleased]

### Changed
- The example app **no longer auto-loads games when it starts**: the PGN viewer used to reload the last used Lichess broadcast archive, or probe and load the newest available month (falling back to the bundled Fischer game). It now starts with an empty game list and waits for the user to choose a source — a Lichess month, a PGN/ZIP file, a URL, pasted PGN, or one of the demo games. Persisted filters, replay settings and the last source URL are still restored, so the previous archive can be reloaded with the **Load URL** button

## [22.8.0] - 2026-10-03

### Added
- PGN viewer **replay options are now persisted and restored on the next launch**: the timing mode (`fixed`, `fast`, `realtime`, `proportional`), the per-mode durations (fixed/fast seconds per move, proportional target minutes and minimum seconds between moves) and the stop-on-error rule (enabled, threshold in pawns, side) are re-applied automatically instead of resetting to the defaults. `PersistedViewerState` gained a `replay` section and the schema moved to version 2; version-1 payloads (filters + data source, no replay options) are migrated on load, so an existing filter selection survives the upgrade. `DEFAULT_PERSISTED_REPLAY_OPTIONS` and `PGN_VIEWER_STATE_MIN_VERSION` are exported from the public API, and stored replay values are validated: an unknown mode/side or a zero, negative or non-finite duration falls back to its default

## [22.7.0] - 2026-09-13

### Added
- The PGN viewer gained a single, typed loading entry point: `NgxPgnViewerComponent.load(source, options?)` accepts a discriminated `PgnSource` (`{kind: 'url' | 'pgn' | 'file'}`) and awaits durable-state hydration internally, so hosts no longer have to write to `urlInput`/`pgnInput` and then call a no-argument loader. `LoadOptions` (`indexStartPositions`, `maxFenPlies`) overrides indexing for one call without touching component state
- New viewer outputs: `loadFailed` (a `PgnViewerError` with a stable `code` — `DOWNLOAD_FAILED`, `PARSE_FAILED`, `CACHE_FAILED`, `ENGINE_FAILED`, `INVALID_SOURCE`), `loadStarted`, `loadProgress` and `stateRestored`. Load errors previously reached only the console and a transient notice, so a host could not react to them programmatically
- `PGN_VIEWER_NOTIFIER` injection token (`PgnViewerNotifier`) decouples user-facing viewer messages from Angular Material. Without a provider they go to the console; hosts bridge them to their own snackbar/toast/live region
- PGN viewer filter selection and data source are now persisted and restored on the next launch: the applied filters (players, result, ECO, time control, event, broadcast, ratings, upsets, FEN, sort order) plus the last Lichess year/month and PGN URL are re-applied automatically after the games finish loading — for the restored archive and for any archive loaded later — instead of being reset by the load. The new `PgnViewerSettingsService` (exported from the public API) owns the storage, and `NgxPgnViewerComponent.restoredStateFromStorage` lets a host reload the same archive before the filters are applied
- The PGN viewer's **Index start positions** option is enabled automatically in the packaged desktop app (detected through the `window.__desktop__` marker injected by `desktop/desktop-adapter.js`); in the browser it stays off unless the user checks it manually

### Changed
- **The PGN viewer no longer depends on Angular Material.** `MatSnackBar` was its only Material usage, yet every consumer of the component was forced to install Material + CDK + a theme for it. Messages now flow through `PGN_VIEWER_NOTIFIER`; `@angular/material` and `@angular/cdk` are declared as **optional** peer dependencies, required only by `PromotionDialogComponent`
- `NgxPgnViewerComponent`'s public surface is now only its inputs, outputs, models and documented methods. The ~39 members that exist purely for the template (move navigation, replay and practice controls, panel resizing, file inputs, cache actions) are `protected` — reachable from the template but no longer part of the contract
- `NgxChessgroundComponent.runFunction` is an `input.required<(el: HTMLElement) => Api>()` instead of a `model()`. A callback is never written back to by the component, and the README already documented it as required — omitting it is now a compile-time error instead of a silently blank board. **Breaking for anyone calling `runFunction.set(...)`**: bind `[runFunction]` in the template instead (see the updated README)
- `NgxPgnViewerComponent.urlInput` is a `linkedSignal` derived from the Lichess year/month picker rather than a plain signal kept in sync by an `effect()`. The derivation rule moved to the exported, unit-tested `resolveBroadcastUrl` helper; a hand-entered or restored custom URL is still preserved across picker changes
- Boolean inputs use `booleanAttribute` transforms, so `<ngx-pgn-viewer highlightLastMove>` yields a boolean rather than the string `''`. (`model()` inputs cannot transform and are unchanged.)
- `indexStartPositions` now defaults to `true` in the packaged desktop app and `false` on the web, decided by the library through `isDesktopRuntime()` instead of requiring every host to replicate that policy
- The RxJS `firstValueFrom` import was dropped from `PromotionService`; `afterClosed()` emits once, so the first value is unwrapped directly
- Startup is much faster when a previously loaded PGN is still cached: `PgnCacheService` now remembers a URL → content-hash bookmark (with the indexed game count / FEN replay window) and the viewer asks the worker to restore the parsed games and FEN index straight from the cache (`loadFromCache`), so the archive is no longer downloaded, decompressed and hashed again. On a cache miss the worker answers `cacheMiss` and the normal download path runs; a FEN-index request only accepts an entry that has the index built for the requested replay window. Hosts can check `NgxPgnViewerComponent.canLoadFromCache(url)` to skip network probes at startup
- The desktop app now opens **maximized**: `Deno.BrowserWindow` has no maximize/fullscreen option in Deno 2.9, so `desktop/server.ts` reads the webview's work area (`screen.availLeft/Top/Width/Height`) and applies it with `setPosition`/`setSize` — filling the screen while staying resizable and keeping the title bar

### Fixed
- `@angular/material` and RxJS were imported by library source but absent from `peerDependencies`, so the published manifest did not describe the package's real requirements. `jszip` was simultaneously listed in `peerDependencies` and in ng-packagr's `allowedNonPeerDependencies`
- `requestIdleCallback` in the viewer (`buildFilterLists` deferral) referenced `window` unguarded, which throws under SSR, and the handle was never cancelled — a pending callback could fire after the component was destroyed and write to its signals. It is now tracked and cancelled in `ngOnDestroy`, with the feature test done via `typeof requestIdleCallback`
- The viewer's file/zip loading duplicated error handling across two paths and used `FileReader`; it now shares one `loadFile(file)` implementation built on `File.text()`, so both inputs report identical failures
- The example app's `in3dDefaults` import reached past the public API into `../../../../ngx-chessground/src/units/in3d`; it is exported from `ngx-chessground` and now imported from there
- **Desktop builds now persist viewer state and the parsed-game cache on disk.** Deno Desktop serves the webview from a random localhost port on every launch, so the webview origin — and therefore `localStorage` and `IndexedDB` — was new each time; saved filters and the cache were silently lost on every restart, which is why the desktop app re-downloaded and re-indexed the archive every time. `desktop/server.ts` gained `/api/state/<key>` and `/api/cache/<hash>` endpoints backed by a per-user data directory, the new `PgnViewerStoreService` routes persistence there **only when `window.__desktop__` is present**, and the worker reads/writes its cache through `/api/cache` in desktop mode while the browser keeps using `localStorage`/`IndexedDB` unchanged. Cache files are capped (1 GiB each, 3 most recently used, 30-day TTL) and `clearPgnCache()` deletes them. Hosts should `await NgxPgnViewerComponent.whenStateReady()` before loading data so the restored archive URL is known

## [22.6.0] - 2026-09-10

### Changed
- Desktop builds now ship **Stockfish 19** WASM instead of Stockfish 18 (locally built from the latest `nmrugg/stockfish.js` + `official-stockfish/Stockfish` sources), giving the packaged macOS and Windows apps a stronger analysis engine

## [22.5.1] - 2026-09-05

### Added
- Windows desktop builds now embed the real app icon: `desktop/icon.ico` is declared per-platform in `deno.json` and passed to the bundler. `scripts/set-exe-icon.js` additionally patches the launcher `.exe` with it when the toolchain allows (Windows host or wine) — Windows reads the taskbar icon from the launcher executable, so cross-compiled builds without wine keep the stock launcher icon

### Fixed
- The packaged Windows desktop app (broken since 22.5.0) could not load its web UI / Stockfish from a compiled `deno desktop` bundle: paths built from `new URL(".", import.meta.url).pathname` produced an invalid `/C:/...` path on Windows. `desktop/server.ts` now derives its module directory from `import.meta.dirname` and joins paths with native separators
- Closing the app window no longer leaves a background process running — the embedded server now exits when the startup window closes

## [22.5.0] - 2026-09-05

### Added
- The app now boots into the **newest available Lichess monthly broadcast** instead
  of a bundled demo game: it probes the most recent archive (the month before the
  current one), falls back to the previous month when the newest isn't available
  yet, and only shows the demo game when no archive exists at all
- Practice mode in the PGN viewer ("Analyze Practice"): free/turn-based play from
  any position with continuous Stockfish analysis, undo/restart controls, and
  export of the session (copy FEN, copy SAN moves, copy/download PGN with
  `[%eval]` comments)
- Optional `config` input on `NgxChessgroundComponent`: applies a partial
  Chessground config to the live instance in place via `Api.set()`
- Desktop release automation: `scripts/release-desktop.sh` builds, packages and
  publishes macOS/Linux/Windows bundles and installers to GitHub Releases in one
  command (`npm run release:desktop -- <version>`)

### Changed
- Board position updates (navigation, replay, practice moves, PV previews) now
  reconfigure the existing Chessground instance in place instead of recreating
  it — preserving move animations and reducing per-update cost
- Practice mode is now **turn-based**: only the side to move may move (legal moves
  only), so flipping the board no longer locks out one side

### Fixed
- Chessground instance leak: every board update created a new Chessground
  instance without destroying the previous one, accumulating drag & drop
  listeners and causing stuck piece dragging (most visible in practice mode).
  Old instances are now destroyed before recreation and on component teardown

## [22.4.0] - 2026-08-14

### Added
- Upset game filter in the PGN viewer: keep only games where the weaker-rated player (by Elo) beats or draws the stronger-rated player, with configurable outcome flags (win/draw) and minimum Elo gap (default 300). When enabled, results sort by upset size (largest gap first by default)
- `stopOnErrorSide` signal on the PGN viewer (`'both' | 'white' | 'black'`) — stop-on-error replay now halts only on errors made by the configured side

### Changed
- Stop-on-error now attributes evaluation drops to the player who just moved (previously any absolute swing beyond the threshold triggered a stop, including moves that *gained* evaluation)

### Fixed
- `isUpsetGame` no longer counts equal-rating games as upsets when the minimum Elo gap is 0

## [22.3.0] - 2026-08-03

### Changed
- Updated Angular to 22.1 (core 22.1.0, CLI 22.1.2) across library and example app
- Library peer dependencies now declare `@angular/core`/`@angular/common` ^22.0.0 (previously ^21.0.0), matching the Angular version the library is built with

### Fixed
- Removed unused `RouterLink` import in privacy policy component

## [22.2.0] - 2026-07-05

### Added
- Privacy Policy page (Angular route + footer link) for Windows Store compliance
- Native MSI installer with proper `ngx-chessground.exe` launcher (no .bat wrapper)

### Changed
- Updated Deno to 2.9.1 canary (laufey v0.5.0) — fixes WebView2 runtime detection on Windows
- Windows portable build now uses `ngx-chessground.exe` entry point

### Fixed
- MSI installer no longer fails with "Failed to find the app exe path" WebView2 error
- Windows Store submission requirements met (privacy policy, x64 architecture, MSI installer)

### Removed
- Broken GitHub Actions cross-compile release workflow

## [22.1.0] - 2026-07-05

### Added
- Desktop app support via Deno Desktop (Linux x64, Linux ARM64, Windows x64, macOS)
- Fast replay mode with configurable time controls
- Meta tags for SEO with route-based title and description handling
- End-of-replay animations and visual enhancements

### Changed
- Refactored heading elements for consistency and improved accessibility
- Upgraded to Angular 22 dependencies
- Refactored PGN viewer and mini player components for accessibility and performance
- Enhanced board display styles and timeout handling in PGN viewer
- Improved scroll handling in HomePageComponent

### Fixed
- Improved DOM rendering and lifecycle management in NgxChessgroundComponent
- Optimized resize handling in PGN viewer with debounced logic

---

## [22.0.0] - Initial Angular 22 release
