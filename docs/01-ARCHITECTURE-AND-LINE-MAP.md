# docs / 01-ARCHITECTURE-AND-LINE-MAP

**Source:** `windhawk-mods-repo\mod.wh.cpp` — merged mod, **148,969 lines**, 6,339,586 bytes, mod ID `window-island` v3.5.0, author `lovinu99`, license GPL-3.0.

Use `docs/00-INDEX.md` for the task → exact-line routing table. This file is the authoritative line map.

---

## 1. File Atlas — every major block `L1 → L148969`

| Marker / block | Lines | Size | Contents |
|---|---|---|---|
| `==WindhawkMod==` | `L1` | 1 | Windhawk mod metadata header |
| `==/WindhawkMod==` | `L11` | 1 | End metadata |
| `==WindhawkModReadme==` | `L51` | 1 | Embedded README start |
| `==/WindhawkModReadme==` | `L71` | 1 | Embedded README end |
| `==WindhawkModSettings==` | `L73` | 1 | Settings YAML start (I1 groups) |
| `==/WindhawkModSettings==` | `L654` | 1 | Settings YAML end (I2 `I2_*` groups) |
| `#include` range | `L656 – L800` | 125 includes | Win32 / STL / C++/WinRT headers (`WINRT_LEAN_AND_MEAN`) |
| `namespace MergedBridge` | `L808 – L1495` | 688 | 2-way bridge + shared runtime services (anchors, hover/gap I2→I1, shared COM, privacy, usage, power, clipboard, WNF DND, SMTC media, toast wake, KB hook coord) |
| `namespace SharedTheme` | `L1508 – L2289` | 782 | 14-theme palette + 5 custom tokens, bidirectional I1↔I2 sync, legacy migration |
| Mod 1 global namespace (dock, panels, island, threads) | `L2290 – L120841` | ~118,552 | `class Panel` (L22303), 26 `*Panel` classes, `class Island`, dock thumbnail, `IslandThreadProc`, `ToastThreadProc`, `PrivacyThreadProc`, `UsageThreadProc`, `ShortcutThreadProc`, `BrightnessThreadProc`, `ApplyStyle`, `WatchThumbnails`, `ClipDockWindow`, `FlyoutFrame`/`MapWindowPoints` hooks |
| `namespace DynamicIsland2` | `L120842 – L148635` | 27,794 | Entire Mod 2 isolated in its own namespace |
| Tail Windhawk entrypoints | `L148636 – L148969` | ~334 | `WhTool_ModInit/Uninit/SettingsChanged`, `Wh_ModInit/AfterInit/Uninit/BeforeUninit/SettingsChanged` |

### Sub-blocks inside Mod 1 global namespace (`L2290 – L120841`)

| Region | Approx. lines | Contents |
|---|---|---|
| I1 settings / theme legacy | `L2290 – L4745` | I1 settings, `ApplyThemeIndex` (L2931–3034), legacy theme ints |
| `class Panel` base + `Panel::Open/Close/Animate/Destroy` | `L22303 – L23457` | Panel base class (decl L21737, def L22303) |
| 26 `*Panel` classes | `L29760 – L69497` | See §4 Panel Registry |
| `class Island` + render | `L70029 – L110512` | `Island::Render` L105705, `PublishAllI1Anchors` L119814 |
| `IslandThreadProc` | `L119865 – L120041` | STA + OLE, animation frames |
| Dock thumbnail / taskbar hooks | `L5946 – L10190` | `ThumbnailSubclassProc` L5946, `WatchThumbnails` L5996, `PlaceThumbnailWindows` L5979, `ClipDockWindow` L10056, `ResetDockOfTaskbar` L8972 |
| `FlyoutFrame_UpdateFlyoutPosition_Hook` | `L120352 – L120413` | Taskbar.View.dll dock positioning |
| `MapWindowPoints_Hook` | `L120361 – L120669` | Thumbnail offset hook |
| `ExplorerModInit/AfterInit/SettingsChanged/BeforeUninit` | `L120645 – L120870` | explorer.exe-only entrypoints |

### Sub-blocks inside `namespace DynamicIsland2` (`L120842 – L148635`)

