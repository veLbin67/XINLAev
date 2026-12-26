# Changelog

## [3.0.0]

### Added

#### Core & Presets
- Major XINLAev 3.0 upgrade (5 Engines + XinTreme + MSAB), Non-Zygisk Android 11–17 ARM64.
- Ready out of the box: EN default & Auto Mode (0 apps = zero load at start).
- Default tuned setup: TSAB Dual+SatSet, GSAB Max, NSAB Esports, FSAB Med+BG Iso+Pin, MSAB Balanced, XT locked OFF.
- Thermal Guard enabled automatically in the 40-48°C range.
- Smooth 2-stage thermal ramp (42°C -> 45°C) to prevent sudden drops.
- 5 one-tap Module Presets on Home (Cool / Daily / Esports / Max / Rec) + Default.
- 6 App Templates (FPS Cool / FPS Max / MOBA / Open World / Chill / Global).

#### MSAB (Module 05 — Memory, LMKD Shield & Storage)
- New MSAB engine supporting Magisk, KernelSU, and APatch.
- 3 real presets (Light, Balanced, Max) ranging from multitasking to clean RAM.
- LMKD Shield (-700) to keep Discord & Screen Recorder alive in-game.
- Automatic shield restore when unchecked and whitelist skipping during Trim.
- Smart RAM Trim that skips cleanup automatically when >4.5GB RAM is free.
- VM Anti-Stutter & Storage I/O Boost.
- Real-time MSAB mode syncing in the UI.

#### NSAB (Network)
- Transition-Only Net Guard (opt-in) blocking IPv4/IPv6 background traffic.
- Multi-user DSCP 46, policy-route handover & 16KB-ready binaries.
- DownloadManager pass-through while in-game.
- Clear Net Guard status (STANDBY / BLOCKED 0 / count) + session TCP retrans log.
- Flexible whitelist (Chrome, YT, YT Music, default launcher).

#### TSAB ("SatSet" — Touch)
- Disabled AOSP resampling (`ro.input.noresample=1`).
- Xiaomi Tier 1 IOCTL (`/dev/xiaomi-touch`, max rate & bump node).
- OPLUS/Realme Tier 1 (`oplus_tp_limit=0` & `direction=1`).
- Expanded Tier 1 Vivo/iQOO touch support.
- Samsung Tier 1 support (`set_game_mode` & `dead_zone`).
- Auto-trace SPI/I2C touch bus chains to prevent sleep.
- Touch IRQs moved to Big-Cores.
- Boosted `input_boost_ms`, MTK `tchbst` & system touch settings.
- Smart Tier 2 touch tuning.
- Stock ROM touch settings preservation after exiting games.

#### FSAB (Frame & Recording)
- Modern frame-pacing thread detection (Vulkan / Swappy / Adreno).
- Automatic BG Isolation lock on homogeneous CPUs.
- Real BG Keep-Alive audio & accurate screen-off detection.
- Screen-Record Boost add-on with C2 encoder & EvRec support.
- Auto-detection of screen recording boost (EvRec or system).
- Selective encoder/composer boost & lower thermal load when recording.

#### Engine, XinTreme & Kernel 6.6
- WALT group migrate & daemon LMKD anti-kill.
- XT: Hold System Thermal Throttle (ADPF / sconfig / KGSL).
- Per-app Target FPS/Hz with automatic restore.
- Kernel 6.6: Even WALT `input_boost` across all cores for GSAB/TSAB.
- Kernel 6.6: Optimized SPI bus chain & anti-duplicate power control.
- Kernel 6.6: Added `walt sched_lib_name`, `glink_slpi` & sensor IRQs.
- Kernel 6.6: Safe auto-probe for kernels <5.10 & low-end devices.
- Magisk: Full ZIP installer + strict ARM64 & Android 11+ checks.

#### Backup, Restore, Reset & QoL
- Full Backup/Restore for engines, profiles, 5 presets, Audio, WL & Shield.
- UI Backup/Restore (theme, palette, texture, nav, corners).
- Factory Reset restoring the module & entire UI to fresh-flash state.
- Clean restoration of all QoL settings upon uninstall.
- Auto-DND, Rotation Lock & Auto-Brightness Lock.

