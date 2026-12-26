# @doelPro Studio v2 - PWA & Android APK (Custom Icon Ready)

Paket ini sudah dilengkapi workflow GitHub Actions (`build-apk.yml`) yang otomatis mengganti ikon bawaan Capacitor saat build APK menggunakan `assets/app-icon.png` dan menghapus `mipmap-anydpi-v26/ic_launcher*.xml`.

## Langkah Sebelum Upload ke GitHub
1. Ekstrak file `.zip` ini.
2. Timpa file **`assets/app-icon.png`** (serta opsional `icon-192.png`, `icon-512.png`, `badge-96.png`, dan salinannya di `www/`) dengan gambar logo **DOELPRO STUDIO** Anda.
3. Upload seluruh isi folder (termasuk `.github`, `.well-known`, `assets`, dan `www`) ke repositori GitHub Anda.
4. Buka tab **Actions** → pilih **Build Android APK (@doelPro Studio)** → klik **Run workflow** (atau otomatis saat push).
5. Unduh artifact **`doelPro-Studio-Debug-APK`**, ekstrak, lalu install `app-debug.apk`.
