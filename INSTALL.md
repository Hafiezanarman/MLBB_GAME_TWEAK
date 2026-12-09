# Installation Guide - MLBB GAME TWEAK v1.0.1

**Author:** CJ7xGAMING  
**Module ID:** `mlbb_game_tweak`  
**Target:** Mobile Legends: Bang Bang (`com.mobile.legends` / `com.mobilelegends.mi`)  
**Platform:** Android 12–17 (ARM64)  
**Root:** Magisk / KernelSU / APatch

---

## 1. Requirements

- Rooted Android device (Magisk v20.4+, KernelSU, or APatch)
- Android 12 or newer (API 31+ recommended)
- ARM64 device
- Mobile Legends: Bang Bang installed (for game detection/auto-apply features)
- Busybox `httpd` available (usually provided by Magisk/KSU/APatch) for local WebUI server

> The module is safe to install even if some kernel nodes are unavailable. Unsupported tweaks are automatically skipped.

## 2. Install (Magisk / KernelSU / APatch)

1. Download/copy `mlbb_game_tweak-v1.0.1.zip` to your phone.
2. Open your root manager:
   - **Magisk:** Modules → Install from storage → select the ZIP
   - **KernelSU:** Modules → Install → select the ZIP
   - **APatch:** Modules → Install → select the ZIP
3. Wait for installation to complete.
4. **Reboot** your device (recommended).
5. After boot, confirm the module is enabled in your root manager.

## 3. First Launch (WebUI)

1. Open Magisk/KernelSU/APatch module list.
2. Tap the **Action** button for **MLBB GAME TWEAK**.
3. The module starts a local WebUI server (`127.0.0.1` only, token-protected) and tries to open your browser.
4. If the browser does not open automatically, copy the URL shown by the action output.

**Alternative (KernelSU):** If your KernelSU build supports module WebUI, you can open the module WebUI directly. The frontend includes a KernelSU `ksu.exec` bridge fallback.

## 4. Recommended First-Time Setup

1. Open the WebUI Dashboard and confirm telemetry is showing (values or `N/A`).
2. Go to **Performance** tab.
3. Leave **Balanced** mode selected (recommended).
4. Keep **Thermal Guard** ON.
5. Optionally enable **Auto-Apply on MLBB** (applies only when module is enabled and MLBB is in foreground).
6. Press **START TWEAK** (or **APPLY**).

> By design, the module does **not** auto-start optimization after installation.

## 5. Usage

- **START TWEAK:** Enables module and applies supported optimizations.
- **STOP:** Disables module and restores original settings.
- **RESTORE DEFAULT:** Restores backed-up original values and disables module.
- **APPLY:** Re-applies optimizations based on current toggles/config.
- **Toggles:** Saved to config and applied by backend scripts.
- **Auto-Apply on MLBB:** When enabled (and module enabled), daemon applies on MLBB foreground and restores when game closes.

## 6. Logs & Troubleshooting

Runtime path: `/data/adb/mlbb_game_tweak/`

- Main log: `/data/adb/mlbb_game_tweak/logs/module.log`
- History: `/data/adb/mlbb_game_tweak/logs/history.log`
- Backups: `/data/adb/mlbb_game_tweak/backup/`
- Active config: `/data/adb/mlbb_game_tweak/config/user.conf`

### Common issues

- **WebUI doesn't open:** Run action button again; ensure busybox httpd is available. Check module log.
- **Some stats show N/A:** Your kernel/ROM does not expose that node (normal). The module will skip unsupported controls.
- **No effect after toggle:** Press **APPLY**; some changes are only meaningful while game is running.
- **Device gets warm:** Thermal Guard will auto-restore tuning when hot. Lower in-game graphics or use Balanced mode.

## 7. Uninstall / Restore

### Normal uninstall
1. Disable/remove the module in Magisk/KernelSU/APatch.
2. Reboot.

The uninstall script stops services, restores backed-up values, and removes runtime files.

### Manual emergency restore (shell)
```sh
su -c 'sh /data/adb/modules/mlbb_game_tweak/scripts/restore.sh all'
```

### If bootloop (Magisk)
- Use Magisk Safe Mode / remove module from recovery or `adb`:
```sh
adb wait-for-device shell su -c 'rm -rf /data/adb/modules/mlbb_game_tweak'
```

## 8. Safety Notes

- No thermal protection is disabled.
- No MLBB game files/assets are modified.
- No fake FPS/ping values.
- No unsupported node forcing.
- Every write is backed up before change and restored on stop/uninstall/thermal-hot.
