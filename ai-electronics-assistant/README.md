# AI Electronics Assistant

Aplikasi web untuk membantu pengguna mencari dan memahami datasheet komponen elektronika, khususnya regulator tegangan. Sistem menggabungkan pencarian dokumen, ekstraksi PDF, parameter terstruktur, kalkulasi deterministik, dan penjelasan teknis berbasis sumber.

> Dokumentasi ini merangkum implementasi awal yang tercatat di repository serta laporan pengembangan lanjutan yang diberikan selama pengerjaan. Status fitur lanjutan perlu dicocokkan dengan source code pada branch ini sebelum dijadikan klaim rilis.

## Prinsip desain

**Deterministic grounding:** nilai numerik spesifikasi harus berasal dari tabel parameter terstruktur yang memiliki referensi datasheet atau dari kalkulasi program yang eksplisit. Retrieval dokumen digunakan untuk menemukan kutipan dan mendukung penjelasan. Model bahasa tidak boleh mengarang nilai spesifikasi. Jika dokumen/bukti tidak tersedia, aplikasi harus menyatakannya.

## Fitur yang tercatat

- Chat teknis untuk komponen yang didukung.
- Pencarian parameter minimum, tipikal, maksimum, kondisi uji, dan sumber.
- Kalkulasi disipasi daya regulator linear: `PD = (Vin - Vout) × Iout`.
- Estimasi temperatur junction: `TJ = TA + RθJA × PD`.
- Pemeriksaan headroom/dropout.
- Pencarian dokumen berbasis BM25, normalisasi istilah, dan ekspansi sinonim.
- Pemrosesan PDF, pemetaan halaman, section-aware chunking, dan conditional OCR pada pengembangan lanjutan.
- Upload dokumen PDF/CSV/TXT dengan pembatasan ukuran dan validasi tipe berkas.

Fitur OCR lanjutan dan pengembangan fase 2.x dicatat dalam [PROGRESS.md](PROGRESS.md). Pastikan source code pada branch ini sudah memuat implementasi tersebut sebelum menganggapnya tersedia pada checkout ini.

## Teknologi

- Python dan Flask (backend/API).
- HTML, CSS, JavaScript vanilla (frontend).
- BM25 dan normalisasi teks (retrieval).
- pypdfium2 (ekstraksi PDF).
- pytest dan skrip testset (pengujian).
- python-dotenv untuk konfigurasi lokal.

## Struktur project

```text
ai-electronics-assistant/
├── backend/
├── frontend/
├── services/
├── data/
│   ├── documents/
│   ├── uploads/
│   ├── docs_meta.json
│   ├── parameter.csv
│   └── set-uji.csv
├── tests/
├── docs/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Menjalankan aplikasi (Windows PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python backend\app.py
```

Buka `http://127.0.0.1:5000`. Jika aktivasi PowerShell diblokir, gunakan interpreter langsung:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe backend\app.py
```

## Konfigurasi rahasia

Salin `.env.example` menjadi `.env` secara lokal, lalu isi API key milik sendiri jika model bahasa digunakan. **Jangan pernah commit `.env`, API key, token, password, private key, cookie, atau kredensial lain.** File `.env.example` hanya boleh berisi placeholder. Lihat [docs/SECURITY.md](docs/SECURITY.md).

## Pengujian

Jalankan test yang tersedia pada checkout lokal:

```powershell
python tests\run_testset.py
python -m pytest tests
```

Nama suite dan hasil pengujian yang pernah dilaporkan dirangkum di [docs/TESTING.md](docs/TESTING.md). Jalankan ulang pada commit yang akan dinilai; hasil historis bukan bukti bahwa commit terbaru telah lulus.

## Datasheet

Metadata dokumen rujukan disimpan di `data/docs_meta.json`. PDF datasheet dikecualikan oleh aturan `.gitignore`; dapatkan dokumen dari sumber resmi produsen dan patuhi ketentuan distribusinya. Jangan mengunggah ulang PDF ke repository publik tanpa memastikan hak distribusinya.

## Dokumentasi tambahan

- [Progress dan riwayat fase](PROGRESS.md)
- [Arsitektur sistem](docs/ARCHITECTURE.md)
- [Strategi dan hasil pengujian](docs/TESTING.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](docs/CHANGELOG.md)
- [Keamanan dan privasi](docs/SECURITY.md)
