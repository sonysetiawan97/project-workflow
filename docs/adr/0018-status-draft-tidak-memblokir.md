# Status draft tidak memblokir skill hilir

- **Tanggal:** 2026-12-08
- **Sumber:** percakapan 2026-12-08
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Mengubah sebagian ADR-0003 dan ADR-0011. `project-fsd`, `project-architecture`, dan `project-contract` tetap berjalan walaupun Artefak hulunya (`docs/prd.md` atau `docs/fsd.md`) masih `Status: draft`. Skill memberi peringatan bahwa hulunya belum final, lalu lanjut. Field `Status` dan langkah approve di PRD dan FSD tetap ada sebagai penanda. Konfirmasi di dalam sesi tidak berubah: recap grilling oleh PM, file `architectures/` dan `contracts/` oleh tech lead, dan Tiket oleh PM.

## Opsi yang Dipertimbangkan

- **Gate `approved` dipertahankan**: ditolak; alur terblokir menunggu satu approval walaupun hilir sudah bisa mulai.
- **Field `Status` dan langkah approve dihapus**: ditolak; tim kehilangan penanda dokumen mana yang sudah final.
- **Skill bertanya dulu apakah lanjut**: ditolak; menambah satu pertanyaan di setiap run tanpa mengubah hasilnya.

## Konsekuensi

- Artefak hilir bisa dibangun dari PRD atau FSD yang masih berubah. Perubahan sesudahnya tertangkap lewat pengecekan `Riwayat Perubahan` yang sudah ada di `project-contract` dan `project-task`.
