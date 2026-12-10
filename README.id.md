# Google Apps Script dengan clasp

[English](README.md) · **Bahasa Indonesia**

Agent skill untuk membangun, menguji, dan merilis Google Apps Script. Cocok untuk otomasi Google Sheets, menu dan sidebar, web app dengan HTML Service, dan trigger terjadwal.

## Pilih lokasi pemasangan

Gunakan **proyek** agar skill tersedia di satu repo atau **global** agar tersedia lintas proyek untuk akun lokal Anda. Pilih satu lokasi per agent. Jalur pada tabel adalah folder induk. Di dalamnya, nama folder skill tetap `clasp-google-apps-script`.

| Agent | Proyek (dari root repo) | Global |
| --- | --- | --- |
| Codex | `.agents/skills` | `$HOME/.agents/skills` |
| Claude Code | `.claude/skills` | `$HOME/.claude/skills` |
| OpenCode | `.opencode/skills` | `$HOME/.config/opencode/skills` |
| Oh My Pi (`omp`, `.omp`) | `.omp/skills` | `$HOME/.omp/agent/skills` |

Jika Codex dan OpenCode dipakai pada proyek yang sama, OpenCode juga bisa membaca salinan di `.agents/skills`.

## Instalasi manual

Jalankan dari root proyek dengan Bash dan Git. Ganti nilai `skill_base` sesuai tabel. Untuk pemasangan global Claude Code, misalnya, gunakan `skill_base="$HOME/.claude/skills"`.

```bash
(
  set -eu

  skill_base=".agents/skills" # Codex, cakupan proyek
  skill_target="$skill_base/clasp-google-apps-script"

  if [ -e "$skill_target" ] || [ -L "$skill_target" ]; then
    printf 'Folder skill sudah ada: %s\n' "$skill_target" >&2
    exit 1
  fi

  skill_source="$(mktemp -d)"
  trap 'rm -rf -- "$skill_source"' EXIT
  git clone --depth 1 https://github.com/vfh-tech/SKILLS-clasp-google-apps-script.git "$skill_source/repo"

  mkdir -p "$skill_base"
  mkdir "$skill_target"
  cp -R "$skill_source/repo"/SKILL.md "$skill_source/repo"/references "$skill_source/repo"/agents "$skill_source/repo"/LICENSE "$skill_target"/
  test -f "$skill_target/SKILL.md"
  test -f "$skill_target/references/clasp-workflow.md"
  test -f "$skill_target/references/gas-runtime.md"
  printf 'Skill terpasang di %s\n' "$skill_target"
)
```

Jika memasang tanpa terminal, unduh ZIP dari menu **Code → Download ZIP**. Dari folder hasil ekstraksi, salin `SKILL.md`, `references/`, `agents/`, dan `LICENSE` ke folder `<lokasi-dari-tabel>/clasp-google-apps-script/`. Pastikan `SKILL.md` berada langsung di folder tersebut.

## Instalasi lewat prompt agent

Buka agent di root proyek yang akan memakai skill. Salin prompt ini. Ubah kata **proyek** ke **global** bila ingin memasangnya untuk semua proyek.

```text
Pasang skill clasp-google-apps-script dari https://github.com/vfh-tech/SKILLS-clasp-google-apps-script untuk cakupan proyek di agent yang sedang saya gunakan. Kerjakan pemasangannya di filesystem.

Gunakan folder induk sesuai agent. Untuk Codex gunakan .agents/skills (global: $HOME/.agents/skills). Untuk Claude Code gunakan .claude/skills (global: $HOME/.claude/skills). Untuk OpenCode gunakan .opencode/skills (global: $HOME/.config/opencode/skills). Untuk Oh My Pi (omp) gunakan .omp/skills (global: $HOME/.omp/agent/skills). Jika agent tidak dapat dikenali, minta saya pilih.

Ambil repo ke folder sementara. Salin SKILL.md, references/, agents/, dan LICENSE ke subfolder clasp-google-apps-script pada lokasi yang dipilih. Pertahankan struktur berkas dan jangan timpa instalasi sebelumnya tanpa persetujuan saya. Verifikasi nama di frontmatter serta kedua file di references/, lalu laporkan path akhir. Cukup pasang skill. Login Google, pemasangan clasp, dan deployment dilakukan ketika diperlukan oleh proyek GAS.
```

## Coba skill

Jika skill belum terlihat di sesi aktif, buka sesi baru dari root proyek.

| Agent | Contoh panggilan |
| --- | --- |
| Codex | `Gunakan $clasp-google-apps-script untuk menyiapkan otomasi Google Sheets.` |
| Claude Code | `/clasp-google-apps-script Siapkan otomasi Google Sheets.` |
| OpenCode | `Muat skill clasp-google-apps-script, lalu siapkan otomasi Google Sheets.` |
| Oh My Pi | `/skill:clasp-google-apps-script Siapkan otomasi Google Sheets.` jika perintah skill diaktifkan. Jika tidak, minta agent membaca `skill://clasp-google-apps-script`. |

Contoh tugas setelah skill terbaca.

> Buat otomasi stok di Google Sheets. Baca stok di kolom F dan batas minimum di kolom J pada tab `STOK`. Uji dengan salinan spreadsheet dan cegah notifikasi ganda saat trigger berjalan ulang.

## Isi repo

| File | Isi |
| --- | --- |
| [SKILL.md](SKILL.md) | Instruksi utama untuk agent, dari pemilihan target sampai verifikasi rilis. |
| [Alur clasp](references/clasp-workflow.md) | Contoh perintah v3.5.0, OAuth, sinkronisasi proyek, deployment, dan rollback. |
| [Pola GAS](references/gas-runtime.md) | Manifest, otorisasi web app, operasi Sheets, trigger, dan pengujian runtime. |

Contoh perintah menggunakan `@google/clasp` v3.5.0. Penggunaan CLI memerlukan Node.js yang kompatibel. Sinkronisasi dan deployment memerlukan akses yang sesuai ke proyek Apps Script.

- [Dokumentasi clasp](https://github.com/google/clasp)
- [Panduan penggunaan skill di Codex](https://learn.chatgpt.com/docs/build-skills)
- [Skill di Claude Code](https://code.claude.com/docs/en/skills)
- [Skill di OpenCode](https://opencode.ai/docs/skills)
- [Penemuan skill di Oh My Pi](https://github.com/can1357/oh-my-pi/blob/main/docs/config-usage.md)
- [Lisensi](LICENSE)
