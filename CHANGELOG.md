# XINLAev Changelog

## v2.0 (Testing / Upcoming)
- Perombakan WebUI 2.5 — Kini Jauh Lebih Ringan, Enteng & Clean!
  - Tersedia 2 Style Home: Tengah, Ringkas (Card), & tombol `? Panduan` cepat
  - Telemetry Bar 4-kolom (`CPU | GPU Adreno/Mali | RAM | TEMP`) & sekat 5-Engine
  - Tab Modules, Profil & Sistem lebih rapi, plus tombol Deskripsi (Penuh/Ringkas)
  - Pilihan Gaya Bahasa Penjelasan (Teknis / Awam) & format dialog lebih jelas
  - Tab Profil: Scan Game, dukung Browser/Launcher, detail efek, & Custom Ping
  - Fitur Kumpulkan 2 Log sekali klik (Probe HW + Log) & Spek 18 Gate
  - Respon UI makin satset: anti-lag, bebas double-tap, & scroll app mulus
- Mode Operasi, Deteksi & Pengaman Baru:
  - Mode Operasi Per-Modul (atur Auto / Always On tiap engine secara terpisah)
  - Safety Guard khusus Always On (redam 45°C & Charging Eco saat ngecas idle)
  - Fix deteksi jendela floating / PiP agar langsung nyala dari standby tanpa jeda
- Engine Baru 05 — XinTreme! (Hazard Gate, Default OFF):
  - Fokus ke CPU & GPU Clock Lock, KGSL anti-sleep, AdrenoBoost, Bus/DDR/L3,
    WALT/Schedutil Overdrive, VM Low-Latency, & CPU DMA 0µs
  - 3 Pengaman: Thermal Cutoff (45°C/43°C), Charging Guard, & Safety Timer
- Audit & Upgrade 4 Engine Biner C:
  - TSAB v2.1 (driver MTK/Exynos, UClamp KEEP_ALL 0x18, restore LIFO)
  - GSAB v4.1 (fallback 4.9 cpuinfo_max_freq, Sensor Priority Boost, restore UClamp)
  - NSAB v1.1 (IFF_UP, 464XLAT, auto BBR v1-v3, IPv4+IPv6 DSCP 46, RPS/IRQ, qdisc)
  - FSAB v2.2+ (Frame Lab fix, KEEP_ALL 0x18, SchedTune 4.9, SchedLib, AdrenoBoost)
- Stabilitas & Kompatibilitas:
  - Thermal Guard seragam 45°C / 43°C + notifikasi status saat terpicu & pulih
  - Wakelock `xin_restore` saat screen-off & Boot Crash Guard pasca crash
  - Support Android 11–17, Kernel 6.6 (EEVDF), & auto-ignore Hybrid Mount
