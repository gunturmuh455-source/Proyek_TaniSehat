# Menjalankan Backend Tani Sehat

## 1. Persiapan

Dari folder `backend`:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Database SQLite dimigrasikan otomatis saat modul API dimuat. Untuk menyiapkan database secara manual:

```bash
python database.py
```

## 2. Jalankan API

```bash
# Buat secret token acak terlebih dahulu dan simpan di environment.
# PowerShell:
$env:TANI_SEHAT_TOKEN_SECRET = [Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
uvicorn main:app --host 0.0.0.0 --port 8000
```

Dokumentasi API: `http://127.0.0.1:8000/docs`
Pemeriksaan database: `http://127.0.0.1:8000/health/db`

## 3. Hubungkan Flutter

- Android Emulator: default `http://10.0.2.2:8000`
- Flutter Web / desktop lokal: default `http://127.0.0.1:8000`
- HP Android fisik: gunakan IP LAN komputer yang menjalankan backend, misalnya:

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8000
```

Pastikan HP dan komputer berada di jaringan yang sama dan firewall mengizinkan koneksi TCP port 8000. Untuk penggunaan produksi, gunakan HTTPS dan nonaktifkan HTTP cleartext Android.

## Catatan keamanan

Jangan memakai nilai default `TANI_SEHAT_TOKEN_SECRET` untuk deployment. Password diproses dengan PBKDF2 di backend. Token saat ini disimpan di memori aplikasi Flutter sehingga pengguna perlu login kembali setelah aplikasi ditutup; integrasi penyimpanan token aman masih menjadi pekerjaan lanjutan.
