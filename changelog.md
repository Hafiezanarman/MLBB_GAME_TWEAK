# Changelog

## v1.0.2 (2026-12-09) - WebUI Readability Fix
**Author:** CJ7xGAMING

### Fixed
- WebUI readability: text contrast increased for AMOLED Liquid Glass theme (labels, descriptions, status, info rows, nav, logs).
- Font sizes increased for small UI elements (stat labels/footers, toggle descriptions/status, monitor values, nav labels, toast, log box).
- Improved spacing/line-height and mobile layout so feature text is easier to read.
- Clearer backend-unavailable message when WebUI exec bridge is not available.

### Notes
- No fake/unsafe optimization changes. Core tuning logic unchanged.

## v1.0.1 (2026-12-09) - Initial Release
**Author:** CJ7xGAMING

### Added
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
