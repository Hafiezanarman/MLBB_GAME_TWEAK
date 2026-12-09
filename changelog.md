# Changelog

## v1.0.5 (2026-12-09) - Fix Panel Feature A/N Tidak Terbaca
**Author:** CJ7xGAMING

### Fixed
- **Panel feature (Performance toggles) tidak terbaca/kosong**: perbaikan parsing status toggle (support bool/number/string 0/1/true/false/on/off) supaya status tidak jadi `N/A`/salah baca.
- **Status feature lebih jelas**: setiap toggle kini tunjuk label jelas `ON / AKTIF` atau `OFF / NONAKTIF` (bukan sekadar warna samar).
- **Telemetry/config keys diselaraskan**: backend telemetry sekarang ikut sertakan key mode/toggle uppercase (`CPU_MODE`, `GPU_OPT`, dll) + `THERMAL_LIMIT_C` supaya WebUI sentiasa boleh baca config realtime.
- **Game installed status**: field `installed_main/installed_alt` dibetulkan dalam telemetry JSON.
- **Readability UI**: panel toggle dibuat lebih solid/kontras (tidak blur/pudar), teks tetap terang walau toggle OFF.

### Changed
- Kekalkan susunan WebUI: Home (Realtime Config) -> Dashboard -> Performance (Config Realtime + Toggles) -> Monitor -> Game (Realtime Status) -> System.
- Versi modul dinaikkan ke v1.0.5 (versionCode 105), metadata update diselaraskan.

## v1.0.4 (2026-12-09) - WebUI Realtime/Config Fix + Layout Update
- Tambah panel realtime config/status dan refresh manual; rapikan layout; tingkatkan kontras.

## v1.0.3 (2026-12-09) - WebUI Readability Hotfix (Strong)
- Perbaikan kontras/saiz font/spacing WebUI.
