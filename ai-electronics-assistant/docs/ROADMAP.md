# Roadmap Pengembangan

## Prioritas 1 — Fase 2.5 Comprehensive Testing

Selesaikan validasi menyeluruh sebelum menambah fitur besar baru.

1. Regression test seluruh suite.
2. Retrieval quality evaluation (precision/recall atau metrik ranking yang disepakati).
3. Validasi deterministic grounding dan citation.
4. Uji PDF digital, scan, dan dokumen campuran.
5. Pasang dan validasi OCR engine nyata.
6. Upload/security testing.
7. Concurrency dan end-to-end testing.
8. Pengukuran latency dan penggunaan memori.
9. Simpan laporan uji yang terikat pada commit hash.

## Prioritas 2 — Penyempurnaan data dan jawaban

- Audit setiap baris parameter terhadap datasheet resmi.
- Pastikan satuan, kondisi uji, rentang min/typ/max, dan halaman benar.
- Pertahankan status belum diverifikasi jika bukti belum cukup.
- Uji pertanyaan Indonesia/Inggris, variasi penulisan komponen, dan pertanyaan lanjutan.

## Prioritas 3 — Finalisasi tugas besar

- Dokumentasi instalasi dan penggunaan sesuai implementasi.
- Screenshot/demo aplikasi yang aktual.
- Dokumentasi arsitektur dan pengujian.
- Audit keamanan dan secret.
- Deployment jika diminta rubrik.
- Persiapkan skenario demonstrasi dan laporan akhir.

## Kriteria siap dinilai

- Aplikasi dapat dijalankan dari instruksi README.
- Fitur inti dapat didemonstrasikan.
- Hasil parameter dan penjelasan memiliki sumber yang dapat ditelusuri.
- Test suite dapat dijalankan ulang.
- Tidak ada credential atau data privat di repository.
- README, PROGRESS, dan source code menggambarkan kondisi yang sama.

Persentase progres akhir harus dihitung dari rubrik tugas besar yang disepakati, bukan dari jumlah commit atau file.
