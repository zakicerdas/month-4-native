1.Apa itu React Native & perbedaan arsitektur baru vs Bridge?
React Native: framework untuk bikin aplikasi mobile pakai JavaScript/React. Arsitektur baru mengganti Bridge asinkron dengan JSI (akses objek native langsung) + Fabric (renderer sinkron) + TurboModules, sehingga komunikasi lebih cepat dan overhead serialisasi hilang.

2.Peran JSI & bagaimana meningkatkan performa?
JSI memberi kemampuan JavaScript memegang referensi ke objek C++ native langsung, menghilangkan serialisasi pesan, sehingga pemanggilan native jadi lebih cepat dan efisien (berguna untuk tugas data-heavy).

3.Apa itu Fabric Renderer & keuntungannya?
Fabric adalah renderer UI baru yang sinkron dengan model layout React; keuntungannya: layout lebih konsisten, pengukuran sinkron, mengurangi visual jumps dan mendukung scheduling yang lebih baik.

4.Konsep TurboModules & pengaruhnya pada interaksi native–JS?
TurboModules adalah modul native generasi baru yang inisialisasinya efisien dan dipanggil lewat JSI, mengurangi overhead pemanggilan dan membuat integrasi modul native lebih cepat dan lebih aman tipe.

5.Bagaimana concurrent rendering React 18 mempengaruhi UX di RN?
Concurrent rendering + automatic batching meningkatkan responsivitas—update prioritas bisa dipisah (transitions), sehingga interaksi penting tetap mulus tanpa blocking render.

6.Bandingkan React Native CLI vs Expo. Kapan gunakan masing-masing?
CLI: kontrol penuh native, butuh setup (JDK, Android Studio) — gunakan bila butuh native code/optimizasi. Expo: setup cepat, terbatas API, cocok prototyping atau app sederhana tanpa banyak native custom.

7.Prasyarat environment untuk RN 0.80 & kenapa diperlukan?
Node.js 18+, JDK 17, Android SDK Platform 35 + Build-Tools 35, Android Studio, Hermes aktif. Alasan: kompatibilitas build, tooling native (Gradle/AVD), dan performa runtime (Hermes).

8.Apa itu Codegen & mengapa penting?
Codegen menghasilkan binding tipe-aman antara JS dan native dari spesifikasi, mengurangi error integrasi dan menjaga konsistensi lintas platform — penting untuk proyek multi-platform dan TurboModules.

9.Langkah buat & jalankan proyek RN CLI; tantangan & solusi singkat.
Langkah: npx ... init, cd, npx react-native run-android (atau run-ios). Tantangan: versi SDK/Gradle mismatch, emulator/variabel PATH; solusi: pasang SDK/build-tools yang direkomendasikan, set ANDROID_HOME & PATH, cek logs Gradle.

10.Bagaimana Synchronous Layout & Effects membantu masalah visual? 
Contoh.
Dengan akses layout sinkron, komponen bisa ukur dan render adaptif tanpa frame perantara → mengurangi flicker. Contoh: mengukur ukuran teks lalu langsung menata ulang elemen sekeliling tanpa terlihat "lompat".