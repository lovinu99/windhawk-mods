# Window Island (Windhawk Mod v3.5.0)

> **Mod ID:** `window-island` · **Version:** 3.5.0 · **Author:** lovinu99 · **License:** GPL-3.0

A merged single-process Windhawk mod that brings **Mac Island & Dock** + **Dynamic Island** to Windows, unified under one shared theme system (`SharedTheme`). It replaces two separate mods (`Mac Island & Dock` v3.5.0 by caliberda and `Dynamic Island for Windows` v1.5.0 by Himanshu / devcode90) plus Taskbar XAML / FlyoutFrame hook patterns by m417z into a single `mod.wh.cpp` (~149,270 lines), running as one `windhawk.exe -tool-mod` process alongside `explorer.exe`.

---

## Overview

Window Island merges two upstream Windhawk mods into one tightly-coupled, resource-shared mod:

* **Island 1 (Mac Island & Dock, I1)** — `caliberda`, GPL-3.0. Transparent taskbar, dock thumbnail previews, 25 pill panels, hardware telemetry, privacy, media, and shortcuts.
* **Island 2 (Dynamic Island for Windows, I2)** — `Himanshu (devcode90)`, MIT (integrated under GPL-3.0, MIT notice preserved). Compact pill that pops up below the taskbar pill, media/brightness/volume HUD, hardware monitor dashboard, transfers, file tray, clipboard.
* **SharedTheme** — one canonical 14-theme palette + 5 custom color tokens shared bidirectionally between I1 and I2 via `MergedBridge`.

The merged mod keeps the two islands' code isolated (I2 lives entirely inside `namespace DynamicIsland2`), but shares runtime services: one COM MTA, one WND DND subscription, one SMTC media thread, one unified keyboard+mouse low-level hook thread, shared clipboard lock, shared power/foreground/usage/privacy caches, and a live anchor bridge (`I1 ↔ I2`) so I2 knows exactly when to hide beneath an open I1 panel and when to reappear.

---

## Upstream Credits & Licenses

