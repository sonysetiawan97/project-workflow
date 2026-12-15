# Daftar Test Case

Indeks semua Test Case. File detail di `docs/test-cases/` adalah sumber kebenaran: kolom `Status` di sini disalin dari field `Status` file detail. Hanya reviewer yang mengubah `Status` menjadi `ready`, dan ia mengubahnya di file detail dan di indeks ini dalam edit yang sama. Test Case `revoked` tetap tercantum di tabel tetapi tidak dihitung di Coverage.

## Project

- **ID Project:** {{ID Project dari `docs/project.md`}}
- **Nama:** {{nama project}}
- **Deskripsi:** {{deskripsi project}}
- **Peserta:** {{email Peserta, dipisah koma}}

## Arti Kode

| Kode | Arti | Sumber |
|---|---|---|
| `F-NN.NN` | Sub-Fitur, misalnya `F-01.02`: Sub-Fitur kedua dari Fitur `F-01` | `Daftar Sub-Fitur` di `docs/fsd.md` |
| `BR-NNN` | Aturan Bisnis (Business Rule), misalnya `BR-003`; nomor global, bukan per Fitur | `docs/fsd.md` |
| `<divisi>/f-NN-NN-<app>-NN` | ID Tiket, misalnya `dev/f-01-02-api-01` | `docs/tasks.md` |
| `TC-NN.NN-NN` | ID Test Case, misalnya `TC-01.02-01`: Test Case pertama untuk Sub-Fitur `F-01.02`; tidak pernah dinomori ulang atau dipakai ulang | `docs/test-cases/f-NN-NN-<slug>.md` |
| `P1` | Prioritas: alur utama dan Aturan Bisnis Fitur `must` | field `Prioritas` Test Case |
| `P2` | Prioritas: uji negatif dan edge case Fitur `must`, serta alur utama Fitur `should` | field `Prioritas` Test Case |
| `P3` | Prioritas: sisanya | field `Prioritas` Test Case |
| `fungsional` | Tipe: menguji alur dan Aturan Bisnis | field `Tipe` Test Case |
| `negatif` | Tipe: menguji input atau kondisi yang harus ditolak | field `Tipe` Test Case |
| `keamanan` | Tipe: menguji hak akses dari `Aktor dan Hak Akses` | field `Tipe` Test Case |
| `draft` | Status: ditulis skill, belum di-review | field `Status` Test Case |
| `ready` | Status: sudah di-review reviewer | field `Status` Test Case |
| `revoked` | Status: dibatalkan karena FSD berubah; alasan dan pengganti ada di `Catatan` | field `Status` Test Case |

## Test Data Global

Diisi manual oleh penguji; skill tidak mengisi atau menghapusnya. Kolom kredensial hanya berisi letak kredensial (misalnya nama entri di password manager), bukan kredensialnya.

| URL Staging | Letak Kredensial |
|---|---|
|  |  |

## Coverage

| Sub-Fitur | Coverage BR | Jumlah Test Case |
|---|---|---|
| {{F-01.01 nama sub-fitur}} | {{BR ter-cover/total BR, misalnya 3/4; atau "Tidak ada BR."}} | {{jumlah Test Case non-`revoked`}} |

## Test Case

| ID | Judul | Sub-Fitur | Rujukan | Prioritas | Tipe | Status | Path |
|---|---|---|---|---|---|---|---|
| {{TC-01.01-01}} | {{judul Test Case}} | {{F-01.01}} | {{BR-001, dev/f-01-01-api-01}} | {{P1}} | {{fungsional}} | {{draft}} | {{`docs/test-cases/f-01-01-<slug>.md`}} |
