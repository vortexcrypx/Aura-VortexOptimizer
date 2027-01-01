# Changelog

All notable releases of **Aura VortexOpti** will be documented here.

## [v1.2.1] — 2027-01-01

### Fixed
- **Auto-Updater Config Lookup in Packaged Builds** — Fixed an issue where `electron-builder` stripped `build.publish` from packaged `package.json`, preventing `v1.0.0–v1.2.0` from seeing new releases automatically. The updater now reads `resources/app-update.yml` directly (with official repo fallback).
  - *Note:* Existing `v1.0.0` / `v1.2.0` users should install `v1.2.1` manually once; all future updates will auto-prompt and install inside the app.

## [v1.2.0] — 2027-01-01

### Added
- **Smart Video Memory Limit (`card_budget`) & Streaming Budget (`stream_budget`)**
  - Automatically tunes both values according to your **VRAM, RAM, and selected graphics mode** (`Performance`, `Quality`, or `Experimental Ultra Performance`):
    - **4 GB VRAM:** `3584 MB` limit · `1500 MB` (`Perf`) / `1800 MB` (`Quality`) / `1200 MB` (`Ultra`)
    - **6 GB VRAM:** `5632 MB` limit · `2200 MB` (`Perf`) / `2600 MB` (`Quality`) / `1800 MB` (`Ultra`)
    - **8 GB VRAM:** `7680 MB` limit · `3000 MB` (`Perf`) / `3600 MB` (`Quality`) / `2400 MB` (`Ultra`)
    - **16 GB VRAM:** `15360 MB` limit · `6000 MB` (`Perf`) / `7500 MB` (`Quality`) / `4500 MB` (`Ultra`)
    - **32 GB VRAM:** `30720 MB` limit · `10000 MB` (`Perf`) / `12000 MB` (`Quality`) / `8000 MB` (`Ultra`)
    - **8 GB RAM safety cap:** Limits `stream_budget` to `1800 MB` max to prevent system RAM / pagefile hitching.
  - Safely updates `data/<USERID>/menu_style.ini` (`card_budget`, `stream_budget`) and `options.ini` (`stream_budget`) while **preserving all comments and unrelated settings**.
  - Automatically saves one-time `.vortexopti.bak` backups for both files and restores them cleanly with **Restore Original**.
  - Displays live **`VRAM ... MB · Stream ... MB`** preview pill inside the app and confirmation modals.

## [v1.1.0] — 2026-12-31

### Added
- **3rd Preset — `Experimental Ultra Performance` (`EXP`)** — Designed to maximize FPS and 1% lows **without lowering resolution below your tier target (min 720p)**:
  - Disables heavy hidden effects (`pom_quality = off`, `tree_tessellation_enabled = off`, `heat_haze = off`, `water_reflection_ssr = off`, `ssro_sample_count = 1`)
  - Locks RT shadows, BVH, GI, volumetrics, water, mirror, particles, decals, fur, alpha transmission, and deepsurface to `low`/`off`
  - Sets ped/people textures to `low`, `crowd_density` & `traffic_density` to `15%`, `object_detail_distance` to `0.35`, `vehicle_hd_count = 1`, and gentle streaming (`texture_upgrades_a_frame = 12`)
  - Keeps Frame Generation **OFF** with `performance` upscaling for lowest latency
- **Auto-Fetch Current `settings.ini` & All-Mode Matching**
  - Automatically reads your current `settings.ini` when opening Step 2, changing hardware, or returning focus to the app window
  - Displays a live **`Current:`** summary chip inside the Optimization Preset header
  - Checks **all 3 presets** simultaneously, marks the matching card with **`✓ Applied`**, and **auto-selects** it right away (`Already Applied`)

## [v1.0.0] — 2026-12-30

### Initial Public Release
- **Smart AURA Folder Scanner** — Browse, paste, or drag & drop your main `AURA` directory to automatically locate `data/<USERID>/settings.ini`.
- **Automatic Hardware Detection** — Detects GPU, real VRAM, CPU, and RAM with a confirmation popup before auto-filling menus.
- **Dynamic Brand Themes** — Automatically switches between **NVIDIA Green** and **AMD Radeon Red**.
- **Full GPU Lineup**
  - NVIDIA: GTX 10x, GTX 16x, RTX 20x, RTX 30x, RTX 40x, RTX 50x
  - AMD: RX 500 / Vega, RX 5000, RX 6000, RX 7000, RX 9000
- **2 Graphics Presets per GPU**
  - `1 ) Performance` — Frame Gen OFF for lower latency and higher FPS.
  - `2 ) Quality` — Frame Gen ON with upscaler and stepped-up resolution/visuals.
- **Monitor-Aware Resolution Scaling** — Automatically matches aspect ratio and caps resolution to your display.
- **Safe Apply & Launcher Control** — Diff checks `settings.ini` (`Already Applied` vs `Apply Optimization`), detects if `Aura Launcher.exe` is running, and safely closes & restarts it after confirmation.
- **One-Click Backup & Restore** — Automatically saves `settings.ini.vortexopti.bak` before first edit.
- **Built-in Auto-Updater** — Seamless in-place updates for `Setup.exe` and update notifications for `Portable.exe`.
- **Support Button** — Quick access to [Support VortexOpti](https://vort3x.pages.dev/support/) directly from the title bar.
