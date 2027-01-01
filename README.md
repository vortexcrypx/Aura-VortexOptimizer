<div align="center">

<img src="assets/logo.png" alt="Aura VortexOpti Logo" width="108" />

# Aura VortexOpti

**Automatic, hardware-tuned `settings.ini` optimizer for Aura Launcher.**  
Built for **NVIDIA GeForce** & **AMD Radeon** — smooth UI, zero telemetry, one-click backups, and built-in auto-updates.

<br />

[![Latest Release](https://img.shields.io/github/v/release/vortexcrypx/Aura-VortexOptimizer?style=for-the-badge&color=22f07a&labelColor=080f0b&label=Release)](https://github.com/vortexcrypx/Aura-VortexOptimizer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/vortexcrypx/Aura-VortexOptimizer/total?style=for-the-badge&color=16c462&labelColor=080f0b&label=Downloads)](https://github.com/vortexcrypx/Aura-VortexOptimizer/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-16c462?style=for-the-badge&labelColor=080f0b)](#download--install)
[![GPUs](https://img.shields.io/badge/NVIDIA%20%26%20AMD-Supported-ff3b47?style=for-the-badge&labelColor=080f0b)](#supported-gpus--presets)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero-22f07a?style=for-the-badge&labelColor=080f0b)](PRIVACY.md)
[![Support](https://img.shields.io/badge/Support-VortexOpti-ff4d5a?style=for-the-badge&labelColor=080f0b&logo=heart&logoColor=white)](https://vort3x.pages.dev/support/)

<br />

[**⬇ Download Setup.exe**](https://github.com/vortexcrypx/Aura-VortexOptimizer/releases/latest) &nbsp;·&nbsp; [**Preview**](#-app-preview) &nbsp;·&nbsp; [**Supported GPUs**](#-supported-gpus--presets) &nbsp;·&nbsp; [**How It Scales**](#-smart-hardware-scaling) &nbsp;·&nbsp; [**Privacy**](#-privacy--safety) &nbsp;·&nbsp; [**FAQ**](#-faq) &nbsp;·&nbsp; [**❤ Support**](https://vort3x.pages.dev/support/)

</div>

---

## ✨ App Preview

<div align="center">

### Dynamic Brand Themes — NVIDIA Green & AMD Radeon Red

| NVIDIA GeForce Theme | AMD Radeon Theme |
| :---: | :---: |
| <img src="screenshots/nvidia-green.png" alt="Aura VortexOpti NVIDIA Green Theme" width="420" /> | <img src="screenshots/amd-red.png" alt="Aura VortexOpti AMD Red Theme" width="420" /> |
| *Auto-enabled for GTX & RTX GPUs* | *Auto-enabled for AMD Radeon RX GPUs* |

### Guided Setup, Auto-Detect & One-Click Restore

| 1. Select AURA Folder | 2. Confirm Detected Hardware | 3. Applied State & Backup |
| :---: | :---: | :---: |
| <img src="screenshots/nvidia-step1.png" alt="Select AURA Folder" width="275" /> | <img src="screenshots/amd-detect.png" alt="Hardware Auto-Detect Modal" width="275" /> | <img src="screenshots/amd-applied.png" alt="Already Applied State" width="275" /> |
| *Browse, paste, or drag & drop* | *Ask before auto-filling menus* | *Ticked confirmation + Restore Original* |

</div>

---

## ⚡ Key Features

| Feature | Details |
| :--- | :--- |
| **Smart Folder Detection** | Browse, paste, or drag & drop your `AURA` main folder to automatically find `data/<USERID>/settings.ini` (supports multiple UserID folders). |
| **Auto Hardware Detection** | Reads your **GPU, real VRAM, CPU, and RAM** locally and asks confirmation before auto-filling menus. |
| **3 Graphics Modes per GPU** | Switch anytime between **`1 ) Performance`** *(Frame Gen OFF — max FPS & lowest latency)*, **`2 ) Quality`** *(Frame Gen `2x` ON — sharper visuals)*, and **`3 ) Experimental Ultra Performance`** *(`EXP` — aggressive FPS tweaks without lowering resolution)*. |
| **Dynamic Brand UI** | Automatically switches between **NVIDIA Green** and **AMD Radeon Red** accents based on your GPU. |
| **Monitor-Matched Resolution** | Computes clean aspect-matched resolutions (`720p` / `950p` / `1080p` / `1440p` / native) that never exceed your display. |
| **Smart Diff Detection** | Automatically reads your current `settings.ini`, displays a live `Current:` summary, checks all 3 presets at once, highlights **`✓ Applied`**, and auto-selects the matching mode. |
| **Launcher Safety Check** | Detects if `Aura Launcher.exe` is running, asks confirmation to close & restart it cleanly, and provides a one-click **`Open Launcher`** button. |
| **Backup & Restore** | Automatically saves `settings.ini.vortexopti.bak` before first edit — revert to original settings in one click. |
| **Built-in Auto-Updater** | Checks GitHub Releases automatically on startup and updates `Setup.exe` seamlessly in-place. Click the **`v1.0.0`** badge to check manually anytime. |

---

## 🎮 Supported GPUs & Presets

Every GPU series includes both **`Performance`** *(Frame Gen OFF)* and **`Quality`** *(Frame Gen `2x` ON)* modes. Representative examples shown below (adjusted automatically to your exact **VRAM, CPU, RAM, and Monitor**):

### NVIDIA GeForce *(Green Theme)*

| GPU Series | Sample VRAM | `1 ) Performance` *(Max FPS / Low Latency)* | `2 ) Quality` *(Balanced Visuals + FG)* | Ray Tracing / Reflections |
| :--- | :---: | :--- | :--- | :--- |
| **GTX 10x** *(Normal/TI/Super)* | 4 GB | `720p, FSR Performance, Frame Gen OFF` | `720p, XeSS Performance, XeSS 2x` | Locked safe (`low` / `off`) |
| **GTX 16x** *(Normal/TI/Super)* | 4 GB | `720p, FSR Performance, Frame Gen OFF` | `720p, XeSS Performance, XeSS 2x` | Locked safe (`low` / `off`) |
| **GTX 16x** *(Normal/TI/Super)* | 6 GB | `950p, FSR Performance, Frame Gen OFF` | `950p, XeSS Balanced, XeSS 2x` | Locked safe (`low` / `off`) |
| **RTX 20x** *(Normal/TI/Super)* | 6 GB | `950p, FSR Performance, Frame Gen OFF` | `1080p, DLSS Balanced, XeSS 2x` | `low` RT · `medium` lighting |
| **RTX 30x** *(Normal/TI/Super)* | 8 GB | `1080p, DLSS Performance, Frame Gen OFF` | `1440p, DLSS Balanced, XeSS 2x` | `medium` RT · SSR `on` (`512×256`) |
| **RTX 40x** *(Normal/TI/Super)* | 16 GB | `1080p, DLSS Balanced, Frame Gen OFF` | `1440p, DLSS Quality, DLSS 2x` | `medium` RT · `high` GI · SSR `1024×512` |
| **RTX 50x** *(Normal/TI/Super)* | 32 GB | `1440p, DLSS Balanced, Frame Gen OFF` | `1440p+ / Native, DLSS Quality, DLSS 2x` | `high` RT · `high` GI · Ray Recon `on` |

### AMD Radeon *(Crimson Red Theme)*

| GPU Series | Sample VRAM | `1 ) Performance` *(Max FPS / Low Latency)* | `2 ) Quality` *(Balanced Visuals + FG)* | Ray Tracing / Reflections |
| :--- | :---: | :--- | :--- | :--- |
| **RX 500 / Vega** | 4 GB | `720p, FSR Performance, Frame Gen OFF` | `720p, FSR Performance, FSR 2x` | Locked safe (`low` / `off`) |
| **RX 5000 Series** | 8 GB | `720p, FSR Performance, Frame Gen OFF` | `950p, FSR Balanced, FSR 2x` | Locked safe (`low` / `off`) |
| **RX 6000 Series** | 8 GB | `950p, FSR Performance, Frame Gen OFF` | `1080p, FSR Balanced, FSR 2x` | `low` RT · `medium` lighting · SSR `on` |
| **RX 7000 Series** | 16 GB | `1080p, FSR Balanced, Frame Gen OFF` | `1440p, FSR Quality, FSR 2x` | `medium` RT · `high` water/trees · SSR `on` |
| **RX 9000 Series** | 16 GB | `1440p, FSR Balanced, Frame Gen OFF` | `1440p+ / Native, FSR Quality, FSR 2x` | `high` RT · `high` GI · SSR `1024×512` |

> **Hybrid laptops** (e.g. AMD Ryzen CPU + NVIDIA GTX/RTX GPU) are detected correctly as **NVIDIA** and keep the Green theme.  
> **Note:** AMD presets automatically disable NVIDIA-only features (`reflex = default`, `ray_reconstruction = off`).

---

## 🧠 Smart Hardware Scaling

Beyond your GPU series, Aura VortexOpti fine-tunes settings using your **VRAM, CPU, and RAM**:

| Factor | Options | What It Tunes |
| :--- | :--- | :--- |
| **VRAM** | `4 GB` · `6 GB` · `8 GB` · `16 GB` · `32 GB` | Texture quality, texture mip level (`texture_detail`), ped/vehicle limits, texture upgrades/frame (`20 → 64`), HD vehicle count (`1 → 6`), reflection resolution, and resolution safety caps to prevent VRAM stutter. |
| **CPU** | `Intel-5` · `Intel-7+` · `Ryzen 4/5` · `Ryzen 7+` | Higher-core CPUs (`Intel-7+` / `Ryzen 7+`) unlock `+15%` crowd & traffic density, `+10%` draw scale, longer object detail distance, and improved imposter quality. |
| **RAM** | `8 GB` · `16 GB` · `16+ GB` | `8 GB` lowers streaming rate (`12/frame`), caps HD vehicles to `1`, and keeps density light to avoid hitching. `16+ GB` boosts streaming headroom for smoother traversal. |

---

## 📥 Download & Install

1. Go to [**Latest Release**](https://github.com/vortexcrypx/Aura-VortexOptimizer/releases/latest).
2. Download **`Aura-VortexOpti-v1.2.1-Setup.exe`** *(Windows 10 / 11, 64-bit)*.
3. Run the installer, review the License, Terms & Privacy Policy, and finish setup.
4. Launch **Aura VortexOpti**, pick your **`AURA`** folder, confirm your hardware, choose **`Performance`**, **`Quality`**, or **`Experimental Ultra Performance`**, and click **`Apply Optimization`**. *(Automatically sets optimal `card_budget` & `stream_budget` too!)*

> **Auto-Updates:** Future updates install automatically when prompted inside the app — your saved folder and original `settings.ini` backup are always preserved.

---

## 🔒 Privacy & Safety

- **Zero Telemetry** — No accounts, no tracking, no analytics, no ads, no cloud uploads.
- **100% Local Detection** — Hardware specs are read locally and never sent anywhere.
- **Safe Editing** — Only touches `<AURA>\data\<USERID>\settings.ini` after creating a one-time backup (`settings.ini.vortexopti.bak`).
- **Verify Authenticity** — Every release includes a **SHA-256 checksum** so you can verify your download.

Read the full policies: [**License (All Rights Reserved)**](LICENSE) · [**Terms & Conditions**](TERMS.md) · [**Privacy Policy**](PRIVACY.md) · [**Changelog**](CHANGELOG.md)

---

## ❓ FAQ

<details>
<summary><b>Why does Windows say "Windows protected your PC"?</b></summary>
<br>
Aura VortexOpti is a free, unsigned indie release. Click <b>More info → Run anyway</b>, or verify the file's SHA-256 hash against the value posted on the GitHub Release page.
</details>

<details>
<summary><b>Can I restore my original settings.ini?</b></summary>
<br>
Yes — click <b>Restore Original</b> inside the app anytime to restore your saved <code>settings.ini.vortexopti.bak</code> backup.
</details>

<details>
<summary><b>Do I need to close Aura Launcher before applying?</b></summary>
<br>
If <code>Aura Launcher.exe</code> is open, VortexOpti warns you first and can automatically close and restart it after applying (unless the launcher runs as Administrator, in which case close it manually first).
</details>

<details>
<summary><b>Will my Performance/Quality choice differ on 1080p vs 1440p monitors?</b></summary>
<br>
Yes — resolutions automatically adapt to your monitor's aspect ratio and never exceed your native screen resolution.
</details>

<details>
<summary><b>Found a bug or want to tune a GPU preset?</b></summary>
<br>
Open a report using the <a href="https://github.com/vortexcrypx/Aura-VortexOptimizer/issues/new/choose">Bug Report Template</a> and include your GPU, VRAM, CPU, RAM, and monitor resolution.
</details>

---

## ❤ Support

If **Aura VortexOpti** helped improve your frames and smoothness, you can support future updates here:

<div align="center">

[![Support VortexOpti](https://img.shields.io/badge/Support%20VortexOpti-vort3x.pages.dev-22f07a?style=for-the-badge&labelColor=080f0b&logo=heart&logoColor=white)](https://vort3x.pages.dev/support/)

<br />

<sub>Aura VortexOpti is an independent community tool not affiliated with Aura, NVIDIA, AMD, or Intel.<br>Copyright © 2026 VortexOpti. All rights reserved.</sub>

</div>