| Region | Lines | Contents |
|---|---|---|
| Internal namespaces (21) | `L120853 – L145176+` | ClipCore, SkyCore, SkyArt, SkyUI, TransferCore, TransferUI, TrafficCollect, MediaLayout, FileTrayLayout, ClipTabLayout, IdleStripLayout, MediaPillLayout, StripModeLayout, DropLayout, ClipLayout, Backdrop, DwmBackdrop, FileIoUtil, FileTrayStore, LocalTransfer, ClipHistory |
| Core structs | `L127149 – L127712` | `ThemePalette`, `Settings`, `MediaSnapshot`, `VolumeSnapshot`, `BrightnessSnapshot`, `SharedState`, `SpringValue` |
| Settings keys (`I2_*`) | `L129206 – L129831` | `Wh_Get/SetIntValue/StringValue` keys |
| Core functions | `L127742 – L130955` | `LoadSettings`, `StepIdleTab`, `ComputeStageLayout`, `GetIslandDockRect`, `ApplyOverlayZOrder`, `EnsureTopmost` |
| Thread procs | `L132152 – L148422` | `MediaThreadProc` L132152, `NotificationThreadProc` L132761, `BluetoothThreadProc` L133515, `AudioThreadProc` L133933, `KeyboardThreadProc` L144186, `TrafficThreadProc` L148422, `DashboardWorker` L145814, `RenderThreadProc` L146917 |
| `class Renderer` | `L136395 – ~L143961` | See §6 |
| `OverlayWndProc` | `L145846 – L146915` | Bridge message handling (`kWmAppI1AnchorChanged` L145924, `kWmAppI2FocusMedia` L145913, `kWmAppSharedThemeChanged` L145907) |
| Lifecycle (`ModInit/Uninit/SettingsChanged`, `StartThreads`/`StopThreads`) | `L148487 – L148635` | `ModInit` L148563, `ModUninit` L148583, `ModSettingsChanged` L148603 |

---

## 2. Process & Threading Architecture (Mermaid)

```mermaid
flowchart LR
    WH[Windhawk Engine]
    WH --> EXP["explorer.exe  (g_isExplorer = true)\nExplorerModInit / AfterInit / SettingsChanged / BeforeUninit\nZERO Mod 2 code, zero I2 windows/threads/resources"]
    WH --> TOOL["windhawk.exe -tool-mod  (single process)\nPermanent MTA via CoIncrementMTAUsage\nMergedBridge::InitSharedResources()\nSingle WNF QuietHours DND subscription"]

    TOOL --> MTA["Permanent MTA\n(WIC, DWrite, IMMDeviceEnumerator shared COM singletons)"]
    TOOL --> I1["Island 1 (Mod 1)\nIslandThreadProc — STA + OleInitialize\n25 Panels (no Pet, no MediaPanel)\nToastThreadProc (WNF→I2) / PrivacyThreadProc (event→I2)\nUsageThreadProc (→I2) / ShortcutThreadProc (LL-hook coord)\nBrightnessThreadProc"]
    TOOL --> I2["Island 2 (DynamicIsland2)\nRenderThreadProc — STA + OleInitialize\nHWND I2, DwmBackdrop, STA g_volumeEnumerator\nMediaThreadProc (unified SMTC, MTA)\nAudioThreadProc, TrafficThreadProc, BluetoothThreadProc\nNotificationThreadProc (0ms WNF wake)\nKeyboardThreadProc (unified KB+Mouse), DashboardWorker"]

    I1 <-->|"In-process SRWLOCK + Atomics\n(MergedBridge: anchors, privacy, usage, media, DND)"| I2
    MTA -.->|"Shared COM singletons\nGetSharedWicFactory / GetSharedDWriteFactory\nGetSharedAudioEnumeratorMTA"| I1
    MTA -.->|"Shared COM singletons"| I2
```

- **`explorer.exe`**: runs only `ExplorerModInit` / `ExplorerModAfterInit` / `ExplorerModSettingsChanged` / `ExplorerModBeforeUninit` (`L120645–L120870`). No I2 code.
- **`windhawk.exe -tool-mod`**: one process containing both I1 and I2, communicating in-process via `MergedBridge` (SRWLOCK + atomics).

---

## 3. COM Apartment & Threading Map (`windhawk.exe -tool-mod`)

