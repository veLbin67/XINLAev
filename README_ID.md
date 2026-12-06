<img width="2560" height="1428" alt="18668" src="https://github.com/user-attachments/assets/36f03c07-657c-4d13-8f23-06eecfcda665" />


🌐 **Language:** [🇬🇧 English](README.md) • [🇮🇩 Bahasa Indonesia](README_ID.md) • 📥 **[Download Releases](https://github.com/veLbin67/XINLAev/releases)**

# XINLAev — All-in-One Android Performance & Input Engine Module

![Latest Release](https://img.shields.io/github/v/release/veLbin67/XINLAev?label=Latest%20Release&style=flat-square)
![Platform](https://img.shields.io/badge/Android-11--17%20(arm64--v8a)-3DDC84?style=flat-square)
![Root](https://img.shields.io/badge/Root-KernelSU%20%7C%20Magisk%20%7C%20APatch-blue?style=flat-square) [![Donate](https://img.shields.io/badge/Donate-Tako.id-ff5e5b?style=flat-square&logo=ko-fi&logoColor=white)](https://tako.id/Aivel/gift)


**Runtime-Only Per-App Tuning • Zero-Placebo Hardware Lock • Full Auto-Restore**  
Developed by **veL** ([Telegram](https://t.me/vlbin67) • [Discussion Group](https://t.me/vlbinchat67))

**Compatibility:** Android 11–17 (SDK 30+) • `arm64-v8a` • KernelSU / Magisk / APatch • Kernel 4.9 – 6.6+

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

Semua project MRVL di sini dibuat sebagai proyek hobi pribadi. Jika terasa bermanfaat, silakan dukung lewat donasi atau bantu tingkatkan stabilitas dengan mengirim log dan laporan bug. Dilarang keras menyalin mentah, menjiplak, atau mirror/re-upload tanpa mencantumkan sumber rilis asli.
