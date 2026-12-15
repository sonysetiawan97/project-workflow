# 01 — Run pertama: Test Case dan Daftar Test Case dari Project baru

- **Tanggal:** 2026-12-15
- **Status:** done
- **Diblokir oleh:** Tidak ada — bisa langsung dimulai
- **Sumber:** `docs/spec/project-test-case.md`, `docs/prd.md`, ADR-0022
- **Selesai:** 2026-12-15 · /Volumes/workspace/ss/skills/project-workflow@uncommitted

## Yang Dibangun

Skill Workflow baru `project-test-case` dengan dua template miliknya: indeks Daftar Test Case dan file detail per Sub-Fitur. Penjalan skill dari Divisi mana pun mengetik `/project-test-case` di Project yang sudah punya FSD dan Tiket `dev` tetapi belum punya Test Case. Skill memeriksa prasyarat, lalu mengerjakan Sub-Fitur satu per satu: Fitur `must` dulu, lalu `should`, lalu `could`, dan di dalam tiap prioritas mengikuti urutan PRD; `F-00` dilewati. Untuk setiap Sub-Fitur, agent mengusulkan daftar Test Case (ID, judul, Tipe, Prioritas, BR yang di-cover). Setelah penjalan mengonfirmasi, skill menulis file detail Sub-Fitur itu sekaligus. Terakhir, skill membangun indeks Daftar Test Case dan menjalankan pengecekan mandiri.

Uji dengan Project contoh di scratchpad (tidak di-commit). Isinya: `docs/project.md`, `glossary.md`, `docs/prd.md`, `docs/fsd.md` (satu Fitur `must` dan satu `should`; satu Sub-Fitur dengan beberapa BR dan satu Sub-Fitur tanpa BR), `docs/tasks.md` beserta Tiket `dev`, dan `architectures/overview.md` yang punya baris `F-00`.

## Kriteria Penerimaan

- [ ] `SKILL.md` berbahasa Inggris, memakai `disable-model-invocation: true`, dan strukturnya mengikuti `project-task` (Language, Templates, aturan Test Case, Process dengan "Done when" di setiap langkah).
- [ ] Template indeks dan template detail berbahasa Indonesia dan menjadi milik skill ini; `project-setup` tidak berubah.
- [ ] Dijalankan tanpa `docs/tasks.md`, skill berhenti dan menyebut `project-task`. Dijalankan tanpa `docs/fsd.md`, skill berhenti dan menyebut `project-fsd`.
- [ ] Jika FSD berstatus `draft`, skill memberi peringatan dan tetap menulis Test Case.
- [ ] Setiap Sub-Fitur non-`F-00` punya satu file detail; Sub-Fitur `F-00` tidak punya file.
- [ ] Setiap blok Test Case memakai ID `TC-NN.NN-NN` dan berisi field `Rujukan` (`BR-NNN` dan ID Tiket `dev`), `Prioritas` (`P1`/`P2`/`P3`), `Tipe` (`fungsional`/`negatif`/`keamanan`), `Status` `draft`, `Prasyarat`, `Langkah`, `Data Uji`, `Hasil yang Diharapkan`, `Kondisi Akhir`, dan `Catatan`, dalam urutan itu.
- [ ] Setiap `BR-NNN` di setiap Sub-Fitur dirujuk minimal satu Test Case.
- [ ] Indeks berisi Project, Arti Kode, `Test Data Global` dengan sel kosong, Coverage per Sub-Fitur (Sub-Fitur tanpa BR menampilkan "Tidak ada BR."), dan satu baris tabel untuk setiap Test Case.
- [ ] Pengecekan mandiri lolos: tidak ada `{{`, tidak ada ID ganda, tidak ada Status `ready`, dan setiap baris indeks punya blok di file detail (begitu pula sebaliknya).
