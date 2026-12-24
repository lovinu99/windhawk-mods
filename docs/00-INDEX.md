# docs / 00-INDEX — AI-Agent-First Navigation Router

**Source:** `windhawk-mods-repo\mod.wh.cpp` (merged mod, **148,969 lines**, 6,339,586 bytes, mod ID `window-island` v3.5.0, author `lovinu99`, license GPL-3.0).

---

## How AI Agents Should Use These Docs

**Never scan 148,969 lines blindly.** `mod.wh.cpp` is a merged mod (Mac Island & Dock I1 + Dynamic Island I2 + SharedTheme) where unrelated code sits in the same file. Use the routing below:

1. **Identify the task** from the Task-to-Code Routing Table (e.g. "edit I1 pill/bar").
2. **Read the target doc file** (`docs/01-ARCHITECTURE-AND-LINE-MAP.md` through `docs/05-EXPLORER-DOCK-AND-PERF.md`) for context and invariants.
3. **Jump to the exact `mod.wh.cpp:Lstart–Lend` range** listed. Read only that range; spot-check neighboring symbols if ambiguous.
4. **Respect the Runtime Invariants** (§4) before any edit — violating them breaks the I1↔I2 bridge or crashes the process.

Doc files:

| Doc | Purpose |
|---|---|
| `docs/00-INDEX.md` | This router: how-to-use + task → code routing table + runtime invariants |
| `docs/01-ARCHITECTURE-AND-LINE-MAP.md` | File atlas (`L1–L148969`), process/threading diagram, COM apartment & thread map, Panel registry (26 classes), DynamicIsland2 internal namespace & core struct/class atlas, Windhawk entrypoints |
| `docs/02-MERGED-BRIDGE-AND-FLOWS.md` | MergedBridge runtime bridge + I1↔I2 flows |
| `docs/03-SHARED-THEME-SYSTEM.md` | SharedTheme palette, tokens, sync |
| `docs/04-SETTINGS-AND-PERSISTENCE.md` | YAML settings & persistence keys |
| `docs/05-EXPLORER-DOCK-AND-PERF.md` | explorer.exe dock thumbnail, perf & memory |

---

## Task-to-Code Routing Table

| Task | Doc | Exact `mod.wh.cpp` range |
|---|---|---|
| Edit I1 pill / bar (Render, pill rect, fixed/notch/bar) | `docs/02-…`, `docs/01-…` | `L105705–L108100` (`Island::Render`), `L16230–L16354` (`IslandItem` enum) |
| Edit I2 renderer / pill (hover, compact pill, avatar spinner) | `docs/03-…` | `L136395–L143961` (`class Renderer`), `L140130–L140170` (`DrawAvatarSpinner`), `L136437–L136440` (`Render`) |
| Add / edit theme (14 palette + 5 custom tokens) | `docs/03-SHARED-THEME-SYSTEM.md` | `L1508–L2289` (`SharedTheme`), `L1530–L1583` (`PaletteDef` defs) |
| Edit anchor / hover / panel-yield (I2 hides when I1 panel open) | `docs/01-…`, `docs/02-…` | `L119814–L119997` (`PublishAllI1Anchors`), `L146900–L146930` (`i1PanelBlockingI2`) |
| Edit media / track-change / avatar spinner | `docs/03-…` | `L132152–L132760` (`MediaThreadProc`), `L140134–L140334` (`DrawMedia` + `HandleUnifiedAvatarLoading`) |
| Edit brightness / volume HUD | `docs/03-…` | `L137596–L142606` (`DrawBrightness`), `L137593–L143050` (`DrawVolume`) |
| Edit hardware monitor click / dashboard | `docs/03-…` | `L139443–L140518` (`DrawHardwareMonitorDashboard`), `L134716` (`OpenOrFocusTaskManager`) |
| Edit dock thumbnail offset (Win11 24H2/25H2) | `docs/02-…`, `docs/05-…` | `L120352–L120413` (`FlyoutFrame_UpdateFlyoutPosition_Hook`), `L120361–L120669` (`MapWindowPoints_Hook`), `L10056–L10190` (`ClipDockWindow`) |
| Edit YAML settings (I1 groups + `I2_*` groups) | `docs/01-…`, `docs/04-…` | `L73–L654` (`==WindhawkModSettings==`) |
| Edit performance / parking (idle wait, media gate, telemetry cache) | `docs/05-…` | `L146917–L148217` (`RenderThreadProc`), `L44170–L44540` (`UsageThreadProc`) |
| Edit I1↔I2 shared theme sync | `docs/04-…` | `L2069–L2083` (`NotifyI2`/`NotifyI1`/`NotifyBoth`), `L2157–L2172` (`PublishChoice`) |
| Edit MergedBridge anchor publish / query | `docs/02-MERGED-BRIDGE-AND-FLOWS.md` | `L808–L1495` (`MergedBridge`), `L839–L871` (`PublishI1Anchors`/`ClearI1Anchors`) |
| Edit I1 Panel open/close/animate | `docs/02-…` | `L22303–L23457` (`class Panel`, `Open`/`Close`/`Animate`/`Destroy`) |
| Edit I1 Panel subclasses (26 classes) | `docs/01-…`, `docs/02-…` | `L29760–L69497` (all `*Panel` classes) |
| Edit I1 Island thread (STA + OLE, animation frames) | `docs/01-…`, `docs/02-…` | `L119865–L120041` (`IslandThreadProc`) |
| Edit I2 threads (Media/Audio/Traffic/BT/Notif/Keyboard/Render/Dashboard) | `docs/03-…` | `L132152`, `L132761`, `L133515`, `L133933`, `L144186`, `L148422`, `L146917`, `L145814` |
| Edit Unified Keyboard+Mouse hook | `docs/01-…`, `docs/03-…` | `L101422–L101646` (`ShortcutThreadProc`), `L143833–L144185` (`KeyboardThreadProc`) |
| Edit Privacy / Usage telemetry bridge | `docs/01-…`, `docs/04-…` | `L54251–L54500` (`PrivacyThreadProc`), `L44170–L44540` (`UsageThreadProc`), `L985–L1000` (bridge structs) |
| Edit Toast WNF wake (I1 → I2 0ms) | `docs/01-…`, `docs/04-…` | `L13737–L13853` (`ToastThreadProc`), `L1489–L1489` (`WakeI2ToastListener`) |
| Edit WNF DND / shared privacy / shared usage | `docs/04-…` | `L1317–L1341` (`StartSharedWnfDnd`), `L985–L1026` (`PublishSharedPrivacy`/`PublishSharedUsage`) |
| Edit tool-mod entrypoints (`WhTool_*` / `Wh_Mod*`) | `docs/01-…` | `L148637–L148967` (tail entrypoints) |
| Edit explorer.exe part (`ExplorerModInit`/After/Before/Uninit/Settings) | `docs/02-…`, `docs/05-…` | `L120645–L120870` |
| Edit SharedTheme init order / migration | `docs/04-…` | `L1976–L2004` (`MigrateLegacyOnce`), `L2088–L2131` (`Init`/`Shutdown`) |

