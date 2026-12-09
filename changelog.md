# Changelog

## v1.0.1 (2026-12-09) - WebUI Readability Fix
**Author:** CJ7xGAMING

### Fixed
- WebUI readability: increased text contrast for labels/descriptions/status/info rows/nav/log on AMOLED liquid-glass theme.
- Increased font sizes for small UI elements (stats, toggle descriptions, monitor KV, info rows, nav labels, toast, logs).
- Improved spacing/line-height and mobile layout (info rows stack on small screens, clearer button/nav text).
- Clearer backend/toast messages when WebUI exec bridge is unavailable.

### Included (base module)
- Complete Magisk/KSU/APatch module structure (`mlbb_game_tweak`).
- Premium Liquid Glass WebUI (AMOLED black + crimson red + titanium silver).
- Real device telemetry dashboard (CPU/GPU/RAM/temp/refresh/freq) with N/A fallback.
- Live monitor charts (canvas, no external deps).
- Game detection engine for `com.mobile.legends` and `com.mobilelegends.mi`.
- CPU/GPU/RAM/touch/network/thermal optimization engines (safe, supported-node-only, backup/restore).
- Manual controls: Start / Stop / Restore / Apply.
- Auto-apply on MLBB foreground (optional, user-controlled).
- Token-protected local WebUI server (127.0.0.1, busybox httpd CGI).
- KernelSU WebUI exec bridge support.
- Logging, history, and error feedback.
- Safe uninstall with full restore and runtime cleanup.

### Safety
- No game asset modification.
- No fake FPS claims.
- No thermal protection disabling.
- No unsupported forced writes.
