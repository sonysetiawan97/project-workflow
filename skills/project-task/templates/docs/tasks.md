# Daftar Task

Overview semua Tiket. File Tiket adalah sumber kebenaran: kolom `Status` di sini disalin dari field `Status` file Tiket. Yang mengubah `Status` sebuah Tiket juga mengubah kolom `Status` Tiket itu di sini, di edit yang sama. Tiket siap dikerjakan jika semua Tiket di `Diblokir oleh` berstatus `done`. Komentar Tiket ditambahkan di bawah `## Komentar` file Tiket, terbaru paling bawah, diawali tanggal `YYYY-MM-DD`.

## Project

- **ID Project:** {{ID Project dari `docs/project.md`}}
- **Nama:** {{nama project}}
- **Deskripsi:** {{deskripsi project}}
- **Peserta:** {{email Peserta, dipisah koma}}

## Arti Kode

| Kode | Arti | Sumber |
|---|---|---|
| `F-NN` | Fitur, misalnya `F-01`; `F-00` adalah Fondasi | tabel `Fitur` di `docs/prd.md`; `F-00` di `architectures/overview.md` |
| `F-NN.NN` | Sub-Fitur, misalnya `F-01.02`: Sub-Fitur kedua dari Fitur `F-01` | `Daftar Sub-Fitur` di `docs/fsd.md`; `F-00.NN` di tabel `Fondasi` `architectures/overview.md` |
| `BR-NNN` | Aturan Bisnis (Business Rule), misalnya `BR-003`; nomor global, bukan per Fitur | `docs/fsd.md` |
| `ADR-NNNN` | catatan keputusan, misalnya `ADR-0002` | `architectures/adr/NNNN-<slug>.md` |
| `<divisi>/f-NN-NN-<app>-NN` | ID Tiket, misalnya `dev/f-01-02-api-01`: Tiket pertama Divisi `dev` untuk Sub-Fitur `F-01.02` di app `api` | `docs/tasks/<divisi>/<app>/<fitur>/f-NN-NN-<app>-NN-<slug>.md`; `<fitur>` adalah slug `Nama` Fitur, `fondasi` untuk `F-00`, dan nama branch `feat/<fitur>` |
| `todo` | Status: belum dikerjakan | field `Status` Tiket |
| `in-progress` | Status: sedang dikerjakan | field `Status` Tiket |
| `blocked` | Status: menunggu Tiket lain atau informasi | field `Status` Tiket |
| `review` | Status: selesai dikerjakan, menunggu review | field `Status` Tiket |
| `done` | Status: selesai dan diterima | field `Status` Tiket |

## {{divisi}}

| ID | Judul | Sub-Fitur | Aplikasi | Status | Diblokir oleh | Path |
|---|---|---|---|---|---|---|
| {{dev/f-01-01-api-01}} | {{judul Tiket}} | {{F-01.01}} | {{folder di `apps/`}} | {{status dari file Tiket}} | {{ID Tiket, atau "Tidak ada."}} | {{`docs/tasks/dev/api/<fitur>/f-01-01-api-01-<slug>.md`}} |
