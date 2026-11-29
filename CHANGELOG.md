# Changelog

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
