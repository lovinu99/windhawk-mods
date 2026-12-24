# 04. Settings & Persistence — Mac Island & Dock (I1) + Dynamic Island (I2)

**Source of truth:** `mod.wh.cpp` (148,969 lines). `==WindhawkModSettings==` block spans **L73–L654**. Every group, key, default, and runtime key below is anchored to `E1_MOD1_MAP.md` (Mod 1), `E2_MOD2_MAP.md` (Mod 2 / I2), and `E3_THEME_AND_GIT.md` (SharedTheme).

---

## 1. Settings block overview

`==WindhawkModSettings==` is a single YAML document containing **15 top-level groups**: 8 Mod 1 groups (`taskbarMode`, `windowsHideTray`, `showIsland`, `calendarIcs`, `hiding`, `icons`, `dock`, `animations`) and 7 Mod 2 groups (`I2_Appearance` … `I2_Shortcuts`). All values are English-only (13 hardcoded languages stripped; `I2_Modules.Language` is EN-only).

| Group | Start line | Sub-key count | Notes |
|---|---:|---:|---|
| `taskbarMode` | L75 | 4 | Mod 1 |
| `windowsHideTray` | L83 | 0 | Mod 1 |
| `showIsland` | L86 | 0 | Mod 1 |
| `calendarIcs` | L89 | 0 | Mod 1 |
| `hiding` | L92 | 11 | Mod 1; includes `AutoHideIdleSeconds` |
| `icons` | L123 | 6 | Mod 1 |
| `dock` | L144 | 16 | Mod 1; includes `dock.thumbnailOffset` (L188) |
| `animations` | L190 | 11 | Mod 1 |
| `I2_Appearance` | L214 | 40 | Mod 2 |
| `I2_Behavior` | L313 | 6 | Mod 2 |
| `I2_Animations` | L342 | 16 | Mod 2 |
| `I2_Themes` | L381 | 36 | Mod 2 |
| `I2_Indicators` | L459 | 9 | Mod 2 |
| `I2_Modules` | L483 | 50 | Mod 2 (EN-only `Language`) |
| `I2_Shortcuts` | L624 | 15 | Mod 2 |

`==/WindhawkModSettings==` closes at **L654**.

---

## 2. Mod 1 groups (`==WindhawkModSettings==` L73–L213)

### `taskbarMode` (L75, 4 sub-keys)
Taskbar behaviour for Mod 1's dock/taskbar integration. Controls how I1 overlays the Windows 11 taskbar.

### `windowsHideTray` (L83, 0 sub-keys)
Boolean: hide the system tray area.

### `showIsland` (L86, 0 sub-keys)
Boolean: show/hide the dynamic island pill.

### `calendarIcs` (L89, 0 sub-keys)
Boolean: enable calendar .ics integration.

### `hiding` (L92, 11 sub-keys)
Auto-hide behaviour for the island/dock. Includes `AutoHideIdleSeconds` (idle seconds before auto-hide; `0` = Never hide).

### `icons` (L123, 6 sub-keys)
Icon visibility/selection for dock and tray icons.

### `dock` (L144, 16 sub-keys)
Dock geometry and thumbnail-preview settings.
- **`dock.thumbnailOffset` (L188)**: int, DIPs, default **`0`**, valid range **`-80..80`**. Offsets taskbar thumbnail previews relative to the dock anchor. See `docs/05-EXPLORER-DOCK-AND-PERF.md` for the `FlyoutFrame::UpdateFlyoutPosition` / `MapWindowPoints_Hook` hook that consumes this value.

### `animations` (L190, 11 sub-keys)
Animation speed/level for I1. Read at runtime via `MergedBridge::SetSharedAnimParams` / `GetSharedAnimSpeedMultiplier` (L1246–L1253). Gotcha: Windhawk-side `animations.speed` is **not** the same key as I1's legacy `animationsIsland`; they are separate storage keys and must not be conflated (see §4).

---

## 3. Mod 2 / I2 groups (`==WindhawkModSettings==` L214–L654)

