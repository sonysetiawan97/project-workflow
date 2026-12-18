# Tiket disimpan per folder app

- **Tanggal:** 2026-12-17
- **Sumber:** percakapan 2026-12-17
- **Status:** superseded by ADR-0025
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Mengubah sebagian ADR-0015. Tiket disimpan di `docs/tasks/<divisi>/<app>/f-NN-NN-<app>-NN-<slug>.md`: satu folder per app di bawah folder Divisi, termasuk saat Project hanya punya satu app. ID Tiket tetap `<divisi>/f-NN-NN-<app>-NN` (ADR-0017).

## Opsi yang Dipertimbangkan

- **Folder per app hanya bila app lebih dari satu**: ditolak; skill hilir harus memahami dua bentuk, dan semua Tiket harus dipindah saat app kedua ditambahkan.
- **Tetap datar di folder Divisi**: ditolak; Tiket dari beberapa app bercampur dalam satu folder.

## Konsekuensi

- Nama app tetap ada di nama file, jadi nama file tetap diawali ID Tiket.
- `docs/tasks.md` tetap satu tabel per Divisi; kolom `Path` memuat folder app.
- Tidak ada migrasi untuk Tiket datar yang sudah ada; workflow ini selalu dipakai untuk Project baru (ADR-0017).