| Component | Thread proc (line) | COM / WinRT apartment | Wake mechanism | Notes |
|---|---|---|---|---|
| Process baseline | `WhTool_ModInit` (`L148637`) | Permanent MTA (`CoIncrementMTAUsage`) | — | Shared COM singletons + 1 WNF QuietHours DND |
| I1 UI | `IslandThreadProc` (`L119865`) | STA (`COINIT_APARTMENTTHREADED`) + `OleInitialize` | Message loop | Owns HWND I1 + 25 Panels |
| I1 Toast | `ToastThreadProc` (`L13737`) | Plain thread + WNF | `kWnfNotificationsChanged` | Calls `WakeI2ToastListener()` (0ms) |
| I1 Privacy | `PrivacyThreadProc` (`L54251`) | MTA | Event-driven (WASAPI session + MF sensor + Registry notify) | Pushes snapshot to `MergedBridge` |
| I1 Usage | `UsageThreadProc` (`L44170`) | Plain thread (PDH/KMT) | Lazy, when UI needs | Pushes CPU/RAM/GPU to `MergedBridge` |
| I1 AI Usage | `AiUsageThreadProc` (`L58777`) | Plain thread | — | AI usage telemetry |
| I1 Brightness | `BrightnessThreadProc` (`L38525`) | Plain thread | Slider drag events | Brightness worker |
| I1 Shortcuts | `ShortcutThreadProc` (`L101422`) | Message loop | `WH_KEYBOARD_LL` | Sets `SetI1KeyboardHookActive(true)` so I2 won't double-hook |
| I2 UI | `DynamicIsland2::RenderThreadProc` (`L147182`) | STA (`COINIT_APARTMENTTHREADED`) + `OleInitialize` | Message loop (`80/150ms` settled; `INFINITE` parked + `TrimForIdle` at 15s) | Owns HWND I2, `DwmBackdrop`, STA `g_volumeEnumerator`; gates media/HW Monitor/Transfers/Privacy/Brightness polls |
| Unified SMTC Media | `DynamicIsland2::MediaThreadProc` (`L132215`) | MTA (`winrt::init_apartment`) | 4 WinRT revokers; sleeps `5000ms` playing / `INFINITE` idle | Single SMTC thread for I1+I2 |
| I2 Audio Loopback | `DynamicIsland2::AudioThreadProc` (`L134085`) | MTA | `g_audioCaptureNeeded` + `g_audioWakeEvent` (`INFINITE` when idle) | Uses `GetSharedAudioEnumeratorMTA()`; gated on active Media tab when expanded |
| I2 DashboardWorker | `DynamicIsland2::DashboardWorker` (`L145963`) | MTA | `{g_stopEvent, g_historyWake, g_privacyWake}` (midnight clamp `300s` if `clipboardTab`, else `INFINITE`) | Clipboard prune/capture + privacy fallback |
| I2 Notification | `DynamicIsland2::NotificationThreadProc` (`L132845`) | MTA (`winrt::init_apartment`) | 0ms WNF/WinRT wake + `60s` subscribed fallback (`INFINITE` on `g_notifWakeEvent` when off) | Toast WNF; 30s→300s backoff on Denied |
| I2 Bluetooth | `DynamicIsland2::BluetoothThreadProc` (`L133628`) | MTA | Gated WinRT `DeviceWatcher`s + `g_btWakeEvent` (`INFINITE` when off or battery poll disabled; exact due-time sleep) | Battery cache capped at 32; `watchersActive` callback guard |
| I2 Traffic | `DynamicIsland2::TrafficThreadProc` (`L148695`) | MTA (delayed until `transfers` enabled) | `g_trafficWakeEvent` (`INFINITE` when off; `1s/3s/5s` adaptive) | NIC-first `GetIfTable2` gate; releases `procs_` after 15 idle ticks & UIA after 20 ticks; lazy `BackgroundJobs` with 60s WMI reset |
| I2 Unified Input | `DynamicIsland2::KeyboardThreadProc` (`L144186`) | Message loop | `WH_MOUSE_LL` / `WH_KEYBOARD_LL` | `MouseThreadProc` merged into this thread (−1 thread) |

---

## 4. Mod 1 Panel Registry

Base class: **`class Panel`** — declaration `L21737`, definition `L22303` (`L22303–L23457`).
Key methods: `Panel::CreateWindowed` `L22903`, `Panel::OpenWindowed` `L23011`, `Panel::Open` `L23120`, `Panel::Close` `L23273`, `Panel::Animate` `L23356`, `Panel::Destroy` `L23058`. `Panel::Open`/`Close` call `PublishAllI1Anchors()` immediately (`L23164`, `L23298`).

All 26 `*Panel` classes (16 direct + 10 via `EditingPanel`):