All I2 groups live under the `I2_*` prefix and are consumed by `DynamicIsland2::LoadSettings` (anchors in `E2_MOD2_MAP.md` §2b).

### `I2_Appearance` (L214, 40 sub-keys)
| Key | Line anchor | Default | Meaning |
|---|---|---|---|
| `I2_Appearance.Enabled` | L129444 | `true` | Master toggle for I2 island (live toggle via `ModSettingsChanged`, no `MarkShuttingDown`). |
| `I2_Appearance.IndependentHover` | L129446 | `false` | Whether I2 hover keeps I1 open independently of I1 panels. `false` = unified show/hide rule (§3.4 of arch doc). |
| `I2_Appearance.AnchorBelowI1` | L129445 | `true` | Anchor I2 dock directly below I1 pill. |
| `I2_Appearance.AnchorBelowI1Gap` | L129447 | `8` | Gap (DIPs) between I1 pill bottom and I2 top. |
| `I2_Appearance.AutoDpiScale` | L129479, L129798 | — | DPI auto-scaling flag. |
| `I2_Appearance.BorderMergedMode` | L130014 | — | Border merge mode for dock. |
| `I2_Appearance.OffsetX` | L129799 | — | Horizontal offset. |
| `I2_Appearance.OffsetY` | L129800 | — | Vertical offset. |
| `I2_Appearance.OffsetYExpanded` | L129802 | — | Vertical offset when expanded. |
| `I2_Appearance.SeparateExpandedOffsetY` | L129801 | — | Separate expanded Y offset. |
| `I2_Appearance.StripMode` | L129828, L136251 | — | Strip/dock mode override. |

### `I2_Behavior` (L313, 6 sub-keys)
| Key | Line anchor | Default | Meaning |
|---|---|---|---|
| `I2_Behavior.AlwaysOnTop` | L129795 | — | Keep I2 window topmost. |
| `I2_Behavior.AutoHideFullscreen` | L130015 | — | Auto-hide in fullscreen. |
| `I2_Behavior.ExpandOnHover` | L129797, L136043, L136261 | — | Expand I2 on hover. |
| `I2_Behavior.HiddenApps[%d]` | L129206 | — | Per-app hide list (indexed). |
| `I2_Behavior.UnhideOnHover` | L129794 | — | Unhide on hover. |
| `I2_Behavior.AutoHideIdleSeconds` | — | **`'5'`** | Notable override: I2 idle auto-hide defaults to 5 seconds (I1 `hiding` group owns the I1-side equivalent). |

Override keys (also read at runtime, anchors in E2 §2b):
- `I2_ExpandOnHoverOverride` — L129796, L136041, L136042, L136259, L136260, L136262
- `I2_PillOpacityOverride` — L129763, L136148, L136153, L136158, L136163, L136168
- `I2_PinnedExpanded` — L136143, L146964
- `I2_StripModeOverride` — L129829, L129831, L136252
- `I2_StripModeOverrideBase` — L129830, L136253
- `I2_W11StyleOverride` — L129809, L129815, L136243
- `I2_NotchStyleOverride` — L129810, L129818, L136244

### `I2_Animations` (L342, 16 sub-keys)
| Key | Line anchor | Meaning |
|---|---|---|
| `I2_Animations.ExpandedMediaTransitions` | L129545 | Media transition animation when expanded. |
| `I2_Animations.PillCoverSpin` | L129546 | Pill cover spin animation. |

### `I2_Themes` (L381, 36 sub-keys)
Theme preset / hex overrides. Live keys consumed by `SharedTheme` migration/sync:
- `I2_Themes.ThemePreset` — YAML preset id; maps to canonical theme index; published via `SharedTheme::PublishChoice` (L1986).
- `I2_Themes.PillBgColor` / `TextPrimaryColor` / secondary / border hex overrides (L1988–L1992) — local I2 override layer, alpha from 4/8-digit hex.
- `I2_Themes.AccentBloom` L129674, `BackdropFillOpacity` L129670, `BackdropTint` L129669, `DropShadow` L129673, `MaterialDepth` L129672, `PillOpacity` L129762, `TextScale` L129675, `TintIntensity` L129761.

