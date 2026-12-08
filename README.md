# LabPinjam

Aplikasi web peminjaman alat laboratorium. Tugas Besar Komputasi Awan dan Terdistribusi (tim 4 orang).

- **Frontend**: HTML, CSS, JavaScript (folder `frontend/`)
- **Backend**: Python Flask, REST API di `/api` (folder `backend/`)
- **Komunikasi**: protokol HTTP (fetch dari frontend ke `/api`), frontend dan API satu origin
- **Data**: in-memory (dictionary Python), tanpa database. Data kembali ke nilai awal saat server restart.

## Tampilan

Dashboard petugas (statistik alat, pencarian, dan CRUD alat):

![Dashboard petugas](screenshots/dashboard-petugas.png)

Dashboard mahasiswa (hanya bisa melihat alat dan meminjam):

![Dashboard mahasiswa](screenshots/dashboard-mahasiswa.png)

Form tambah alat (khusus petugas):

![Tambah alat](screenshots/tambah-alat.png)

## Fitur
- Register, login, dan logout dengan token Bearer bertanda tangan (stateless via `itsdangerous`); kata sandi disimpan dalam bentuk hash
- Dua peran dengan hak akses berbeda: petugas dan mahasiswa
- Halaman **Tim Pengembang** khusus petugas (`#tim-pengembang`)
- Dashboard statistik (total alat, tersedia, dipinjam, terlambat)
- CRUD alat, peminjam, dan transaksi peminjaman
- Validasi: ketersediaan alat, kondisi alat, dan tanggal jatuh tempo
- Status otomatis: Tersedia, Dipinjam, Terlambat, Dikembalikan
- Pengujian API otomatis (`backend/test_api.py`)

## Menjalankan

### macOS / Linux
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py            # buka http://localhost:5001
```

### Windows
```bash
cd backend
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Port bawaan 5001 (port 5000 dipakai AirPlay di macOS). Ganti dengan `PORT=8000 python app.py`.
Untuk produksi: `gunicorn -w 1 -b 0.0.0.0:5001 app:app` (satu worker karena data in-memory).

### Deploy ke Vercel
Proyek ini sudah dilengkapi `vercel.json`, `api/index.py`, dan `requirements.txt` di root repositori:
1. Install Vercel CLI (`npm i -g vercel`) atau hubungkan repositori GitHub ke dashboard Vercel.
2. Jalankan `vercel` (atau `vercel --prod`) dari folder root proyek.
3. Opsional: atur Environment Variable `SECRET_KEY` di pengaturan proyek Vercel untuk penandatanganan token autentikasi.

> Catatan: Karena data masih disimpan **in-memory** tanpa database, perubahan data selama runtime bersifat sementara per instance serverless dan akan kembali ke data awal saat instance di-restart.

## Akun demo
| Peran | Username / NIM | Kata sandi |
|---|---|---|
| Petugas | `petugas` | `admin123` |
| Mahasiswa (contoh) | `103112400072` (atau akun tim lainnya) | `mahasiswa123` |
| Mahasiswa baru | daftar sendiri lewat halaman Register | bebas (minimal 6 karakter) |

## Endpoint utama
| Method | Path | Keterangan |
|---|---|---|
| POST | /api/auth/register, /api/auth/login, /api/auth/logout | Autentikasi (token Bearer) |
| GET | /api/auth/me, /api/dashboard | Info pengguna dan ringkasan |
| GET POST | /api/alat | Daftar / tambah alat (tambah: petugas) |
| GET PATCH DELETE | /api/alat/&lt;id&gt; | Detail / ubah / hapus alat |
| GET POST | /api/peminjam | Daftar / tambah peminjam |
| GET PATCH DELETE | /api/peminjam/&lt;id&gt; | Detail / ubah / hapus peminjam |
| GET POST | /api/peminjaman | Riwayat / catat peminjaman |
| GET PATCH DELETE | /api/peminjaman/&lt;id&gt; | Detail / ubah jatuh tempo atau pengembalian / hapus |

## Pengujian
```bash
cd backend && python test_api.py
```

## Teknologi
Python, Flask, REST API, JavaScript, HTML, CSS, Git.
