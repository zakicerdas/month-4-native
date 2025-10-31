1. Konsep dasar React Native
React Native adalah framework untuk membuat aplikasi mobile native pakai JavaScript/TypeScript dan React.
Berbeda dari React web karena React Native merender komponen native UI (bukan HTML).
Versi 0.80 bawa New Architecture (JSI, Fabric, TurboModules) yang membuat komunikasi JS–native lebih cepat dan efisien, sehingga performa aplikasi meningkat.

2. Perbandingan React Native CLI vs Expo

Arsitektur:
CLI punya akses penuh ke kode native (folder android/, ios/).
Expo pakai managed workflow yang menyembunyikan kode native.

Kelebihan:

CLI: fleksibel dan bisa custom native module.

Expo: setup cepat dan cocok pemula.

Kekurangan:

CLI: setup rumit.

Expo: akses native terbatas.

Contoh:
Proyek besar/performa tinggi → CLI.
App sederhana/prototipe cepat → Expo.

3. Komponen SDK Android dan fungsinya

SDK Platforms (android-35): berisi API Android 15 untuk build dan compatibility.

Build Tools (35.0.0): alat untuk kompilasi dan signing APK.

Platform Tools: berisi adb dan logcat untuk testing dan debugging.
Tanpa salah satu, proyek bisa gagal build atau tidak bisa dijalankan di emulator/device.

4. Prasyarat umum setup React Native CLI v0.80

Node.js: runtime JS untuk bundler dan dependency manager.

Watchman: memantau perubahan file untuk hot reload.

Yarn: package manager cepat dan stabil.
Semua dibutuhkan agar kode JS bisa berjalan dan terhubung dengan native runtime.

5. Struktur folder proyek React Native CLI

android/: kode dan konfigurasi native Android.

ios/: kode native iOS.

App.js: komponen utama aplikasi React Native.

metro.config.js: konfigurasi bundling JS.
Struktur ini memisahkan kode native dan JS, mendukung cross-platform dan memudahkan navigasi di VS Code.