| # | Line | Class | Base clause | Derivation |
|---|---|---|---|---|
| 1 | `L22303` | `Panel` | — | base |
| 2 | `L29760` | `CalendarPanel` | `public Panel {` | direct |
| 3 | `L38772` | `ControlPanel` | `public Panel {` | direct |
| 4 | `L40849` | `NotificationPanel` | `public Panel {` | direct |
| 5 | `L42944` | `PowerPanel` | `public Panel {` | direct |
| 6 | `L43539` | `ProfilesPanel` | `public Panel {` | direct |
| 7 | `L44368` | `UsagePanel` | `public Panel {` | direct |
| 8 | `L45051` | `EditingPanel` | `public Panel {` | direct (editing base) |
| 9 | `L45277` | `NotesPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 10 | `L46125` | `TasksPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 11 | `L47929` | `CommandsPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 12 | `L49307` | `ShortcutsPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 13 | `L51526` | `LyricsPanel` | `public Panel {` | direct |
| 14 | `L51877` | `WeatherPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 15 | `L53070` | `UpdatesPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 16 | `L54848` | `DrivesPanel` | `public Panel {` | direct |
| 17 | `L56031` | `TimerPanel` | `public Panel {` | direct |
| 18 | `L57613` | `RecycleBinPanel` | `public Panel {` | direct |
| 19 | `L58851` | `AiUsagePanel` | `public EditingPanel {` | indirect via EditingPanel |
| 20 | `L59674` | `TrayListPanel` | `public Panel {` | direct |
| 21 | `L60149` | `KeyboardPanel` | `public Panel {` | direct |
| 22 | `L61559` | `KomorebiPanel` | `public Panel {` | direct |
| 23 | `L62223` | `DesktopsPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 24 | `L64557` | `ShelfPanel` | `public Panel {` | direct |
| 25 | `L65452` | `LauncherPanel` | `public EditingPanel {` | indirect via EditingPanel |
| 26 | `L65918` | `FoldersPanel` | `public EditingPanel, public DropTarget::Receiver {` | indirect via EditingPanel |
| 27 | `L69497` | `WallpaperPanel` | `public Panel {` | direct |

Removed (not present): `PetPanel`, `MediaPanel` (MediaPanel removed, `-2,864` lines; click Media/Visualizer on I1 switches to I2 Media tab via `SwitchI2ToMediaTab()`).

---

## 5. DynamicIsland2 Internal Namespace & Core Struct/Class Atlas

All namespaces live inside `namespace DynamicIsland2` (`L120842–L148635`).

### 5.1 Internal namespaces (21)

| Namespace | Line |
|---|---|
| `ClipCore` | `L120853` |
| `SkyCore` | `L121117` |
| `SkyArt` | `L121127` |
| `SkyUI` | `L121182` |
| `TransferCore` | `L121307` |
| `TransferUI` | `L122688` |
| `TrafficCollect` | `L123871` |
| `MediaLayout` | `L126806` |
| `FileTrayLayout` | `L126876` |
| `ClipTabLayout` | `L126911` |
| `IdleStripLayout` | `L126957` |
| `MediaPillLayout` | `L126987` |
| `StripModeLayout` | `L127030` |
| `DropLayout` | `L127610` |
| `ClipLayout` | `L127633` |
| `Backdrop` | `L130130` |
| `DwmBackdrop` | `L130174` |
| `FileIoUtil` | `L133890` |
| `FileTrayStore` | `L144244` |
| `LocalTransfer` | `L144812` |
| `ClipHistory` | `L145176` |

### 5.2 Core structs

| Struct | Line |
|---|---|
| `ThemePalette` | `L127149` |
| `Settings` | `L127223` |
| `MediaSnapshot` | `L127386` |
| `VolumeSnapshot` | `L127446` |
| `BrightnessSnapshot` | `L127455` |
| `SharedState` | `L127637` |
| `SpringValue` | `L127712` |

### 5.3 `class Renderer` (line `136395`; body ends ~`L143961`)

| Method | Line(s) |
|---|---|
| `BeginFrameResources(` | `L136566`, `L137327` |
| `AcquireBrush(` | `L137335`, `L137657`, `L137948`, `L137979`, `L138237`, `L138272`, `L138716`, `L138724`, `L138844`, `L138864`, `L139063`, `L139077`, `L139519`, `L139566`, `L139598`, `L140061`, `L140139`, `L140142`, `L140148`, `L140486`, `L140495`, `L140499`, `L140960`, `L141007`, `L141008`, `L141264`, `L143571` |
| `AcquireLayer(` | `L136898`, `L137351`, `L137572`, `L139741`, `L139776`, `L140224`, `L140343`, `L140690`, `L140709`, `L141430`, `L141925`, `L142039`, `L142615`, `L142697`, `L142744`, `L142768` |
| `UseLinearGradient(` | `L136892`, `L137371`, `L137704`, `L137777`, `L142091` |
| `ReleaseCachedResources(` | `L136689`, `L137457` |
| `EnsureBrushes(` | `L136568`, `L137192` |
| `DrawAvatarSpinner(` | `L140134`, `L140169` |
| `HandleUnifiedAvatarLoading(` | `L140157`, `L140334`, `L140700` |
| `DrawMedia(` | `L137584`, `L140199` |
| `DrawBrightness(` | `L137596`, `L142606` |
| `DrawVolume(` | `L137593`, `L143050` |
| `DrawHardwareMonitorDashboard(` | `L139443`, `L139887`, `L140518` |
| `DrawSourceDock(` | `L140516`, `L140867` |
| `DrawArtLandingFx(` | `L142075`, `L142217`, `L142225` |
| `Render(` | `L136437`, `L140130`, `L143827`, `L143883` |
| `Shutdown(` | `L136688` |

Note: `Renderer::Render` fixes `hoverScale = 1.0f` (no hover zoom/pinch); `DrawAvatarSpinner` + `HandleUnifiedAvatarLoading` share one spinner between expanded (64×64) and compact (32×32) pills.

### 5.4 UI / WndProc / Lifecycle

| Symbol | Line(s) |
|---|---|
| `ShowContextMenu` | `L135944`, `L146836` |
| `OverlayWndProc` | `L145846` (body `L145846–L146915`) |
| `StartThreads` | `L130099`, `L148487`, `L148573`, `L148609` |
| `StopThreads` | `L148512`, `L148574`, `L148588`, `L148613`, `L148619` |
| `ModInit` | `L148563` |
| `ModUninit` | `L148583` |
| `ModSettingsChanged` | `L148603` |

**Message-id markers inside `OverlayWndProc`:**

| Marker | Line |
|---|---|
| `kWmAppSharedThemeChanged` | `L145907` |
| `kWmAppI2FocusMedia` | `L145913` |
| `kWmAppI1AnchorChanged` | `L145924` |
| `WM_SETCURSOR` | `L146043` |
| `WM_LBUTTONUP` | `L146361` |

OverlayWndProc handles `kWmAppI1AnchorChanged` (I1 anchor → `ComputeStageLayout()` + `Render()`), `kWmAppI2FocusMedia` (switch to Media tab), `kWmAppSharedThemeChanged` (`LoadSettings()` + `g_layoutDirty = true` + repaint, no geometry-cache reset).

---

## 6. Tail Windhawk Entrypoints (`L148636 – L148969`)

| Symbol | Line | Role |
|---|---|---|
| `WhTool_ModInit` | `L148637` | Tool-mod init: `CoIncrementMTAUsage` → `LoadSettings()` → `g_sharedClipboardReadLock` → `InitSharedResources()` → `StartSharedWnfDnd()` → `StartToastWatch()` → `StartIslandThread()` (I1) → `DynamicIsland2::ModInit()` (I2) |
| `WhTool_ModUninit` | `L148667` | `MarkShuttingDown()` → `ModUninit()` (I2) → `StopIslandThread()` (I1) → `StopSharedWnfDnd()` → `ShutdownSharedResources()` → `clear_factory_cache()` → `CoDecrementMTAUsage` |
| `WhTool_ModSettingsChanged` | `L148719` | Restart I1 → `DynamicIsland2::ModSettingsChanged()` (live I2 toggle via `I2_Appearance.Enabled`, no `MarkShuttingDown()`) |
| `Wh_ModInit` | `L148779` | Tool-mod process mutex + module handle |
| `Wh_ModAfterInit` | `L148869` | Post-init snippet launch |
| `Wh_ModBeforeUninit` | `L148937` | Pre-uninit cleanup |
| `Wh_ModUninit` | `L148957` | Calls `WhTool_ModUninit()` |
| `Wh_ModSettingsChanged` | `L148943` | Calls `WhTool_ModSettingsChanged()` |
| EOF | `L148969` | End of `mod.wh.cpp` |

`ExplorerModInit` / `ExplorerModAfterInit` / `ExplorerModSettingsChanged` / `ExplorerModBeforeUninit` live at `L120645–L120870` (explorer.exe path only).
