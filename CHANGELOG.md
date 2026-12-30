# Changelog

All notable releases of **Aura VortexOpti** will be documented here.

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
