<!--
Template glosarium: sama dengan skills/project-setup/templates/glossary.md.
-->
# project-workflow

Kumpulan skill yang membangun project dari nol sampai Tiket siap dikerjakan, dengan dokumen berbahasa Indonesia.

## Istilah

**Project**:
Repo aplikasi yang dibangun dengan workflow ini, berisi `architectures/`, `contracts/`, `skills/`, `docs/`, dan `apps/`.
_Hindari_: Repo, aplikasi

**ID Project**:
UUID v4 yang dibuat sekali oleh `project-setup` dan disimpan di `docs/project.md`; tidak pernah berubah.
_Hindari_: Project key, kode project

**Peserta**:
Anggota tim sebuah Project, dicatat per email di `docs/project.md`; Role dan Divisi boleh kosong.
_Hindari_: Member, anggota, user

**Artefak**:
Dokumen yang ditulis sebuah skill ke dalam Project, misalnya PRD, FSD, ADR, atau Tiket.
_Hindari_: Output, file, dokumen hasil

**Template**:
Kerangka heading dan field yang wajib diikuti persis oleh sebuah Artefak.
_Hindari_: Format, contoh

**Template Bersama**:
Template yang dipakai lebih dari satu skill (ADR, glossary) dan disalin ke Project oleh `project-setup`.
_Hindari_: Template global

**Skill Pemilik**:
Satu-satunya skill yang boleh menulis sebuah Artefak; glossary dan ADR tidak punya Skill Pemilik dan ditulis oleh skill yang sedang berjalan.
_Hindari_: Writer, owner

**Divisi**:
Kelompok kerja yang mengerjakan Tiket secara paralel; default `dev`, `qc`, `ui-ux`.
_Hindari_: Tim, departemen

**Fitur**:
Kemampuan produk yang didaftarkan di PRD dengan ID `F-01`; `F-00` dicadangkan untuk Fondasi.
_Hindari_: Modul, feature

**Fondasi**:
Fitur cadangan `F-00` berisi pekerjaan teknis yang dibutuhkan banyak Fitur, misalnya migration awal; Sub-Fitur-nya didaftarkan di `architectures/overview.md`, bukan di PRD.
_Hindari_: Groundwork, setup, init

**Sub-Fitur**:
Bagian dari sebuah Fitur dengan ID `F-01.01`, dispesifikasikan di FSD, atau di `architectures/overview.md` untuk Fondasi; setiap Fitur punya minimal satu.
_Hindari_: Sub-feat, sub-modul, child feature

**Aturan Bisnis**:
Aturan perilaku sistem di FSD dengan ID global `BR-001`.
_Hindari_: Business rule, rule

**Tiket**:
Satu unit kerja kecil satu Divisi untuk satu Sub-Fitur dan satu Aplikasi, disimpan di `docs/tasks/<divisi>/<app>/<fitur>/f-NN-NN-<app>-NN-<slug>.md` (`<fitur>` slug `Nama` Fitur, `fondasi` untuk `F-00`) dan dirujuk `<divisi>/f-NN-NN-<app>-NN`, misalnya `dev/f-01-02-api-01`.
_Hindari_: Issue, task, sub-task

**Daftar Task**:
`docs/tasks.md`, overview PM berisi arti kode rujukan dan tabel semua Tiket dengan Status yang disalin dari file Tiket.
_Hindari_: Tracker, backlog, task utama

**Test Case**:
Spesifikasi satu uji yang bisa dijalankan, berisi prasyarat, langkah, data, dan hasil yang diharapkan, yang diturunkan dari FSD dan dipetakan ke Aturan Bisnis.
_Hindari_: Skenario, scenario, kasus uji, test scenario

**Prioritas Test Case**:
Urgensi menjalankan sebuah Test Case: `P1` alur utama dan Aturan Bisnis Fitur `must`, `P2` uji negatif dan edge case Fitur `must` serta alur utama Fitur `should`, `P3` sisanya.
_Hindari_: Prioritas (tanpa keterangan), severity

**Daftar Test Case**:
`docs/test-cases.md`, indeks berisi Test Data Global, Coverage per Sub-Fitur, dan tabel semua Test Case dengan Status yang disalin dari file detail.
_Hindari_: Test plan, test suite, traceability matrix

**Skeleton**:
Codebase awal yang menjadi dasar sebuah app, misalnya `node-bono`, `go-bono`, atau `laravel`, beserta tabel, konvensi, dan kontrak tetap bawaannya; dipilih per app lewat ADR dan diringkas di `architectures/skeleton.md`.
_Hindari_: Boilerplate, template, starter

**Contract**:
Spesifikasi OpenAPI antar-app di `contracts/` yang wajib diikuti kode.
_Hindari_: Kontrak, API spec

**Cakupan**:
Field ADR yang menyebut wilayah keputusan: `product`, `architecture`, `contract`, atau sebuah Divisi.
_Hindari_: Scope

**Pemutus**:
Role yang memutuskan isi sebuah ADR.
_Hindari_: Decider

**Skill Workflow**:
Skill `project-*` dari repo ini, di-install global oleh setiap anggota tim, kecuali `project-commit` yang disalin `project-setup` ke `skills/` Project.
_Hindari_: Skill global

**Skill Project**:
Skill khusus satu Project yang disimpan di folder `skills/` Project itu.
_Hindari_: Skill lokal

**Setup Token**:
Placeholder huruf besar seperti `{{PROJECT_NAME}}` yang diisi `project-setup`.
_Hindari_: Variabel
