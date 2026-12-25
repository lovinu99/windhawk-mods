# 02 — Merged Bridge & Flows (`namespace MergedBridge`, L808–L1495)

Reference source: `mod.wh.cpp` (canonical, 148,969 lines). All symbols and line numbers come from `E1_MOD1_MAP.md` (Mod 1 map) and `E2_MOD2_MAP.md` (DynamicIsland2 map).

`namespace MergedBridge` (`L808–L1495`, 688 lines) is the in-process bidirectional bridge between Island 1 (Mod 1, global namespace) and Island 2 (`namespace DynamicIsland2`). It lives inside `windhawk.exe -tool-mod` (the single process hosting both islands) and exposes shared runtime services through SRWLOCK-protected shared state, atomics, shared COM factories, shared caches, and `WM_APP` bridge messages (`0x460` / `0x461`).

---

## 1. API & Data Contract Reference Table

Complete `namespace MergedBridge` surface (`L808–L1495`):

| Line | Kind | Symbol | Contract / Purpose |
|------|------|--------|--------------------|
| `810` | const | `constexpr UINT kWmAppI1AnchorChanged = WM_APP + 0x460;` | Bridge message posted I1 → I2 when I1 anchors (pill rect, open/closed state, panel-open state) change. |
| `812` | struct | `struct I1AnchorEntry` | Per-monitor I1 anchor record: monitor handle, pill screen rect, isOpen, anyPanelOpen, plus bookkeeping fields. |
| `831` | func | `inline void SetI2Hwnd(HWND hwnd)` | Registers I2 window handle target for `PostMessageW` bridge messages. |
| `835` | func | `inline uint64_t GetI1AnchorGen()` | Returns current anchor generation counter (`g_anchorGen`); bumped on anchor state change so consumers can detect staleness. |
| `839` | func | `inline void PublishI1Anchors(const std::vector<I1AnchorEntry>& entries)` | Publishes the full per-monitor anchor set from `Island::Render` / `Panel::Open`/`Close` under SRWLOCK; bumps generation and posts `kWmAppI1AnchorChanged` when state changed. |
| `871` | func | `inline void ClearI1Anchors()` | Clears published anchors (used on shutdown / I1 teardown). |
| `887` | func | `inline bool QueryI1Anchor(HMONITOR monitor, I1AnchorEntry* out)` | Read-side query for I2's `ComputeStageLayout` to anchor under the I1 pill on the right monitor. |
| `907` | struct | `struct I2InteractionEntry` | Per-monitor I2 interaction record: visibility, active state, pill rect, used for hover-keep-open and bridge-gap math. |
| `918` | func | `inline void SetI2ContextMenuOpen(bool open)` | Marks I2 context menu open/closed (suppresses hover-keep-open while menu is shown). |
| `922` | func | `inline void SetI2Interaction(HMONITOR monitor, bool visible, bool active, const RECT& pillRect)` | Publishes I2 hover/active state back to I1 (`Island::CheckAutoHide` consumes it). |
| `931` | func | `inline void ClearI2Interaction()` | Clears I2 interaction state. |
| `937` | func | `inline bool IsI2HoveredOrActive(HMONITOR monitor, POINT cursor)` | Bridge gap: true when cursor is over I2 pill / in the `[max(pillScreenRect.bottom, bottomWithPanels) - 4 .. i2.top + 4]` gap — keeps I1 open like an I1 panel. |
| `981` | func | `inline void SetI2PrivacyWake(HANDLE ev)` | Registers I2 privacy wake event handle. |
| `985` | func | `inline void PublishSharedPrivacy(bool active, const std::wstring& micApp, const std::wstring& camApp)` | Event-driven privacy snapshot (mic/cam app names) pushed to I2; no polling. |
| `1005` | func | `inline bool TryReadSharedPrivacy(bool* micActive, ...)` | O(1) read of shared privacy state by I2. |
| `1022` | func | `inline bool IsSharedPrivacyActive()` | Fast check so I2 `RenderThreadProc` skips 3s fallback polling when I1's event-driven `PrivacyThreadProc` is already pushing updates via `g_privacyWake`. |
| `1026` | func | `inline void PublishSharedUsage(int cpu, int ram, int gpu, ULONGLONG tick)` | Hardware telemetry (CPU/RAM/GPU + tick) published by I1's `UsageThreadProc` for I2 reuse. |
| `1035` | func | `inline bool TryReadSharedUsage(int* cpu, int* ram, int* gpu)` | I2 reads cached telemetry; freshness checked against `g_sharedUsageTick` and `GetTickCount64()`. |
| `1055` | func | `inline bool GetPowerStatusCached(SYSTEM_POWER_STATUS* out)` | 1s TTL cached `GetSystemPowerStatus` shared by both islands (Battery Saver / percent checks). |
| `1087` | func | `inline void MarkShuttingDown()` | Sets shutdown flag so bridge services stop accepting new publications. |
| `1091` | func | `inline HRESULT GetSharedWicFactory(IWICImagingFactory** out)` | Singleton `IWICImagingFactory` created once in permanent MTA (`CoIncrementMTAUsage`); shared by I1 + I2 thumbnail decode. |
| `1127` | func | `inline HRESULT GetSharedDWriteFactory(IDWriteFactory** out)` | Singleton `IDWriteFactory` (`DWRITE_FACTORY_TYPE_SHARED`) shared across both islands. |
| `1165` | func | `inline HRESULT GetSharedAudioEnumeratorMTA(IMMDeviceEnumerator** out)` | MTA `IMMDeviceEnumerator` shared by I2 `AudioThreadProc` / `DashboardWorker` (STA `g_volumeEnumerator` kept separate). |
| `1202` | func | `inline void InitSharedResources()` | Initializes shared COM singletons + WNF DND subscription (called from `WhTool_ModInit`). |
| `1212` | func | `inline void ShutdownSharedResources()` | Releases shared COM factories + WNF subscription (called from `WhTool_ModUninit`). |
| `1230` | struct | `struct ClipboardLockGuard` | RAII guard around the shared clipboard read lock (`g_sharedClipboardReadLock` → Mod 1 `g_clipboardReadLock`) to avoid `OpenClipboard()` contention. |
| `1246` | func | `inline void SetSharedAnimParams(int speedPercent, int level)` | Pushes I1 `ApplyAnimationChoice` speed (50–200%) and level into the bridge; consumed by `RenderThreadProc`. |
| `1250` | func | `inline float GetSharedAnimSpeedMultiplier()` | Returns the shared animation speed multiplier. |
| `1253` | func | `inline int GetSharedAnimLevel()` | Returns the shared animation level. |
| `1258` | const | `constexpr UINT kWmAppI2FocusMedia = WM_APP + 0x461;` | Bridge message posted I1 → I2 to switch I2 to the Media tab when Media/Visualizer is clicked on the I1 pill. |
| `1260` | func | `inline void SwitchI2ToMediaTab()` | Posts `kWmAppI2FocusMedia` to I2's `OverlayWndProc`; I2 sets `g_idleTab = 0` / `I2_LastTab = 0` and renders immediately. |
| `1269` | func | `inline void SetI2BrightnessCallback(void (*cb)(int))` | Registers I2's brightness-change callback target. |
| `1273` | func | `inline void NotifyBrightnessChanged(int percent)` | Instant brightness push from `Island::SetBrightness` → `OnI1BrightnessChanged` (LCD-poll guard + first-step nudge). |
| `1280` | const | `constexpr ULONGLONG kSharedWnfQuietHours = 0x0D83063EA3BF1C75ULL;` | Single shared WNF quiet-hours / DND subscription UUID. |
| `1288` | func | `inline void SetI1DndTarget(HWND hwnd, UINT msg, WPARAM wp)` | Registers I1 as DND drop target (hwnd + message + wparam) for shared WNF DND. |
| `1293` | func | `inline void SetI2DndCallback(void (*cb)(bool))` | Registers I2 DND active-state callback. |
| `1296` | func | `inline bool GetSharedDndActive()` | Returns shared DND active state (atomically read). |
| `1317` | func | `inline void StartSharedWnfDnd()` | Starts the single kernel WNF DND subscription updating I1 (`WM_APP_STATUS`) + I2 (`OnSharedDndChanged`). |
| `1341` | func | `inline void StopSharedWnfDnd()` | Stops the shared WNF DND subscription. |
| `1360` | func | `inline void QueryForegroundCached(HWND* outHwnd, RECT* outRect, HMONITOR* outMon)` | 150ms TTL cached foreground window / fullscreen / process-path query for `ShouldSuppressForForeground`. |
| `1391` | struct | `struct SharedMediaSnapshot` | Zero-copy media snapshot: track title/artist, album art as `shared_ptr<const vector<BYTE>>`, playback state, volume, brightness, `artLoading` state machine. |
| `1411` | func | `inline void SetI2MediaWakeEvent(HANDLE ev)` | Registers I2 media wake event. |
| `1414` | func | `inline void WakeI2Media()` | Signals I2 media wake event. |
| `1419` | func | `inline void SetI1MediaWatch(bool wanted, HWND hwnd, UINT msg)` | Registers I1 as media watch target (hwnd + message). |
| `1425` | func | `inline bool IsI1MediaWanted()` | Returns whether I1 wants media notifications. |
| `1428` | func | `inline void PublishSharedMedia(const SharedMediaSnapshot& snap)` | Publishes a media snapshot (single unified SMTC source via `MediaThreadProc`). |
| `1437` | func | `inline bool TryReadSharedMedia(SharedMediaSnapshot* out)` | O(1) read of the latest shared media snapshot. |
| `1444` | func | `inline void QueueI1MediaCommand(int cmd, double posSec)` | Queues media commands (play/pause/prev/next/seek) destined for I1. |
| `1450` | func | `inline bool PopI1MediaCommands(std::vector<std::pair<int, double>>* out)` | Drains queued I1 media commands. |
| `1466` | func | `inline void SetI2InputThreadId(DWORD tid)` | Registers I2 input thread id. |
| `1469` | func | `inline void WakeI2InputThread()` | Wakes I2 input thread. |
| `1474` | func | `inline void SetI1KeyboardHookActive(bool active)` | Tells I2 whether I1's `ShortcutThreadProc` owns `WH_KEYBOARD_LL` (avoids duplicate low-level keyboard hook). |
| `1479` | func | `inline bool IsI1KeyboardHookActive()` | Query for I2's `KeyboardThreadProc`. |
| `1486` | func | `inline void SetI2ToastWake(void (*fn)())` | Registers I2 toast wake callback. |
| `1489` | func | `inline void WakeI2ToastListener()` | Wakes I2 `NotificationThreadProc` at 0ms from I1's `ToastThreadProc` WNF notification. |

