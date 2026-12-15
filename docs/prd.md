# PRD: project-test-case

## Problem

Workflow ini berhenti di Tiket `dev`. Belum ada skill yang menurunkan Test Case dari FSD, sehingga Divisi yang menguji menulis Test Case dengan format sendiri, tanpa ID yang bisa ditelusuri ke Sub-Fitur dan Aturan Bisnis, dan tanpa cara melihat Aturan Bisnis mana yang belum diuji. Template yang ada (`test-case` v3.0) memakai ID dari format PRD lain (`REQ-NNN`, `AC-NNN.M`, `EC-N`, `NFR-NNN`) yang tidak ada di workflow ini.

## Goals / Non-Goals

**Goals**

- Skill `project-test-case` menulis Test Case per Sub-Fitur dari FSD, dipetakan ke `BR-NNN` dan Tiket `dev`.
- Daftar Test Case menampilkan Coverage BR per Sub-Fitur dan semua Test Case dalam satu tabel.

**Non-Goals**

- Mencatat hasil eksekusi (`PASS`, `FAIL`, `BLOCKED`, `SKIPPED`).
- Test Case NFR, performa, dan regresi (Template C dari template asal).
- Test Case untuk Fondasi (`F-00`).
- Menulis Test Case sebagai Tiket Divisi `qc`.
- Memberi nomor Kriteria Penerimaan atau Edge Case di FSD.

## Users / Actors

- **Penjalan skill**: anggota Divisi mana pun; mengonfirmasi daftar Test Case per Sub-Fitur.
- **Reviewer**: mengubah Status Test Case dari `draft` ke `ready` secara manual.

## Requirements

1. Skill bernama `project-test-case`, langkah ke-8 workflow, dijalankan setelah `project-task`.
2. Skill berhenti jika `docs/fsd.md` atau `docs/tasks.md` tidak ada; jika FSD berstatus `draft`, skill memberi peringatan lalu lanjut (ADR-0018).
3. Isi Test Case diturunkan dari FSD (alur, Aturan Bisnis, field, state, edge case, Kriteria Penerimaan, Aktor dan Hak Akses). Tiket `dev` hanya dipakai sebagai rujukan.
4. Sub-Fitur `F-00.NN` dilewati.
5. Satu file detail per Sub-Fitur di `docs/test-cases/f-NN-NN-<slug>.md`, hanya berisi blok Test Case.
6. Indeks Daftar Test Case di `docs/test-cases.md` berisi `Project`, `Arti Kode`, `Test Data Global`, `Coverage`, dan tabel semua Test Case (ID, judul, Sub-Fitur, Rujukan, Prioritas, Tipe, Status, path). Indeks dibangun ulang dari file detail setiap run.
7. `Test Data Global` (URL staging, letak kredensial) kosong secara default dan diisi manual; skill tidak menanyakannya, dan isinya dipertahankan saat indeks dibangun ulang. Kolom kredensial hanya berisi letak kredensial, bukan nilainya.
8. ID Test Case berbentuk `TC-01.02-01` (Test Case pertama Sub-Fitur `F-01.02`); tidak pernah dinomori ulang atau dipakai ulang; ID baru mengambil nomor tertinggi di Sub-Fiturnya plus satu.
9. Field setiap Test Case, dalam bahasa Indonesia: `Rujukan`, `Prioritas`, `Tipe`, `Status`, `Prasyarat`, `Langkah`, `Data Uji`, `Hasil yang Diharapkan`, `Kondisi Akhir`, `Catatan` (default "Tidak ada.").
10. `Rujukan` berisi `BR-NNN` yang diuji dan ID Tiket `dev` yang diverifikasi, misalnya `BR-003, dev/f-01-02-api-01`. Edge case tanpa BR dirujuk lewat kutipan teksnya.
11. `Prioritas` bernilai `P1`, `P2`, atau `P3` sesuai definisi Prioritas Test Case di `glossary.md`. Agent mengusulkan, penjalan skill mengonfirmasi.
12. `Tipe` bernilai `fungsional`, `negatif`, atau `keamanan`; `keamanan` diturunkan dari `Aktor dan Hak Akses`.
13. `Status` bernilai `draft`, `ready`, atau `revoked`. Skill menulis `draft` dan `revoked`, tidak pernah `ready`. Yang mengubah Status mengubah file detail dan indeks di edit yang sama.
14. Per Sub-Fitur, agent mengusulkan daftar Test Case (ID, judul, tipe, prioritas, BR yang di-cover), penjalan skill mengoreksi dan mengonfirmasi, lalu semuanya ditulis sekaligus.
15. Test Case basi berstatus `draft` diubah langsung di file. Test Case basi berstatus `ready` menjadi `revoked` tanpa diubah isinya, dan penggantinya ditulis sebagai Test Case baru. Test Case yang BR atau Sub-Fiturnya hilang dari FSD menjadi `revoked` apa pun Status-nya. Tidak ada Test Case yang dihapus.
16. Test Case `revoked` mendapat baris `Catatan` berisi tanggal, alasan, dan ID pengganti bila ada, misalnya `2026-12-15: BR-004 berubah; diganti TC-01.02-05.`
17. Coverage per Sub-Fitur = jumlah BR yang dirujuk Test Case non-`revoked` / total BR Sub-Fitur itu, plus jumlah Test Case non-`revoked`. Sub-Fitur tanpa BR menampilkan "Tidak ada BR." dan tetap wajib punya minimal satu Test Case non-`revoked`.
18. Test Case basi dideteksi dengan dua cara, seperti `project-task`: baris `Riwayat Perubahan` di `docs/fsd.md` yang bertanggal setelah perubahan terakhir file Test Case, dan pembandingan isi FSD dengan isi Test Case di setiap run.
19. `README.md` repo ini diperbarui: baris skill di tabel `Skill`, nama skill di perintah uninstall, dan langkah ke-7 di `Cara Pakai`.
20. Template indeks dan detail milik skill ini, di `skills/project-test-case/templates/docs/`. `SKILL.md` berbahasa Inggris; template dan isi Artefak berbahasa Indonesia (ADR-0008).

