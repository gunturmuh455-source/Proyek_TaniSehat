# Pembaruan Database Tani Sehat (SQLite)

## Isi perubahan

- SQLite tetap memakai `tani_sehat.db` yang lama.
- Hanya tiga tanaman aktif: tomat, jagung, kedelai.
- Tepat 22 kelas model; nama kelas (`class_name`) dipertahankan persis agar indeks output model tidak berubah.
- Informasi penyakit: nama awam, kondisi, gejala, penyebab, deskripsi, dan 76 langkah penanganan awal.
- Katalog awal 7 produk disalin dari data contoh Flutter. Harga/stok adalah data contoh aplikasi dan semua produk diberi `status_verifikasi='perlu_verifikasi'`.
- Pengguna, alamat, keranjang, pesanan, detail pesanan, dan pembayaran.
- Relasi penyakit-produk untuk rekomendasi kategori awal. Relasi ini bukan klaim khasiat/registrasi produk.
- Riwayat prediksi lama dipertahankan. Satu riwayat kentang yang lama dipindahkan ke `riwayat_prediksi_arsip`, sehingga tidak muncul sebagai tanaman aktif.
- Migrasi tercatat di `schema_migrations` dan seed dapat dijalankan berulang.

## Backup sebelum migrasi

Dari folder `backend`:

```bash
copy tani_sehat.db tani_sehat_backup.db
```

Linux/macOS:

```bash
cp tani_sehat.db tani_sehat_backup.db
```

## Jalankan migrasi dan seed

```bash
python database.py
```

Perintah ini aman dijalankan ulang. Output ringkas yang diharapkan:

```text
plants: tomat, jagung, kedelai
disease_classes: 22
products: 7
migrations: [1, 2]
```

## Instalasi backend

Gunakan Python yang kompatibel dengan TensorFlow, lalu:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

```bash
pip install -r requirements.txt
```

Set secret token sebelum menjalankan server. Contoh Windows PowerShell:

```powershell
$env:TANI_SEHAT_TOKEN_SECRET="ganti-dengan-random-secret-panjang"
```

Linux/macOS:

```bash
export TANI_SEHAT_TOKEN_SECRET="ganti-dengan-random-secret-panjang"
```

Jalankan dari folder `backend`:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

Dokumentasi: http://127.0.0.1:8000/docs

## Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/health/db` | Ringkasan database |
| GET | `/plants` | Tiga tanaman aktif |
| POST | `/predict` | Prediksi foto; simpan riwayat |
| GET | `/history` | Riwayat tamu lama atau riwayat milik token |
| GET | `/diseases?plant=tomat` | Daftar kelas penyakit |
| GET | `/diseases/{id}` | Detail penyakit, penanganan, produk terkait |
| GET | `/products` | Katalog produk |
| GET | `/products/{kode}` | Detail produk |
| POST | `/auth/register` | Registrasi pengguna |
| POST | `/auth/login` | Login dan token Bearer |
| GET | `/auth/me` | Profil pengguna |
| GET/POST | `/addresses` | Daftar/tambah alamat |
| GET | `/cart` | Keranjang pengguna |
| POST | `/cart/items` | Tambah produk ke keranjang |
| DELETE | `/cart/items/{kode}` | Hapus item keranjang |
| POST | `/orders` | Checkout dan pengurangan stok transaksional |
| GET | `/orders` | Daftar pesanan pengguna |

Endpoint pengguna memerlukan header `Authorization: Bearer <token>`.

### Contoh alur

1. `POST /auth/register` dengan JSON `{"nama":"Nama","email":"email@example.com","password":"minimal8karakter"}`.
2. Simpan token dari respons.
3. Tambah alamat lewat `POST /addresses` dengan header Bearer.
4. Tambahkan produk lewat `POST /cart/items` dengan JSON `{"produk_kode":"p1","jumlah":1}`.
5. Checkout lewat `POST /orders` dengan JSON `{"alamat_id":1,"metode_pembayaran":"COD"}`.

## Catatan penting sebelum produksi

- Deskripsi gejala/penyebab/penanganan yang di-seed adalah panduan awal berbasis nama kelas, bukan diagnosis laboratorium. Validasi dengan ahli/penyuluh pertanian.
- Harga, promo, stok, dan nama produk berasal dari data contoh Flutter. Verifikasi dengan barang dan pemasok sebenarnya sebelum transaksi nyata.
- Jangan mengisi dosis pestisida secara perkiraan. Ikuti label produk terdaftar, komoditas sasaran, dan arahan penyuluh.
- Token saat ini ditandatangani HMAC dan berlaku 30 hari. Gunakan secret acak yang kuat dan HTTPS; rotasi secret akan membatalkan token lama.
- Flutter `ApiService` sudah memiliki fungsi untuk endpoint backend dan deteksi telah diarahkan ke `/predict`. UI login, katalog, keranjang, checkout, alamat, dan pesanan di `AppState` masih perlu dialihkan bertahap dari state lokal ke pemanggilan API agar seluruh fitur benar-benar persisten.
- File `main.py` lama yang menjalankan model lain telah dijadikan entry point alias ke `app.py`, agar hanya ada satu backend.
