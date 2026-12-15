# Test Case sebagai Artefak tersendiri, dipetakan ke Aturan Bisnis

- **Tanggal:** 2026-12-15
- **Sumber:** percakapan 2026-12-15
- **Status:** accepted
- **Cakupan:** architecture
- **Pemutus:** pemilik repo

## Keputusan

Skill baru `project-test-case`, dijalankan Divisi mana pun setelah `project-task`, menulis Test Case sebagai Artefak tersendiri di `docs/test-cases/`, bukan sebagai Tiket Divisi `qc`. Test Case diturunkan dari FSD. Tiket `dev` hanya menjadi rujukan. Setiap Test Case dipetakan ke `BR-NNN`, dan Coverage dihitung per Sub-Fitur sebagai jumlah BR yang ter-cover dibanding total BR. Kriteria Penerimaan dan Edge Case di FSD tetap tidak bernomor.

## Opsi yang Dipertimbangkan

- **Test Case sebagai Tiket `qc`**: ditolak; Tiket adalah unit kerja satu Aplikasi dan paling lama satu hari kerja dengan Status `todo`…`done`, sedangkan Test Case adalah spesifikasi uji.
- **Test Case diturunkan dari Kriteria Penerimaan tiap Tiket**: ditolak; QC harus bisa menulis Test Case dari FSD tanpa menunggu dev (ADR-0005).
- **`project-fsd` memberi nomor Kriteria Penerimaan (`KP-NNN`) dan Edge Case (`EC-NNN`)**: ditolak; template FSD dan FSD yang sudah ada berubah, padahal setiap baris Kriteria Penerimaan sudah menyebut `BR-NNN`.

## Konsekuensi

- Edge Case tanpa `BR-NNN` dirujuk lewat kutipan teksnya, sehingga rujukan itu bisa putus saat FSD berubah.
- Fondasi (`F-00`) tidak punya Test Case karena tidak punya section di FSD.
- Template NFR dan regresi dari template asal tidak dipakai, karena PRD dan FSD tidak punya sumbernya.
- Test Case tidak pernah dihapus. Test Case basi berstatus `ready`, atau yang BR atau Sub-Fiturnya hilang dari FSD, menjadi `revoked`, dan alasannya ditulis di `Catatan`; perubahan isi ditulis sebagai Test Case baru. Test Case basi berstatus `draft` diubah langsung di file.
