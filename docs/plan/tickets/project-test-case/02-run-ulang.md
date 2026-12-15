# 02 — Run ulang: Test Case basi dan Test Data Global yang dipertahankan

- **Tanggal:** 2026-12-15
- **Status:** done (unverified: run ulang di Project contoh, perlu sesi interaktif)
- **Diblokir oleh:** 01 — Run pertama
- **Sumber:** `docs/spec/project-test-case.md`, `docs/prd.md`, ADR-0022
- **Selesai:** 2026-12-15 · /Volumes/workspace/ss/skills/project-workflow@uncommitted

## Yang Dibangun

Skill dijalankan lagi setelah FSD berubah. Skill mendeteksi Test Case basi dengan dua cara: baris `Riwayat Perubahan` di FSD yang lebih baru daripada file Test Case, dan pembandingan isi (BR yang dirujuk hilang atau berubah, kutipan edge case tidak cocok lagi, Sub-Fitur keluar dari FSD). Test Case basi berstatus `draft` diubah langsung di file. Test Case basi berstatus `ready` menjadi `revoked` tanpa diubah isinya, lalu penggantinya ditulis sebagai Test Case baru. Test Case yang BR atau Sub-Fiturnya hilang menjadi `revoked`, apa pun Status-nya. Tidak ada file Test Case yang dihapus. `Test Data Global` yang sudah diisi manual tetap utuh saat indeks dibangun ulang.

Uji dengan Project contoh dari tiket 01. Sebelum skill dijalankan lagi: isi `Test Data Global` secara manual, ubah satu Test Case jadi `ready`, ubah satu BR di FSD, dan tambahkan baris `Riwayat Perubahan`.

## Kriteria Penerimaan

- [ ] Test Case `draft` yang merujuk BR yang berubah diubah langsung di file, dan ID-nya tetap.
- [ ] Test Case `ready` yang merujuk BR yang berubah menjadi `revoked` dengan isi utuh, dan `Catatan`-nya berisi tanggal, alasan, dan ID pengganti, misalnya `2026-12-15: BR-004 berubah; diganti TC-01.02-05.`
- [ ] ID pengganti adalah nomor tertinggi di Sub-Fiturnya plus satu, dengan nomor `revoked` ikut dihitung.
- [ ] Test Case yang BR atau Sub-Fiturnya dihapus dari FSD menjadi `revoked`, dan filenya tidak dihapus.
- [ ] Test Case `revoked` tetap muncul di tabel indeks tetapi tidak dihitung di Coverage.
- [ ] Isi `Test Data Global` sama persis dengan isi sebelum skill dijalankan lagi.
- [ ] Skill tidak menulis Status `ready`, dan pengecekan mandiri dari tiket 01 tetap lolos.
