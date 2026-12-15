# Spec: project-test-case

Sumber: keputusan sesi grilling 2026-12-15 (Q1–Q25), ditambah `docs/prd.md` yang membahas Fitur yang sama. Spec ini catatan keputusan untuk sesi baru, jadi tidak mengandalkan konteks percakapan apa pun.

## Problem Statement

Workflow `project-*` berakhir di Tiket `dev`. Belum ada skill yang menurunkan Test Case dari FSD. Akibatnya, anggota tim yang menguji menulis Test Case dengan format masing-masing, tanpa ID yang bisa ditelusuri ke Sub-Fitur, Aturan Bisnis, atau Tiket, dan tanpa cara melihat Aturan Bisnis yang belum diuji. Template yang tersedia (`test-case` v3.0) memakai ID dari format PRD lain (`REQ-NNN`, `AC-NNN.M`, `EC-N`, `NFR-NNN`) yang tidak ada di workflow ini.

## Solution

Skill Workflow baru, `project-test-case`, menjadi langkah ke-8 setelah `project-task` dan boleh dijalankan anggota Divisi mana pun. Untuk setiap Sub-Fitur di FSD, agent mengusulkan daftar Test Case. Penjalan skill mengoreksi dan mengonfirmasi daftar itu, lalu skill menulis satu file detail per Sub-Fitur di `docs/test-cases/`. Indeks Daftar Test Case di `docs/test-cases.md` menampilkan Coverage BR per Sub-Fitur dan semua Test Case dalam satu tabel. Setiap Test Case dipetakan ke `BR-NNN` dan ke Tiket `dev` yang diverifikasinya. Reviewer menandai Test Case `ready` secara manual. Saat FSD berubah, Test Case basi yang masih `draft` diubah langsung, sedangkan yang sudah `ready` dibatalkan dengan Status `revoked` lalu diganti Test Case baru.

## User Stories

