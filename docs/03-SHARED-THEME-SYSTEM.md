# 03 — Shared Theme System (`namespace SharedTheme`, L1508–L2289)

Reference source: `mod.wh.cpp` (canonical, 148,969 lines). All symbols, line numbers, and theme values come from `E1_MOD1_MAP.md`, `E2_MOD2_MAP.md`, and `E3_THEME_AND_GIT.md`.

---

## 1. Architecture & Motivation

Before unification, Island 1 (Mod 1, global namespace) and Island 2 (`namespace DynamicIsland2`) maintained fully separate themes:

- **I1**: `ThemeId` — 9 themes (Black/Graphite/Light/Accent/Glass/Auto/AutoInverted/Custom/Vice) hardcoded in `ApplyThemeIndex` (L2931–L3034); `IslandTheme{background[3], backgroundAlpha, foreground[3], icon[3], light, vice, neon[4][3], realNeon}`; 3 custom color ints (`islandColorBackground` / `islandColorText` / `islandColorIcons`, `0xRRGGBB`); 5 Vice neon presets; theme blend `0.45s` (`StepTheme()`, unchanged).
- **I2**: `ThemePalette` — 8 preset hex + Custom (`kThemePalettes` ~L126132–L126141, `ThemePreset` enum L126102–L126114, `I2_ColorThemeV2` int); `MaterialTokens` / brush pool; `resolveColor` helper; hex override via YAML `I2_Themes.*`.
- No shared theme API existed in `MergedBridge` (only shared animation speed/level). I2 palette swap was cheap (brush `SetColor`, no geometry-cache reset).

`namespace SharedTheme` (`L1508–L2289`, 782 lines) unifies both into one canonical catalog with bidirectional sync, one-shot legacy migration, persistence, and system-event refresh. I2 palette swap remains cheap (brush pool / geometry cache NOT reset on I1→I2 notifications).

Core surface (exact anchors):

| Line | Kind | Symbol |
|------|------|--------|
| `1527` | const | `constexpr int kCount = static_cast<int>(PaletteIndex::Count);` (= 14) |
| `1528` | const | `constexpr UINT kWmAppSharedThemeChanged = WM_APP + 0x462;` |
| `1530` | struct | `struct Color` |
| `1534` | struct | `struct PaletteDef` |
| `1543` | struct | `struct ResolvedPalette` |
| `1584` | func | `inline PCWSTR Id(int index)` |
| `1585` | func | `inline PCWSTR Label(int index)` |
| `1587` | func | `inline bool IEquals(...)` |
| `1599` | func | `inline std::wstring_view TrimView(...)` |
| `1611` | func | `inline int IndexFromId(std::wstring_view id, int fallback = -1)` |
| `1633` | func | `inline bool ParseHexAlpha(std::wstring_view text, uint32_t& rgb, ...)` |
| `1676` | func | `inline bool ParseHex(std::wstring_view text, uint32_t& rgb, uint8_t& alphaPct)` |
| `1694` | struct | `struct State` |
| `1720` | func | `inline Color ColorFromRgb(uint32_t rgb, float alpha = 1.0f)` |
| `1725` | func | `inline uint32_t RgbFromFloat(float r, float g, float b)` |
| `1733` | func | `inline Color BlendColor(const Color& from, const Color& to, float t)` |
| `1739` | func | `inline uint32_t BlendRgb(uint32_t from, uint32_t to, float t)` |
| `1744` | func | `inline ResolvedPalette Resolve(int choice, const uint32_t* tok, int bgAlpha, const float neon[4][3], bool realNeon)` |
| `1841` | func | `inline State ReadState()` |
| `1858` | func | `inline void Rebuild(int choice)` |
| `1869` | func | `inline std::wstring ReadStoredString(PCWSTR name)` |
| `1877` | func | `inline std::wstring ReadSettingString(PCWSTR name)` |
| `1886` | func | `inline uint32_t ReadColorKey(PCWSTR name, uint32_t fallback)` |
| `1892` | func | `inline int I1LegacyToCanonical(int legacy)` |
| `1907` | func | `inline int I2LegacyToCanonical(int legacy)` |
| `1918` | func | `inline int ToI1Legacy(int choice)` |
| `1938` | func | `inline int ToI2Legacy(int choice)` |
| `1953` | func | `inline void MirrorLegacy(int choice)` |
| `1958` | func | `inline bool HexDiffersFromDefaults(std::wstring_view value, ...)` |
| `1976` | func | `inline void MigrateLegacyOnce()` |
| `2069` | func | `inline void NotifyI2()` |
| `2075` | func | `inline void NotifyI1()` |
| `2083` | func | `inline void NotifyBoth()` |
| `2088` | func | `inline void Init()` |
| `2131` | func | `inline void Shutdown()` |
| `2136` | func | `inline bool SyncEnabled()` |
| `2140` | func | `inline int Choice()` |
| `2144` | func | `inline ResolvedPalette Snapshot()` |
| `2151` | func | `inline uint32_t Generation()` |
| `2157` | func | `inline void PublishChoice(int paletteIndex, Source source)` |
| `2172` | func | `inline void SetSyncEnabled(bool on)` |
| `2181` | func | `inline uint32_t CustomTokenValue(int token)` |
| `2191` | func | `inline void SetCustomToken(int token, uint32_t rgb, bool persist, ...)` |
| `2216` | func | `inline void SetCustomBgAlpha(int pct, Source source = Source::System)` |
| `2235` | func | `inline void Reset(Source source = Source::I1)` |
| `2251` | func | `inline void RefreshSystem(Source source = Source::System)` |
| `2263` | func | `inline void PublishViceState(const float neon[4][3], bool realNeon)` |
| `2279` | func | `inline void SetI1NotifyTarget(HWND hwnd, UINT msg)` |