## Acceptance Criteria

1. Menjalankan skill di Project tanpa `docs/tasks.md` berhenti dengan pesan untuk menjalankan `project-task`.
2. Menjalankan skill dengan FSD `draft` menampilkan peringatan dan tetap menghasilkan Test Case.
3. Setelah run, setiap Sub-Fitur FSD (kecuali `F-00`) punya file di `docs/test-cases/`, dan `docs/test-cases.md` punya satu baris tabel per Test Case.
4. Tidak ada Test Case yang ditulis skill dengan Status `ready`.
5. Mengubah sebuah BR di FSD lalu menjalankan skill lagi: Test Case `draft` yang merujuknya berubah di tempat; Test Case `ready` yang merujuknya menjadi `revoked` dengan `Catatan` yang menyebut ID pengganti.
6. Mengisi `Test Data Global` manual lalu menjalankan skill lagi tidak menghapus isinya.
7. Tidak ada `{{` tersisa di file Test Case atau indeks yang ditulis skill; sel `Test Data Global` yang belum diisi kosong, bukan placeholder.
8. Tidak ada ID Test Case yang muncul dua kali.

## Constraints / Assumptions

- ID dan istilah mengikuti `glossary.md`: Test Case, Prioritas Test Case, Daftar Test Case.
- Keputusan artefak tersendiri, pemetaan ke `BR-NNN`, dan aturan `revoked`: ADR-0022.
- Kriteria Penerimaan dan Edge Case di FSD tetap tidak bernomor; template FSD tidak diubah.
- Satu Artefak, satu Template, satu Skill Pemilik (ADR-0007); `project-setup` tidak membuat `docs/test-cases/`.

## Companion Docs

Tidak ada: repo ini kumpulan skill markdown tanpa database, endpoint, atau halaman.

## Changelog

<!-- newest first -->

- **2026-12-15** — Requirement 17 diperjelas (Sub-Fitur tanpa BR), requirement 18 (deteksi Test Case basi) dan 19 (README) ditambah; template jadi requirement 20. Keputusan sebelum spec.
- **2026-12-15** — PRD pertama: skill `project-test-case` dari sesi grilling 2026-12-15 (Q1–Q25), menyesuaikan template `test-case` v3.0 ke ID workflow ini (`F-NN.NN`, `BR-NNN`). Lihat ADR-0022.
