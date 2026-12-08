# Fitur dipecah jadi Sub-Fitur di FSD

- **Tanggal:** 2026-12-08
- **Sumber:** percakapan 2026-12-08
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Mengubah sebagian ADR-0011. `project-fsd` memecah setiap Fitur PRD jadi satu atau lebih Sub-Fitur dengan ID `F-NN.NN`. Agent mengusulkan pecahannya, lalu PM/BA mengonfirmasi. PRD tetap per Fitur. Section Fitur berisi `Tujuan` dan tabel `Daftar Sub-Fitur` (ID, nama, deskripsi singkat). Setiap Sub-Fitur punya `Deskripsi` satu paragraf dan semua subsection spesifikasi: alur, aturan bisnis, field, state, edge case, kriteria penerimaan, dan catatan UI. Fitur kecil tetap punya tepat satu Sub-Fitur, supaya FSD hanya punya satu bentuk. Operasi contract di-tag dengan ID Sub-Fitur. Setiap Tiket milik satu Sub-Fitur dan satu Aplikasi, dan ID-nya memuat keduanya: `<divisi>/f-<fitur>-<sub-fitur>-<app>-<nomor>`, misalnya `dev/f-01-02-api-01` untuk Tiket pertama Sub-Fitur `F-01.02` di app `api`. Satu Sub-Fitur boleh punya banyak Tiket. Pekerjaan fondasi (migration awal, auth middleware) masuk Fitur cadangan `F-00 Fondasi`, yang tidak tercantum di PRD; Sub-Fitur-nya didaftarkan tech lead di section `Fondasi` pada `architectures/overview.md` lewat `project-architecture`.

## Opsi yang Dipertimbangkan

- **Sub-Fitur ditetapkan di PRD**: ditolak; pemecahan adalah detail fungsional, sedangkan PRD membahas cakupan.
- **Sub-Fitur opsional**: ditolak; skill hilir harus memahami dua bentuk FSD.
- **ID `F-01-01`**: ditolak; mudah tertukar dengan ID Tiket.
- **Satu Sub-Fitur satu Tiket**: ditolak; Sub-Fitur sering menyentuh beberapa app, padahal FSD ditulis sebelum apps diketahui, sehingga Tiket tidak bisa dijaga kecil.
- **Pekerjaan fondasi sebagai Fitur di PRD**: ditolak; PM belum tahu kebutuhannya saat PRD ditulis, sehingga PRD harus diulang setelah arsitektur.
- **Nomor Tiket urut per Fitur tanpa Sub-Fitur dan app**: ditolak; penelusuran FSD ke Tiket butuh tabel pemetaan tambahan.

## Konsekuensi

- Tidak ada migrasi dari FSD atau Tiket format lama; workflow ini selalu dipakai untuk Project baru.
- Setiap Sub-Fitur yang memanggil service punya minimal satu operasi ber-tag ID-nya.
- Nomor terakhir ID Tiket dihitung per Sub-Fitur, app, dan Divisi: Tiket baru mengambil nomor tertinggi plus satu.
- Aturan ukuran Tiket (satu Aplikasi, paling lama satu hari kerja) tetap berlaku.
- `project-fsd` menetapkan `Tujuan` Fitur, mengusulkan pecahan Sub-Fitur untuk dikonfirmasi PM/BA, lalu mewawancarai tiap Sub-Fitur. Sub-Fitur baru mengambil nomor tertinggi plus satu dalam Fiturnya; nomor yang dihapus tidak dipakai ulang.
- `F-00` tidak tercantum di FSD. `project-task` mewajibkan minimal satu Tiket `dev` untuk setiap Sub-Fitur di FSD dan di section `Fondasi`.
- Baris Konsekuensi ADR `FSD perlu diubah:` menyebut `F-NN.NN`, atau `F-NN` untuk perubahan di level Fitur (mengubah sebagian ADR-0016).
