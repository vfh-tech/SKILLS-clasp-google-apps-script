# Pola aplikasi Google Apps Script

## Manifest dan wewenang

- Pakai zona waktu bisnis yang eksplisit. Contoh operasi WIB memakai `Asia/Jakarta`. Untuk Sheets, cocokkan zona waktu spreadsheet ketika membaca tanggal atau membentuk tanggal laporan. Jadikan zona waktu dalam tes sebagai bagian dari kontrak.
- Kelola `oauthScopes` eksplisit saat mengunci akses produksi atau merilis ke audiens luas. Pilih scope terkecil yang bekerja. Untuk container-bound, pertimbangkan `@OnlyCurrentDoc` atau scope khusus dokumen saat layanan mendukungnya. Uji consent setelah perubahan scope dengan akun yang representatif.
- Saat layanan Advanced Google dibutuhkan, cek deklarasi `enabledAdvancedServices` dalam manifest dan status API di Cloud project yang relevan.
- `USER_ACCESSING` memakai wewenang pengguna dan cocok bila pengguna memang boleh mengakses resource yang diperlukan. `USER_DEPLOYING` memakai wewenang pihak yang merilis. Jika dipakai, batasi audiens dan otorisasi setiap operasi sensitif di server. `Session.getActiveUser().getEmail()` dapat kosong tergantung konteks. Tolak operasi yang butuh identitas bila identitas tidak tersedia. Jangan gunakan email dari payload atau `getEffectiveUser()` untuk mewakili pemanggil.
- Untuk uji pribadi, `MYSELF` cukup. Untuk aplikasi internal, pertimbangkan `DOMAIN` sesuai kebijakan Workspace. Publik atau anonim memerlukan kebutuhan yang jelas serta desain autentikasi dan otorisasi yang sesuai.

## Web app, HTML, dan integrasi

- Gunakan `doGet` untuk pembacaan atau render dan `doPost` untuk penerimaan payload jika diperlukan. Untuk `doPost`, validasi payload, ukuran aplikasi, content type yang tersedia, dan idempotency key sesuai kontrak. `HtmlService` cocok untuk UI. `ContentService` cocok untuk respons data sederhana.
- `google.script.run` berjalan asinkron. Gunakan success dan failure handler, urutkan permintaan dependen, dan kirim tipe serializable, termasuk tanggal dalam format ISO. Jadikan helper internal berakhiran underscore, lalu validasi otorisasi pada fungsi publik yang tersisa.
- Render input dengan `textContent` di browser atau contextual escaping di template. Gunakan force-print hanya untuk markup statis yang dipercaya. Cegah formula injection pada kolom teks jika nilai berasal dari pengguna, misalnya dengan penyimpanan literal melalui Sheets API `RAW`. Uji hasil pembacaan balik.
- Pastikan kontrak webhook cocok dengan kemampuan GAS. Jika provider mensyaratkan verifikasi signature dari HTTP header yang tidak tersedia pada event `doPost`, atau kontrol status/response headers, tempatkan validasi di gateway yang mendukung kontrak tersebut. Uji replay dan retry di staging. Gunakan `UrlFetchApp` untuk permintaan keluar dan hindari target URL bebas dari pengguna.
- V8 GAS berbeda dari lingkungan Node dan browser. Gunakan adapter tipis untuk `SpreadsheetApp`, `UrlFetchApp`, dan `PropertiesService`. Batasi akses editor pada project yang menyimpan pengaturan sensitif. Script Properties dapat diakses oleh kode proyek dan tidak berfungsi sebagai vault yang terisolasi dari editor.

## Sheets, trigger, dan operasi terjadwal

1. Baca blok data dengan `getValues()`, hitung perubahan di memori, dan tulis dengan `setValues()`. Pisahkan kontrak nama tab, header, tipe, dan kolom kunci dari indeks hard-coded bila tata letak dapat berubah.
2. Gunakan ID bisnis yang stabil dan kunci idempotensi agar pengiriman ulang tidak membuat baris atau notifikasi ganda. Jika beberapa eksekusi memodifikasi resource bersama, gunakan `getScriptLock()` untuk koordinasi dalam satu proyek, cek hasil `tryLock()`, lalu baca ulang setelah lock didapat. Batasi bagian yang dikunci, flush perubahan Sheets bila perlu sebelum melepas lock, dan lepaskan dalam `finally`. Koordinasi lintas proyek memerlukan mekanisme yang mencakup semua penulis.
3. Trigger sederhana punya pembatasan otorisasi. Untuk email atau request keluar, siapkan trigger installable dengan akun yang tepat. Installable trigger berjalan dengan identitas pembuat dan daftar trigger `getProjectTriggers()` hanya mencakup trigger proyek milik pengguna saat ini. Kelola pemasangan secara idempotent dari akun pengelola dan catat fungsi, event, target, serta pemilik. Jangan menguji `onEdit` dengan mengandalkan programmatic `setValue` sebagai pemicu event.
4. Untuk job panjang, proses per batch dan simpan checkpoint yang aman untuk dilanjutkan. Catat status pengiriman sebelum retry dan tangani hasil yang belum pasti jika API eksternal timeout. Gunakan retry terbatas untuk kegagalan sementara. Pantau durasi, kuota, dan konkurensi berdasarkan akun yang menjalankan.
5. Log event, durasi, hasil, dan correlation ID bila tersedia. Hindari token, payload mentah, atau detail pribadi. Gunakan Apps Script Executions untuk diagnosis awal.

## Pengujian yang sesuai runtime

| Kebutuhan | Verifikasi |
| --- | --- |
| Cek stok minimum per barang | Tes batas tepat minimum, sel kosong, dan angka tidak valid. Tes logika murni dengan input kecil. |
| Pencatatan ke Sheets | Uji header/tab salah, batch tulis, nilai berawalan formula, dan dua permintaan dengan ID sama memakai spreadsheet uji. |
| Notifikasi terjadwal | Jalankan dengan tujuan uji. Cek event di Executions, pemilik trigger, zona waktu, retry, dan cegah pengiriman ganda. |
| Web app internal | Uji role di server, akses dokumen, kegagalan RPC, serta `/exec` dari browser dengan akun yang sesuai dan akun di luar audiens. |
| Fungsi jarak jauh | Pakai `clasp run-function` bila memang membutuhkan API executable. Siapkan standard Cloud project yang sama dan OAuth dengan scope runtime. Jalankan hanya fungsi uji dengan efek samping yang dipahami. |

- [Manifest web app dan API executable](https://developers.google.com/apps-script/manifest/web-app-api-executable)
- [Panduan web app](https://developers.google.com/apps-script/guides/web)
- [Batas runtime V8](https://developers.google.com/apps-script/guides/v8-runtime)
- [Best practices](https://developers.google.com/apps-script/guides/support/best-practices)
- [Installable triggers](https://developers.google.com/apps-script/guides/triggers/installable)
- [Kuota](https://developers.google.com/apps-script/guides/services/quotas)
- [Menjalankan fungsi melalui Apps Script API](https://developers.google.com/apps-script/api/how-tos/execute)