`MediaAutoExpand` is **removed** from settings and **hardcoded `true`** — media always auto-expands the I2 pill; no YAML key remains.

### `I2_Indicators` (L459, 9 sub-keys)
| Key | Line anchor | Meaning |
|---|---|---|
| `I2_Indicators.PrivacyDots` | L130041 | Privacy indicator dots. |
| `I2_Indicators.PrivacyDotsCam` | L130043 | Camera privacy dot. |
| `I2_Indicators.PrivacyDotsMic` | L130042 | Microphone privacy dot. |

### `I2_Modules` (L483, 50 sub-keys)
Per-module toggles and module-specific settings. `I2_Modules.Language` is **English-only** (no multilingual table).
| Key | Line anchor | Meaning |
|---|---|---|
| `I2_Modules.Media` | L129567 | Media module. |
| `I2_Modules.MediaPopupMinDurationSec` | L490, L129569 | Track-change popup minimum duration in seconds (default `60`, range `0..3600`, `0` disables). Ignores short clips/Shorts/Reels/ads; livestreams (`endTicks <= 0`) still trigger. |
| `I2_Modules.Volume` | L129565 | Volume module. |
| `I2_Modules.Brightness` | L129570 | Brightness module. |
| `I2_Modules.StatusCountdownProgress` | L129577 | Status/countdown progress. |
| `I2_Modules.Clipboard` | L129576 | Clipboard module. |
| `I2_Modules.Battery` | L129579 | Battery module. |
| `I2_Modules.CapsLock` | L129580 | CapsLock module. |
| `I2_Modules.TimerModule` | L129581 | Timer module. |
| `I2_Modules.PomodoroLongBreakMinutes` | L129591 | Pomodoro long-break minutes. |
| `I2_Modules.DateFirst` | L129683 | Date-first ordering. |
| `I2_Modules.MediaPillClock` | L129684 | Media pill clock. |
| `I2_Modules.ShowSeconds` | L129678 | Show seconds. |
| `I2_Modules.FileTrayModule` | L129699 | File tray module. |
| `I2_Modules.FileTrayMaxItems` | L129700 | Max file-tray items. |
| `I2_Modules.FileTrayPersist` | L129701 | Persist file tray. |
| `I2_Modules.NotificationBanners` | L129654 | Notification banners. |
| `I2_Modules.NotificationRespectDnD` | L129656 | Respect Do Not Disturb. |
| `I2_Modules.DoNotDisturbIndicator` | L129655 | DnD indicator. |
| `I2_Modules.BluetoothIndicator` | L129649 | Bluetooth indicator. |
| `I2_Modules.BluetoothShowBattery` | L129650 | Show Bluetooth battery. |
| `I2_Modules.BluetoothLowBattery` | L129653 | Bluetooth low battery. |
| `I2_Modules.BluetoothTab` | L129651 | Bluetooth tab. |
| `I2_Modules.ClipboardTab` | L129652 | Clipboard tab. |
| `I2_Modules.HardwareMonitorModule` | L130017 | Hardware monitor module. |
| `I2_Modules.Transfers` | L129767 | Transfers module. |
| `I2_Modules.TransfersInPill` | L129768 | Transfers in pill. |
| `I2_Modules.TransferSound` | L129790 | Transfer sound. |
| `I2_Modules.TransferHistory` | L129791 | Transfer history. |

### `I2_Shortcuts` (L624, 15 sub-keys)
| Key | Line anchor | Meaning |
|---|---|---|
| `I2_Shortcuts.HideShowHotkeyEnabled` | L129594 | Hide/show hotkey toggle. |

---

## 4. Notable overrides & removals