| Component | Upstream mod | Author & link | License | Integrated as |
|---|---|---|---|---|
| Island 1, 25 Panels, Dock & Taskbar | Mac Island & Dock v3.5.0 | caliberda — [GitHub](https://github.com/cesarkali) · [Homepage](https://island.caliberda.com.br) | GPL-3.0 | GPL-3.0 |
| Taskbar XAML / FlyoutFrame hook patterns | Taskbar tray auto-hide / Taskbar on top / Multirow taskbar | m417z — [ramensoftware/windhawk-mods](https://github.com/ramensoftware/windhawk-mods) | GPL-3.0 | GPL-3.0 |
| Island 2 (`namespace DynamicIsland2`) | Dynamic Island for Windows v1.5.0 | Himanshu (devcode90) — [GitHub](https://github.com/devcode90) · [Homepage](https://island-site-phi.vercel.app/) | MIT | MIT (integrated under GPL-3.0, MIT notice preserved) |

The merged mod is distributed under **GPL-3.0**. The MIT-licensed I2 portions retain their original MIT copyright/permission notices where present in `mod.wh.cpp` (`L1–74`).

---

## Key Highlights

* **Unified I1 + I2 block** — one `windhawk.exe -tool-mod` process runs both islands; `explorer.exe` only hosts the I1 dock/taskbar hooks.
* **SharedTheme 14-theme palette** — obsidian, graphite, slate, nord, evergreen, espresso, plum, porcelain, auto, auto-inverted, accent, glass, vice, custom; plus 5 custom tokens (bg/fg/sec/icon/border) with independent bg alpha. Bidirectional I1 ↔ I2 sync via `kWmAppSharedThemeChanged` (`WM_APP + 0x462`).
* **Compact Track-Change Pill + Unified Avatar Spinner** — 44×sizeScale compact pill, width scales to track length (156–320px × sizeScale), single avatar spinner logic shared between expanded (64×64) and compact (32×32) states.
* **Shared Runtime Bridge** (`MergedBridge`) — live anchors, hover/menu gap I2→I1, shared COM (WIC/DWrite/MTA audio enumerator), privacy, usage, power, clipboard, WNF DND, SMTC media, toast WNF wake, keyboard hook coordination.
* **Win11 24H2/25H2 Dock Thumbnail positioning** — `dock.thumbnailOffset` (-80..80 DIP) via `FlyoutFrame::UpdateFlyoutPosition` + `MapWindowPoints` hooks on `Taskbar.View.dll`.
* **Performance / memory optimizations** — merged process (~30–60 MB RAM saved), D2D brush/gradient/layout/geometry pooling + 15s parked `TrimForIdle` (reclaims DIB/D2D/backdrop), dirty-check anchor & interaction publish, NIC-first `TrafficCollect` idle gate (releases ~200–350 `OpenProcess` handles after 15 idle ticks, lazy WMI/BITS `BackgroundJobs` with 60s reset, 20-tick UIA release, gated WinRT Store/Metered), zero-wake `INFINITE` idle events for Audio/Traffic/Notification/Bluetooth threads, settings-gated Bluetooth `DeviceWatcher`s, active-tab Media/HW Monitor/Transfers CPU gating, dead `foregroundTitle` removal, `-2` background threads, `-1` WNF subscription, `-1` duplicate `WH_KEYBOARD_LL`.

---

## Documentation

| Doc | Purpose |
|---|---|
| `docs/00-INDEX.md` | AI-agent-first navigation router: how to use these docs + task → code routing table + runtime invariants |
| `docs/01-ARCHITECTURE-AND-LINE-MAP.md` | File atlas (every block `L1–L148969`), process/threading diagram, COM apartment & thread map, Panel registry (26 classes), DynamicIsland2 internal namespace & core struct atlas, Windhawk entrypoints |
| `docs/02-MERGED-BRIDGE-AND-FLOWS.md` | MergedBridge runtime bridge + I1↔I2 flows |
| `docs/03-SHARED-THEME-SYSTEM.md` | SharedTheme palette, tokens, sync |
| `docs/04-SETTINGS-AND-PERSISTENCE.md` | YAML settings & persistence keys |
| `docs/05-EXPLORER-DOCK-AND-PERF.md` | explorer.exe dock thumbnail, perf & memory |

See `docs/00-INDEX.md` for the complete task → exact-line routing table (e.g. `edit I1 pill/bar → mod.wh.cpp:L105705–L108100`).

---

## Quick Install / Compile (Windhawk)

### Prerequisites
* Windows 11 24H2 or 25H2
* Windhawk installed (Editor workspace)
* Administrator rights to write into `C:\ProgramData\Windhawk\EditorWorkspaces\<N>`

### Compile (syntax check)
From the Windhawk compiler:

```powershell
& "C:\Progra~1\Windhawk\Compiler\bin\clang++.exe" -c -O1 -x c++ -std=c++23 -target x86_64-w64-mingw32 `
  -ffp-exception-behavior=maytrap -DUNICODE -D_UNICODE -DWINVER=0x0A00 -D_WIN32_WINNT=0x0A00 -D_WIN32_IE=0x0A00 -DNTDDI_VERSION=0x0A000008 -D__USE_MINGW_ANSI_STDIO=0 -DWH_MOD -DWH_EDITING -include windhawk_api.h `
  -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers -Wno-cast-function-type-mismatch -Wno-unneeded-internal-declaration -Wno-unused-private-field `
  -I"C:\Progra~1\Windhawk\Compiler\include" -DWIN32_LEAN_AND_MEAN `
  "mod.wh.cpp" -o "$env:TEMP\mod_check.o"
```

### Install
Run PowerShell as Administrator:

```powershell
Copy-Item -Force "mod.wh.cpp" "C:\ProgramData\Windhawk\EditorWorkspaces\<N>\mod.wh.cpp"
```

Then reload the mod in Windhawk Settings. Do **not** commit `mod.wh - Copy.cpp` (untracked stray copy) — it is ignored by `.gitignore`.

---

**Note:** This repo contains the merged mod (`mod.wh.cpp`, ~149,270 lines) and its AI-agent architecture docs. Do not scan `mod.wh.cpp` blindly — use `docs/00-INDEX.md` to route to exact line ranges.
