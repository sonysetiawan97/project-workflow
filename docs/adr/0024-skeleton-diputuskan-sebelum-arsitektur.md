# Skeleton diputuskan dan dibaca sebelum arsitektur ditulis

- **Tanggal:** 2026-12-18
- **Sumber:** masukan tech lead poc-vms setelah Tiket `dev/f-00-02` (`vms-management-api`, `node-bono`), 2026-12-18
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

`project-architecture` menanyakan Skeleton setiap app saat menulis `overview.md` dan mencatatnya sebagai ADR, termasuk "Tanpa Skeleton". Bawaan Skeleton dibaca dari kodenya dan diringkas di file baru `architectures/skeleton.md`; `data-model.md` menandai setiap tabel dan kolom `Bawaan`, `Tambahan`, atau `Diubah ADR-NNNN`. Setiap penyimpangan dari Skeleton diputuskan tech lead sebagai ADR di tahap arsitektur atau contract, sebelum Tiket dibuat. Agen yang mengerjakan Tiket tidak menulis ADR dan tidak mengubah dokumen root Project; konflik membuat Tiket `blocked`.

## Opsi yang Dipertimbangkan

- **Bawaan Skeleton ditulis di `stack.md`**: ditolak; `stack.md` berisi teknologi dan versi, sedangkan bawaan Skeleton adalah tabel dan konvensi yang dirujuk `data-model.md`, contract, dan Tiket.
- **Konflik diselesaikan dev saat implementasi**: ditolak; di `f-00-02` agen dev mengubah `data-model.md` dan ADR Skeleton sendiri tanpa keputusan tech lead.
- **Pemeriksaan kesesuaian dengan script**: ditolak; skema Skeleton berbeda per framework. Pemeriksaan membandingkan `data-model.md` dan contract dengan `skeleton.md`, yang ditulis dari kode Skeleton.

## Konsekuensi

- `architectures/` berisi lima file; `project-contract` dan `project-task` membaca kelimanya.
- `skeleton.md` hanya bisa ditulis bila kode Skeleton sudah ada di `apps/<app>/` atau salinan lokalnya; tanpa itu `project-architecture` berhenti.
- Pekerjaan kode untuk penyimpangan masuk `Fondasi`, jadi dev mengerjakannya lewat Tiket biasa.
- Aturan agen dev di `AGENTS.md` Project harus diikuti skill dev di repo lain (`ss-agents`); repo ini tidak mengubahnya.
