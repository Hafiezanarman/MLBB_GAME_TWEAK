# Changelog

All notable changes to MLBB GAME TWEAK.

Format based on Keep a Changelog. Versioning follows the module `versionCode`.

## [v1.0.8] — 2026-12-09

`versionCode 108`.

### Changed
- **WebUI theme** switched from crimson red to a dark royal-purple palette:
  `#a855f7` accent, purple-tinted glass/ambient/surfaces, and matching
  particle and logo colours. Destructive actions (STOP) keep red for clarity.

### Added
- **Daemon status in the WebUI**: a live pill in the header shows
  `DAEMON ON` with a green dot while the monitor daemon runs (and
  `DAEMON OFF` when it is stopped), and the Monitor page's Live Readout lists
  `Monitor Daemon` as `Running 🟢` / `Stopped 🔴`.

### Fixed
- **GPU detection** in the WebUI now discovers devfreq GPUs whose node is
  named `*.mali` / `*.gpu` / `*3d0` (not only `*gpu*`), normalises Hz/kHz/MHz
  frequencies, and reads usage from Adreno `gpubusy`/`gpu_busy_percentage`,
  Mali `utilisation`, MediaTek GED `gpu_utilization`, and devfreq `load`.
- **Refresh-rate detection** now checks `fb0` single-value nodes, fb/DRM mode
  strings, SurfaceFlinger properties, and multiple `dumpsys display` /
  `dumpsys SurfaceFlinger` field formats (`fps=`, `mRefreshRate=`,
  `renderFrameRate=`, `vsyncRate=`, `60 Hz`) before giving up.
- **FPS detection** now backfills a missing `fpsmon` flag, trims the
  SurfaceFlinger layer name, tries several candidate layers, handles both
  `--latency` layouts, validates the result, and falls back to the MediaTek GED
  GPU FPS counter. Telemetry now reports which source produced the sample, so
  the WebUI no longer labels a GPU-counter reading as SurfaceFlinger. The WebUI
  also explains when sampling is disabled or the game is not running.

## [v1.0.7] — 2026-12-09

`versionCode 107`.

### Added
- Magisk / KernelSU / APatch update notifications. `module.prop` now points to
  the repository `update.json`, and `tools/gen_update.sh` regenerates the
  manifest for each release.
- Home hero banner (`webroot/assets/banner.png`) with a glass frame, gradient
  scrim and responsive crop.

### Changed
- Version and `versionCode` moved to the `vMAJOR.MINOR.PATCH` scheme
  (`v1.0.7` = `107`), replacing the old `10000`-style code so update
  notifications compare correctly.
- Version labels refreshed in the WebUI, installer banner and documentation.

### Fixed
- **Game detection** could report "Game not detected" while MLBB was running.
  Detection now discovers every installed MLBB package (`com.mobile.legends*`,
  `com.mobilelegends*`, regional `*mlbb*` builds), tries `pgrep -f`, `pgrep -x`
  and `pidof` (including the 15-character truncated `comm` name), then a
  single-pass `/proc/*/cmdline` scan with a `comm` fallback, a `ps` pass and a
  throttled `dumpsys` foreground check. A deep pass is the default, so it also
  works when the monitor loop is not running.
- The Game page now shows the real PID instead of the word `detected`, plus an
  Installed row, the detection source, and a **RE-CHECK GAME** button wired to
  a `detect` backend action.
- `/system/bin` is added to `PATH` in the shared library, so detection tools are
  reachable when the backend is started from `ksu.exec` or busybox CGI.

## [v1.0.0] — 2026-12-08

Initial release. `versionCode 10000`.

### Added

**Engines**
- CPU engine: per-policy governor detection, safe governor selection, minimum
  frequency floor, UCLAMP hint, vendor input boost.
- GPU engine: Adreno (KGSL) and Mali (devfreq) detection, governor selection,
  Adreno `min_pwrlevel` floor. No maximum-frequency locking.
- RAM engine: ZRAM-aware swappiness, writeback ratio tuning, one-shot clean
  page-cache drop. No app killing, no LMK rewrite.
- Touch engine: controller detection from `/proc/bus/input/devices`, vendor
  input-boost enabling.
- Network engine: BBR when available, socket buffers, TCP Fast Open,
  slow-start-after-idle. DNS and security untouched.
- Thermal guard: battery / CPU / GPU / max zone monitoring, relaxation of the
  module's own tweaks with hysteresis. Android thermal protection untouched.
- Game detection: `com.mobile.legends`, `com.mobilelegends.mi`, pidof + cmdline
  scan, optional auto-apply and auto-restore.

**WebUI**
- Premium Liquid Glass interface: AMOLED black, crimson accents, titanium
  silver type, frosted panels, floating glass dock, ambient particles.
- Five pages: Home, Performance, Monitor, Game, System.
- Real-time telemetry every 1.5 s with `N/A` for unavailable values.
- Canvas history charts for CPU, RAM and temperature.
- Seven functional toggles with immediate apply/revert while running.
- START / STOP / RESTORE / APPLY controls with confirmation dialogs.
- Optimization history and error log viewer.
- Configuration editor with backend validation.

**Backend**
- Whitelisted `api.sh` entry point, strict argument validation.
- Token-protected local HTTP bridge on `127.0.0.1` for Magisk/APatch.
- `ksu.exec` bridge for KernelSU/APatch built-in WebUI.
- `mkdir`-based lock to prevent overlapping optimization runs.
- Per-session random token, `0600` configuration and state files.

**Safety**
- Exact-byte backup of every modified file with manifest tracking.
- Per-component and global restore paths.
- No boot-time tuning; engine idle until started.
- Uninstall restores before removal.
- No system partition modifications.

**Documentation**
- README, INSTALL, COMPATIBILITY, TESTING, CHANGELOG, LICENSE.

### Known limitations

- Magisk has no native WebUI; a local token-protected server is used instead.
- Game FPS requires SurfaceFlinger layer access and may report `N/A`.
- Vendor sysfs nodes vary; unsupported tweaks are skipped and logged.