---

## 2. Flow 1 — Unified I1 ↔ I2 Anchor, Panel-Yielding, Hover-Keep-Open & Single Collapse Origin

### 2.1 Sequence diagram

```mermaid
sequenceDiagram
    participant I1R as I1 Island::Render (L105705)
    participant PUB as PublishAllI1Anchors (L119814)
    participant BR as MergedBridge::g_anchors (L812)
    participant MSG as PostMessage kWmAppI1AnchorChanged 0x460 (L810)
    participant I2OW as I2 OverlayWndProc (L145846)
    participant RTL as I2 RenderThreadProc (L146917)
    participant CSL as I2 ComputeStageLayout (L130713)
    participant REN as I2 Renderer::Render (L136437)

    I1R->>I1R: 11-field dirty check (isOpen, pillScreenRect, anchorDrawnRect, anyPanelOpen, ...)
    I1R->>PUB: PublishAllI1Anchors() — called on render + Panel::Open/Close + SetMinimized/SetBarHidden
    PUB->>PUB: Gather per-HMONITOR: pillScreenRect.bottom, isOpen, anyPanelOpen
    PUB->>BR: PublishI1Anchors(entries) — SRWLOCK protected (L839)
    alt anchor rect or isOpen/anyPanelOpen changed
        BR->>BR: g_anchorGen++ (L835 GetI1AnchorGen)
        BR->>MSG: PostMessageW(i2Hwnd, kWmAppI1AnchorChanged)
        MSG->>I2OW: OverlayWndProc handles kWmAppI1AnchorChanged (L145924)
        I2OW->>I2OW: g_wokenByI1 = true; invalidate layout
        I2OW->>RTL: unpark RenderThreadProc (0ms via MsgWaitForMultipleObjects QS_ALLINPUT)
        RTL->>CSL: ComputeStageLayout() — anchor under pillScreenRect.bottom
        CSL->>CSL: collapseOriginY = max(work.top, (pill.top + pill.bottom) * 0.5f) (single collapse origin)
        CSL->>CSL: openT = SmoothStep01(Clamp(pillH / refFullH, 0, 1)); desiredPillTop = lerp(collapseOriginY, openPillTop, openT)
        RTL->>REN: Renderer::Render — tuckFade when height < 35% * refFullH; fade DWM backdrop when tuckFade < 0.20
    else no change
        BR-->>I2: no message (0-polling when idle)
    end
    I2->>I1: SetI2Interaction(visible, active, pillRect) (L922)
    I1R->>I1R: Island::CheckAutoHide / CheckBarAutoHide — IsI2HoveredOrActive(monitor, cursor) keeps I1 open (L937)
    note over I1R, I2R: Hover-Keep-Open: I2 treated like an I1 panel; bridge gap from max(pill.bottom, bottomWithPanels)-4 to i2.top+4
    note over I1R, I2R: Panel-Yielding: anyPanelOpen => i1PanelBlockingI2 => I2 hidden; panel close => I2 restored
```