| Item | Value / status | Source |
|---|---|---|
| `I2_Behavior.AutoHideIdleSeconds` | `'5'` | I2 default idle auto-hide (5 s). |
| `I2_Appearance.IndependentHover` | `false` | Unified I1↔I2 show/hide; I2 hover does not independently keep I1 open. |
| `dock.thumbnailOffset` | `0` (range `-80..80` DIPs) | L188; consumed by `FlyoutFrame::UpdateFlyoutPosition` hook. |
| `MediaAutoExpand` | **removed**, hardcoded `true` | No YAML key; media always expands I2 pill. |
| `I2_Modules.MediaPopupMinDurationSec` | `60` (range `0..3600` s) | L490, L129569; suppresses track-change popup for clips shorter than threshold (same-track resume also suppressed). |
| `I2_Modules.Language` | English-only | 13 hardcoded language tables stripped; no locale YAML. |
| `animationsIsland` vs `animations.speed` | Separate keys | `animationsIsland` is I1 legacy; `animations.speed` is Windhawk-side; do not conflate. |

---

## 5. Runtime persistence inventory (`Wh_Get*Value` / `Wh_Set*Value`)

All runtime persistence runs inside `windhawk.exe -tool-mod` (single process hosts I1 + I2). `explorer.exe` writes no mod settings.

### 5.1 SharedTheme keys (E3 §1.5)

| Key | Type | Default | Meaning |
|---|---|---|---|
| `sharedThemeId` | string | none (not migrated) | Canonical theme id; absence means not yet migrated. |
| `sharedThemeMigrated` | int | `0` | One-shot migration flag (0/1). |
| `sharedThemeSync` | int | `1` (ON) | Bi-directional I1↔I2 theme sync toggle. OFF → each island falls back to legacy keys. |
| `sharedCustomBg` | int | `0x1C1C1E` | Custom token bg (TokBg). |
| `sharedCustomFg` | int | `0xFFFFFF` | Custom token fg (TokFg). |
| `sharedCustomSec` | int | `0xA8A8AE` | Custom token secondary (TokSec). |
| `sharedCustomIcon` | int | `0x64D2FF` | Custom token icons (TokIcon). |
| `sharedCustomBorder` | int | `0x323236` | Custom token border (TokBorder). |
| `sharedCustomBgAlpha` | int | `100` (1..100) | Custom bg alpha percent. |

Read path (L1869–L1891): `ReadStoredString`, `ReadSettingString`, `ReadColorKey(name, fallback)`. Migration one-shot at `SharedTheme::Init()` (L2088), before `StartIslandThread()` and `DynamicIsland2::ModInit()` (E3 §1.4 init order). Sync message: `kWmAppSharedThemeChanged = WM_APP + 0x462` (L1532).

### 5.2 Mod 1 key gotchas

| Key | Gotcha |
|---|---|
| `islandTheme` | I1 legacy theme index; read as fallback/migrate source (L1977: `Wh_GetIntValue(L"islandTheme", -1)`). Mirror mapping in E3 §1.5 (e.g. I1 7→2, 8→5, 10→3, 12→8, 13→7). |
| `islandColorBackground` / `islandColorText` / `islandColorIcons` | I1 3 custom color ints (0xRRGGBB); map to TokBg/TokFg/TokIcon only when theme == Custom (L1978–L1980). |
| `animationsIsland` vs `animations.speed` | Separate storage keys; `animationsIsland` is I1 legacy, `animations.speed` is Windhawk-side. Do not conflate. |
| `I2_ColorThemeV2` | I2 theme index; read at L1984 (`Wh_GetIntValue(L"I2_ColorThemeV2", -1)`). Mirror mapping in E3 §1.5 (never renumber `kThemePalettes`/`ThemePreset`/`I2_ColorThemeV2`). |
| `I2_ColorTheme` | I2 legacy theme index; read at L1985 (`Wh_GetIntValue(L"I2_ColorTheme", -1)`). |

I1 local-only overrides (untouched by sync): `islandWindowColor`, Vice neon flow (`islandViceColors`/`islandViceOwnColor`/`islandViceFlow`), fill/lyrics/visualizer/battery colors, per-monitor `IslandLook` profile.

