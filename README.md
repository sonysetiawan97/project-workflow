# project-workflow

Kumpulan skill untuk membangun project dari nol: skeleton, grilling PM, PRD, FSD, arsitektur, contract, Tiket, dan commit.

## Skill

| Urutan | Skill | Dipakai oleh | Menghasilkan | Status |
|---|---|---|---|---|
| 1 | `project-setup` | siapa pun | skeleton project, `docs/project.md` | tersedia |
| 2 | `project-grilling` | PM | `glossary.md`, ADR produk | tersedia |
| 3 | `project-prd` | PM | `docs/prd.md` | tersedia |
| 4 | `project-fsd` | PM/BA | `docs/fsd.md` | tersedia |
| 5 | `project-architecture` | tech lead | `architectures/`, ADR teknis | tersedia |
| 6 | `project-contract` | tech lead | `contracts/` | tersedia |
| 7 | `project-task` | PM | `docs/tasks.md`, Tiket di `docs/tasks/dev/` | tersedia |
| 8 | `project-test-case` | siapa pun | `docs/test-cases.md`, `docs/test-cases/` | tersedia |
| - | `project-commit` | siapa pun | commit di repo Project dengan ID Tiket | skill bawaan Project, disalin `project-setup` |

## Struktur Project yang Dihasilkan

```
AGENTS.md            sumber utama instruksi agent
CLAUDE.md            berisi @AGENTS.md
glossary.md
architectures/       overview.md, skeleton.md, stack.md, domain-model.md, data-model.md
  adr/               README.md (template ADR), 0001-<slug>.md, ...
contracts/           README.md, http/<service>.openapi.yaml
docs/
  project.md         ID Project, nama, deskripsi, Peserta
  prd.md
  fsd.md
  tasks.md           Daftar Task: identitas project, arti kode, dan tabel semua Tiket
  tasks/             <divisi>/<app>/<fitur>/f-NN-NN-<app>-NN-<slug>.md
  test-cases.md      Daftar Test Case: indeks semua Test Case
  test-cases/        file detail Test Case per Sub-Fitur
apps/<app>/          repo terpisah, diabaikan .gitignore
skills/              skill khusus project, termasuk project-commit
.gitignore
.claude/skills  ->  ../skills
.agents/skills  ->  ../skills
```

## Aturan Repo Ini

- `SKILL.md` ditulis dalam bahasa Inggris. Template, dokumen yang dihasilkan, dan sesi grilling memakai bahasa Indonesia.
- Nama file dan folder huruf kecil kebab-case, kecuali `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `README.md`, `LICENSE`.
- Satu artefak, satu template, satu skill pemilik. Pengecualian: glossary dan ADR ditulis oleh skill yang sedang berjalan.
- Template milik satu skill ada di `skills/<skill>/templates/`, dengan path yang mencerminkan path di project.
- Template bersama (ADR, glossary) ada di `skills/project-setup/templates/`. `project-setup` menyalinnya ke project, lalu semua skill membacanya dari project.
- Placeholder `{{HURUF_BESAR}}` diisi `project-setup`. Placeholder `{{teks biasa}}` diisi skill pemilik artefak.
- Keputusan desain repo ini ada di `docs/adr/`. Istilah ada di `glossary.md`.

## Prasyarat

- macOS atau Linux, karena project memakai symlink `.claude/skills` dan `.agents/skills`.
- Node.js, untuk `npx`.
- Agent yang membaca skill dari `~/.claude/skills/` (Claude Code) atau `~/.agents/skills/`.
- Parser YAML, misalnya Python 3 dengan PyYAML, untuk pengecekan di `project-contract`.

## Install

Pasang kedelapan skill di level user lewat [`skills`](https://www.npmjs.com/package/skills):

```sh
npx skills add sonysetiawan97/project-workflow -g --skill '*'
```

CLI menanyakan agent yang dipasangi; tambahkan `-a claude-code` untuk langsung memilih Claude Code.

- Update ke versi terbaru: `npx skills update -g`.
- Uninstall: `npx skills remove -g --skill project-setup project-grilling project-prd project-fsd project-architecture project-contract project-task project-test-case`.

## Cara Pakai

Semua skill dijalankan manual dengan mengetik namanya, misalnya `/project-setup`. Setiap skill mengecek Artefak hulunya dan berhenti jika belum ada. Artefak hulu yang masih `draft` hanya memberi peringatan, tidak menghentikan skill.

1. **Siapa pun**, di folder project baru: `/project-setup`. Skill menanyakan nama, deskripsi, email Peserta, dan Divisi, lalu membuat ID Project dan menyalin `project-commit` ke `skills/`. Jalankan lagi untuk mengubah Peserta.
2. **PM**: `/project-grilling`, lalu `/project-prd` di percakapan yang sama. PRD disusun dari rekap grilling, jadi jangan membuka percakapan baru di antara keduanya.
3. **PM/BA**: `/project-fsd`, setelah PRD ditulis. Setiap fitur dipecah jadi Sub-Fitur. Boleh dilanjutkan di percakapan baru; skill melanjutkan dari fitur yang belum ditulis.
4. **Tech lead**: `/project-architecture`, setelah FSD ditulis, lalu `/project-contract`. Setiap file diusulkan agent dan dikonfirmasi tech lead. Pekerjaan fondasi (misalnya init migration) dicatat sebagai Fitur `F-00` di `architectures/overview.md`. Skeleton tiap app diputuskan lebih dulu dan harus sudah ada di `apps/<app>/` (atau salinan lokalnya); model data dan contract ditulis sebagai selisih dari Skeleton, dan setiap penyimpangan menjadi ADR sebelum Tiket dibuat.
5. **PM**: `/project-task`, setelah contract dikonfirmasi. Tiket diusulkan per Sub-Fitur dan per app, lalu dikonfirmasi PM. Tiket disimpan satu folder per app, lalu satu folder per Fitur yang dinamai slug `Nama` Fitur (`fondasi` untuk `F-00`), yang juga menjadi nama branch `feat/<fitur>`. Jalankan lagi setelah PRD atau FSD berubah.
6. **Siapa pun**, kapan saja ada perubahan di repo Project: `/project-commit`, skill bawaan di `skills/` Project, tidak di-install global. Skill menanyakan Tiket yang selesai, mengubah Status-nya jadi `review`, lalu commit dengan trailer `Tiket:` dan `ID-Project:`, plus `Co-Authored-By:` berisi nama model bila AI ikut mengerjakan. Cari commit sebuah Tiket dengan `git log --grep='Tiket: dev/f-01-02-api-01'`. Skill tidak push dan tidak menyentuh repo di `apps/`.
7. **Siapa pun**: `/project-test-case`, setelah `project-task`. Skill mengusulkan Test Case per Sub-Fitur dan menulisnya setelah dikonfirmasi. Kolom `ready` diisi manual oleh reviewer, dan `Test Data Global` diisi manual.

## Lisensi

[MIT](LICENSE).