I1 integration (~L3214–L3860): `SetIslandPref(Theme)`, custom-token dialog, Vice state, `LoadSettings()` + `LoadTheme(true)` + `ApplyThemeIndex(true)` = 0.45s smooth blend on `WM_APP_RELOAD_SETTINGS` (existing L117338 handler).
I2 integration (~L128999–L129998, L135022–L136108, L145899–145903): `OverlayWndProc` handles `kWmAppSharedThemeChanged` (L145907) → `LoadSettings()` + `g_layoutDirty = true` + repaint; brush pool NOT reset (`SetColor` per frame); no geometry-cache reset.
`EnsureBrushes` (L136568 / L137192) — I2 brush pool; shared theme changes hit `SetColor` per frame, preserving cached geometry.

Init order (`WhTool_ModInit`, L148637): `SharedTheme::Init()` (migrate once + snapshot) **before** `StartIslandThread()` and `DynamicIsland2::ModInit()`.

---

## 2. 14 Canonical Themes (idx 0–13)

Append-only catalog; IDs stable; never renumbered. 8 curated + 6 dynamic/special.

### 2.1 Curated themes (I2 hex preserved exactly)

| Idx | id | bg | fg | sec | border | light |
|-----|-----|---------|---------|---------|---------|-------|
| 0 | `obsidian` | `#08080A` | `#FFFFFF` | `#9B9BA5` | `#1E1E22` | no |
| 1 | `graphite` | `#1C1C1E` | `#FFFFFF` | `#A8A8AE` | `#323236` | no |
| 2 | `slate` | `#111721` | `#E9EEF6` | `#92A2B8` | `#232C3A` | no |
| 3 | `nord` | `#2E3440` | `#ECEFF4` | `#A7B0C0` | `#3B4252` | no |
| 4 | `evergreen` | `#0C1512` | `#E4F1EA` | `#8CAE9D` | `#1A2A23` | no |
| 5 | `espresso` | `#1A1512` | `#F6EEE7` | `#B7A395` | `#2E2420` | no |
| 6 | `plum` | `#16111C` | `#F1EAF6` | `#AC9BB9` | `#281F33` | no |
| 7 | `porcelain` | `#F5F6F8` | `#14161A` | `#5B6270` | `#D8DBE1` | yes |

### 2.2 Dynamic / special themes

| Idx | id | Definition |
|-----|-----|------------|
| 8 | `auto` | `IsDarkMode() ? obsidian : porcelain` |
| 9 | `auto-inverted` | `IsDarkMode() ? porcelain : obsidian` |
| 10 | `accent` | bg = `WindowsAccentColor() * 0.55` per channel; fg `#FFFFFF`; sec = `blend(fg, bg, 0.64)`; border = `blend(fg, bg, 0.82)`; icon = fg; light = false |
| 11 | `glass` | bg `#303036` alpha 94%; fg `#FFFFFF`; sec = `blend(fg, bg, 0.64)`; border = `blend(fg, bg, 0.82)`; icon = fg |
| 12 | `vice` | bg `#171421` alpha 93%; fg `#E0E8F5`; icon = `neon[3]`; accent = `neon[1]`; border `#2D2640`; neon from `VicePaletteOf(g_settings.islandViceColors, islandViceOwnColor)` (5 presets + custom hue) |
| 13 | `custom` | 5 tokens from shared custom keys (`sharedCustom*`); bg alpha from `sharedCustomBgAlpha` |