1. Sebagai penjalan skill, saya ingin menjalankan `/project-test-case` setelah `project-task`, supaya Test Case tersusun dari FSD yang sama dengan Tiket `dev`.
2. Sebagai penjalan skill dari Divisi mana pun (`qc`, `dev`, `ui-ux`, atau Divisi lain), saya ingin boleh menjalankan skill ini, supaya penulisan Test Case tidak bergantung pada satu Divisi.
3. Sebagai penjalan skill, saya ingin skill berhenti dan menyebut `project-fsd` jika `docs/fsd.md` belum ada, supaya Test Case tidak ditulis tanpa sumber.
4. Sebagai penjalan skill, saya ingin skill berhenti dan menyebut `project-task` jika `docs/tasks.md` belum ada, supaya `Rujukan` ke Tiket `dev` selalu bisa diisi.
5. Sebagai penjalan skill, saya ingin hanya diberi peringatan saat FSD masih `draft`, supaya pekerjaan tidak terblokir menunggu approval (ADR-0018).
6. Sebagai penjalan skill, saya ingin Sub-Fitur `F-00.NN` dilewati, supaya tidak ada Test Case tanpa sumber di FSD.
7. Sebagai penjalan skill, saya ingin agent mengusulkan daftar Test Case per Sub-Fitur (ID, judul, Tipe, Prioritas, BR yang di-cover), supaya saya cukup mengoreksi, tidak menulis dari nol.
8. Sebagai penjalan skill, saya ingin semua Test Case satu Sub-Fitur ditulis sekaligus setelah saya mengonfirmasi daftarnya, supaya file tidak berisi usulan yang belum disetujui.
9. Sebagai penjalan skill, saya ingin setiap Test Case diturunkan dari alur, Aturan Bisnis, field, state, edge case, Kriteria Penerimaan, dan `Aktor dan Hak Akses` di FSD, supaya Test Case bisa ditulis tanpa menunggu dev (ADR-0005).
10. Sebagai penguji, saya ingin satu file per Sub-Fitur di `docs/test-cases/f-NN-NN-<slug>.md`, supaya nama file sejalan dengan Tiket dan mudah dicari.
11. Sebagai penguji, saya ingin ID seperti `TC-01.02-01`, supaya Sub-Fitur sebuah Test Case langsung terbaca dari ID-nya.
12. Sebagai penguji, saya ingin ID Test Case tidak pernah dinomori ulang atau dipakai ulang, supaya rujukan ke Test Case lama tidak berpindah arti.
13. Sebagai penguji, saya ingin `Rujukan` setiap Test Case menyebut `BR-NNN` dan ID Tiket `dev` yang diverifikasi, supaya saya tahu aturan dan pekerjaan mana yang diuji.
14. Sebagai penguji, saya ingin edge case tanpa BR dirujuk lewat kutipan teksnya, supaya edge case tetap tercakup walau FSD tidak memberinya nomor.
15. Sebagai penguji, saya ingin `Prioritas` bernilai `P1`, `P2`, atau `P3` sesuai definisi di glossary, supaya urutan pengujian sebelum rilis jelas.
16. Sebagai penguji, saya ingin `Tipe` bernilai `fungsional`, `negatif`, atau `keamanan`, supaya uji hak akses dari `Aktor dan Hak Akses` terpisah dari uji alur.
17. Sebagai penguji, saya ingin setiap Test Case punya `Prasyarat`, `Langkah` (satu aksi teramati per langkah), `Data Uji` (nilai spesifik), `Hasil yang Diharapkan` (terukur), dan `Kondisi Akhir`, supaya Test Case bisa dijalankan tanpa bertanya.
18. Sebagai PM atau lead, saya ingin indeks `docs/test-cases.md` menampilkan Coverage per Sub-Fitur (BR ter-cover/total dan jumlah Test Case), supaya Aturan Bisnis yang belum diuji terlihat.
19. Sebagai PM atau lead, saya ingin Sub-Fitur tanpa BR menampilkan "Tidak ada BR." di Coverage, supaya tidak muncul angka 0/0 yang menyesatkan.
20. Sebagai PM atau lead, saya ingin satu tabel semua Test Case di indeks (ID, judul, Sub-Fitur, Rujukan, Prioritas, Tipe, Status, path), supaya status pengujian terlihat di satu tempat.
21. Sebagai penguji, saya ingin mengisi `Test Data Global` (URL staging, letak kredensial) secara manual, dan isinya tidak terhapus saat skill dijalankan lagi.
22. Sebagai penguji, saya ingin kolom kredensial hanya berisi letak kredensial, supaya rahasia tidak ikut ter-commit.
23. Sebagai reviewer, saya ingin menjadi satu-satunya yang mengubah Status ke `ready`, supaya `ready` berarti sudah di-review orang lain.
24. Sebagai reviewer, saya ingin perubahan Status ditulis di file detail dan di indeks dalam edit yang sama, supaya keduanya tidak berbeda.
25. Sebagai penjalan skill, saya ingin Test Case basi berstatus `draft` diubah langsung, supaya draf yang belum di-review tidak menumpuk versi.
26. Sebagai reviewer, saya ingin Test Case basi berstatus `ready` menjadi `revoked` dengan isi utuh dan diganti Test Case baru, supaya yang sudah saya review tidak berubah diam-diam.
27. Sebagai penguji, saya ingin Test Case yang BR atau Sub-Fiturnya hilang dari FSD menjadi `revoked`, bukan dihapus, supaya jejaknya tetap ada.
28. Sebagai penguji, saya ingin `Catatan` Test Case `revoked` berisi tanggal, alasan, dan ID pengganti, misalnya `2026-12-15: BR-004 berubah; diganti TC-01.02-05.`
29. Sebagai PM atau lead, saya ingin Test Case `revoked` tetap tercantum di indeks tetapi tidak dihitung di Coverage, supaya Coverage hanya mencerminkan Test Case yang berlaku.
30. Sebagai penjalan skill, saya ingin skill mendeteksi Test Case basi dari baris `Riwayat Perubahan` FSD yang lebih baru daripada file Test Case dan dari pembandingan isi, supaya perubahan FSD tidak terlewat.
31. Sebagai penjalan skill, saya ingin skill memeriksa hasilnya sendiri sebelum selesai (tidak ada `{{`, tidak ada ID ganda, tidak ada `ready` yang ditulis skill, indeks dan file detail cocok), supaya kesalahan tertangkap di sesi yang sama.
32. Sebagai anggota tim, saya ingin `README.md` repo ini mencantumkan skill baru di tabel `Skill`, perintah uninstall, dan langkah ke-7 `Cara Pakai`, supaya skill ini bisa ditemukan dan di-install.
33. Sebagai anggota tim, saya ingin istilah yang dipakai sama dengan `glossary.md` (Test Case, Prioritas Test Case, Daftar Test Case), supaya tidak ada sinonim seperti "skenario".

## Implementation Decisions

