# Alur kerja clasp

## Versi dan autentikasi

Contoh memakai `@google/clasp` 3.5.0. Versi ini mensyaratkan Node.js >=20. Gunakan Node LTS yang masih didukung, cek `--help` pada versi repo, dan ubah pin secara sengaja saat upgrade.

```bash
npm install --save-dev --save-exact @google/clasp@3.5.0
npm exec -- clasp --version
npm exec -- clasp --help
```

Penyiapan sekali untuk pengguna yang bertanggung jawab atas proyek:

1. Aktifkan akses **Google Apps Script API** di [pengaturan Apps Script](https://script.google.com/home/usersettings). Ikuti kebijakan admin Workspace bila akses dibatasi.
2. Gunakan OAuth client sendiri di Google Cloud. Aktifkan Apps Script API di proyek OAuth, konfigurasi consent, dan buat client bertipe Desktop. Simpan file client di luar repo dan di luar `rootDir`. Upstream menjadwalkan penonaktifan OAuth client bawaan pada 1 Maret 2027. Periksa kembali pengumuman upstream saat menyiapkan akses.
3. Gunakan profil bernama dan periksa akun sebelum akses remote. Jalankan login interaktif hanya ketika perlu. Jangan salin kredensial ke chat, Git, atau log.

```bash
npm exec -- clasp --user gas-staging login --creds "$CLASP_OAUTH_CLIENT_FILE"
npm exec -- clasp --user gas-staging show-authorized-user
```

Pisahkan akses lokal ke Google dari OAuth produksi. Pada CI, jalankan verifikasi lokal tanpa kredensial. Jika deployment CI diperlukan, gunakan job dengan environment yang dilindungi, serialisasi release per target, dan gunakan identitas yang telah diuji untuk operasi yang sebenarnya. Pengaturan identitas untuk push/pull tidak otomatis berlaku untuk `scripts.run`. Hindari kredensial rilis di job PR yang dapat menjalankan kode penulis PR.

## Buat atau adopsi proyek

Pilih satu jalur. Jalankan create/clone pada checkout bersih dengan lokasi output yang disengaja.

```bash
# Standalone baru, cocok untuk web app atau otomasi terjadwal.
npm exec -- clasp --user gas-staging create-script --type standalone --title "Stok Staging" --rootDir ./gas

# Alternatif untuk spreadsheet yang sudah ada.
npm exec -- clasp --user gas-staging create-script --parentId "$SPREADSHEET_ID" --title "Otomasi Stok" --rootDir ./gas

# Alternatif untuk mengadopsi skrip yang sudah ada.
npm exec -- clasp --user gas-staging clone-script "$SCRIPT_ID" --rootDir ./gas
```

Untuk perubahan yang telah dibuat di editor, clone HEAD ke direktori terpisah dan bandingkan payload dengan Git atau artefak rilis sebelumnya. Gunakan `clasp pull` bila target benar dan working tree aman untuk ditimpa. Pada proyek terkompilasi, rekonsiliasi perubahan remote ke sumber dan build ulang. Jika remote berubah di luar alur rilis, tinjau dan gabungkan sebelum mendorong kembali.

## Pisahkan sumber dan payload

- Proyek JavaScript kecil dapat mengunggah `gas/` langsung. Untuk TypeScript, gunakan `src/` sebagai sumber dan `dist/` sebagai hasil build. Jadikan `dist` sebagai `rootDir`, bangun ulang dari keadaan bersih, dan salin manifest serta HTML yang diperlukan.
- Dengan ESM di sumber, gunakan bundler yang menghasilkan JavaScript polos yang kompatibel dengan GAS, misalnya IIFE. Sediakan deklarasi fungsi global yang mendelegasikan ke bundle, seperti `function doGet(e) { return GasApp.handleGet(e); }`. Periksa handler aktual pada artefak. Tes Node boleh memakai ESM dan mock. Kode GAS tidak membawa import/export, modul Node, atau browser globals.
- `.claspignore` berada di samping konfigurasi proyek. Polanya relatif terhadap `rootDir`. Contoh bila payload hanya membutuhkan manifest, satu bundle, satu file entry point, dan satu halaman:

```gitignore
**/*
!appsscript.json
!server.js
!entrypoints.js
!Index.html
```

- Gunakan `show-file-status` setelah build dan periksa seluruh daftar. Tambah pengecualian spesifik untuk berkas yang memang diperlukan. Jauhkan tests, sourcemaps, dataset, `.env`, dan kredensial dari direktori payload. Abaikan `.clasprc.json` dan file OAuth di Git. Kelola target lewat konfigurasi per lingkungan atau file lokal yang dibuat dari template; simpan ID sesuai kebijakan tim.
- Pada staging dan produksi, verifikasi pemetaan akun → script ID → resource ID → deployment ID. File target terpisah bisa dipilih dengan opsi global `--project <path>`.

## Rilis dan rollback

Jalankan dalam checkout artefak yang akan dirilis dengan konfigurasi target yang telah diperiksa. Contoh berikut mengasumsikan akses produksi sudah disetujui dan payload lulus uji staging. Satukan proses rilis agar push lain tidak menyela push dan snapshot versi.

```bash
npm exec -- clasp --user gas-prod show-authorized-user
npm exec -- clasp show-file-status
npm exec -- clasp --user gas-prod list-deployments
npm exec -- clasp --user gas-prod push
npm exec -- clasp --user gas-prod create-version "$RELEASE_DESCRIPTION"
```

Ambil angka dari hasil `create-version` ke `VERSION`. Untuk rilis web app pertama, tetapkan akses dan identitas melalui editor atau `webapp` di manifest. Dengan manifest siap, jalankan perintah berikut satu kali dan simpan Deployment ID serta URL.

```bash
npm exec -- clasp --user gas-prod create-deployment --versionNumber "$VERSION" --description "$RELEASE_DESCRIPTION"
```

Untuk rilis berikutnya, gunakan Deployment ID yang sama.

```bash
npm exec -- clasp --user gas-prod create-deployment --deploymentId "$DEPLOYMENT_ID" --versionNumber "$VERSION" --description "$RELEASE_DESCRIPTION"
npm exec -- clasp --user gas-prod list-deployments
```

Jika pembaruan gagal atau CLI timeout, periksa deployment dan versi yang tercatat sebelum mengulang. Untuk rollback web app, ulangi pembaruan memakai `PREVIOUS_VERSION` yang sudah diverifikasi. Untuk rollback trigger, build ulang commit terakhir yang baik lalu tinjau dan push payload lengkap guna memulihkan HEAD. Rollback kode juga perlu memeriksa kompatibilitas terhadap perubahan schema atau data yang sudah berjalan.

## Diagnosis

| Gejala | Pemeriksaan |
| --- | --- |
| Login atau API ditolak | Periksa profil, Apps Script API, hak edit, OAuth consent, dan kebijakan Workspace. |
| File hilang dari payload | Periksa `rootDir`, pola `.claspignore`, hasil build, dan nama HTML. |
| Push sukses tetapi `/exec` masih lama | Cocokkan Deployment ID dan versi di `list-deployments`. |
| Handler tidak ditemukan | Cek nama global dari bundle, manifest, dan nama fungsi trigger. |
| `run-function` gagal | Cek API executable, standard Cloud project yang sama, dan OAuth scope runtime. |
| Trigger gagal setelah push | Cek HEAD, akun pembuat trigger, grant OAuth, dan panel Executions. |

- [README clasp v3.5.0](https://github.com/google/clasp/blob/v3.5.0/README.md)
- [Konfigurasi clasp](https://github.com/google/clasp/blob/v3.5.0/docs/config-files.md)
- [Deployment Apps Script](https://developers.google.com/apps-script/concepts/deployments)
- [Project HEAD dan API updateContent](https://developers.google.com/apps-script/api/reference/rest/v1/projects/updateContent)
