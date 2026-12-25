# 05. Explorer Dock & Performance — Mac Island & Dock (I1) + Dynamic Island (I2)

**Source of truth:** `mod.wh.cpp` (149,270 lines). Symbol anchors from `E1_MOD1_MAP.md` (Mod 1/explorer symbols), `E2_MOD2_MAP.md` (I2 / `DynamicIsland2`), and `MERGED_MOD_ARCHITECTURE.md` (§1, §2.1, §6).

---

## 1. explorer.exe Dock & Taskbar Subsystem

### Process-isolation guarantee: ZERO Mod 2 code in `explorer.exe`

`explorer.exe` runs **only** the Mod 1 explorer part (dock, transparent taskbar, tray, progress hooks). It loads `ExplorerModInit` / `ExplorerModAfterInit` / `ExplorerModSettingsChanged` / `ExplorerModBeforeUninit` and **does not** initialize any Mod 2 (`DynamicIsland2`) window, thread, or resource. All Mod 2 code lives in `windhawk.exe -tool-mod` inside `namespace DynamicIsland2` (L120842–L148635).

| Symbol | Line | Role |
|---|---:|---|
| `ExplorerModInit` | L120645 | Explorer-side init; taskbar.dll symbol loading. |
| `ExplorerModAfterInit` | L120684 | Post-init explorer setup. |
| `ExplorerModSettingsChanged` | L120803 | React to Windhawk settings changes in explorer. |
| `ExplorerModBeforeUninit` | L120708 | Explorer teardown. |

### ApplyStyle

Three occurrences (E1 §"Explorer.exe key functions"):
- **L9065**: `bool ApplyStyle(XamlRoot xamlRoot, HWND hWnd, bool mainTaskbar)` — applies dock styling to a taskbar XAML root.
- L9262 / L9266: lambda invocation + failure log (`IslandLog(L"ApplyStyle failed for %p", hWnd)`).

Runs on the taskbar thread; styles the taskbar XAML so the I1 dock overlays correctly.

### OnRendering

Five occurrences (E1):
- **L6058**: `void OnRendering(winrt::Windows::Foundation::IInspectable const&, ...)` — composition rendering callback that keeps the dock aligned with the taskbar.
- L6066: `winrt::auto_revoke, OnRendering` revoker registration.
- L7050, L7273 (second `OnRendering` at L7273), L9199.

Maintains the relative origin at the taskbar corner so dock clipping stays correct as the taskbar renders.

### ClipDockWindow

Fifteen occurrences; definition at **L10056**: `void ClipDockWindow(HWND hWnd, const RECT* next = nullptr)`. Clips the dock window to the taskbar/work area so dock icons and the shelf are cut around fullscreen apps and moving taskbars. Taskbar-thread only (L5746 comment). Call sites: L7904, L10190, L12286.

### ResetDockBehavior

Four occurrences; definition at **L8908**: `void ResetDockBehavior()`. Declaration L4900; call sites L4903, L10058 comment. Resets dock auto-hide/show behaviour when the taskbar state changes.

### ResetDockOfTaskbar (g_ownClips dead-HWND pruning)

Five occurrences; definition at **L8972**: `void ResetDockOfTaskbar()`. Declaration L8906; call sites L8921, L8952, L9078. Recomputes dock clipping per taskbar and performs **`g_ownClips` dead-HWND pruning** — removes clip entries whose HWND no longer exists so stale clips don't accumulate across taskbar restarts.

---

## 2. Windows 11 24H2 / 25H2 Taskbar Thumbnail Preview Positioning

### Symbol hooks in `Taskbar.View.dll`

| Symbol | Line | Role |
|---|---:|---|
| `FlyoutFrame_UpdateFlyoutPosition_Hook` | L120352 | `void WINAPI FlyoutFrame_UpdateFlyoutPosition_Hook(void* pThis)` — hooks `Taskbar.View.dll`'s `FlyoutFrame::UpdateFlyoutPosition` to reposition thumbnail flyouts relative to the dock. Registered at L120413. |
| `MapWindowPoints_Hook` | L120361 | `int WINAPI MapWindowPoints_Hook(HWND hWndFrom, ...)` — intercepts `MapWindowPoints` so thumbnail coordinates are translated into dock-relative space. Registered at L120669 via `WindhawkUtils::SetFunctionHook(MapWindowPoints, MapWindowPoints_Hook, ...)`. |
| `FindDockThumbnailAnchor` | ~L4980 / ~L119260 (arch §1) | Locates the dock anchor HWND/RECT that thumbnail previews attach to. |

