# Commit di repo Project dengan ID Tiket di trailer

- **Tanggal:** 2026-12-09
- **Sumber:** percakapan 2026-12-09
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Skill baru `project-commit` meng-commit perubahan di repo Project saja, dengan pesan dari `skills/project-commit/templates/commit-message.txt`. Format Conventional Commits berbahasa Indonesia; ID Tiket ditulis di trailer `Tiket:` (satu baris per Tiket) dan ID Project di trailer `ID-Project:`. Commit tanpa Tiket diperbolehkan. Tiket yang selesai di commit itu diubah Status-nya jadi `review`. Skill tidak push.

## Opsi yang Dipertimbangkan

- **Commit juga di repo app `apps/<app>/`**: ditolak; skill hanya mengurus repo Project.
- **ID Tiket di awal subject atau sebagai scope**: ditolak; ID panjang memakan baris pertama, dan trailer bisa dicari dengan `git log --grep`.
- **Status langsung `done`**: ditolak; `done` berarti sudah diterima, jadi diubah oleh reviewer.
- **Skill ikut push**: ditolak; push dilakukan manual.

## Konsekuensi

- Kunci trailer tanpa spasi (`ID-Project`) supaya terbaca `git interpret-trailers`; ini beda dari nama field `ID Project` di dokumen.
- Commit di repo app tidak punya format dari workflow ini.
