# Arsitektur Sistem

## Gambaran umum

Sistem menggunakan pola web client–server.

```text
Browser (HTML/CSS/JavaScript)
  ├── Chat interface
  ├── Parameter search/comparison
  └── Document management
          │ HTTP
          ▼
Flask API (backend/app.py)
  ├── Chat orchestration (services/chat.py)
  ├── Parameter data (services/parameters.py)
  └── Retrieval (services/retrieval.py)
       ├── PDF/text extraction
       ├── Normalization/tokenization
       ├── Chunking and page metadata
       ├── Conditional OCR (services/ocr.py, fase lanjutan)
       └── BM25 search
          │
          ▼
Data files
  ├── data/parameter.csv
  ├── data/docs_meta.json
  ├── data/set-uji.csv
  ├── data/documents/
  └── data/uploads/
```

Diagram merangkum desain yang tercatat; verifikasi modul dan jalur aktual pada checkout sebelum menjadikannya dokumentasi implementasi final.

## Komponen

- **Frontend:** antarmuka chat, pencarian parameter, perbandingan komponen, pengelolaan dokumen, dan pengaturan.
- **Flask API:** menerima request, validasi input, rate limiting, dan menghubungkan layanan.
- **Chat service:** klasifikasi intent, parsing, lookup parameter, kalkulasi deterministik, dan penjelasan berbasis sumber.
- **Parameter service:** membaca data parameter terstruktur. Angka spesifikasi harus berasal dari tabel tervalidasi atau kalkulasi eksplisit.
- **Retrieval service:** ekstraksi dokumen, normalisasi, chunking, indeks BM25, dan pengembalian kutipan beserta metadata halaman.
- **OCR service:** pada fase lanjutan, OCR kondisional digunakan untuk halaman scan yang tidak memiliki teks digital memadai.

## Alur lookup parameter

1. Pengguna mengajukan pertanyaan.
2. Sistem mengidentifikasi komponen dan parameter.
3. Parser mengekstrak konteks/nilai input.
4. Parameter service mencari data pada tabel.
5. Jika dibutuhkan, sistem menjalankan rumus deterministik.
6. Jawaban menampilkan nilai, kondisi uji, status verifikasi, dan sumber.

## Alur penjelasan datasheet

1. Pertanyaan dinormalisasi dan sinonim diperluas.
2. BM25 mencari chunk relevan.
3. Sistem mempertahankan identitas dokumen dan informasi halaman.
4. Penjelasan dibentuk dari bukti retrieval (LLM hanya jika dikonfigurasi).
5. Jawaban menyertakan sumber yang dapat ditelusuri.

## Prinsip deterministic grounding

- Jangan menghasilkan angka spesifikasi tanpa sumber.
- Bedakan nilai minimum, tipikal, maksimum, dan kondisi uji.
- Bedakan halaman fisik PDF dari nomor halaman tercetak.
- Jangan membuat kutipan atau nomor halaman yang tidak ditemukan.
- Jika dokumen tidak tersedia, nyatakan dokumen belum tersedia.

## Batasan yang perlu diperhatikan

Status implementasi fase lanjutan, OCR runtime, autentikasi, persistence multi-user, dan deployment harus diverifikasi terhadap kode aktif. Jangan mengasumsikan fitur tersedia hanya karena tercantum pada roadmap.
