# Layvura Studio — Native Android

Versi native Kotlin/Jetpack Compose. Tujuan migrasi adalah aplikasi editor Android murni, bukan pembungkus situs web.

## Build APK

Build otomatis tersedia melalui GitHub Actions workflow **Build Layvura Studio Native APK**. Upload isi folder proyek ini ke root repository, lalu jalankan workflow. Artifact debug APK baru dapat dianggap berhasil setelah job Actions berstatus hijau.

Panduan lengkap: [`docs/CARA_BUILD_APK.md`](docs/CARA_BUILD_APK.md).

## Migrasi dari Web 1.0.4

Sumber web asli disimpan di `migration-reference/web/` hanya sebagai referensi porting. Folder ini tidak dimasukkan ke runtime APK dan tidak dibuka menggunakan WebView. Lihat [`docs/WEB_TO_NATIVE_PARITY_MAP.md`](docs/WEB_TO_NATIVE_PARITY_MAP.md) untuk status modul.

## Native status

- Project storage, `.vura` serialization, autosave/resume, undo/redo.
- Native Compose home/account/editor screens.
- Canvas preview, timeline scrubbing/zoom, keyframe transform evaluation.
- Native photo/video/audio import.
- Layer duplicate, reorder, visibility/lock, shape presets.

Fitur GPU effects, full filter stack, 3D rendering, synced video/audio playback, advanced timeline editing, XML import, and media export are still migration work. Tidak ada klaim parity penuh sebelum fitur-fitur tersebut benar-benar diimplementasikan dan diuji.
