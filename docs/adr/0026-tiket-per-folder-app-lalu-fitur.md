# Tiket disimpan per folder app, lalu per folder Fitur

- **Tanggal:** 2026-12-18
- **Sumber:** percakapan 2026-12-18
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Menggantikan ADR-0025. Tiket disimpan di `docs/tasks/<divisi>/<app>/<fitur>/f-NN-NN-<app>-NN-<slug>.md`: di bawah folder Divisi ada satu folder per app, termasuk saat Project hanya punya satu app, dan di dalamnya satu folder per Fitur. `<fitur>` adalah slug kebab-case dari kolom `Nama` tabel `Fitur` di `docs/prd.md`, dan `fondasi` untuk `F-00`; slug yang sama dipakai di setiap folder app dan menjadi nama branch `feat/<fitur>` di repo app. ID Tiket tetap `<divisi>/f-NN-NN-<app>-NN` (ADR-0017).

## Opsi yang Dipertimbangkan

- **Folder Fitur tanpa folder app (ADR-0025)**: ditolak; setiap app punya repo sendiri (ADR-0014), jadi dev mengerjakan Tiket per app, dan Tiket satu app harus terkumpul di satu folder.
- **Folder app tanpa folder Fitur (ADR-0023)**: ditolak; Tiket semua Fitur bercampur, dan folder tidak bisa jadi basis branch `feat/`.
- **Folder Fitur lalu folder app**: ditolak; dev satu app harus membuka setiap folder Fitur untuk melihat pekerjaannya.
- **Folder bernama ID Fitur (`f-01`)**: ditolak; ID tidak terbaca sebagai nama branch `feat/`.

## Konsekuensi

- Nama app dan ID Fitur tetap ada di nama file, jadi nama file tetap diawali ID Tiket.
- Slug folder Fitur ditetapkan saat Tiket pertama Fitur itu dibuat dan tidak diubah walau `Nama` Fitur berganti. Folder Fitur yang sudah ada ditemukan dari awalan `f-NN-` file Tiket di dalamnya; folder app baru untuk Fitur itu memakai slug yang sama.
- `docs/tasks.md` tetap satu tabel per Divisi; kolom `Path` memuat folder app dan Fitur.
- Tidak ada migrasi untuk Tiket di bentuk folder lama; workflow ini selalu dipakai untuk Project baru (ADR-0017).
