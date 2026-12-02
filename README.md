# Perpustakaan API

REST API sederhana untuk mengelola buku perpustakaan (Python + Flask).

## Identitas Mahasiswa
- Nama  : (Amanda Anggraini)
- NIM   : (2371020052)
- Kelas : (VI A)

## Tautan
- Repositori GitHub : (https://github.com/amandaanggraini123/Perpustakaan-api.git)
- Video Tutorial    : (isi link Google Drive — akses "Anyone with the link")

## Fitur & Konsep
- **Dasar pemrograman**: variabel, operator, if-else, for, function (`app/service.py`)
- **Struktur data**: `dict` untuk penyimpanan buku, `list` untuk hasil query
- **OOP** (`app/models.py`):
  - *Encapsulation*: atribut `__stok` private + property
  - *Inheritance*: `BukuFisik` dan `BukuDigital` mewarisi `Buku`
  - *Polymorphism*: `hitung_denda()` di-override tiap subclass
- **API & JSON**: Flask (`app/main.py`)
- **Error handling**: 400, 404, 405, 500 dengan pesan JSON

## Endpoint
| Method | Path | Keterangan |
|---|---|---|
| GET | `/buku?jenis=fisik` | Daftar buku (filter opsional) |
| GET | `/buku/<id>` | Detail buku |
| POST | `/buku` | Tambah buku `{"judul","penulis","stok","jenis"}` |
| DELETE | `/buku/<id>` | Hapus buku |
| POST | `/buku/<id>/pinjam` | Pinjam (stok -1) |
| POST | `/buku/<id>/kembali` | Kembalikan `{"hari_telat": n}` → denda |

## Menjalankan Lokal
```bash
pip install -r requirements.txt
python -m app.main
python -m unittest discover -s tests -t .
```

## Menjalankan dengan Docker
```bash
docker build -t perpustakaan-api .
docker run -p 5000:5000 perpustakaan-api
# atau
docker compose up --build
```

## Contoh Uji (cURL)
```bash
curl -X POST localhost:5000/buku -H "Content-Type: application/json" \
  -d '{"judul":"Bumi","penulis":"Tere Liye","stok":3,"jenis":"fisik"}'
curl localhost:5000/buku
# Skenario error:
curl -X POST localhost:5000/buku -H "Content-Type: application/json" -d '{"judul":"","penulis":"x","stok":1}'   # 400
curl localhost:5000/buku/99   # 404
```