### 2.2 Step-by-step trace

1. **`Island::Render` (L105705)** — each frame performs an 11-field dirty check (open state, pill screen rect, drawn rect, any-panel-open flag, etc.). On any change it calls **`PublishAllI1Anchors()` (L119814)** immediately (0ms delay). `PublishAllI1Anchors` is also invoked from `Panel::Open`/`Close`, `Panel::Animate`, `Panel::Destroy`, `Island::SetMinimized`, `Island::SetBarHidden`.
2. **`PublishAllI1Anchors`** gathers per-`HMONITOR` state (`pillScreenRect.bottom`, `isOpen`, `anyPanelOpen`) and calls **`MergedBridge::PublishI1Anchors(entries)` (L839)**, which writes `g_anchors` under an SRWLOCK.
3. If rect or `isOpen`/`anyPanelOpen` changed, `g_anchorGen++` and **`PostMessageW(i2Hwnd, kWmAppI1AnchorChanged)`** (`kWmAppI1AnchorChanged = WM_APP + 0x460`, L810) is posted to I2's `OverlayWndProc` (L145846; handled at L145924).
4. I2's `OverlayWndProc` sets `g_wokenByI1 = true`, invalidates layout, and unparks **`RenderThreadProc` (L146917)** which waits on `MsgWaitForMultipleObjects(..., QS_ALLINPUT)` for 0ms wake while open.
5. **`ComputeStageLayout` (L130713)** computes the single collapse origin: `collapseOriginY = max(work.top, (pillScreenRect.top + pillScreenRect.bottom) * 0.5f)`; `openT = SmoothStep01(Clamp(pillH / refFullH, 0, 1))`; `desiredPillTop = lerp(collapseOriginY, openPillTop, openT)`; X axis interpolates `offsetX * openT` onto `i1.centerX`. `prevI1AnchorGen` (local in `RenderThreadProc`) makes restart-safe.
6. **`Renderer::Render`**: `tuckFade` applied when `height < 35% * refFullH`; DWM backdrop hidden when `tuckFade < 0.20` as I2 tucks into I1's center. `hoverScale = 1.0f` (no edge zoom).
7. **Visibility rules**: `i1OpenNow = hasUnifiedI1 && frameI1Anchor.isOpen && !frameI1Anchor.anyPanelOpen` → I2 expands under I1. `i1PanelBlockingI2 = hasUnifiedI1 && frameI1Anchor.anyPanelOpen` → I2 hidden while another I1 panel is open; restored when panels close (**single collapse origin**, no competing hide/show sources).
8. **Hover-Keep-Open**: `Island::CheckAutoHide` / `CheckBarAutoHide` call **`MergedBridge::IsI2HoveredOrActive(monitor, cursor)` (L937)**, which is true over I2's pill or in the bridge gap `[max(pillScreenRect.bottom, bottomWithPanels) - 4 .. i2.top + 4]`, keeping I1 open exactly like an I1 panel.
9. **I2 → I1**: `SetI2Interaction(visible, active, pillRect)` (L922) publishes I2 hover/active state back; `SetI2ContextMenuOpen` suppresses hover-keep-open while I2's menu is shown.

