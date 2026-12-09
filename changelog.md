# Changelog

## v1.0.4 (2026-12-09) - WebUI Realtime/Config Fix + Layout Update
**Author:** CJ7xGAMING

### Fixed
- **Config realtime terbaca**: panel "Realtime Config & Status" ditambahkan di Home dengan nilai jelas (module, game, CPU/GPU mode, thermal limit, auto apply, last update, backend, status koneksi).
- **Performance config terbaca**: panel "Config Realtime" ditambahkan di halaman Performance (mode CPU/GPU, thermal guard, auto apply, status modul, thermal state).
- **Game status realtime**: panel status game realtime ditambahkan di halaman Game (package, state, active, auto apply).
- **Status koneksi/error terbaca**: pesan backend (connecting/terhubung/offline/error) ditampilkan jelas, termasuk petunjuk buka WebUI dari tombol Action modul.
- **Kontras/ukuran teks** diperkuat untuk kartu, toggle, panel, KV rows, segmented mode, log, nav, dan chart label agar mudah dibaca di layar kecil.

### Changed
- Susunan WebUI dirapikan: Home (status realtime dulu) -> Dashboard -> Performance (config realtime + profile + toggles) -> Monitor -> Game (realtime status) -> System.
- Tombol refresh realtime ditambahkan di Home/Performance/Game untuk memaksa pembacaan status.
- Versi modul dinaikkan ke v1.0.4 (versionCode 104) dan metadata update diselaraskan.

### Notes
- Tidak ada perubahan logic tweak berbahaya (CPU/GPU/RAM/Touch/Network/Thermal guard tetap memakai mekanisme aman yang sama).