#### WebUI (Doff Space UI)
- Full Doff Space UI redesign with borderless Soft-Doff cards.
- Segmented borderless cards & compact engine chips.
- 9 palettes (Horizon, Nebula, Pulsar, Corona, Aurora, Red Giant, Classic, Quasar, Eclipse).
- 4 textures (Starfield, Nebula, Void, Black Hole OLED).
- Solid-core planet dial with rotating rings & comet.
- Smooth twinkling stars + constellation accent on planet dial.
- 6-arc engine radar & cosmic touch ripples on planet dial.
- Dynamic thermal glow on Home planet & red XT indicator.
- Minimal borderless Classic XINLAev UI option (Astro default).
- Complete Settings Hub with sub-pages & System Hub search.
- Isolated Danger Zone to prevent accidental taps.
- `[OFF|ON]` pill toggles & spring sliding switches.
- Sliding tab bar & instant profile filter pill animation.
- 120Hz anim toggle, Info/Description buttons & About page.
- Mini phone Live Sandbox inside appearance settings.
- Card corners (Sharp / Studio / Plush) & cosmic wavy slider.
- Symmetrical bottom nav bar (Capsule / Full styles).
- Light frosted glass blur (sheets/dialogs) & adaptive dock.
- Velocity-tracked swipe-down to close sheets.
- Sticky status pill on scroll & full Back stack (incl. chips).
- Snappier UI response & auto-sync when refocusing.
- Instant launch, app list & tab switch via pure C (60/90Hz ok).

#### Telemetry & Home
- 2x2 Bento cards (+ battery %) & Bento matrix gauges.
- 10-LED CPU/GPU/RAM/Temp gauges & rolling numbers.
- Live battery Wattage on Home & session Watt/NG stats.
- 14-session thermal heatmap + Manual & +CHG labels.
- Show/hide toggles for Home cards.
- Always On / Manual toggle & per-module mode status.
- Stuck daemon CPU warning banner directly on Home.

#### Profiles, Presets & Lab
- Full Auto-Scan Games (Android category + engine libs).
- Direct Launch button & safe cleanup of removed targets.
- Long-press Quick Peek on app list & quick -/+ steppers.
- Up to 5 user-saved Custom Presets per app profile.
- Share/Import preset codes (`XIN1`).
- Undo button when deleting presets or switching templates.
- Lab: Quick Switch & manual lock sync when returning to Auto.
- Lab: FPS percentile chart & interactive ping chart scrubbing.
- Lab: Interactive Touch Lab delay chart & live Hz Gyro scope.
- Lab: Simple Sheet sliding ruler.
- Lab: Export themed PNG cards (+ % gain & comparison bars).

#### Diagnostics, Language & Support
- 4-filter Log viewer + search + 1-tap Live Snapshot.
- 4-server DNS Test & engine health Self-Check.
- Conflict, GameSpace clash & stuck daemon CPU checks.
- Conflict Check: Scans module names & IDs (case-insensitive), legacy modules, root tuners & Battery Saver.
- Network Info: Shows active VPN tunnel & OEM game daemon status in Probe & Net Lab.
- Vivo/MTK probe info & log-sending helper popup.
- Lightweight 5-lang support (EN / ID / RU / ZH / KO) + Telegram fix info.
- Offline QRIS donation (+ Save to Gallery) & Tako support.

### Changed

- Tuned GSAB/TSAB sensor & touch priority floors for cooler 400Hz gameplay.
- Improved GSAB sensor queue efficiency within factory Hz limits.
- Consistent engine chip capitalization, gyro-less display & clean Data Saver restore.
- Upgraded Lab PNG export resolution to sharp 2x HD (1440x1880) with neutral 0% badge.
- Switched Lab Touch tail-latency metric to P95 cut & updated About DS 7.0 label.

### Fixed

