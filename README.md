# Yuenium Portal — Aplikasi Android (6.0+)

Aplikasi Android ringan berbasis WebView untuk membuka portal Yuenium langsung dari HP, mendukung **Android 6.0 Marshmallow (API 23)** hingga **Android 14 (API 34)**. Ukuran APK ±2,4 MB.

## Unduh APK siap pasang

APK release (ditandatangani) tersedia di tab [Releases](https://github.com/surutonnashiro-tech/yuenium-portal-android/releases/latest) — file `yuenium-portal-v1.0.0-release.apk`.

### Cara pasang di HP

1. Unduh APK dari [halaman Releases](https://github.com/surutonnashiro-tech/yuenium-portal-android/releases/latest).
2. Buka file APK; izinkan "Instal aplikasi tidak dikenal" bila diminta (normal untuk APK di luar Play Store).
3. Selesai — aplikasi muncul dengan nama **Yuenium**.

## Fitur

- WebView portal dengan JavaScript, DOM storage, dan cookie pihak ketiga (mendukung login Google).
- **Pull-to-refresh** + indikator progres di atas layar.
- **Halaman offline** dengan tombol "Muat Ulang" saat koneksi terputus.
- **Foreground service ringan** (`KeepAliveService`) — notifikasi status hemat daya agar sesi tetap stabil di latar belakang; bisa dihentikan langsung dari notifikasi.
- Tautan di luar domain portal dibuka di aplikasi lain; domain login Google/Firebase tetap dibuka di dalam WebView.
- Pemilih file untuk unggahan dari WebView, navigasi back antar halaman, tema amber/krem khas Yuenium.

## Spesifikasi

| Item | Nilai |
| --- | --- |
| Nama aplikasi | Yuenium |
| applicationId | `id.yuenium.portal` |
| Versi | 1.0.0 (versionCode 1) |
| Minimum Android | 6.0 Marshmallow (API 23) |
| Target Android | 14 (API 34) |
| Verifikasi tanda tangan | v1 + v2 + v3 |

## Build ulang

### GitHub Actions (tanpa Android Studio)

- **Build Yuenium Android APK (6.0+)** — berjalan otomatis pada setiap push ke `main`; artefak debug APK dapat diunduh di tab Actions. Bisa juga dijalankan manual (**Run workflow**).
- **Rilis Yuenium Portal (GitHub Release)** — membangun APK release bertanda tangan dan membuat GitHub Release; dipicu otomatis saat ada perubahan pada `release-config/**`, atau manual via **Run workflow**.

### Lokal (Android Studio)

1. Buka folder proyek ini di Android Studio, tunggu *Gradle Sync* selesai.
2. `Build → Build Bundle(s) / APK(s) → Build APK(s)` untuk APK debug.
3. Untuk APK release bertanda tangan: letakkan `yuenium-release.keystore` di root proyek (ekstrak dari `release-config/yuenium-release.keystore.b64` dengan `base64 -d`), lalu jalankan `gradle assembleRelease`.

Detail build manual: lihat [README-BUILD-APK.md](README-BUILD-APK.md).

## Struktur proyek

```
app/src/main/java/id/yuenium/portal/MainActivity.java     # WebView + UI + izin notifikasi
app/src/main/java/id/yuenium/portal/KeepAliveService.java # Foreground service ringan
app/src/main/res/...                                      # Tema amber/krem, ikon adaptif, layout
.github/workflows/build-apk.yml                           # CI: artefak debug APK
.github/workflows/release.yml                             # CI: GitHub Release + APK release
release-config/                                           # Keystore (base64) + catatan rilis
ci/kotlin-fix.init.gradle                                 # Perbaikan versi kotlin-stdlib untuk build Gradle
```

## Catatan keamanan

- Tidak ada API key atau token rahasia di kode Android — autentikasi ditangani portal web.
- Untuk mengganti alamat server, cukup ubah konstanta `APP_URL` di `MainActivity.java`.
- Keystore rilis disertakan dalam bentuk base64 (`release-config/`) agar build CI dapat menandatangani APK. Untuk penggunaan produksi, pindahkan password ke GitHub Actions Secrets (`YUENIUM_STORE_PASSWORD` / `YUENIUM_KEY_PASSWORD`) dan rotasi kunci.
