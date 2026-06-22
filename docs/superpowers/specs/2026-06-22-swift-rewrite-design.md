# DevTools — Full Native Swift Rewrite

**Date:** 2026-06-22
**Status:** Approved design, pending implementation plan
**Branch:** `feature/swift-rewrite`

## Summary

Rewrite DevTools from a Tauri v2 app (Rust shell + React/TypeScript webview + Python
sidecar) into a **single native SwiftUI macOS application**. The UI, the app shell, and
**all backend logic** are reimplemented in Swift. There is **no inter-process
communication**: the former Python backend modules become in-process Swift `Service`
types that `@Observable` stores call directly with `async/await`.

The result is one native binary — no webview, no Rust, no Node, no Python.

## Motivation

- **Primary goal:** a true native macOS feel (real SwiftUI controls, window chrome,
  menus, scrolling, text editing, accessibility) — not a webview.
- Going native *and* keeping a Python sidecar was rejected as incoherent: it keeps two
  languages and makes bundling/signing/notarizing harder, not easier. Full native removes
  the entire IPC layer and yields a single, trivially-signable binary.

## Accepted trade-offs

1. **macOS-only, permanently.** Cross-platform (Windows/Linux/iOS) via Tauri is given up.
   The existing `src-tauri/icons/` Windows/iOS sets are abandoned.
2. **`networking_stats` is the one non-trivial port.** Replicating `psutil`'s per-interface
   byte counters requires `sysctl(NET_RT_IFLIST2)` + `getifaddrs()` C-interop. Every other
   backend module is a clean `Process` / `URLSession` / string-parsing port.
3. **Rewriting working, shipping software** (v0.1.3, Homebrew cask). Accepted because the
   end state is materially cleaner and native feel is the priority.
4. **LaTeX rendering fidelity.** KaTeX → **SwiftMath** (native). SwiftMath covers common
   math but a narrower symbol set than KaTeX; rare symbols may not render.

## Platform & dependencies

- **Target:** macOS 14 (Sonoma) — `@Observable` macro, modern SwiftUI, Swift Charts.
- **Distribution:** non-sandboxed app bundle via Homebrew cask (unchanged channel). Non-sandboxed
  is required so `lsof`, `netstat`, `crontab`, and `kill()` work without entitlements.
- **Dependencies:**
  - Apple frameworks only for 6 of 7 modules: SwiftUI, Swift Charts, Foundation, Network, Darwin/C interop.
  - **SwiftMath** (SPM) — LaTeX math rendering. The only third-party dependency. Vendored/pinned for offline builds.
- **Offline-first preserved:** no runtime network calls except the speed-test module (which is itself a network tool). No CDN assets.

## Architecture

```
macos/
  DevTools.xcodeproj
  DevTools/
    App/
      DevToolsApp.swift        @main, WindowGroup, app menus
      RootView.swift           sidebar + content split
      Sidebar.swift            collapsible, drag-reorder, ⌘1–9
      ModuleRegistry.swift     [Module] driving the sidebar (mirrors module-registry.ts)
      Icon.swift               icon-name → SF Symbol mapping
    Theme/
      Theme.swift              token struct + 3 concrete themes
      ThemeStore.swift         @Observable, persisted via @AppStorage
      Color+Hex.swift          hex/rgba → Color helpers
    Services/                  ← the former Python backend, now in-process
      PortService.swift
      NetworkService.swift     sysctl/getifaddrs C-interop
      SpeedTestService.swift   URLSession multi-stream + progress
      CronService.swift        crontab read/parse/write, job runner
      JSONService.swift        format / validate (was Rust)
      SysInterop/              thin C-interop helpers for NetworkService
    Modules/
      JSON/  Ports/  SpeedTest/  Network/  Regex/  LaTeX/  Cron/
        <Module>Store.swift    @Observable state (mirrors each Zustand store)
        <Module>View.swift     + sub-views
    Resources/
      servers.json             speed-test server list (15 entries, ported as-is)
    Tests/                     XCTest — services + pure logic
```

### Layering

- **View** (SwiftUI) → **Store** (`@Observable`, holds state + intents) → **Service**
  (stateless-ish async functions doing the system work). Views never touch Services
  directly; Stores own the async calls and own all polling lifecycles.