---

## 3. Flow 2 — Shared Animation Speed & Curve

`ApplyAnimationChoice()` (L3512, Mod 1) reads the animation settings and calls **`MergedBridge::SetSharedAnimParams(speedPercent, level)`** (L1246), pushing I1's shared speed (50–200%) and animation level into the bridge.

I2's **`RenderThreadProc` (L146917)** consumes them via **`MergedBridge::GetSharedAnimSpeedMultiplier()`** (L1250) and **`GetSharedAnimLevel()`** (L1253) when animating open/close under I1:

| Parameter | Value | Source |
|-----------|-------|--------|
| Open time | `kOpenSeconds = 0.42s` | I1 critically-damped open curve |
| Close time | `kCloseSeconds = 0.26s` | I1 critically-damped close to 0 |
| Shrink omega | `shrinkOmega = 0.34s` | tuck/shrink settling |
| Speed multiplier | `GetSharedAnimSpeedMultiplier()` | `SetSharedAnimParams` from `ApplyAnimationChoice` |
| Animation level | `GetSharedAnimLevel()` | `SetSharedAnimParams` |

Both islands therefore share one animation speed & curve; I1's `ApplyAnimationChoice` is the single writer, `RenderThreadProc` the single reader. Restart-safe via `prevI1AnchorGen` local to `RenderThreadProc`.