### dock.thumbnailOffset

`dock.thumbnailOffset` (YAML L188, `dock` group L144): int, DIPs, default **`0`**, valid range **`-80..80`**. Offsets the positioned taskbar thumbnail preview relative to the dock anchor. Consumed by the `FlyoutFrame::UpdateFlyoutPosition` / `MapWindowPoints_Hook` hook pair so previews sit beside/above the dock instead of under it.

### WatchThumbnails()

| Symbol | Line | Role |
|---|---:|---|
| `WatchThumbnails` | L5996 | `void WatchThumbnails()` — starts/stops monitoring taskbar thumbnail windows. |
| `PlaceThumbnailWindows` | L5979 | Places/docks the thumbnail preview windows. Call sites L7941, L7945, L10095. |
| `ThumbnailSubclassProc` | L5946 | `LRESULT CALLBACK ThumbnailSubclassProc(...)` — subclass proc for thumbnail windows. |
| `UnwatchThumbnails` | L6034 | `void UnwatchThumbnails()` — stops monitoring. Call site L8918. |

Throttle: **`200ms` / `500ms`** (watch cadence vs. placement cadence). Includes **dead-HWND pruning** — thumbnail windows whose HWND is gone are dropped from the tracking list so the list doesn't grow unbounded across explorer restarts.

---

## 3. Complete Optimization Ledger (Tiers 1–4 + Regression Fix Pass)

### Reduction summary

| Metric | Before | After | Delta |
|---|---:|---:|---|
| Source lines (`mod.wh.cpp`) | 189,076 | **148,969** | −40,107 (−30%+) |
| Object `-O1` size | — | ~9.1 MB | −30%+ |

### What was stripped / merged

| Item | Saving | Detail |
|---|---:|---|
| 13 hardcoded languages (Mod 1) + `Loc()` tables (I2) | −25,119 lines | 100% English retained; multilingual string tables removed. |
| Metadata + multilingual YAML (13–14 languages) | −1,339 lines | Header/README/settings YAML trimmed to 660 lines with dual author attribution. |
| Faísca pet (entirety) | −10,203 lines | `Panels()` 27 → 26; 0 pet timer, 0 pet audio thread, 0 pet pack load, 0 pet window. |
| Duplicate I1 `MediaThreadProc` | ~−580 lines | Unified into single `DynamicIsland2::MediaThreadProc` (L132152). |
| Duplicate I1 `MediaPanel` + `MediaPanel::*` | −2,864 lines | `class MediaPanel` removed; `Panels()` 26 → 25. Click Media/Visualizer on I1 now opens I2 Media tab via `SwitchI2ToMediaTab`. I1 volume/brightness scroll bubble removed (I2 handles HUD directly). |
| Merged KB + Mouse hook thread | −1 thread / −1 MB stack | `MouseThreadProc` folded into `DynamicIsland2::KeyboardThreadProc` (L144186). I2 skips `WH_KEYBOARD_LL` when I1's `ShortcutThreadProc` (L101646) is active (`SetI1KeyboardHookActive`). |
| Single WNF DND | −1 WNF kernel subscription | One `0x0D83063EA3BF1C75ULL` subscription shared by I1 + I2 (`StartSharedWnfDnd` L2638 / `StopSharedWnfDnd`). |

### Tier 4 + CPU / Memory / Handle regression fixes

| Fix | Symbol / anchor | Effect |
|---|---|---|
| D2D brush / gradient pooling | `Renderer::AcquireBrush` (L137335), `sheenGrad_` | Zero per-frame brush/gradient allocation; brushes acquired from cache, gradients pooled. |
| Zero-copy thumbnail | `MergedBridge` shared `shared_ptr` thumbnail | Bypasses ~100 KB cover-art copy per frame; thumbnail shared by ref-counted pointer. |
| 11-field `Island::Render` anchor dirty-check + `thread_local` | `Island::Render` (L105705) | 11 anchor fields dirty-checked; `thread_local` avoids cross-frame recompute; `PublishAllI1Anchors()` only when anchor state actually changed (`g_anchorGen++`). |
| `TrafficCollect` idle UIA `ReadTaskbar` gating | `TrafficCollect` (L123871), `Collector::Tick` (L124779) | UIA `ReadTaskbar` gated when idle; UIA proxy released after 60 ticks; `taskbar_.Reset()` every 60 ticks. Adaptive sleep 1s / 2s / 4s. |
| `mediaAnimating` / `g_audioCaptureNeeded` gating | `MediaThreadProc` (L132152), `AudioThreadProc` (L133933) | Visibility + playing gating keeps collapsed media at 60 FPS; audio loopback capture only when needed. |
| Dirty-rect anchor updates | `Island::Render` (L105705) | Anchor rect updates limited to dirty rect; no full repaint when anchor unchanged. |
| `EnsureTopmost` 5s rate-limit | `EnsureTopmost` (L130894) | Topmost enforcement rate-limited to once per 5s to stop z-order thrash. |
| `BluetoothThreadProc` adaptive sleep | `BluetoothThreadProc` (L133640) | Gated WinRT `DeviceWatcher`s behind BT settings + event-driven `g_btWakeEvent` (`INFINITE` when off or battery poll disabled; exact due-time sleep otherwise). |