- No protocol seam / RPC abstraction between Store and Service (decision: "Full native, no
  IPC"). Services are concrete types injected into Stores for testability.

### State & persistence

- Per-module state: one `@Observable` class each, mirroring the existing Zustand store
  fields (enumerated per module below).
- Persisted preferences via `@AppStorage` (UserDefaults), replacing Zustand `persist` +
  localStorage:
  - `theme`: `"light" | "dark" | "tokyo-night"` (default `dark`; cycles light→dark→tokyo-night).
  - `moduleOrder`: `[String]` sidebar order (new modules appended).
  - LaTeX palette: `openCategories`, `categoryOrder`, `enabledCategories`.

### Polling

Each store owns a `Task` started in `.task {}` / `.onAppear` and cancelled on disappear.
Intervals preserved from today: Network **500ms**, Ports **2000ms**, Speed-test progress
**500ms**, Cron output **400ms**, Cron validation debounce **300ms**.

## Theming

Three themes are `Theme` value types holding the full existing token set, switched at
runtime through the SwiftUI `Environment` and persisted with `@AppStorage`. SF Symbols are
used for all icons (native feel).

Token groups (recreated exactly from the current CSS custom properties):

- **Background:** `bgPrimary`, `bgSurface`, `bgSurfaceHover`, `bgSurfaceActive`
- **Text:** `textPrimary`, `textSecondary`, `textTertiary`
- **Border:** `border`, `borderStrong`
- **Accent:** `accent`, `accentHover`, `accentText`
- **Status:** `danger`, `success`, `warning`
- **Syntax:** `syntaxString`, `syntaxNumber`, `syntaxBoolean`, `syntaxNull`, `syntaxKey`, `syntaxBracket`
- **Editor:** `editorBg`, `editorGutter`, `editorLineHighlight`, `editorCursor`, `editorSelection`

Concrete values (from `dark.css` / `light.css` / `tokyo-night.css`):

| Token | Light | Dark | Tokyo Night |
|---|---|---|---|
| bgPrimary | #f8f8fa | #1a1a1e | #1a1b26 |
| bgSurface | #ffffff | #232328 | #24283b |
| bgSurfaceHover | #f0f0f3 | #2c2c32 | #2a2e42 |
| bgSurfaceActive | #e8e8ec | #35353c | #32364a |
| textPrimary | #1c1c1e | #e8e8ed | #c0caf5 |
| textSecondary | #6b6f76 | #8b8b97 | #7982a9 |
| textTertiary | #9ca0a8 | #5c5c66 | #565f89 |
| border | rgba(0,0,0,.08) | rgba(255,255,255,.08) | rgba(192,202,245,.08) |
| borderStrong | rgba(0,0,0,.14) | rgba(255,255,255,.14) | rgba(192,202,245,.14) |
| accent | #5e6ad2 | #7c85eb | #7aa2f7 |
| accentHover | #4f5bc4 | #8b93ee | #89aff7 |
| accentText | #ffffff | #ffffff | #1a1b26 |
| danger | #e5484d | #e5484d | #f7768e |
| success | #30a46c | #30a46c | #9ece6a |
| warning | #f5a623 | #f5a623 | #ff9e64 |

(Syntax/editor token values are lifted directly from the three theme CSS files during
implementation.)

## Modules

### 1. JSON

- **Service (`JSONService`):** `format(content, indent) -> String` and
  `validate(content) -> (valid, error?, line?, column?)` via `JSONSerialization`. Replaces
  the **Rust** fast-path (these were never in Python). `indent == 0` minifies.
- **View:** toolbar (Open ⌘O, Save ⌘S, Validate, Format/Minify ⌘⇧F, view-mode picker),
  editor / tree / split views, drag-drop of `.json` files, file I/O via
  `NSOpenPanel`/`NSSavePanel`.
- **Store state:** `content`, `filePath?`, `isDirty`, `viewMode (editor|tree|split)`,
  `validationError?{message,line,column}`.

### 2. Ports

- **Service (`PortService`):** `listPorts() -> [PortEntry]` by running
  `lsof -i -P -n -s TCP:LISTEN` via `Process` and parsing (the macOS fallback path is the
  primary path natively — no root). `kill(pid)` via Darwin `kill(pid, SIGTERM)`; treat
  `ESRCH` as success, surface `EPERM` as a permission error.
- **`PortEntry`:** `pid, process, protocol="TCP", address, port` (sorted by port, dedup by (pid,port)).
- **View:** sortable table, kill button on row hover (kill → 500ms → refetch), 2s poll.
- **Store state:** `ports`, `error?`.

### 3. Speed Test

- **Service (`SpeedTestService`):**
  - `listServers() -> [ServerInfo]` from bundled `servers.json` (15 servers; `cloudflare` default).
  - `runPingBatch(nSamples=6, serverId?) -> PingBatchResult` — parallel TCP-connect timing
    (Cloudflare/Google/Quad9 default targets, or server host:443). Returns
    `latency_ms (median), min_ms, max_ms, jitter_ms, providers, samples, all_ms`.
  - `runDownloadTest(serverId?, numStreams=6, durationTargetS=10)` and
    `runUploadTest(...)` — multi-stream `URLSession` throughput. Returns
    `SpeedTestResult { speed_mbps, total_bytes, duration_s, streams }`.
  - Live progress exposed as an async stream / shared actor state (replacing the polled
    `get_speed_progress`): `{ total_bytes, elapsed_s, speed_mbps }` per phase, surfaced to
    the store at 500ms.
  - `ServerInfo`: `id, name, location, continent, download_url, upload_url?` (`{size}`
    templating + `Range` header logic ported).
- **View:** server picker grouped by continent (`(dl only)` when no upload URL), Start
  Test runs ping → download → upload; `MetricCard` gauges via **Swift Charts**; offline
  overlay via a lightweight reachability check.
- **Store state:** `ping/download/upload: TestMetric{status,value,subtitle,error?}`,
  `isRunning`, `isOnline`, `servers`, `selectedServerId?`, `downloadResult?`,
  `uploadResult?`, `pingDetails?`.

### 4. Network

- **Service (`NetworkService`):** `snapshot() -> NetworkSnapshot` — the one C-interop
  module:
  - Totals + per-interface byte/packet/error/drop counters via `sysctl(NET_RT_IFLIST2)`
    (`if_msghdr2`) — the psutil-equivalent path.
  - Interface flags/MTU via `getifaddrs()` (`IFF_UP`) + `ioctl(SIOCGIFMTU)`; addresses
    (IPv4/IPv6/MAC) via `getifaddrs()`.
  - Connections by status via parsing `netstat -an -p tcp` (+udp). On failure, `{total:0, by_status:{}}`.
  - `NetworkSnapshot { totals, interfaces{name→{io,is_up,speed,mtu,addrs}}, connections{total,by_status}, timestamp }`.
- **View:** dual-series bandwidth + packets area charts (**Swift Charts**), cumulative
  totals card, connections card, interface cards (up first, then by traffic). 500ms poll.
- **Store state:** `latest?`, `rates: [RatePoint]` (rolling window max **241**, computed as
  delta/Δt in-client), `error?`. `RatePoint { bytesRecv/SentPerSec, packetsRecv/SentPerSec }`.

### 5. Regex (client-side, no service)

- Native engine via Swift `Regex` / `NSRegularExpression`. Flags g/i/m/s mapped to
  options; global vs non-global controls all-matches vs first.
- **View:** flag toggles + match counter, pattern input, test string with synchronized
  colored highlight overlay (5 rotating colors), match list (text, `start:end`, positional
  `$1..` + named groups), replace panel with live preview + copy.
- **Store state:** `pattern`, `flags{global,caseInsensitive,multiline,dotAll}`,
  `testString`, `replacePattern`. (Session-only; not persisted.)

### 6. LaTeX (client-side, no service)

- Rendering via **SwiftMath**. Symbol data ported from `latex-symbols.ts`: **15
  categories, ~150 symbols** (`command`, `display`, `description`).
- **View:** collapsible/filterable/drag-reorderable symbol palette (left, resizable
  divider 15–50%), editor + live display-mode preview, inline `$…$` and display `$$…$$`
  copy blocks, Clear. Symbol buttons insert `command` at cursor and place the caret inside
  the first `{}`.
- **Store state (persisted):** `latex`, `openCategories: Set`, `categoryOrder: [String]`,
  `enabledCategories: Set`.
- **Render fidelity note:** symbols unsupported by SwiftMath fall back to showing the raw
  command rather than crashing; preview errors render inline, never fatal.

### 7. Cron

- **Service (`CronService`):** crontab as single source of truth via `Process`
  (`crontab -l`, `crontab -`). Managed jobs marked `# devtools:<uuid> <name>`; disabled by
  prefixing the command line with `# DISABLED: `; external jobs/comments/env preserved on
  rewrite.
  - `getJobs`, `addJob(name,cronExpression,command)`, `updateJob(id, …partial)`,
    `deleteJob(id)`, `toggleJob(id,enabled)`, `runNow(id) -> runId`,
    `getRunOutput(runId) -> {output,done,exit_code?}`, `validateExpression(expr) -> {valid,error?}`.
  - `CronJob { id, name, cronExpression, command, isEnabled, source: "devtools"|"external" }`.
  - Job runner: background `Process`, stdout/stderr buffered per `runId` in an actor;
    5-field cron validation ported (regex + per-field range checks, no deps).
- **View:** header (counts, refresh, +), error banner, table (toggle / name / schedule /
  command / edit-delete-run, `ext` badge for external), slide-in form (preset dropdown +
  free text, 300ms debounced validation indicator), terminal-style output panel polling at
  400ms.
- **Store state:** `jobs`, `error?`, `loading`, `editingJob?`, `isAdding`,
  `runState?{jobId,jobName,jobCommand,runId,output,done,exitCode?}`.

## Testing & success criteria

- **Unit tests (XCTest):** `JSONService` format/validate (incl. error line/column), regex
  engine (flags, groups, replace), cron validation + crontab parse/rebuild round-trip,
  network rate computation (delta/Δt, window cap), `Theme` token completeness (every token
  present in all 3 themes), `lsof`/`netstat` parsers against captured fixtures.
- **Manual parity:** app builds via `xcodebuild`, launches, every module reaches
  behavioral parity with the current app (ports list + kill, live network charts, full
  speed test, cron CRUD + run, regex highlighting, latex preview, json format/tree).
- **Definition of done:** all 7 modules at parity; `src/`, `src-tauri/`, and `backend/`
  removed; release/Homebrew pipeline updated to build and ship the native app.

## Out of scope

- New features beyond current parity.
- Windows/Linux/iOS targets.
- App Store / sandboxing.
- Changing the speed-test server list or cron semantics.

## Migration / retirement

`src/`, `src-tauri/`, and `backend/` are deleted once parity is verified. `package.json`,
Vite, Tailwind, and Tauri config are removed. The release workflow and Homebrew cask are
updated to build the Swift app bundle. `.claude/CLAUDE.md` is updated to describe the new
Swift architecture.
