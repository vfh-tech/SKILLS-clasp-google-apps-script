# Google Apps Script dengan clasp

Agent skill untuk membangun, menguji, dan merilis Google Apps Script. Cocok untuk otomasi Google Sheets, menu dan sidebar, web app dengan HTML Service, dan trigger terjadwal.

## Pasang di proyek Codex

Jalankan dari root proyek. Perintah ini memasang salinan skill untuk proyek tersebut.

```bash
skill_source="$(mktemp -d)"
git clone --depth 1 https://github.com/vfh-tech/SKILLS-clasp-google-apps-script.git "$skill_source"
skill_target=".agents/skills/clasp-google-apps-script"
mkdir -p "$skill_target"
cp -R "$skill_source"/SKILL.md "$skill_source"/agents "$skill_source"/references "$skill_target"/
```

Buka proyek di Codex dan panggil skill melalui prompt berikut.

> Gunakan `$clasp-google-apps-script` untuk membuat otomasi stok di Google Sheets. Baca stok di kolom F dan batas minimum di kolom J pada tab `STOK`. Uji dengan salinan spreadsheet dan cegah notifikasi ganda saat trigger berjalan ulang.

## Isi repo

| File | Isi |
| --- | --- |
| [SKILL.md](SKILL.md) | Instruksi utama untuk agent, dari pemilihan target sampai verifikasi rilis. |
| [Alur clasp](references/clasp-workflow.md) | Contoh perintah v3.5.0, OAuth, sinkronisasi proyek, deployment, dan rollback. |
| [Pola GAS](references/gas-runtime.md) | Manifest, otorisasi web app, operasi Sheets, trigger, dan pengujian runtime. |

Contoh perintah menggunakan `@google/clasp` v3.5.0. Penggunaan CLI memerlukan Node.js yang kompatibel. Sinkronisasi dan deployment memerlukan akses yang sesuai ke proyek Apps Script.

- [Dokumentasi clasp](https://github.com/google/clasp)
- [Panduan penggunaan skill di Codex](https://learn.chatgpt.com/docs/build-skills)
- [Lisensi](LICENSE)
