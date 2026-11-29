# Strategi Pengujian

## Tujuan

Memastikan parser dan normalizer konsisten, retrieval relevan, pemetaan halaman akurat, OCR terisolasi, dan perubahan baru tidak merusak perilaku baseline.

## Hasil historis yang dilaporkan

| Suite | Hasil |
|---|---:|
| `tests/run_testset.py` | 10/10 status sesuai harapan |
| `tests/test_parser.py` | 18/18 |
| `tests/test_normalizer.py` | 38/38 |
| `tests/test_section_chunking.py` | 9/9 |
| `tests/test_page_mapping.py` | 8/8 |
| `tests/test_ocr.py` | 16/16 |
| `tests/test_concurrency.py` | Lulus; jumlah tidak tercatat |

Hasil di atas berasal dari laporan tahap yang berbeda. Ini bukan hasil satu eksekusi gabungan dan tidak membuktikan semua jawaban teknis benar. Baseline testset memeriksa status yang diharapkan; isi jawaban tetap perlu dinilai terhadap sumber/kunci.

## Jalankan ulang pada checkout lokal

```powershell
python tests\run_testset.py
python -m pytest tests\test_parser.py
python -m pytest tests\test_normalizer.py
python -m pytest tests\test_section_chunking.py
python -m pytest tests\test_page_mapping.py
python -m pytest tests\test_ocr.py
python -m pytest tests\test_concurrency.py
```

Sesuaikan nama file dengan suite yang benar-benar tersedia di branch aktif.

## Rencana Fase 2.5 — Comprehensive Testing

- **Regression:** jalankan semua suite dalam environment bersih.
- **Retrieval quality:** ukur relevansi hasil pencarian bahasa Indonesia dan Inggris.
- **Grounding:** pastikan angka kuantitatif bersumber dari tabel atau kalkulasi.
- **Citation:** validasi dokumen, kutipan, physical page, dan printed page.
- **PDF/OCR:** uji PDF digital, scan, campuran, kosong, rusak, dan multi-page.
- **OCR runtime:** pasang engine nyata dan uji pada scan sungguhan; fake worker saja tidak cukup.
- **Upload/security:** ukuran, magic bytes, ekstensi palsu, file corrupt, nama file, dan sanitasi.
- **Concurrency:** akses chat/search saat indexing/upload berjalan.
- **End-to-end:** browser → Flask → services → data → jawaban.
- **Performance:** indexing time, query latency, memory, dan overhead OCR.

## Kriteria lulus

- Tidak ada regresi pada baseline.
- Kegagalan test ditelusuri dan didokumentasikan.
- Sumber dan nomor halaman jawaban dapat diverifikasi.
- OCR nyata diuji terpisah dari unit test stub.
- Hasil disimpan bersama tanggal, commit hash, versi Python, dependency, dan perintah.
