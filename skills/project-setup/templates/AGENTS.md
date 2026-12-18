# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Peta Folder

| Path | Isi | Ditulis oleh |
|---|---|---|
| `glossary.md` | bahasa domain project; template di header file | skill yang sedang berjalan |
| `docs/project.md` | ID Project, nama, deskripsi, Peserta | `project-setup` |
| `docs/prd.md` | PRD | `project-prd` |
| `docs/fsd.md` | FSD | `project-fsd` |
| `architectures/` | model domain, sistem, data, stack, bawaan Skeleton per app | `project-architecture` |
| `architectures/adr/` | catatan keputusan semua cakupan; template di `architectures/adr/README.md` | skill yang sedang memutuskan |
| `contracts/` | OpenAPI antar-app, sumber kebenaran antarmuka | `project-contract` |
| `docs/tasks.md` | Daftar Task: arti kode rujukan dan tabel semua Tiket | `project-task` |
| `docs/tasks/<divisi>/<app>/<fitur>/` | Tiket per divisi, app, dan Fitur, folder Fitur bernama slug Fitur (basis branch `feat/<fitur>`), `f-NN-NN-<app>-NN-<slug>.md` | `project-task` |
| `apps/<app>/` | kode aplikasi | divisi dev |
| `skills/` | skill khusus project, termasuk skill bawaan `project-commit`; aturan di `skills/README.md` | tim; `project-commit` disalin `project-setup` |

## Aturan

- Nama file dan folder huruf kecil kebab-case, kecuali `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `README.md`, `LICENSE`.
- Dokumen ditulis dalam bahasa Indonesia.
- Setiap dokumen mengikuti templatenya persis: heading dan field sama, urutan sama.
- Pakai istilah dari `glossary.md`.
- Ubah `contracts/` dulu, baru kode di `apps/`.
- Keputusan yang sulit dibalik dicatat sebagai ADR.
- Agen yang mengerjakan Tiket hanya mengubah kode di `apps/<app>/`, `Status` dan `Komentar` Tiket, dan `docs/tasks.md`. Agen itu tidak menulis ADR dan tidak mengubah `architectures/`, `contracts/`, `glossary.md`, `docs/prd.md`, `docs/fsd.md`, atau dokumen dan ADR bawaan Skeleton di `apps/<app>/`.
- Tiket yang bertentangan dengan `architectures/`, `contracts/`, atau Skeleton dihentikan: `Status` menjadi `blocked`, dan `Komentar` bertanggal menyebut file dan baris yang bertentangan serta rujukan Skeleton-nya. Tech lead memperbaikinya lewat `project-architecture` atau `project-contract`, lalu Tiket dilanjutkan.
- Yang mengubah `Status` sebuah Tiket juga mengubah kolom `Status` Tiket itu di `docs/tasks.md`, di edit yang sama.
- Hapus `.gitkeep` dari folder yang sudah berisi file lain.

## Workflow

1. `project-grilling`: PM, tanya jawab sampai fitur, aktor, dan scope jelas.
2. `project-prd`: PM, menulis `docs/prd.md`.
3. `project-fsd`: PM/BA, menulis `docs/fsd.md` dari PRD.
4. `project-architecture`: tech lead, menulis `architectures/` dan ADR teknis.
5. `project-contract`: tech lead, menulis `contracts/`.
6. `project-task`: PM, menulis `docs/tasks.md` dan Tiket di `docs/tasks/dev/`.

Commit di repo Project memakai `project-commit`: Tiket yang selesai menjadi `review`, dan ID Tiket ditulis di trailer `Tiket:`.

## Commands

Belum ada. Diisi setelah app pertama ada di `apps/`.