- **Skill baru** `project-test-case`, Skill Workflow yang di-install global seperti enam skill lain (bukan Skill Project bawaan seperti `project-commit`). `disable-model-invocation: true`, sama dengan skill `project-*` lain. `SKILL.md` berbahasa Inggris; percakapan, template, dan Artefak berbahasa Indonesia (ADR-0008).
- **Struktur `SKILL.md`** mengikuti `project-task`: `Language`, `Templates`, tabel aturan Test Case, lalu `Process` dengan langkah bernomor yang masing-masing punya kalimat "Done when".
- **Dua template milik skill ini** (ADR-0007), tidak disalin `project-setup`:
  - indeks Daftar Test Case untuk `docs/test-cases.md`;
  - file detail per Sub-Fitur untuk `docs/test-cases/f-NN-NN-<slug>.md`, berisi blok Test Case berulang.
- **Field blok Test Case**, berurutan: `Rujukan`, `Prioritas`, `Tipe`, `Status`, `Prasyarat`, `Langkah`, `Data Uji` (tabel Field/Nilai), `Hasil yang Diharapkan`, `Kondisi Akhir`, `Catatan` (default "Tidak ada."). Judul blok: `### TC-NN.NN-NN <judul>`. File detail tidak punya tabel Coverage atau Traceability; keduanya ada di indeks.
- **Section indeks**: `Project` (disalin dari `docs/project.md`, seperti `docs/tasks.md`), `Arti Kode` (`TC-NN.NN-NN`, `P1`/`P2`/`P3`, tiga Tipe, `draft`/`ready`/`revoked`, plus kode yang sudah ada di `docs/tasks.md`), `Test Data Global` (tabel URL staging dan letak kredensial, sel kosong secara default), `Coverage` (satu baris per Sub-Fitur), lalu tabel semua Test Case.
- **Pembangunan ulang indeks**: setiap run mengganti indeks dari file detail, kecuali section `Test Data Global` yang diambil dari indeks lama bila ada.
- **ID**: `TC-<fitur>.<sub-fitur>-<urutan>`, misalnya `TC-01.02-01`. Test Case baru mengambil nomor tertinggi di Sub-Fiturnya plus satu, termasuk nomor yang sudah `revoked`.
- **Prioritas**: `P1` untuk alur utama dan Aturan Bisnis Fitur `must`; `P2` untuk uji negatif dan edge case Fitur `must` serta alur utama Fitur `should`; `P3` untuk sisanya. Agent mengusulkan, penjalan skill mengonfirmasi.
- **Status**: skill menulis `draft` dan `revoked`, tidak pernah `ready`.
- **Langkah proses**:
  1. **Check**: `glossary.md`, `docs/project.md`, `docs/fsd.md`, dan `docs/tasks.md` ada; FSD `draft` hanya memunculkan peringatan. Skill membaca ADR di `architectures/adr/`, FSD, PRD (untuk prioritas Fitur), Tiket `dev`, dan Test Case yang sudah ada. Antrean = Sub-Fitur tanpa Test Case non-`revoked`, BR tanpa Test Case, dan Test Case basi; urutannya must, should, could, lalu urutan PRD, seperti `project-task`.
  2. **Propose**: per Sub-Fitur, agent mengusulkan daftar Test Case, penjalan skill mengoreksi dan mengonfirmasi, lalu semuanya ditulis sekaligus. Test Case basi ditangani dengan aturan `draft` dan `revoked`.
  3. **Index**: indeks dibangun ulang, lalu pengecekan mekanis dijalankan dan hasilnya dilaporkan.
- **Deteksi basi**: (a) baris `Riwayat Perubahan` di `docs/fsd.md` yang bertanggal setelah perubahan terakhir file Test Case; (b) pembandingan isi: BR yang dirujuk hilang atau berubah, Kriteria Penerimaan atau edge case yang dikutip tidak cocok lagi, Sub-Fitur keluar dari FSD.
- **Penyelesaian Sub-Fitur**: setiap Sub-Fitur non-`F-00` punya minimal satu Test Case non-`revoked`, dan setiap `BR-NNN` di Sub-Fitur itu dirujuk minimal satu Test Case non-`revoked`.
- **Istilah baru** yang dibutuhkan Project ditulis ke `glossary.md` Project oleh skill ini (ADR-0010).
- **FSD butuh perubahan** (misalnya edge case yang tidak bisa diuji karena perilakunya tidak disebut): skill berhenti, menyimpan yang sudah ditulis, dan menyebut `project-fsd`, sama seperti `project-task`.
- **README repo**: tabel `Skill` mendapat baris urutan 8 (`project-test-case`, Divisi mana pun, `docs/test-cases.md` dan `docs/test-cases/`, tersedia); perintah uninstall mendapat nama skill baru; `Cara Pakai` mendapat langkah ke-7.
- **Alasan desain** (Artefak tersendiri, bukan Tiket `qc`; pemetaan ke `BR-NNN`; aturan `revoked`) tercatat di ADR-0022.

