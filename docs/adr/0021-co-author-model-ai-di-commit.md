# Trailer `Co-Authored-By` untuk model AI di commit Project

- **Tanggal:** 2026-12-15
- **Sumber:** percakapan 2026-12-15
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Menambah ADR-0019. Bila agent AI menulis atau mengubah file yang di-commit, `project-commit` menambah trailer `Co-Authored-By: <nama model> <email noreply penyedia>`, misalnya `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`, satu baris per model. Commit yang seluruhnya ditulis manusia tidak memakai trailer ini.

## Opsi yang Dipertimbangkan

- **Selalu ditambahkan**: ditolak; commit yang hanya dijalankan lewat agent, tanpa isi dari AI, tidak perlu co-author.
- **Nama vendor saja tanpa model**: ditolak; nama model menunjukkan versi yang menulis perubahan.

## Konsekuensi

- Format `Co-Authored-By` dikenali GitHub dan GitLab, jadi model tampil sebagai co-author.
- Project lama baru mendapat aturan ini setelah `skills/project-commit/` dihapus lalu `project-setup` dijalankan lagi (ADR-0020).
