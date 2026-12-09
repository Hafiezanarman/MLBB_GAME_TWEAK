# MLBB GAME TWEAK

**Premium Liquid Glass performance optimization engine for Mobile Legends: Bang Bang (Magisk / KernelSU / APatch)**

> Author: **CJ7xGAMING**  
> Version: **v1.0.4**  
> Module ID: `mlbb_game_tweak`  
> Target: `com.mobile.legends` / `com.mobilelegends.mi`  
> Platform: Android 12–17 (ARM64)

---

## Overview

MLBB GAME TWEAK is a safe, real-telemetry Magisk module designed to improve gameplay consistency for Mobile Legends: Bang Bang. It focuses on **measurable, reversible tuning** (frame pacing stability, responsiveness, background overhead, and thermal safety) instead of placebo tweaks.

The module includes a **premium Liquid Glass WebUI** (AMOLED black + crimson red + titanium silver) with real backend integration.

## Key Features

- **Game detection engine** for MLBB packages (foreground/background detection)
- **CPU optimization** (governor/freq policy tuning, safe boost hints, uclamp hints when supported)
- **GPU optimization** (Adreno/Mali/devfreq governor tuning where supported)
- **RAM/background optimization** (safe VM tweaks only; never kills apps/services)
- **Touch responsiveness hints** (only supported input/boost nodes)
- **Network tuning** (safe, reversible sysctl tuning; no DNS/security changes)
- **Thermal guard** (monitors temps; auto-restores tuning on overheat; never disables thermal protection)
- **Real-time telemetry** (CPU/GPU/RAM/temp/refresh/freq) with N/A for unavailable nodes
- **Manual control** (Start / Stop / Restore / Apply)
- **Automatic backup & restore** of every modified node
- **Local WebUI server** (token-protected, localhost only) + KernelSU WebUI API fallback

## Safety Principles (No Fake Tweaks)

This module **does NOT**:
- disable thermal protection/throttling
- modify MLBB game assets or bypass game restrictions
- fake FPS/benchmark numbers
- force unsupported kernel nodes
- permanently lock max CPU/GPU frequency
- kill essential Android services
- change DNS or disable network security

Every tweak is:
- capability-detected first
- backed up before write
- skipped when unsupported
- restored on stop / game exit / thermal hot / uninstall

## Module Structure

```text
mlbb_game_tweak/
├── META-INF/com/google/android/
│   ├── update-binary
│   └── updater-script
├── module.prop
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── action.sh
├── config/
│   ├── default.conf
│   └── user.conf
├── scripts/
│   ├── const.sh
│   ├── logger.sh
│   ├── util.sh
│   ├── api.sh
│   ├── game_detect.sh
│   ├── cpu_tweak.sh
│   ├── gpu_tweak.sh
│   ├── ram_tweak.sh
│   ├── touch_tweak.sh
│   ├── network_tweak.sh
│   ├── thermal_guard.sh
│   ├── telemetry.sh
│   ├── restore.sh
│   ├── daemon.sh
│   └── webui_server.sh
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── httpd.conf
│   ├── assets/
│   └── cgi-bin/
│       └── api.sh
└── logs/
```

## Installation

1. Download the `mlbb_game_tweak-v1.0.4.zip`.
2. Flash in **Magisk / KernelSU / APatch**.
3. Reboot (recommended).
4. Open the module **Action** button to launch the WebUI (or use KernelSU WebUI if available).
5. Enable the desired toggles and press **START TWEAK** / **APPLY**.

> The module is **manual-control by default** (no auto-start optimization on boot). You can enable "Auto-Apply on MLBB" in the WebUI.

## WebUI

The WebUI provides:
- Dashboard (game status, CPU/GPU/RAM/temp/refresh/freq, thermal state)
- Performance toggles (CPU/GPU/RAM/Touch/Network/Thermal/FPS monitor/Auto-apply)
- Live monitor charts (real sampled telemetry)
- Game settings (packages, modes)
- System info + logs + history

**Backend**: local busybox `httpd` CGI on `127.0.0.1` with a random session token (opened via module action).  
The WebUI also supports KernelSU `ksu.exec` bridge when running inside KernelSU WebUI.

## How It Works

- `service.sh` starts a lightweight daemon after boot.
- Daemon detects MLBB foreground state and (if enabled) applies safe optimizations.
- All original values are backed up under `/data/adb/mlbb_game_tweak/backup/`.
- When MLBB closes, temperature becomes unsafe, user presses Stop/Restore, or module is uninstalled: original values are restored.

## Logs & Runtime

- Runtime: `/data/adb/mlbb_game_tweak/`
- Logs: `/data/adb/mlbb_game_tweak/logs/module.log`
- History: `/data/adb/mlbb_game_tweak/logs/history.log`
- Backups: `/data/adb/mlbb_game_tweak/backup/`

## Compatibility Notes

- Designed for Android 12–17, ARM64.
- Supports Magisk / KernelSU / APatch.
- Actual tunables depend on device kernel/vendor nodes. Unsupported items are skipped safely.
- GPU usage/frequency nodes vary by vendor (Adreno/Mali); the UI shows `N/A` when not exposed.

## Uninstall

Uninstall from Magisk/KSU/APatch. The `uninstall.sh` script:
- stops daemon/server
- restores backed-up original values
- removes runtime files

## Disclaimer

Use at your own risk. This module applies conservative, reversible system tuning, but device kernels/ROMs differ. The author is not responsible for any damage or instability. Always keep a way to disable modules (Magisk safe mode / module removal).

## Credits

- **CJ7xGAMING** — concept, design, and development

## License

MIT (see `LICENSE`).