### 5.3 All `I2_*` prefixed runtime keys (anchors from E2_MOD2_MAP.md §2b)

| Key | Line anchors | Notes |
|---|---|---|
| `I2_LastTab` | L128462, L145916, L148566 | Last I2 tab; saved by `StepIdleTab` (`Wh_SetIntValue(L"I2_LastTab", next)`), restored in `ModInit` (L148100). Never reset to 0 on close/reopen/song change. |
| `I2_ColorThemeV2` | L129674 area (L1984 read) | I2 canonical theme index. |
| `I2_ColorTheme` | L1985 read | I2 legacy theme index. |
| `I2_Appearance.*` | L129444–L130014 | Appearance toggles/offsets (see §3 table). |
| `I2_Behavior.*` | L129206–L130015 | Behaviour toggles + `HiddenApps[%d]`. |
| `I2_Animations.*` | L129545, L129546 | Animation flags. |
| `I2_Themes.*` | L129669–L129765 | Theme hex/opacity/scale. |
| `I2_Indicators.*` | L130041–L130043 | Privacy dots. |
| `I2_Modules.*` | L129563–L130017 | Module toggles (EN-only `Language`). |
| `I2_Shortcuts.HideShowHotkeyEnabled` | L129594 | Hide/show hotkey. |
| Override keys | See §3 tables | `I2_ExpandOnHoverOverride`, `I2_PillOpacityOverride`, `I2_PinnedExpanded`, `I2_StripModeOverride`, `I2_StripModeOverrideBase`, `I2_W11StyleOverride`, `I2_NotchStyleOverride`. |

Collision rule: every I2 runtime key carries the `I2_` prefix so it can never collide with I1's legacy keys or Windhawk built-ins.

---

## 6. Disk storage layout under `%ModStorage%`

Both mods share one Windhawk mod storage root (`%ModStorage%`). I2 uses dedicated sub-paths to avoid colliding with I1's files:

| Path | Owner | Contents |
|---|---|---|
| `%ModStorage%\` (root) | I1 | I1 settings/state files. |
| `%ModStorage%\i2_filetray\<SID>\items.dat` | I2 | File-tray items, per-user SID folder. |
| `%ModStorage%\i2_Clipboard\history.bin` | I2 | Clipboard history binary. |
| `%ModStorage%\i2_transfers.dat` | I2 | Transfer history dat. |

I1 keeps its files at the root; I2 is isolated under `i2_*` prefixed paths. No shared file is written by both mods.

---

## 7. Collision-isolation rules

| Resource | I1 (Mod 1) | I2 (Mod 2, `DynamicIsland2`) | Isolation rule |
|---|---|---|---|
| Window classes | `WindhawkMacIslandDockIsland`, `WindhawkMacIslandDockPanel` | `Windhawk.MacIslandDock.DynamicIsland2`, `Windhawk.MacIslandDock.DynamicIsland2Backdrop` | Unique class names; no class-name collision. |
| Settings keys | I1 legacy keys (`islandTheme`, `islandColor*`, `animationsIsland`, …) | `I2_*` prefix keys | `I2_` prefix guarantees no key collision. |
| `WM_APP` bridge messages | — | `kWmAppI1AnchorChanged = WM_APP + 0x460` (L810), `kWmAppI2FocusMedia = WM_APP + 0x461` (L1258), `kWmAppSharedThemeChanged = WM_APP + 0x462` (L1532) | Distinct `WM_APP + 0x46x` range; no overlap with other mods. |
| Hotkey IDs | I1-owned | `0x4201` (Hide/Show), `0x4202` (Mic Mute) | Unique IDs. |
| Timer ID (clipboard) | I1-owned | `0x4949` (`kClipHistoryTimerId`) | Unique timer id. |
| Runtime storage | I1 root files | `i2_filetray\<SID>\items.dat`, `i2_Clipboard\history.bin`, `i2_transfers.dat` | `i2_*` prefixed paths. |
