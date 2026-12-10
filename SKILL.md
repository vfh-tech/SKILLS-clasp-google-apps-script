---
name: clasp-google-apps-script
description: Build, refactor, test, debug, and release Google Apps Script (GAS) projects with google/clasp. Use for standalone scripts, Google Sheets/Docs/Forms automation, bound projects, custom menus and sidebars, HTML Service web apps, doGet/doPost endpoints, time-driven triggers, or moving an Apps Script project into Git. Covers clasp create/clone/pull/push, appsscript.json, OAuth, TypeScript builds, deployment updates, and rollback.
---

# Google Apps Script dengan clasp

## Tentukan target

1. Periksa `package.json`, lockfile, `.clasp.json`, `.claspignore`, `appsscript.json`, dan alur build yang sudah ada. Hormati versi dan struktur repo. Untuk proyek baru, pin `@google/clasp` sebagai dev dependency dan simpan lockfile. Gunakan CLI lokal dengan `npm exec -- clasp`. Baca [alur clasp](references/clasp-workflow.md) untuk autentikasi, perintah versi 3.5.0, staging, dan rollback.
2. Pilih standalone untuk web app atau otomasi yang mengakses file lewat ID. Pilih container-bound bila perlu menu, sidebar, atau interaksi dengan dokumen induk. Dalam web app atau eksekusi API, akses file secara eksplisit, misalnya `SpreadsheetApp.openById`.
3. Bedakan Script ID untuk sinkronisasi, ID Google Sheet/Doc/Form untuk resource, dan Deployment ID untuk rilis. Identifikasi akun, lingkungan, serta data yang boleh disentuh. Pakai proyek staging dan data uji bila ada akses tulis, trigger, email, atau webhook. Jika akses belum tersedia, selesaikan implementasi dan pengujian lokal.
4. Untuk proyek yang sudah ada di editor, ambil snapshot HEAD ke direktori bersih dan bandingkan sebelum menggabungkannya ke repo. Hindari pull di atas perubahan lokal. Sepakati sumber utama setelah migrasi dan periksa perubahan editor sebelum push.

## Implementasi

- Pertahankan entry point global seperti `doGet(e)`, `doPost(e)`, `onOpen(e)`, dan handler trigger. Buat entry point tipis. Pisahkan validasi, logika bisnis yang bisa diuji lokal, dan akses layanan GAS. Gunakan JavaScript V8 langsung untuk proyek kecil. Bila TypeScript memberi manfaat, kompilasi atau bundle terlebih dahulu dan verifikasi simbol global dalam hasil build.
- Simpan manifest bersama sumber. Sesuaikan `timeZone`, gunakan `runtimeVersion: "V8"` dan `exceptionLogging: "STACKDRIVER"` untuk proyek baru, dan tinjau dependensi serta OAuth scopes saat layanan berubah. Jangan menyalin scope Drive, Gmail, atau akses publik dari template tanpa kebutuhan nyata.
- Validasi input dan otorisasi di server pada setiap operasi sensitif. Pilih audiens web app dan identitas eksekusi sesuai akses data. Simpan konfigurasi server di Script Properties bila cocok dengan model kepercayaan editor. Pisahkan nilai untuk staging dan produksi serta jaga token di luar repo, log, HTML, dan respons.
- Batch panggilan Sheets, tangani kuota dan retry, serta gunakan lock dan kunci idempotensi bila ada penulisan bersamaan atau efek samping. Untuk pemilihan scope, web app, trigger, keamanan data, dan contoh pengujian, baca [pola aplikasi GAS](references/gas-runtime.md).

## Uji dan rilis

1. Jalankan install dari lockfile, lint, typecheck, tes logika, dan build sesuai stack. Tinjau payload dengan `npm exec -- clasp show-file-status`. Pastikan manifest, JS hasil build, dan HTML yang diperlukan tercakup.
2. Saat push diizinkan, pastikan target dan perubahan remote sudah ditinjau. `push` mengganti seluruh HEAD proyek. Trigger dan eksekusi yang memakai HEAD dapat langsung memakai kode tersebut. Hindari `--force`, `--watch`, dan pull dengan penghapusan sebagai default.
3. Uji di runtime Google dengan data staging. Untuk web app, cek `/dev` dengan editor, lalu uji deployment staging `/exec` dengan akun pengguna yang representatif dan akun tanpa izin. Untuk trigger, cek akun pembuat, satu eksekusi nyata, serta perilaku saat event diproses ulang.
4. Rilis web app dengan versi bernomor. Saat memperbarui aplikasi, arahkan Deployment ID yang sudah ada ke versi baru agar URL stabil. Catat versi sebelumnya, commit, dan hasil smoke test. Rollback web app dengan mengarahkan deployment yang sama ke versi lama. Untuk trigger, pulihkan HEAD dari artefak yang diketahui baik.
5. Laporkan perubahan, target, pengujian yang benar-benar dijalankan, status push/deploy, dan sisa verifikasi. Jangan menyamakan unit test Node dengan integrasi layanan GAS.
