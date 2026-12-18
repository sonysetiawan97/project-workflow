# Tiket disimpan per folder Fitur

- **Tanggal:** 2026-12-18
- **Sumber:** percakapan 2026-12-18
- **Status:** superseded by ADR-0026
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Menggantikan ADR-0023. Tiket disimpan di `docs/tasks/<divisi>/<fitur>/f-NN-NN-<app>-NN-<slug>.md`: satu folder per Fitur di bawah folder Divisi. `<fitur>` adalah slug kebab-case dari kolom `Nama` tabel `Fitur` di `docs/prd.md`, dan `fondasi` untuk `F-00`, sehingga bisa langsung dipakai sebagai nama branch `feat/<fitur>`. Tidak ada folder app; app hanya ada di nama file. ID Tiket tetap `<divisi>/f-NN-NN-<app>-NN` (ADR-0017).

## Opsi yang Dipertimbangkan

- **Folder per app (ADR-0023)**: ditolak; PM membaca dan mengonfirmasi Tiket per Fitur, sedangkan folder app mencampur Tiket semua Fitur.
- **Folder bernama ID Fitur (`f-01`)**: ditolak; ID tidak terbaca sebagai nama branch `feat/`.
- **Folder Fitur lalu folder app di dalamnya**: ditolak; satu Fitur biasanya hanya punya sedikit Tiket per app, dan nama file sudah memuat app.

## Konsekuensi

- Slug folder ditetapkan saat Tiket pertama Fitur itu dibuat dan tidak diubah walau `Nama` Fitur berganti, supaya path Tiket dan branch tetap. Folder sebuah Fitur ditemukan dari awalan `f-NN-` file Tiket di dalamnya, bukan dari namanya.
- `docs/tasks.md` tetap satu tabel per Divisi; kolom `Path` memuat folder Fitur.
- Tidak ada migrasi untuk Tiket di folder app yang sudah ada; workflow ini selalu dipakai untuk Project baru (ADR-0017).
