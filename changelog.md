# Changelog

## v1.0.0 (2026-12-09) - Initial Release
**Author:** CJ7xGAMING

### Added
- Complete Magisk/KSU/APatch module structure (`mlbb_game_tweak`).
- Premium Liquid Glass WebUI (AMOLED black + crimson red + titanium silver).
- Real device telemetry dashboard (CPU/GPU/RAM/temp/refresh/freq) with N/A fallback.
- Live monitor charts (canvas, no external deps).
- Game detection engine for `com.mobile.legends` and `com.mobilelegends.mi`.
- CPU optimization engine with governor detection, safe min-freq nudging, boost/uclamp hints (supported nodes only), backup/restore.
- GPU optimization engine for Adreno/Mali/devfreq nodes (supported nodes only), backup/restore.
- RAM optimization (safe VM tweaks only; no app killing).
- Touch responsiveness hints (supported nodes only).
- Network optimization (safe reversible sysctl tweaks; no DNS/security changes).
- Thermal guard (monitoring + auto-restore on hot; never disables thermal protection).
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