### Tier 5 — Idle CPU, Handle & Memory Spike Hardening

| Fix | Symbol / anchor | Effect |
|---|---|---|
| `TrafficCollect` NIC-first idle gate + handle release | `Collector::Tick` (`L124815`), `BackgroundJobs` (`L124547`, `L124715`) | Runs 1 `GetIfTable2` + non-blocking `DirWatch` + `FindWindowW(OperationStatusWindow)` first; skips `RefreshProcesses`/`SampleProcesses`, WinRT `StoreTick` (`AppInstallManager`), WinRT `CheckMetered` (`NetworkInformation`), `SteamTick`, `TorrentTick`, `ReadTitles`, `ExplorerTick` when idle; clears `procs_`/`denied_` after 15 idle ticks (**−200–350 `OpenProcess` kernel handles**); lazy-starts `BackgroundJobs` on first Windows background traffic + releases WMI `svc` & calls `CoFreeUnusedLibraries()` after 60s idle; `taskbar_.Reset()` at 20 idle ticks + `CoFreeUnusedLibraries()`; caps `steamCovers_` (64) & `adapters_` (64). |
| Zero-wake event-driven idle parking (4 threads) | `g_audioWakeEvent` / `g_trafficWakeEvent` / `g_notifWakeEvent` / `g_btWakeEvent` (`L127878`), `StartThreads`/`StopThreads` (`L148768–L148845`) | `AudioThreadProc` parks `INFINITE` when `!g_audioCaptureNeeded`; `TrafficThreadProc` delays `winrt::init_apartment` & parks `INFINITE` when `!settings.transfers` (1s active / 3s idle / 5s parked); `NotificationThreadProc` parks `INFINITE` & clears caches when `!g_bannersEnabled`, replaces 500ms slice loop with 60s subscribed fallback (0ms WNF/WinRT wake), backs off 30s→300s on `Denied`; `BluetoothThreadProc` gates Classic+BLE `DeviceWatcher`s on BT settings, guards callbacks via `watchersActive`, caps `g_bluetoothBatteryCache` (32), checks `g_stopEvent` + `g_bluetoothConnectGeneration` in retry thread. |
| Non-media tab & empty Transfers CPU gate | `RenderThreadProc` (`L147830`, `L148105`, `L148161`) | `primaryMediaViewVisible` gates `mediaWaveformVisible` & `mediaAnimating` on active Media tab (or `g_tabAnimating`) when expanded, preventing 60 FPS CPU software D2D + 16ms WASAPI loopback on Clock/FileTray/HW Monitor/Bluetooth/Clipboard/Transfers tabs; empty Transfers card renders at 0 FPS instead of 15 FPS. |
| `RenderThreadProc` & `UpdateSystemSnapshot` poll reduction | `UpdateSystemSnapshot` (`L134724`), `RenderThreadProc` (`L147447`, `L147741`, `L147988`, `L148419`), `DashboardWorker` (`L145979`) | Removes dead `foregroundTitle` (`OpenProcess` + `QueryFullProcessImageNameW` every 1s) and skips `UpdateSystemSnapshot` entirely when `!hwMonitorVisible` (closing PDH GPU/Net immediately); caches `GetDiskFreeSpaceExW` 10s; gates privacy wake via `privacyDots` + `MergedBridge::IsSharedPrivacyActive()` (15s safety / 3s fallback); relaxes steady brightness poll 4 Hz → 1 Hz (4 Hz only while flyout active); throttles missing audio/mic endpoint retry 1s → 30s; dirty-checks `SetI2Interaction` and reuses `frameAnchorMon`; relaxes settled idle wait 50/100ms → 80/150ms; raises `DashboardWorker` midnight clamp 15s → 300s. |
| Idle memory reclaim & hot-path D2D/DWrite pooling | `Renderer::TrimForIdle` (`L136838`), `DrawTimeDashboard` (`L139788`), `DrawIslandShape` (`L138081`) | After 15s parked/hidden, frees backing DIB + transient D2D pools + `transferBitmaps_` + `DwmBackdrop::DestroyAll()`; pools 11 hot-path `CreateSolidColorBrush` sites (`DrawStyledProgress`, `DrawSpectrum*`, `DrawHardwareMonitorDashboard`, `DrawPrivacyDots`, `DrawClipboard`, `DrawCountdownProgress`, `DrawBluetoothDashboard`, `DrawFileTray`, `DrawMedia` divider); caches 3-slot `IDWriteTextLayout` in `DrawTimeDashboard` (0 allocs/frame when unchanged, cleared in `EnsureTextFormats`/`ReleaseCachedResources`); routes `DrawIslandShape` notch stroke through `GetShapeGeometry`; removes dead `IslandDndCallback`. |