---

## Top 8 Non-Negotiable Runtime Invariants

1. **Process split:** `explorer.exe` runs ONLY `ExplorerModInit`/`AfterInit`/`SettingsChanged`/`BeforeUninit` — zero Mod 2 code, zero windows/threads/resources of I2. Both islands run in a single `windhawk.exe -tool-mod` process. Never add I2 code to the explorer path.
2. **COM apartment rules:** I1 UI = STA (`IslandThreadProc`, `COINIT_APARTMENTTHREADED` + `OleInitialize`). I2 UI = STA (`RenderThreadProc`). Shared COM singletons (WIC, DWrite, MTA `IMMDeviceEnumerator`) live in the permanent MTA from `WhTool_ModInit` (`CoIncrementMTAUsage`). I2 keeps its own STA `g_volumeEnumerator`.
3. **Lock ordering:** `g_settingsMutex` is the **leaf lock** — never take another lock while holding it; never nest it inside `g_anchors` SRWLOCK. Anchor publish uses `PublishI1Anchors` under the anchors SRWLOCK only.
4. **Shutdown ordering:** `MarkShuttingDown()` → `DynamicIsland2::ModUninit()` → `StopIslandThread()` (I1) → `StopSharedWnfDnd()` → `ShutdownSharedResources()` → `winrt::clear_factory_cache()` → `CoDecrementMTAUsage`. Never uninit I2 after I1 thread stops.
5. **SharedTheme no-reset rule:** I2 palette swap is cheap (brush `SetColor`, no geometry-cache reset). Never reset geometry caches on theme change; only `PostMessageW(kWmAppSharedThemeChanged)` + `LoadSettings()` + `g_layoutDirty = true` + repaint.
6. **`I2_` prefix isolation:** All I2 settings keys carry the `I2_` prefix; I2 lives entirely in `namespace DynamicIsland2`. Never read I2 keys without the prefix, never leak I1 keys into `DynamicIsland2`.
7. **`animationsIsland` gotcha:** `g_animationChoice`/`SetAnimationChoice` is shared between processes; edits to animation speed/level flow through `MergedBridge::SetSharedAnimParams`. Do not duplicate animation state in I2.
8. **Echo/lock guard on theme sync:** `Source` param + `s_lastConfiguredPreset` + `s_presetInitialized` prevent YAML/settings-change loops from re-publishing. Always pass the correct `Source` (`Source::I1` / `Source::I2` / `Source::System`) in `PublishChoice`/`SetCustomBgAlpha`.
