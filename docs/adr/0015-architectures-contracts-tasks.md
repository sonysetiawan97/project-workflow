# `architectures/`, `contracts/`, dan `docs/tasks/`; semua ADR di `architectures/adr/`

- **Tanggal:** 2026-11-30
- **Sumber:** sesi grilling prd-docs-generator, `docs/adr/0014-struktur-workspace-architectures-contracts-tasks.md` di repo itu
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Menggantikan ADR-0002, ADR-0005, ADR-0006, dan bagian Tiket dari ADR-0007. Folder project `architecture/` dan `contract/` menjadi `architectures/` dan `contracts/`. Semua ADR project, termasuk Cakupan `product`, ada di `architectures/adr/` dengan satu urutan nomor; templatenya `architectures/adr/README.md`. `docs/tracker/` dihapus dan diganti Daftar Task `docs/tasks.md` plus Tiket `docs/tasks/<divisi>/f-NN-NN-<slug>.md` (dirujuk `<divisi>/f-NN-NN`), ditulis skill baru `project-task` oleh PM setelah `project-contract`, untuk Divisi `dev` saja di versi ini. Template Tiket dan Daftar Task milik `project-task`, bukan Template Bersama. Status Tiket ditulis di file Tiket sebagai sumber kebenaran dan disalin ke Daftar Task karena PM butuh overview.

## Opsi yang Dipertimbangkan

- **ADR product tetap di `docs/adr/`**: ditolak; dua lokasi ADR membuat ADR mudah terlewat dibaca.
- **Tiket per folder fitur (`docs/tracker/<divisi>/<fitur>/`)**: ditolak; folder datar dengan `f-NN` di nama file cukup, dan ID Tiket langsung menyebut Fitur.
- **Status hanya di Daftar Task**: ditolak; Tiket dikerjakan per file, jadi Status ikut file Tiket.

## Konsekuensi

- Project lama dengan path lama tidak dimigrasi; project itu dibuat ulang.
- Yang mengubah Status Tiket wajib mengubah kolom Status di `docs/tasks.md` di edit yang sama; setiap run `project-task` menyamakan ulang indeks dari file Tiket.
- Tiket berstatus selain `todo` tidak diubah saat PRD atau FSD berubah; perubahannya menjadi Tiket baru dengan Komentar bertanggal di Tiket lama.
- Folder bernama teknis `architectures/` kini juga menyimpan ADR product.