Blend helper: `BlendRgb(from, to, t)` (L1739) / `BlendColor` (L1733). `Resolve(int choice, const uint32_t* tok, int bgAlpha, const float neon[4][3], bool realNeon)` (L1744) builds `ResolvedPalette` from `kDefs[index]` (L1756).

---

## 3. 5 Custom Color Tokens

| Token | Key | Default | Role |
|-------|-----|---------|------|
| `TokBg` | `sharedCustomBg` | `0x1C1C1E` (graphite bg) | Custom background |
| `TokFg` | `sharedCustomFg` | `0xFFFFFF` | Custom foreground / text |
| `TokSec` | `sharedCustomSec` | `0xA8A8AE` | Custom secondary text |
| `TokIcon` | `sharedCustomIcon` | `0x64D2FF` | Custom icon color |
| `TokBorder` | `sharedCustomBorder` | `0x323236` | Custom border |
| `TokBgAlpha` | `sharedCustomBgAlpha` | `100` (1..100) | Custom background alpha percent |

Accessors:
- `CustomTokenValue(int token)` (L2181) → `g_tok[token]` (L2186).
- `SetCustomToken(int token, uint32_t rgb, bool persist, ...)` (L2191).
- `SetCustomBgAlpha(int pct, Source source = Source::System)` (L2216) → `clamp(pct, 1, 100)` (L2217).

Mapping:
- I1's 3 legacy ints (`islandColorBackground` / `islandColorText` / `islandColorIcons`) map to `TokBg` / `TokFg` / `TokIcon` **only when theme == Custom**; 2 new tokens (Secondary text + Border) added to I1 Colors page.
- I2 hex override stays as a **local override layer** (4 hex: bg/fg/sec/border; alpha from bg if 4/8-digit; Icon = Fg).
- I1 local-only overrides stay untouched: `islandWindowColor`, Vice neon flow (`islandViceColors` / `islandViceOwnColor` / `islandViceFlow`), fill / lyrics / visualizer / battery colors, per-monitor `IslandLook` profile.

---

## 4. Bidirectional I1 ↔ I2 Sync Flow

Message: `SharedTheme::kWmAppSharedThemeChanged = WM_APP + 0x462` (`0x460`/`0x461` already used by `MergedBridge`).

### 4.1 Sequence diagram

```mermaid
sequenceDiagram
    participant U as User / Settings UI
    participant ST as SharedTheme (L1508–L2289)
    participant MB as MergedBridge
    participant I1 as I1 (IslandTheme, ApplyThemeIndex L2931)
    participant I2 as I2 (ThemePalette, OverlayWndProc L145846)

    U->>ST: Choose preset / custom token / Vice state / system event
    ST->>ST: PublishChoice(idx, Source::I1 | Source::I2 | Source::System) (L2157)
    ST->>ST: guard: Source param + s_lastConfiguredPreset + s_presetInitialized (no echo/loop)
    ST->>ST: persist sharedThemeId; mirror islandTheme / I2_ColorThemeV2 (MirrorLegacy L1953)
    ST->>ST: Rebuild(idx) (L1858) — SRWLOCK + atomic gen++ (L1860)
    alt Source == I1
        ST->>MB: PostMessageW(i2Hwnd, kWmAppSharedThemeChanged 0x462) — NotifyI2 (L2069)
        MB->>I2: OverlayWndProc (L145846; `kWmAppSharedThemeChanged` case L145907) → LoadSettings() + g_layoutDirty = true + repaint
        note over I2: brush pool SetColor per frame; NO geometry-cache reset; EnsureBrushes (L136568)
    else Source == I2
        ST->>MB: PostMessageW(I1 hwnd, WM_APP_RELOAD_SETTINGS) — NotifyI1 (L2075)
        MB->>I1: existing handler L117338 → LoadSettings() + LoadTheme(true) + ApplyThemeIndex(true)
        note over I1: 0.45s smooth blend via StepTheme() (unchanged)
    end
    SYS->>ST: WM_DWMCOLORIZATIONCOLORCHANGED / WM_THEMECHANGED / dark-mode change
    ST->>ST: RefreshSystem(Source::System) (L2251) → Rebuild + NotifyBoth (L2083)
    note over ST, U: sharedThemeSync toggle (default ON) — OFF ⇒ each island falls back to legacy keys
```

### 4.2 Direction details