## Testing Decisions

- Test yang baik di sini memeriksa **file yang ditulis skill**, bukan isi atau kata-kata `SKILL.md`.
- **Seam tunggal**: menjalankan `/project-test-case` dari awal sampai akhir di sebuah Project contoh. Project contoh berisi `docs/project.md`, `glossary.md`, `docs/prd.md`, `docs/fsd.md` (dua Fitur, satu `must` dan satu `should`; satu Sub-Fitur dengan beberapa `BR-NNN` dan satu Sub-Fitur tanpa BR), `docs/tasks.md` beserta Tiket `dev`, dan `architectures/overview.md` dengan baris `F-00`.
- **Pengecekan per run** (shell, sesuai AC 1–8 di PRD):
  - tanpa `docs/tasks.md`, skill berhenti dan menyebut `project-task`;
  - FSD `draft` memunculkan peringatan, dan skill tetap menulis Test Case;
  - setiap Sub-Fitur non-`F-00` punya file; tidak ada file untuk `F-00`;
  - tidak ada `{{`; tidak ada ID ganda; tidak ada `ready` yang ditulis skill;
  - setiap baris indeks punya blok di file detail, dan sebaliknya;
  - Sub-Fitur tanpa BR menampilkan "Tidak ada BR.".
- **Skenario run ulang**: isi `Test Data Global` manual, ubah satu Test Case jadi `ready`, ubah satu BR di FSD dan tambahkan baris `Riwayat Perubahan`, lalu jalankan skill lagi. Hasil yang diharapkan:
  - Test Case `draft` yang merujuk BR itu berubah di tempat;
  - Test Case `ready` menjadi `revoked`, dengan `Catatan` yang menyebut ID pengganti;
  - Test Case `revoked` tidak dihitung di Coverage;
  - `Test Data Global` tetap utuh.
- **Pengecekan mandiri**: pengecekan mekanis yang sama ditulis di "Done when" pada `SKILL.md`, supaya skill memverifikasi hasilnya setiap run.
- **Contoh yang sudah ada**: langkah `Verify` di `project-setup` (pengecekan `test -f`), pengecekan parser YAML di `project-contract`, dan syarat "Done when" di `project-task` (ID di `Diblokir oleh` ada, tidak ada `{{`). Repo ini belum punya folder test atau fixture.

## Out of Scope

- Mencatat hasil eksekusi (`PASS`, `FAIL`, `BLOCKED`, `SKIPPED`, `EXECUTED`).
- Test Case NFR, performa, dan regresi (Template C dari template asal), karena PRD dan FSD tidak punya `NFR-NNN`.
- Test Case untuk Fondasi (`F-00`).
- Test Case sebagai Tiket Divisi `qc`, termasuk Tiket untuk menjalankan uji.
- Memberi nomor Kriteria Penerimaan atau Edge Case di FSD (`KP-NNN`, `EC-NNN`), dan mengubah template FSD.
- Tautan `Test Plan`, karena Artefak itu tidak ada di workflow ini.
- Skala prioritas `must/should/could` untuk Test Case; Test Case memakai `P1`/`P2`/`P3`.
- Skill yang menanyakan atau mengisi `Test Data Global`.
- Menghapus file Test Case dalam kondisi apa pun.
- Pola "satu Test Case per stream" dari template asal; konfirmasi dilakukan per Sub-Fitur.
- Menyalin template ini ke Project lewat `project-setup`.

## Further Notes

- Template asal: `~/Downloads/template-test-case.md` (skill `test-case` v3.0). Pemetaannya: `REQ-NNN` jadi Sub-Fitur `F-NN.NN`; `AC`/`EC` jadi `BR-NNN` atau kutipan edge case; `Mapped To` jadi `Rujukan`; Traceability per file dan Coverage mini-table jadi indeks `docs/test-cases.md`; Template C dibuang.
- Istilah sudah ada di `glossary.md` repo ini: Test Case, Prioritas Test Case, Daftar Test Case. Sebuah Project baru mendapat istilah itu kalau skill menulisnya ke `glossary.md` Project saat dijalankan, karena template glossary di `project-setup` tidak berubah.
- "Langkah ke-8" mengikuti urutan setup, grilling, prd, fsd, architecture, contract, task, test-case. `project-commit` tetap di luar urutan.
- Project lama tidak perlu migrasi; `docs/test-cases/` baru dibuat saat skill pertama kali dijalankan.
