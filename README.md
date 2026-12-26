# @doelPro Studio - Project PWA & Android APK (GitHub Actions)

Paket ini berisi seluruh source code **@doelPro Studio** yang sudah siap di-upload ke GitHub untuk:
1. **Build APK Android Otomatis** menggunakan **GitHub Actions** (`.github/workflows/build-apk.yml`).
2. **Hosting PWA** di GitHub Pages (dilengkapi `manifest.json`, `sw.js`, `.nojekyll`, dan ikon lengkap).

## Cara Build APK di GitHub Actions
1. Ekstrak file `.zip` ini.
2. Upload seluruh isinya (termasuk folder tersembunyi `.github` dan `.well-known`) ke repositori GitHub Anda.
3. Buka tab **Actions** di repositori GitHub Anda.
4. Workflow **Build Android APK (@doelPro Studio)** akan berjalan otomatis (atau klik **Run workflow**).
5. Setelah selesai (tanda centang hijau), buka hasil run tersebut lalu unduh file **`doelPro-Studio-Debug-APK`** di bagian **Artifacts**.
6. Ekstrak dan install `app-debug.apk` di perangkat Android Anda.
