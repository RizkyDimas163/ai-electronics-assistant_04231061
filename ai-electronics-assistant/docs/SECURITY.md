# Keamanan dan Privasi

## Jangan pernah commit

- `.env` dan konfigurasi lokal yang berisi rahasia.
- API key, access token, refresh token, webhook secret.
- Password, kredensial database, private key, SSH key.
- Cookie/session, data pengguna, file upload privat.
- Log, dump database, atau backup yang mengandung informasi sensitif.

## Konfigurasi lokal

1. Salin `.env.example` menjadi `.env`.
2. Isi secret hanya di mesin lokal atau secret manager.
3. Pastikan `.env` masuk ke `.gitignore`.
4. Isi `.env.example` hanya dengan placeholder, bukan nilai asli.

## Pemeriksaan sebelum push

```powershell
git status --short
git diff --cached
git ls-files
```

Periksa staged files sebelum commit. Jangan mengunggah `.venv/`, cache, upload privat, atau kredensial.

Jika secret pernah masuk riwayat Git, segera cabut/rotasi secret di penyedia layanan. Menghapus file pada commit terbaru saja tidak menghapus paparan pada riwayat sebelumnya.

## Datasheet dan data

PDF datasheet tidak otomatis bebas untuk didistribusikan ulang. Periksa hak distribusi dan ketentuan produsen. Repository dapat menyimpan metadata dan tautan resmi bila redistribusi PDF tidak diizinkan.

Dokumen ini adalah panduan operasional, bukan audit keamanan formal.