### Resulting runtime characteristics

- Single `windhawk.exe -tool-mod` process hosts I1 + I2 (permanent MTA via `CoIncrementMTAUsage`).
- Unified SMTC media thread (`MediaThreadProc` L132152): WinRT revokers, sleeps `INFINITE` when idle / `5000ms` when playing; serves both I1 and I2.
- Unified input thread (`KeyboardThreadProc` L143833): KB + Mouse in one thread.
- Shared COM singletons: `IWICImagingFactory` (L2440), `IDWriteFactory` (L2476), MTA `IMMDeviceEnumerator` (L2514).
- Shared foreground cache TTL 150ms (`QueryForegroundCached` L2681), shared `GetSystemPowerStatus` TTL 1s (`GetPowerStatusCached` L2404), shared clipboard lock (`g_sharedClipboardReadLock` L2577).

---

## 4. Do-Not-Regress Checklist for Future AI Agents

Before touching any of the following, confirm the invariant still holds:

1. **explorer.exe isolation**: No `DynamicIsland2` symbol, window, thread, or WNF subscription may be created in `explorer.exe`. Only `ExplorerModInit/AfterInit/SettingsChanged/BeforeUninit`.
2. **`I2_` prefix**: All I2 settings/runtime keys keep the `I2_` prefix; never introduce an I2 key that could collide with I1 legacy keys (`islandTheme`, `islandColor*`, `animationsIsland`).
3. **`WM_APP + 0x46x` range**: `kWmAppI1AnchorChanged` (0x460), `kWmAppI2FocusMedia` (0x461), `kWmAppSharedThemeChanged` (0x462) — do not reuse these IDs for other messages.
4. **Window classes**: `Windhawk.MacIslandDock.DynamicIsland2` and `Windhawk.MacIslandDock.DynamicIsland2Backdrop` must remain unique; do not reuse I1's `WindhawkMacIslandDockIsland` / `...Panel` classes.
5. **Hotkey IDs**: `0x4201` (Hide/Show), `0x4202` (Mic Mute) stay reserved for I2.
6. **Timer ID**: `0x4949` (`kClipHistoryTimerId`) stays reserved.
7. **Storage paths**: I2 stays under `i2_filetray\<SID>\items.dat`, `i2_Clipboard\history.bin`, `i2_transfers.dat`; do not write I2 files to the I1 mod-storage root.
8. **SharedTheme keys**: `sharedThemeId`, `sharedThemeMigrated`, `sharedThemeSync`, `sharedCustomBg/Fg/Sec/Icon/Border`, `sharedCustomBgAlpha` — migration is one-shot (`sharedThemeMigrated`); do not republish on every settings change (`s_lastConfiguredPreset` / `s_presetInitialized` guards).
9. **Brush/gradient pooling & idle trim**: `AcquireBrush` / `raisedStrongBrush_` / `sheenGrad_` / `timeDashCache_` must stay cached (no per-frame `CreateSolidColorBrush` / `CreateNotchGeometry` / `CreateTextLayout` in hot draw paths); keep `Renderer::TrimForIdle()` + `DwmBackdrop::DestroyAll()` after 15s parked.
10. **Thumbnail zero-copy**: Keep `shared_ptr` thumbnail sharing; do not reintroduce ~100 KB per-frame cover-art copies.
11. **Anchor dirty-check**: `PublishAllI1Anchors()` (L119814) only fires when the 11 anchor fields changed (`g_anchorGen++`); do not call it unconditionally every frame.
12. **TrafficCollect idle gating**: Keep the NIC-first `GetIfTable2` gate, 15-tick idle `procs_.clear()` (releasing `OpenProcess` handles), 20-tick `taskbar_.Reset()` + `CoFreeUnusedLibraries()`, lazy `BackgroundJobs` + 60s WMI reset, gated `StoreTick`/`CheckMetered`, and adaptive 1s/3s/5s sleep (`INFINITE` when disabled).
13. **Media/audio gating**: `mediaAnimating` / `g_audioCaptureNeeded` must keep visibility + active-Media-tab (when expanded) + playing gating so collapsed media holds 60 FPS while non-media tabs incur 0 FPS / 0 WASAPI loopback, and `AudioThreadProc` parks `INFINITE` on `g_audioWakeEvent`.
14. **`EnsureTopmost` rate-limit**: Keep the 5s rate-limit; do not call every frame.
15. **`BluetoothThreadProc` & `NotificationThreadProc` idle wait**: Keep WinRT `DeviceWatcher`s gated behind BT settings, `watchersActive` callback guard, and `INFINITE` event-driven waits (`g_btWakeEvent` / `g_notifWakeEvent`) when disabled or idle.
16. **`dock.thumbnailOffset` range**: Keep validation within `-80..80` DIPs; default `0`.
17. **`MediaAutoExpand`**: remains removed/hardcoded `true`; do not resurrect a YAML key.
18. **`I2_Modules.Language`**: English-only; do not re-add multilingual tables.
19. **`animationsIsland` vs `animations.speed`**: remain separate storage keys; do not conflate.
20. **Compile target**: `clang++.exe -c -O1` object build must still pass with 0 errors (only pre-existing warnings allowed).

