# `project-commit` sebagai skill bawaan Project

- **Tanggal:** 2026-12-09
- **Sumber:** percakapan 2026-12-09
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Mengubah sebagian ADR-0002 dan ADR-0019. `project-commit` tidak di-install global. Sumbernya ada di `skills/project-setup/templates/skills/project-commit/`, dan `project-setup` menyalinnya ke `skills/project-commit/` di setiap Project, sehingga `skills/` Project selalu berisi skill ini. Nama tetap `project-commit`.

## Opsi yang Dipertimbangkan

- **Global dan salinan di Project sekaligus**: ditolak; isi skill ada di dua tempat yang bisa berbeda, dan agent melihat dua skill bernama sama.
- **Tetap global saja**: ditolak; skill ini harus ada di setiap Project sebagai bawaan.
- **Diganti nama tanpa prefix `project-`**: ditolak; nama tetap `project-commit`.

## Konsekuensi

- `skills/` Project tidak lagi hanya berisi Skill Project buatan tim; aturan prefix di `skills/README.md` menyebut `project-commit` sebagai pengecualian.
- Perubahan `project-commit` di repo ini baru sampai ke Project lama setelah folder `skills/project-commit/` dihapus lalu `project-setup` dijalankan lagi, karena `project-setup` hanya menulis path yang belum ada.
- Tim boleh menyesuaikan `project-commit` per Project.