---

## 4. Flow 3 — Unified SMTC Media Pipeline, Compact Track-Change Pill & Avatar Loading Spinner

### 4.1 Pipeline

A single **`MediaThreadProc` (L132152)** owns SMTC for both islands (I1's old `MediaThreadProc` removed):

- **4 WinRT revokers** event-driven (playback state, track change, volume, property changes); sleeps `INFINITE` when idle, `5000ms` when playing — no 650ms polling.
- **Track-change popup filter (`MediaThreadProc` L132520–L132620)**:
  - **No trigger on same-track resume**: `isDifferentTrack` requires actual title/artist identity change (`!prevPlaying && next.playing` alone no longer triggers `titleChangedAt` or `TriggerNudge()`).
  - **Repeat guard (`lastNotifiedTitle`/`lastNotifiedArtist`)**: returning to the same track after a filtered short clip/ad does not re-trigger the popup; resets when media closes (`!next.available`).
  - **Minimum duration filter (`I2_Modules.MediaPopupMinDurationSec`, default `60`s, `0` to disable)**: suppresses popup when `endTicks > 0 && endTicks < minDurTicks` (ignores Shorts/Reels/ads); livestreams (`endTicks <= 0`) still trigger.
- **Track-switch hysteresis**: `1.2s` / `0.40s` hysteresis guards against state flips on track switch; `0ms` for manual Play/Pause.
- **`artLoading` state machine**: `200ms` poll, timeout `2.0s`; falls back after `2.0s` if same album or no cover.
- **Zero-copy thumbnail**: `shared_ptr<const vector<BYTE>>` album art — no ~100 KB copy per frame; `sharedThumbSerial` only bumps on real art change (`artGeneration`).
- Output: **`SharedMediaSnapshot` (L1391)** published via **`MergedBridge::PublishSharedMedia` (L1428)**; I1 reads via `TryReadSharedMedia` (L1437); I1 media commands queued via `QueueI1MediaCommand` (L1444) / `PopI1MediaCommands` (L1450).
- I1 media wake: `SetI1MediaWatch` (L1419) / `IsI1MediaWanted` (L1425); I2 wake via `SetI2MediaWakeEvent` (L1411) / `WakeI2Media` (L1414).
- Click Media/Visualizer on I1 pill → `CloseAllPanels(); MergedBridge::SwitchI2ToMediaTab();` → posts **`kWmAppI2FocusMedia` (`WM_APP + 0x461`, L1258)** → `OverlayWndProc` (L145846; `kWmAppI2FocusMedia` case L145913) switches I2 to Media tab (`g_idleTab = 0`, `I2_LastTab = 0`), expands I2, renders immediately.

### 4.2 Compact Track-Change Pill

When `recentTrackChange` and I1 closed / I2 collapsed (`!isHoverExpanded && !pinned && !i1OpenNow`): I2 shows a **compact 44px × sizeScale track-change pill**, width scales with track length (`[156..320]px × sizeScale`), no spectrum/clock, just round avatar + track title (`DrawMarqueeText` when long). Other transient popups (Volume, Brightness, Notification, Clipboard) still expand smoothly from pill center.

### 4.3 Unified Avatar Loading Spinner

`DrawAvatarSpinner` (L140134) + `HandleUnifiedAvatarLoading` (L140157) serve both Expanded (`64×64`) and Compact/Collapsed (`32×32`) pill: while `media.artLoading`, show `SkyUI::Arc` spinning at 60fps (no stale old cover); on load, fade-in + slight grow (`0.88 → 1.0`, `0.24s`) into the real avatar, with `2.0s` fallback.

---

## 5. Flow 4 — Instant Brightness Push & Smooth Flyout

`Island::SetBrightness(int level)` (L101778, Mod 1) → **`MergedBridge::NotifyBrightnessChanged(int percent)`** (L1273) → **`OnI1BrightnessChanged` (L134686)**:

- **LCD-poll guard**: `g_brightnessExternalUntil` holds external control for `0.75s` so rapid slider drags don't fight the system brightness thread (`BrightnessThreadProc`, L38525).
- **First-step-only `TriggerNudge`**: only the first brightness step triggers a nudge; subsequent drags coalesce.
- **`brightnessBarSpring` (`520/46`)**: spring constants for the brightness bar flyout animation.
- **`DrawBrightness` (L137596 / L142606)** renders the flyout from the pill center (smooth open/close, no hard `widthSpring.Reset`).

Result: instant push from I1 slider to I2 brightness HUD, smooth spring-driven flyout, guard against brightness-thread fights.

---

## 6. Flow 5 — Z-Order Layering (I1 Settings Bubble Above I2)

I1's settings bubble must render above I2:

- **`I1AnchorEntry::islandHwnd`** — I1 island window handle recorded per anchor.
- **`Island::ShowGearBubble` (L109694)** — shows I1's settings bubble with **`HWND_TOPMOST`**.
- **`ResolveOverlayTopmostAfter` (L130819)** / **`ApplyOverlayZOrder` (L130832)** — compute and apply the topmost chain so the I1 gear bubble stays above I2's overlay.
- **`IsShellOwnedWindow` (L130855)** — recognizes `WindhawkMacIslandDockIsland` + `WindhawkMacIslandDockPanel` window classes as shell-owned (I1), excluding them from I2 z-order shuffling.
- **`EnsureTopmost` (L130894)** — enforces topmost placement on the I1 bubble window.

Layering order (bottom → top): I2 overlay → I1 island/dock → I1 gear/settings bubble (`HWND_TOPMOST`).

---

## 7. Flow 6 — Hardware Monitor Click → Task Manager (Single Instance)

I2 hardware monitor dashboard (`DrawHardwareMonitorDashboard`, L139443) is clickable:

- **`WM_SETCURSOR`** sets cursor to **`IDC_HAND`** over the monitor (hand cursor = clickable).
- **`WM_LBUTTONUP`** (L146361) triggers **`OpenOrFocusTaskManager()`** (L134716):
  - `FindWindowW(L"TaskManagerWindow")` locates an existing Task Manager.
  - If found, focuses it; otherwise launches `taskmgr.exe`.
  - **1200ms debounce** prevents double-launch on rapid clicks.

Single instance guaranteed by the window-class lookup + debounce.

---

## 8. Flow 7 — Shared WNF DND, 0ms Toast Wake, Unified KB+Mouse Hook & Shared Clipboard/Usage/Privacy/Power

| Service | Bridge API | Behavior |
|---------|-----------|----------|
| **Shared WNF DND** | `StartSharedWnfDnd` (L1317) / `StopSharedWnfDnd` (L1341) / `kSharedWnfQuietHours = 0x0D83063EA3BF1C75ULL` (L1280) | One kernel WNF subscription updates I1 (`WM_APP_STATUS`) and I2 (`OnSharedDndChanged`); replaces two subscriptions. |
| **0ms Toast Wake** | `SetI2ToastWake` (L1486) / `WakeI2ToastListener` (L1489) | I1 `ToastThreadProc` (L13737) catches WNF notifications and wakes I2 `NotificationThreadProc` (L132761) at **0ms**; fallback polling reduced `1.5s → 10s`. |
| **Unified KB+Mouse Hook** | `SetI1KeyboardHookActive` (L1474) / `IsI1KeyboardHookActive` (L1479) | `MouseThreadProc` merged into `KeyboardThreadProc` (L144186, −1 thread / −1 MB stack). I2 skips `WH_KEYBOARD_LL` when I1's `ShortcutThreadProc` (L101422) owns it. |
| **Shared Clipboard** | `ClipboardLockGuard` (L1230) / `g_sharedClipboardReadLock` | Reuses Mod 1's `g_clipboardReadLock`; I2 `DashboardWorker` prunes/captures under the same lock — no `OpenClipboard()` contention. |
| **Shared Usage** | `PublishSharedUsage` (L1026) / `TryReadSharedUsage` (L1035) | I1 `UsageThreadProc` (L44170) publishes CPU/RAM/GPU + tick; I2 reads fresh (<3.5s) data, no duplicate PDH/GPU Engine queries. |
| **Shared Privacy** | `PublishSharedPrivacy` (L988) / `TryReadSharedPrivacy` (L1005) / `IsSharedPrivacyActive` (L1022) | I1 `PrivacyThreadProc` (L54251) event-driven (WASAPI + MF sensor + registry) pushes mic/cam app names; I2 O(1) read and gates `g_privacyWake` on `privacyDots` + `IsSharedPrivacyActive()` (15s safety / 3s fallback). |
| **Shared Power** | `GetPowerStatusCached` (L1055) | 1s TTL `GetSystemPowerStatus` cache shared by both islands (battery % / Battery Saver). |
| **Foreground Cache** | `QueryForegroundCached` (L1360) | 150ms TTL foreground/fullscreen/process-path cache for `ShouldSuppressForForeground`. |

---

## 9. Init / Shutdown Order

From `WhTool_ModInit` (L148637) / `WhTool_ModUninit` (L148667):

1. `CoIncrementMTAUsage` → permanent MTA.
2. `LoadSettings()`.
3. `g_sharedClipboardReadLock` assignment.
4. `MergedBridge::InitSharedResources()` (L1202) — shared COM factories + shared WNF DND.
5. `MergedBridge::StartSharedWnfDnd()` (L1317).
6. `StartToastWatch()`.
7. `StartIslandThread()` (I1, `IslandThreadProc` L119865).
8. `DynamicIsland2::ModInit()` (I2).

Shutdown (reverse): `MarkShuttingDown()` (L1087) → `DynamicIsland2::ModUninit()` → `StopIslandThread()` → `StopSharedWnfDnd()` (L1341) → `MergedBridge::ShutdownSharedResources()` (L1212) → `winrt::clear_factory_cache()` → `CoDecrementMTAUsage`.