- FSAB auto-refloor (3x retry cap) & cleaner WALT game-lib matching.
- Mali / Exynos / Xclipse devfreq GPU floor & Exynos 80% lock.
- DNS Test, Touch Lab saving & first-run Lab test stability.
- Touch Lab charts, Quick Peek, telemetry bars & presets.
- Refresh interval & accent glow sync after reset/restore.
- Prevented Touch Extreme restarts on devices without DMA latency node.
- Narrowed Qualcomm SLPI sensor IRQ pinning to avoid modem/audio/DSP IRQs.
- Enabled clickable Toast Undo, proper Touch Lab status label & faster DNS compare.
- Stricter Xiaomi report-rate check, exact BBR token match & homogeneous CPU BG lock.

## [v2.0.1] - 04-12-2026
update-binary standar Magisk + Action button auto-open WebUI.


## [v2.0] — 2026-11-30
> Major release introducing **Engine 05 (XinTreme)**, **WebUI Cockpit v2.5**, per-module operation modes, and full C-binary upgrades.

### WebUI 2.5 Overhaul — Lighter, Faster & Cleaner
* **2 Home Styles:** Choose between **Center** or **Compact (Card)** layout, complete with a quick `?` guide button.
* **4-Column Telemetry Bar:** Live monitoring for `CPU | GPU Adreno/Mali | RAM | TEMP` alongside a segmented 5-Engine status bar.
* **Cleaner Navigation & Descriptions:** Refined Modules, Profile, and System tabs with **Full / Compact** description toggles and selectable explanation styles (**Technical / Simple**).
* **Smarter Profile Tab:** Built-in Game Scanner, Browser/Launcher support, active effect breakdown, and Custom Ping configuration.
* **One-Tap Diagnostics:** Collect both logs in one click (**HW Probe + Log**) plus an **18-Gate Spec Sheet** (SoC, GPU, Root/ROM, Governor, Devfreq/Bus, Touch & TCP details).
* **Snappier UI Response:** Lag-free interaction, double-tap prevention, and smooth app list scrolling.

### New Operation Modes, Detection & Protections
* **Per-Module Operation Mode:** Configure `Auto` or `Always On` mode independently for each engine.
* **Always-On Safety Guard:** Automatic thermal throttling at `45°C` plus **Charging Eco** mode while plugged in.
* **Instant Floating / PiP Detection:** Wakes immediately from standby with zero delay when opening floating windows or PiP.

### 05 / XinTreme Engine *(Hazard Gate, Default OFF)*
* **Full Hardware Overdrive:** Focused on CPU & GPU Clock Lock, KGSL anti-sleep, AdrenoBoost, Bus/DDR/L3 scaling, WALT/Schedutil Overdrive, VM Low-Latency, and CPU DMA `0µs`.
* **Triple Built-In Protection:** Thermal Cutoff (`45°C` / `43°C`), Charging Guard, and Safety Timer.

### 4 C-Binary Engines Audit & Upgrade
* **TSAB v2.1:** Added MTK/Exynos driver support, UClamp `KEEP_ALL 0x18`, and LIFO state restore.
* **GSAB v4.1:** Kernel 4.9 `cpuinfo_max_freq` fallback, Sensor Priority Boost, and UClamp restore.
* **NSAB v1.1:** `IFF_UP`, `464XLAT`, auto BBR v1–v3, IPv4+IPv6 DSCP 46, RPS/IRQ, and `qdisc` optimization.
* **FSAB v2.2+:** Frame Lab fixes, `KEEP_ALL 0x18`, SchedTune 4.9, SchedLib, AdrenoBoost, and thread repinning.

### Stability & Compatibility
* **Unified Thermal Guard (`45°C` / `43°C`):** Includes status notifications when triggered and when temperatures recover.
* **System Safeguards:** `xin_restore` wakelock on screen-off and **Boot Crash Guard** for automatic post-crash recovery.
* **Safe Installation:** 100% runtime-only (`0%` `/system` modifications), auto-ignore Hybrid Mount during flash, and full Manager auto-update support (`Android 11–17`, `Kernel 6.6 EEVDF`).

---

## [v1.0.2] — 2026-11-25
> Initial public All-in-One release (including minor bug hotfixes).