---

## 5. Build & deploy commands

### 5.1 Object compile (Windhawk compiler, `-c -O1`)

Run from an elevated PowerShell in the workspace or pointing at the target file:

```powershell
& "C:\Progra~1\Windhawk\Compiler\bin\clang++.exe" -c -O1 -x c++ -std=c++23 -target x86_64-w64-mingw32 `
  -ffp-exception-behavior=maytrap -DUNICODE -D_UNICODE `
  -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 `
  -D__USE_MINGW_ANSI_STDIO=0 -DWH_MOD -DWH_EDITING -include windhawk_api.h `
  -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers `
  -Wno-cast-function-type-mismatch -Wno-unneeded-internal-declaration -Wno-unused-private-field `
  -I"C:\Progra~1\Windhawk\Compiler\include" -DWIN32_LEAN_AND_MEAN `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp" `
  -o "$env:TEMP\mod_check.o"
```

Expected: exit 0, 0 errors (only pre-existing warnings). Full merged build is `mod.wh.cpp` at `C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp` (6,339,586 bytes).

### 5.2 Administrator deployment (`C:\ProgramData\Windhawk\EditorWorkspaces\5\`)

The current user (`danh`, `BUILTIN\Users`) has **read + execute only** on this folder and its `.git` (no write/append). Deploy must run as Administrator (Windhawk Editor elevated, or `TakeOwn`/`icacls` fix by an admin):

```powershell
# Run PowerShell as Administrator
Copy-Item -Force `
  "C:\Users\hdanh\.t3\scratch\2026-12-22-1-c-5cprogramdata-5cwindhawk-5ceditorworkspaces-1b877d6a\merged_mod1.wh.cpp" `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\mod.wh.cpp"
Copy-Item -Force `
  "C:\Users\hdanh\.t3\scratch\2026-12-22-1-c-5cprogramdata-5cwindhawk-5ceditorworkspaces-1b877d6a\MERGED_MOD_ARCHITECTURE.md" `
  "C:\ProgramData\Windhawk\EditorWorkspaces\5\MERGED_MOD_ARCHITECTURE.md"
```

Backup-first pattern (recommended per thread note): `Copy-Item ... -Force` after backing up the existing `mod.wh.cpp`. After deploy, restart Windhawk / reload the mod so `WhTool_ModInit` re-runs (`SharedTheme::Init()` → `StartIslandThread()` → `DynamicIsland2::ModInit()`).

---

**Doc file line counts:** `docs/04-SETTINGS-AND-PERSISTENCE.md` + `docs/05-EXPLORER-DOCK-AND-PERF.md` created under `windhawk-mods-repo\docs\`.
