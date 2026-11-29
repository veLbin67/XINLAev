🌐 **Language:** [🇬🇧 English](README.md) • [🇮🇩 Bahasa Indonesia](README_ID.md)

# XINLAev — All-in-One Android Performance & Input Engine Module

![Latest Release](https://img.shields.io/github/v/release/veLbin67/XINLAev?label=Latest%20Release&style=flat-square)
![Platform](https://img.shields.io/badge/Android-11--17%20(arm64--v8a)-3DDC84?style=flat-square)
![Root](https://img.shields.io/badge/Root-KernelSU%20%7C%20Magisk%20%7C%20APatch-blue?style=flat-square)

**Runtime-Only Per-App Tuning • Zero-Placebo Hardware Lock • Full Auto-Restore**  
Developed by **veL** ([Telegram](https://t.me/vlbin67) • [Discussion Group](https://t.me/vlbinchat67))

**Compatibility:** Android 11–17 (SDK 30+) • `arm64-v8a` • KernelSU / Magisk / APatch • Kernel 4.9 – 6.6+

---

## 🇬🇧 English Notes

### 1. Engine Breakdown (5 Modules)
* **01 — TSAB (Touch):** Optimizes screen touch response so finger swipes register faster and more consistently. Unlocks native High-Hz panel modes (**Tier 1**) and prioritizes kernel input/IRQ queues (**Tier 2**) + optional **Extreme Mode** (`0µs` DMA & Big-Core touch pinning).
* **02 — GSAB (Gyroscope):** Maximizes gyroscope polling rates (up to hardware ceiling) while cutting delay, over-bounce, and signal jitter. Includes **Sensor Priority Boost** (`nice -16` + `uclamp`) for smoother aiming.
* **03 — NSAB (Network):** Stabilizes game ping via Wi-Fi Low-Latency/Hi-Perf HAL, IPv4+IPv6 DSCP 46 game packet priority, `fq_codel` anti-bufferbloat, and BBR (v1/v2/v3) without modifying system DNS.
* **04 — FSAB (Frame):** Stabilizes frame rates (FPS) during heavy fights via UClamp (`KEEP_ALL` / SchedTune 4.9 fallback), background LITTLE-core isolation, render thread pinning, Storage I/O boost, AdrenoBoost, and optional PowerHAL / Android Game Mode.
* **05 — XinTreme (Hazard Gate, Default OFF):** High-load SoC overdrive focusing on CPU & GPU Clock Lock (80%/100%), KGSL anti-sleep, Bus/DDR/L3 floors, WALT/Schedutil Overdrive, VM low-latency, and `0µs` DMA — backed by 3 built-in guards (**45°C Thermal Auto-Cutoff**, **Charging Guard**, & **Safety Timer**).

### 2. Operation Modes, Cockpit & Per-App Profiles
* **Auto:** Boost activates automatically only when apps/games enabled in **Profiles** (including floating/PiP windows) are active on screen.
* **Always On:** Boost stays active across all apps while still applying custom per-game presets, protected by **Always-On Safety Guard** (steps down at `≥45°C` & Charging Eco when idle).
* **Manual:** Free ON/OFF power switch on Home (automatically resets to OFF after reboot).
* **Per-Module Mode & WebUI:** Set Auto/Always On individually per engine, pick Center or Compact Home style, switch Tech / Simple explanation style, and use Auto Scan Games in Profiles. *(Open WebUI via the WebUI button in KernelSU/APatch, or KSU WebUI Standalone / MMRL on Magisk.)*

### 3. Security & Protection (6 Layers)
* **Anti-Placebo & Hardware Lock:** Uses only verified kernel paths; unsupported features are auto-locked.
* **Full Auto-Restore + Verifier:** All kernel, CPU, and network states 100% restore and auto-verify on OFF or screen-off (protected by `xin_restore` wakelock).
* **Emergency Safe Flag:** Create a folder/empty file at `/sdcard/XINLAev/SAFE` to force-stop all boosts immediately.
* **Boot Crash Guard (~0% Bootloop):** 0% `/system` edits & auto-resets to Manual OFF if boot fails under 15s.
* **Transition-Only:** Single lightweight daemon writes only when state changes (zero write spam).
* **Display & Network Safe:** Never alters OLED brightness, screen refresh rate, or system DNS.

### 4. Locked Features or Found a Bug?
Tap **Collect 2 Logs** on the Home tab (or go to **System → Hardware → Export Log**) — 100% read-only & safe — then share both saved files from `Download/` to the [Discussion Group](https://t.me/vlbinchat67).

---

## 🇮🇩 Catatan Bahasa Indonesia

### 1. Penjelasan Tiap Engine (5 Modul)
* **01 — TSAB (Touch):** Mengoptimalkan respons sentuhan layar agar gerakan jari terbaca lebih cepat dan konsisten lewat mode High-Hz panel (**Tier 1**), prioritas antrean input/IRQ kernel (**Tier 2**), plus opsi **Extreme Mode** (DMA `0µs` & pin thread sentuh ke Big-Core).
* **02 — GSAB (Gyroscope):** Membuka polling sensor gyroscope sampai batas hardware sekaligus mengurangi delay, pantulan berlebih (*bounce*), dan getaran sinyal (*jitter*). Dilengkapi **Sensor Priority Boost** agar aiming lebih halus.
* **03 — NSAB (Network):** Menjaga kestabilan koneksi lewat Wi-Fi Low-Latency/Hi-Perf HAL, prioritas paket game DSCP 46 (IPv4+IPv6), `fq_codel` anti-macet, & BBR (v1/v2/v3) tanpa mengubah DNS HP.
* **04 — FSAB (Frame):** Menjaga kestabilan *frame rate* (FPS) saat adegan berat lewat UClamp (`KEEP_ALL` / fallback SchedTune 4.9), isolasi proses latar ke LITTLE core, pinning thread render, Storage I/O boost, AdrenoBoost, & opsi PowerHAL / Game Mode.
* **05 — XinTreme (Hazard Gate, Default OFF):** Mode overdrive level SoC yang fokus ke CPU & GPU Clock Lock (80%/100%), KGSL anti-sleep, Bus/DDR/L3, WALT/Schedutil Overdrive, VM low-latency, & DMA `0µs` — lengkap dengan 3 pengaman (**Thermal Auto-Cutoff 45°C**, **Charging Guard** saat ngecas, & **Safety Timer**).

### 2. Mode Operasi, Cockpit & Profil Per-App
* **Auto:** Boost aktif otomatis hanya saat aplikasi/game yang di-ON-kan di tab **Profil** (termasuk jendela floating/PiP) berada di layar.
* **Always On:** Boost nyala terus di semua aplikasi sambil tetap menerapkan profil khusus game, dilindungi **Safety Guard Always On** (redam di `≥45°C` & Charging Eco saat ngecas idle).
* **Manual:** Saklar ON/OFF bebas di Home (otomatis reset OFF setelah reboot).
* **Mode Per-Modul & WebUI:** Bisa atur Auto/Always On tiap modul terpisah, pilih tampilan Home Tengah atau Ringkas, pilih bahasa penjelasan Teknis / Awam, & pakai Scan Game otomatis di Profil. *(Buka WebUI lewat tombol WebUI di KernelSU/APatch, atau pakai KSU WebUI Standalone / MMRL di Magisk.)*

### 3. Keamanan & Proteksi (6 Lapis)
* **Anti-Placebo & Gembok Hardware:** Hanya memakai jalur kernel terverifikasi; fitur yang tidak didukung otomatis dikunci.
* **Full Auto-Restore + Verifier:** Seluruh setelan kernel, CPU, dan jaringan pulih 100% dan dicek otomatis saat OFF atau layar mati (dikawal wakelock `xin_restore`).
* **Emergency Safe Flag:** Buat folder/file kosong `/sdcard/XINLAev/SAFE` untuk mematikan semua boost seketika dalam kondisi darurat.
* **Boot Crash Guard (~0% Bootloop):** 0% edit `/system` & otomatis reset ke Manual OFF bila boot terputus di bawah 15 detik.
* **Transition-Only:** Daemon watcher tunggal hanya menulis saat status berubah (nol write spam).
* **Display & Network Safe:** Tidak mengubah refresh rate layar, kecerahan OLED, atau DNS sistem.

### 4. Ada Fitur Terkunci atau Menemukan Bug?
Tekan **Kumpulkan 2 Log** di tab Home (atau buka **Sistem → Hardware → Ekspor Log**) — 100% read-only & aman — lalu kirim kedua file di folder `Download/` ke [Grup Diskusi](https://t.me/vlbinchat67).
