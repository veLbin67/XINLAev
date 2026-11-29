# Changelog

## [v1.0.2] — 2026-11-25
> **Note:** Initial public All-in-One release (including minor bug hotfixes).

### 🇬🇧 English
#### General & Architecture
* **All-in-One Package:** Unites four engines (TSAB, GSAB, NSAB, FSAB) into a single lightweight module.
* **Hardware-Adaptive:** Automatically adapts to device specifications to avoid placebos and bugs.
* **No MacroDroid Toggle Support.**
* **Independent Master Switches:** Each engine can be toggled off separately with 0% background process overhead.
* **Instant Execution:** Settings apply rapidly in the background without relying on the root manager's Action button.
* **6-Layer Module Security** & **3 Operation Modes** (`Auto` / `Always On` / `Manual`).
* **Configuration Export, Import & Restore** plus **Module Reset Settings** with 5 selective options.
* **Full Auto-Restore Verifier & Dry-Run Preview:** Automatically verifies zero leftover settings (PowerHAL, Game Mode, network) when OFF, plus Dry-Run to preview parameters before applying.
* **Full App Detection:** Detects all installed applications instead of relying on limited presets.

#### 01 / Touch Sampling Engine (ex-TSAB v2.1)
* **3 Main Presets:** Dual Boost (High-Hz + VIP touch queue), Tier 1 Only, and Tier 2 Only.
* **Extreme Mode:** Faster touch response by locking threads to performance cores.
* **Edge Rejection:** Accidental edge-touch prevention filter.
* **Thermal Guard:** Steps down at `≥47°C` and recovers at `≤44°C`.

#### 02 / Gyroscope Sensors Engine (ex-GSAB v4.1)
* **5 Speed Presets:** Low (25%), Med (50%), High (75%), Max (Recommended), and Adaptive (auto-steps down at `≥47°C`).
* **Target & Priority Boost:** Sensor focus selection (All Motion vs Gyroscope Only) plus high priority for jitter-free aiming.
* **Watchdog Self-Heal & Thermal Guard:** Automatic sensor service recovery if interrupted, plus optional thermal protection (`≥47°C` / `≤44°C`).

#### 03 / Network Stability Engine (NSAB)
* **3 Network Presets:** Balanced (power-saving), Esports (Recommended: Wi-Fi Low-Latency + game packet priority), and Overdrive.
* **Separate Wi-Fi & Cellular Profiles:** Distinct settings for Wi-Fi and 4G/5G, plus Cellular Quick Recovery and background data restriction.
* **Thermal Guard & DNS Check:** Automatic load step-down when hot (`47°C`/`44°C`) along with DNS latency monitoring.

#### 04 / Frame Stability Engine (FSAB)
* **4 Stability Presets:** Low (20%), Med (35% — Recommended), High (50%), and Adaptive (auto-softens at `≥47°C`).
* **CPU/GPU Freq Floor & Anti-Stutter:** Maintains minimum processor clock floors to prevent sudden FPS drops.
* **Isolation & Render Thread Pinning:** Isolates background apps to efficiency cores and pins game threads to prime cores.
* **Auto Thread Re-Scan & VM Anti-Stutter:** Automatically detects newly spawned render threads in heavy games alongside memory/RAM anti-stutter tuning.
* **Storage I/O, PowerHAL & Game Mode:** Faster game asset loading plus Android Game Mode support (automatically disengages on Low preset).

#### Per-App Control (Profiles Tab)
* **App Profiles:** Set custom engine presets per app, including a *"Disable for this app"* (OFF) option.
* **Profile Extras:** Includes Quick Templates, BG Audio Keep-Alive, app filters, and active add-on indicators.

#### Real-World Lab (Stock vs Boost)
* **4 Lab Test Pads:** Direct tests for Touch Pad, Gyro (Real Hz & Waveform Scope), Network Ping, and Frame Render Stress.
* **Stock vs Boost Comparison Mode:** Measure factory baseline (Stock) first and compare directly against Boost across all four test pads.
* **History & Auto Verdict:** Saves the last 20 test sessions complete with Stock vs Boost comparisons and temperature deltas.

#### WebUI Appearance & Settings
* **Matte Concrete UI:** Lightweight matte interface (Dark & Light Mode) with 5 accent color options (Mono, Sage, Olive, Crimson, Steel).
* **Full English & Indonesian Support.**
* **Live Telemetry & Multi-Step Back Navigation:** Real-time CPU/GPU/RAM usage monitor on Home, plus layered back-gesture navigation (`dialog` → `sheet` → `subpage` → `tab history`).
* **Dashboard & Utilities:** Features live Hz/% info per engine, Device Spec Sheet, Backup/Restore, selective Reset, and Activity Logs.

---