**I1 → I2 (instant repaint):** `SetIslandPref(Theme)` / custom-token dialog / Vice state / system events → `SharedTheme::PublishChoice(idx, Source::I1)` → persist `sharedThemeId` + mirror `islandTheme` / `I2_ColorThemeV2` + rebuild snapshot (SRWLOCK + atomic gen) → `PostMessageW(MergedBridge::g_i2Hwnd, kWmAppSharedThemeChanged)` → I2 `OverlayWndProc` (L145846; `kWmAppSharedThemeChanged` case L145907) handles it: `LoadSettings()` + `g_layoutDirty = true` + repaint; brush pool NOT reset (`SetColor` per frame); no geometry-cache reset.

**I2 → I1 (0.45s smooth blend):** `PublishChoice(idx, Source::I2)` → mirror legacy keys + rebuild snapshot → `PostMessageW(I1 target hwnd, WM_APP_RELOAD_SETTINGS)` (existing L117338 handler) → I1 does `LoadSettings()` + `LoadTheme(true)` + `ApplyThemeIndex(true)` = 0.45s smooth blend via existing `StepTheme()` (unchanged).

**Echo/loop guard:** `Source` parameter + `s_lastConfiguredPreset` guard + `s_presetInitialized` so YAML / settings-changed loops do not re-publish. `s_lastConfiguredPreset` also guards YAML writes.

**System events:** dark mode / Windows accent / `WM_DWMCOLORIZATIONCOLORCHANGED` / `WM_THEMECHANGED` → `SharedTheme::RefreshSystem(Source::System)` (L2251) → rebuild snapshot + notify both.

**`sharedThemeSync` toggle** (default ON): OFF → each island falls back to its legacy keys; ON → mirror legacy keys for back-compat.

---

## 5. Persistence, One-Shot Migration & Legacy Mirror Mapping

### 5.1 Persistence keys (mod storage via `Wh_GetStringValue` / `Wh_SetStringValue` / `Wh_GetIntValue` / `Wh_SetIntValue`)

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `sharedThemeId` | string | none (not migrated) | Canonical theme id |
| `sharedThemeMigrated` | int (0/1) | 0 | One-shot migration flag |
| `sharedThemeSync` | int (0/1) | 1 (ON) | Sync on/off toggle |
| `sharedCustomBg` | int | `0x1C1C1E` | Custom bg token |
| `sharedCustomFg` | int | `0xFFFFFF` | Custom fg token |
| `sharedCustomSec` | int | `0xA8A8AE` | Custom sec token |
| `sharedCustomIcon` | int | `0x64D2FF` | Custom icon token |
| `sharedCustomBorder` | int | `0x323236` | Custom border token |
| `sharedCustomBgAlpha` | int | 100 (1..100) | Custom bg alpha |

### 5.2 Legacy keys kept (read = migrate / fallback)

`islandTheme`, `islandColorBackground`, `islandColorText`, `islandColorIcons`, `I2_ColorThemeV2`, `I2_ColorTheme`, YAML `I2_Themes.ThemePreset`, YAML `I2_Themes.*` hex overrides.

### 5.3 One-shot migration

`MigrateLegacyOnce()` (L1976) reads:
- `i1 = Wh_GetIntValue(L"islandTheme", -1)` (L1977)
- `i1Bg = ReadColorKey(L"islandColorBackground", 0x1C1C1E)` (L1978)
- `i1Fg = ReadColorKey(L"islandColorText", 0xFFFFFF)` (L1979)
- `i1Icons = ReadColorKey(L"islandColorIcons", 0x64D2FF)` (L1980)
- `i2v2 = Wh_GetIntValue(L"I2_ColorThemeV2", -1)` (L1984)
- `i2Legacy = Wh_GetIntValue(L"I2_ColorTheme", -1)` (L1985)
- `yamlPreset = ReadSettingString(L"I2_Themes.ThemePreset")` (L1986) → `yamlIdx = IndexFromId(...)` (L1987)
- `yBg = ReadSettingString(L"I2_Themes.PillBgColor")` (L1988), `yFg = ...TextPrimaryColor` (L1989), `ySec` (L1990), `yBorder` (L1992)
- `customHexI2Changed` (L1994)

Source resolution (L2000–L2004):
- `i1Explicit = (i1 >= 0 && i1 != 0) || i1CustomChanged` (L2000)
- `i2Explicit = (i2v2 >= 0 && i2v2 != 0) || (yamlIdx > 0) || ...` (L2001)
- `source = i2Explicit ? 2 : i1Explicit ? 1 : 0` (L2004) — priority: explicit I2 > explicit I1 > obsidian (idx 0)

Custom mapping: I1 Bg/Fg/Icon from `g_customColors`, Sec = `blend(Fg, Bg, 0.64)`, Border = `blend(Fg, Bg, 0.82)`; I2 from 4 hex fields (alpha from bg if 4/8-digit), Icon = Fg.

