# Panduan Build APK Yuenium (Android 6.0+ / API 23+)

Proyek ini sudah dikonfigurasi untuk berjalan ringan di **Android 6.0 Marshmallow (API 23) ke atas** dengan **Foreground Service + notifikasi status hemat daya** agar sesi tetap stabil di latar belakang.

- **URL Aplikasi:** `https://ais-dev-2j7sfjmlujizklb5fhoag2-554856005054.asia-east1.run.app`
- **Minimum Android:** Android 6.0 (API 23)
- **Target Android:** Android 14 (API 34)
- **Keamanan:** Tidak ada API key atau token rahasia yang ditanam di kode Android.

## Cara 1 — Build Otomatis via GitHub Actions (Tanpa Install Android Studio)

1. Buka tab **Actions** di repositori ini.
2. Pilih workflow **Build Yuenium Android APK (6.0+)**, lalu klik **Run workflow**.
3. Setelah selesai, unduh artefak **yuenium-android-6plus-debug-apk** dan pasang `.apk` di HP Android 6+ (APK debug, untuk uji coba).

## Cara 2 — Build Lokal di Android Studio

1. Buka Android Studio lalu pilih **Open** dan arahkan ke folder repositori ini (hasil clone atau unduh ZIP).
2. Tunggu proses *Gradle Sync* selesai.
3. Pilih menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File `.apk` tersedia di `app/build/outputs/apk/debug/`.

## Fitur Latar Belakang Ringan

- Aplikasi menjalankan `KeepAliveService` dengan notifikasi status berprioritas rendah (tanpa suara dan tanpa polling berat).
- Anda dapat mematikan layanan latar belakang kapan saja melalui tombol **Hentikan** langsung di notifikasi.
- Untuk mengganti alamat server, cukup ubah konstanta `APP_URL` di `MainActivity.java`.
