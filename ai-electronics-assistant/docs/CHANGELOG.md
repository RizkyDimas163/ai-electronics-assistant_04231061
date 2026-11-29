# Changelog

Ringkasan ini disusun dari laporan implementasi yang diberikan selama pengembangan. Periksa commit dan source code untuk memastikan perubahan ada pada branch yang sedang digunakan.

## Fondasi awal
- Aplikasi web Flask dan frontend.
- Parameter terstruktur dan kalkulasi regulator.
- BM25 retrieval untuk dokumen.
- Baseline testset 10 pertanyaan.
- Prinsip angka spesifikasi dari tabel parameter atau kalkulasi deterministik.

## Fase 1 — Stabilitas inti
- Perbaikan thread-safety retrieval.
- Parser parameter Vin, Vout, Iout, dan TA.
- Graceful handling folder dokumen kosong.
- Rate limiter memory cleanup.
- Parser test dilaporkan 18/18 lulus.

## Fase 2.1 — Normalisasi teks
- Normalisasi teks dan tokenisasi.
- Kanonisasi satuan dan sinonim bilingual.
- Perbaikan ambiguitas MΩ dan mΩ.
- Normalizer test dilaporkan 38/38 lulus.

## Fase 2.2 — Section-aware chunking
- Chunking mempertahankan konteks section.
- Test dilaporkan 9/9 lulus.

## Fase 2.3 — Page mapping
- Pemetaan halaman fisik dan halaman tercetak.
- Audit enam datasheet / 203 halaman.
- Test dilaporkan 8/8 lulus.

## Fase 2.4 — Conditional OCR
- OCR kondisional pada halaman scan/bergambar dengan teks digital yang tidak memadai.
- Warning ketika OCR gagal.
- Worker diisolasi dengan multiprocessing spawn dan timeout.
- Test OCR dilaporkan 16/16 lulus.
- OCR engine nyata masih perlu diuji pada PDF scan sungguhan.

## Fase 2.5
- Comprehensive Testing masih menjadi pekerjaan berikutnya pada laporan terakhir.
