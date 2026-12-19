# Yuenium Portal v1.0.0 — APK Android siap pasang

Rilis perdana aplikasi Android **Yuenium Portal** — WebView ringan untuk membuka portal Yuenium langsung dari HP, mendukung **Android 6.0 (Marshmallow) hingga Android 14**.

## Unduhan

- **yuenium-portal-v1.0.0-release.apk** — APK release resmi (ditandatangani, ±2,4 MB)
- Checksum SHA-256 tercantum di bagian akhir catatan ini

## Fitur utama

- WebView portal dengan JavaScript, DOM storage, dan cookie pihak ketiga (mendukung login Google)
- Pull-to-refresh dan indikator progres di atas layar
- Halaman offline dengan tombol "Muat Ulang" saat koneksi terputus
- Foreground service ringan (KeepAliveService) — notifikasi status hemat daya tanpa polling berat; bisa dihentikan langsung dari notifikasi
- Tautan eksternal dibuka di aplikasi lain; domain portal & login Google tetap di dalam WebView

## Cara pasang

1. Unduh `yuenium-portal-v1.0.0-release.apk` dari aset di bawah.
2. Buka file APK dari pengelola file. Bila muncul peringatan "Instal aplikasi tidak dikenal", izinkan instalasi dari sumber tersebut.
3. Selesai — aplikasi muncul dengan nama **Yuenium**.

## Detail teknis

- applicationId: `id.yuenium.portal` (versionCode 1, versionName 1.0.0)
- minSdk 23 (Android 6.0) — targetSdk 34 (Android 14)
- Verifikasi tanda tangan: v1 + v2 + v3
- Tanpa API key atau kredensial rahasia di dalam aplikasi