Migration runs once (`sharedThemeMigrated`); after that `sharedThemeId` is authoritative.

### 5.4 Legacy mirror mapping (sync ON, back-compat)

`islandTheme` (I1 legacy ThemeId → canonical idx): `0→0, 1→1, 2→0, 3→1, 4→0, 5→1, 6→0, 7→2, 8→5, 9→6, 10→3, 11→4, 12→8, 13→7`.

`I2_ColorThemeV2` (I2 → canonical idx): `0→0, 1→1, 2→2, 3→3, 4→4, 5→5, 6→6, 7→7, 8→0/7` (dark-mode dependent), `9→7/0`, `10→2, 11→1, 12→6, 13→8`.

`ToI1Legacy(int choice)` (L1918) / `ToI2Legacy(int choice)` (L1938) perform the conversions; `MirrorLegacy(int choice)` (L1953) writes both mirror keys.

### 5.5 Compat rules

- Never renumber `kThemePalettes` / `ThemePreset` / `I2_ColorThemeV2`.
- YAML `I2_Themes.ThemePreset` stays live (maps to canonical → publish).
- Per-monitor `IslandLook` profile keeps per-island look (island follows shared only when not in own-look mode).
- `s_lastConfiguredPreset` guards YAML writes.

---

## 6. Exact Line Anchors

### SharedTheme core (`L1508–L2289`)

| Anchor | Line | Symbol |
|--------|------|--------|
| Namespace start | `1508` | `namespace SharedTheme` |
| Theme count | `1527` | `kCount` (= 14) |
| Shared change message | `1528` | `kWmAppSharedThemeChanged = WM_APP + 0x462` |
| Palette definition | `1534` | `struct PaletteDef` |
| Resolved palette | `1543` | `struct ResolvedPalette` |
| Hex parsing | `1633` / `1676` | `ParseHexAlpha` / `ParseHex` |
| Blend | `1733` / `1739` | `BlendColor` / `BlendRgb` |
| Palette resolve | `1744` | `Resolve(...)` |
| State read / rebuild | `1841` / `1858` | `ReadState` / `Rebuild` |
| Legacy conversion | `1892` / `1907` / `1918` / `1938` / `1953` | `I1LegacyToCanonical` / `I2LegacyToCanonical` / `ToI1Legacy` / `ToI2Legacy` / `MirrorLegacy` |
| One-shot migration | `1976` | `MigrateLegacyOnce` |
| Notify I2 / I1 / both | `2069` / `2075` / `2083` | `NotifyI2` / `NotifyI1` / `NotifyBoth` |
| Init / Shutdown | `2088` / `2131` | `Init` / `Shutdown` |
| Choice / Snapshot / Generation | `2140` / `2144` / `2151` | `Choice` / `Snapshot` / `Generation` |
| Publish choice | `2157` | `PublishChoice(int, Source)` |
| Custom tokens | `2181` / `2191` / `2216` | `CustomTokenValue` / `SetCustomToken` / `SetCustomBgAlpha` |
| Reset / RefreshSystem | `2235` / `2251` | `Reset` / `RefreshSystem` |
| Vice state / I1 notify target | `2263` / `2279` | `PublishViceState` / `SetI1NotifyTarget` |

### I1 integration (~L3214–L3860)

| Anchor | Line (approx) | Symbol |
|--------|---------------|--------|
| ApplyThemeIndex | `2931–3034` | 9 hardcoded I1 themes |
| StepTheme blend | existing | `0.45s` smooth blend (unchanged) |
| WM_APP_RELOAD_SETTINGS handler | `117338` | I1 reload entry from I2→I1 sync |
| SetIslandPref / custom-token dialog / Vice state | ~L3214–L3860 | I1 → I2 publish path |

### I2 integration (~L128999–L129998, L135022–L136108, L145899–145903)

| Anchor | Line | Symbol |
|--------|------|--------|
| kWmAppSharedThemeChanged in OverlayWndProc | `145907` | message dispatch |
| kWmAppI1AnchorChanged | `145924` | anchor message (cross-ref) |
| kWmAppI2FocusMedia | `145913` | media focus message (cross-ref) |
| EnsureBrushes | `136568` / `137192` | brush pool (SetColor per frame, no reset) |
| ShowContextMenu (14-item submenu + *Use shared palette* toggle) | `135944` / `146836` | theme UI in I2 context menu |
| OverlayWndProc body | `145846–146915` | window proc handling bridge messages |

### I2 context menu

`ShowContextMenu` (L135944, also L146836) exposes a **14-item theme submenu** including the ***Use shared palette*** toggle, which writes `sharedThemeSync` and triggers `PublishChoice` accordingly.