### General & Architecture
* **All-in-One Package:** Unites four engines (TSAB, GSAB, NSAB, FSAB) into a single lightweight module.
* **Hardware-Adaptive:** Automatically adapts to device specifications to avoid placebos and bugs.
* **No MacroDroid Toggle Support.**
* **Independent Master Switches:** Each engine can be toggled off separately with 0% background process overhead.
* **Instant Execution:** Settings apply rapidly in the background without relying on the root manager's Action button.
* **6-Layer Module Security** & **3 Operation Modes** (`Auto` / `Always On` / `Manual`).
* **Configuration Export, Import & Restore** plus **Module Reset Settings** with 5 selective options.
* **Full Auto-Restore Verifier & Dry-Run Preview:** Automatically verifies zero leftover settings (PowerHAL, Game Mode, network) when OFF, plus Dry-Run to preview parameters before applying.
* **Full App Detection:** Detects all installed applications instead of relying on limited presets.

### 01 / Touch Sampling Engine (ex-TSAB v2.1)
* **3 Main Presets:** Dual Boost (High-Hz + VIP touch queue), Tier 1 Only, and Tier 2 Only.
* **Extreme Mode:** Faster touch response by locking threads to performance cores.
* **Edge Rejection:** Accidental edge-touch prevention filter.
* **Thermal Guard:** Steps down at `≥47°C` and recovers at `≤44°C`.

### 02 / Gyroscope Sensors Engine (ex-GSAB v4.1)
* **5 Speed Presets:** Low (25%), Med (50%), High (75%), Max (Recommended), and Adaptive (auto-steps down at `≥47°C`).
* **Target & Priority Boost:** Sensor focus selection (All Motion vs Gyroscope Only) plus high priority for jitter-free aiming.
* **Watchdog Self-Heal & Thermal Guard:** Automatic sensor service recovery if interrupted, plus optional thermal protection (`≥47°C` / `≤44°C`).

### 03 / Network Stability Engine (NSAB)
* **3 Network Presets:** Balanced (power-saving), Esports (Recommended: Wi-Fi Low-Latency + game packet priority), and Overdrive.
* **Separate Wi-Fi & Cellular Profiles:** Distinct settings for Wi-Fi and 4G/5G, plus Cellular Quick Recovery and background data restriction.
* **Thermal Guard & DNS Check:** Automatic load step-down when hot (`47°C`/`44°C`) along with DNS latency monitoring.

### 04 / Frame Stability Engine (FSAB)
* **4 Stability Presets:** Low (20%), Med (35% — Recommended), High (50%), and Adaptive (auto-softens at `≥47°C`).
* **CPU/GPU Freq Floor & Anti-Stutter:** Maintains minimum processor clock floors to prevent sudden FPS drops.
* **Isolation & Render Thread Pinning:** Isolates background apps to efficiency cores and pins game threads to prime cores.
* **Auto Thread Re-Scan & VM Anti-Stutter:** Automatically detects newly spawned render threads in heavy games alongside memory/RAM anti-stutter tuning.
* **Storage I/O, PowerHAL & Game Mode:** Faster game asset loading plus Android Game Mode support (automatically disengages on Low preset).

### Per-App Control (Profiles Tab)
* **App Profiles:** Set custom engine presets per app, including a *"Disable for this app"* (OFF) option.
* **Profile Extras:** Includes Quick Templates, BG Audio Keep-Alive, app filters, and active add-on indicators.

### Real-World Lab (Stock vs Boost)
* **4 Lab Test Pads:** Direct tests for Touch Pad, Gyro (Real Hz & Waveform Scope), Network Ping, and Frame Render Stress.
* **Stock vs Boost Comparison Mode:** Measure factory baseline (Stock) first and compare directly against Boost across all four test pads.
* **History & Auto Verdict:** Saves the last 20 test sessions complete with Stock vs Boost comparisons and temperature deltas.

### WebUI Appearance & Settings
* **Matte Concrete UI:** Lightweight matte interface (Dark & Light Mode) with 5 accent color options (Mono, Sage, Olive, Crimson, Steel).
* **Full English & Indonesian Support.**
* **Live Telemetry & Multi-Step Back Navigation:** Real-time CPU/GPU/RAM usage monitor on Home, plus layered back-gesture navigation (`dialog` → `sheet` → `subpage` → `tab history`).
* **Dashboard & Utilities:** Features live Hz/% info per engine, Device Spec Sheet, Backup/Restore, selective Reset, and Activity Logs.