### 🇮🇩 Bahasa Indonesia
#### Umum & Arsitektur
* **Paket All-in-One:** Menyatukan empat engine (TSAB, GSAB, NSAB, FSAB) dalam satu modul.
* **Adaptif Hardware:** Modul menyesuaikan dengan spesifikasi perangkat untuk menghindari placebo dan bug.
* **Tidak Mendukung MacroDroid Toggle.**
* **Saklar Master Mandiri:** Setiap engine bisa dimatikan terpisah dengan 0% beban proses di latar belakang.
* **Eksekusi Instan:** Pengaturan berjalan cepat di latar belakang tanpa tombol Action bawaan root manager.
* **6 Lapis Keamanan Modul** & **3 Mode Operasi** (`Auto` / `Always On` / `Manual`).
* **Export, Import & Restore Konfigurasi** serta **Pengaturan Reset Modul** dengan 5 pilihan selektif.
* **Full Auto-Restore Verifier & Dry-Run Preview:** Verifikasi otomatis tanpa sisa pengaturan (PowerHAL, Game Mode, jaringan) saat OFF, serta fitur Dry-Run untuk mengintip parameter sebelum diterapkan.
* **Deteksi Aplikasi Penuh:** Mendeteksi semua aplikasi yang terpasang, tidak lagi menggunakan preset terbatas.

#### 01 / Touch Sampling Engine (eks TSAB v2.1)
* **3 Preset Utama:** Dual Boost (High-Hz + antrean sentuh VIP), Tier 1 Only, dan Tier 2 Only.
* **Extreme Mode:** Respons sentuhan lebih instan dengan penguncian ke core kencang.
* **Edge Rejection:** Filter anti-kepencet tepi layar.
* **Thermal Guard:** Turun di `≥47°C` (pulih `≤44°C`).

#### 02 / Gyroscope Sensors Engine (eks GSAB v4.1)
* **5 Preset Kecepatan:** Low (25%), Med (50%), High (75%), Max (Rekomendasi), dan Adaptive (otomatis turun saat `≥47°C`).
* **Target & Priority Boost:** Pilihan fokus sensor (All Motion vs Gyroscope Only) serta prioritas tinggi agar aim bebas jitter.
* **Watchdog Self-Heal & Thermal Guard:** Pemulihan otomatis layanan sensor bila berhenti mendadak, serta pengaman suhu opsional (turun di `≥47°C`, pulih `≤44°C`).

#### 03 / Network Stability Engine (NSAB)
* **3 Preset Jaringan:** Balanced (hemat daya), Esports (Rekomendasi: Wi-Fi Low-Latency + prioritas game), dan Overdrive.
* **Profil Wi-Fi & Seluler Terpisah:** Pengaturan berbeda untuk Wi-Fi dan 4G/5G, ditambah Cellular Quick Recovery & pembatas data latar.
* **Thermal Guard & Cek DNS:** Penurunan beban otomatis saat panas (`47°C`/`44°C`) serta pemantau latensi DNS.

#### 04 / Frame Stability Engine (FSAB)
* **4 Preset Stabilitas:** Low (20%), Med (35% — Rekomendasi), High (50%), dan Adaptif (otomatis melunak di `≥47°C`).
* **CPU/GPU Freq Floor & Anti-Stutter:** Menjaga batas bawah frekuensi prosesor agar FPS tidak mudah drop mendadak.
* **Isolasi & Render Thread Pinning:** Memisahkan aplikasi latar ke core hemat daya dan mengunci thread game ke core utama.
* **Auto Re-Scan Thread & VM Anti-Stutter:** Otomatis mendeteksi thread render baru di game berat disertai optimasi memori/RAM anti-stutter.
* **Storage I/O, PowerHAL & Game Mode:** Percepatan loading aset game serta dukungan Android Game Mode (otomatis lepas di preset Low).

#### Kontrol Per-Aplikasi (Tab Profil)
* **Profil Aplikasi:** Atur preset khusus tiap engine per aplikasi, termasuk opsi *"Matikan di aplikasi ini"* (OFF).
* **Fitur Pelengkap Profil:** Tersedia Template Cepat, BG Audio Keep-Alive, filter aplikasi, dan indikator add-on aktif.

#### Lab Uji Nyata (Stock vs Boost)
* **4 Test Lab Uji:** Tes langsung Touch Pad, Gyro (Real Hz & Osiloskop), Network Ping, dan Render Stress Frame.
* **Mode Pembanding Stock vs Boost:** Ukur kondisi pabrik (Stock) terlebih dahulu lalu bandingkan langsung dengan kondisi Boost di keempat papan uji.
* **Riwayat & Kesimpulan Otomatis:** Menyimpan 20 sesi uji terakhir lengkap dengan perbandingan Stock vs Boost dan delta suhu.

#### Tampilan WebUI & Pengaturan
* **Matte Concrete UI:** Tampilan doff ringan (Mode Gelap & Terang) dengan 5 pilihan warna aksen (Mono, Sage, Olive, Crimson, Steel).
* **Mendukung Penuh Bahasa Inggris dan Indonesia.**
* **Live Telemetry & Navigasi Back Bertingkat:** Pantauan langsung beban CPU/GPU/RAM di Home, plus navigasi tombol/gesture Back bertingkat (`dialog` → `sheet` → `subpage` → `riwayat tab`).
* **Dashboard & Utilitas:** Dilengkapi info real Hz/% tiap engine, Lembar Spesifikasi HP, Backup/Restore, Reset selektif, dan Log Aktivitas.
