# LAPORAN PRAKTIKUM 4B (LKP 4B)
## Integrasi REST API Express.js dengan MongoDB Atlas

---

### Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Muhammad Syarofi Kunaedi |
| **NIM** | 240511024 |
| **Kelas** | TI24D |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Pertemuan** | Pertemuan 7 — Integrasi Database (MongoDB) |
| **Program Studi** | S1 Teknik Informatika — Universitas Muhammadiyah Cirebon |

---

## 1. Tujuan Praktikum

Mahasiswa mampu mengintegrasikan server REST API Express.js dengan database NoSQL **MongoDB Atlas** menggunakan ODM **Mongoose**, menerapkan skema & validasi data, *environment variables* (`dotenv`), serta penanganan error berbasis `async/await` dan `try-catch`.

---

## 2. Dasar Teori

1. **MongoDB & MongoDB Atlas**  
   MongoDB adalah database NoSQL berbasis dokumen berformat BSON/JSON yang fleksibel. MongoDB Atlas menyediakan layanan *cloud database* gratis (*Free Tier M0*) yang mudah diakses dari aplikasi Node.js.
2. **Mongoose ODM**  
   Mongoose (*Object Document Mapper*) memetakan dokumen MongoDB ke objek JavaScript dengan dukungan *Schema*, validasi bawaan (`required`, `min`, `default`), dan `timestamps: true` (`createdAt` & `updatedAt` otomatis).
3. **Operasi CRUD Asynchronous**  
   Operasi database bersifat *asynchronous* menggunakan `async/await`: `Item.find()`, `Item.findById()`, `Item.create()`, `Item.findByIdAndUpdate()`, dan `Item.findByIdAndDelete()`.
4. **Keamanan Kredensial (`.env` & `.gitignore`)**  
   Connection string database disimpan di file `.env` dan dimuat melalui paket `dotenv`, sementara `.env` dan `node_modules/` dikecualikan dari Git melalui `.gitignore`.

---

## 3. Struktur Folder

```text
lkp-4b/
├── .env              # (lokal, tidak di-commit ke GitHub)
├── .env.example      # template variabel environment
├── .gitignore
├── package.json
├── server.js
├── README.md
├── LAPORAN.md
├── models/
│   └── Item.js
├── routes/
│   └── items.js
└── screenshots/
    ├── 1-get-all.png
    ├── 2-get-by-id.png
    ├── 3-post-item.png
    ├── 4-put-item.png
    ├── 5-delete-item.png
    └── 6-mongodb-atlas.png
```

---

## 4. Langkah Kerja & Implementasi

### 4.1 Setup MongoDB Atlas & Proyek

1. Membuat akun di MongoDB Atlas dan membuat cluster *Free Tier (M0)*.
2. Membuat *database user* & *password*, serta menambahkan *Network Access / IP Whitelist* (`0.0.0.0/0` untuk tahap *development*).
3. Menyalin *connection string* ke file `.env` (`MONGODB_URI` dan `PORT=3000`).
4. Inisialisasi proyek Node.js:

```bash
mkdir lkp-4b && cd lkp-4b
npm init -y
npm install express mongoose dotenv
npm install --save-dev nodemon
```

### 4.2 Schema & Model (`models/Item.js`)

File [`models/Item.js`](./models/Item.js) mendefinisikan `itemSchema` dengan:
- `nama`: `String`, wajib diisi (`required: [true, "Nama wajib diisi"]`).
- `harga`: `Number`, wajib diisi, nilai minimum `0` (`min: [0, "Harga tidak boleh negatif"]`).
- `kategori`: `String`, nilai default `"umum"`.
- Opsi `{ timestamps: true }` agar `createdAt` dan `updatedAt` tercatat otomatis.

### 4.3 Modular Routing & Error Handling (`routes/items.js`)

File [`routes/items.js`](./routes/items.js) menggunakan `express.Router()` untuk memisahkan logika endpoint CRUD:
- Setiap handler menggunakan `async (req, res)` dan blok `try-catch`.
- `PUT` menggunakan opsi `{ new: true, runValidators: true }` agar mengembalikan dokumen terbaru sekaligus menjalankan validasi schema.
- ID yang tidak valid menghasilkan status `400`, dokumen tidak ditemukan menghasilkan `404`, dan kesalahan server menghasilkan `500`.

### 4.4 Entry Point Server (`server.js`)

File [`server.js`](./server.js) memuat `.env`, mendaftarkan middleware `express.json()` serta router `/api/items`, lalu menghubungkan ke MongoDB melalui `mongoose.connect(process.env.MONGODB_URI)` sebelum menjalankan server pada `PORT`.

### 4.5 Commit Git

```bash
git add lkp-4b/
git commit -m "LKP 4B: Integrasi REST API Express dengan MongoDB Atlas"
git push
```

*(Pastikan `.env` dan `node_modules/` tidak ikut ter-commit).*

---

## 5. Hasil Pengujian (5 Screenshot Postman + MongoDB Atlas)

> *Catatan: Simpan 5 screenshot pengujian Postman dan 1 screenshot koleksi `items` di MongoDB Atlas pada folder `lkp-4b/screenshots/`.*

1. **GET Semua Item**  
   ![GET All](./screenshots/1-get-all.png)
2. **GET Item by ID**  
   ![GET by ID](./screenshots/2-get-by-id.png)
3. **POST Tambah Item**  
   ![POST Item](./screenshots/3-post-item.png)
4. **PUT Update Item**  
   ![PUT Item](./screenshots/4-put-item.png)
5. **DELETE Hapus Item**  
   ![DELETE Item](./screenshots/5-delete-item.png)
6. **Bukti Data Tersimpan di MongoDB Atlas (Collection `items`)**  
   ![MongoDB Atlas](./screenshots/6-mongodb-atlas.png)

---

## 6. Analisis & Pembahasan

| Kriteria Penilaian | Hasil Implementasi | Status |
| :--- | :--- | :---: |
| **Koneksi MongoDB** | Koneksi menggunakan `mongoose.connect(process.env.MONGODB_URI)` dengan penanganan `.then()` dan `.catch()`. | Tercapai |
| **Schema & Model** | `models/Item.js` dilengkapi validasi `required`, `min`, `default`, dan `timestamps`. | Tercapai |
| **CRUD Lengkap & Persisten** | Seluruh endpoint terhubung ke MongoDB; data tetap ada meskipun server di-restart, lengkap dengan `_id`, `createdAt`, dan `updatedAt`. | Tercapai |
| **Error Handling** | Setiap endpoint dibungkus `try-catch` dengan status code yang sesuai (`200`, `201`, `400`, `404`, `500`). | Tercapai |
| **Dokumentasi & Keamanan** | Dilengkapi `README.md`, `.env.example`, dan `.gitignore` untuk melindungi kredensial. | Tercapai |

Perbedaan utama dibandingkan LKP 4A adalah sifat persistensi data: pada LKP 4B seluruh data tersimpan permanen di *cloud* MongoDB Atlas dengan struktur kode yang lebih modular (terpisah antara `models/`, `routes/`, dan `server.js`).

---

## 7. Kesimpulan

Integrasi Express.js dengan MongoDB Atlas menggunakan Mongoose berhasil diterapkan. Aplikasi REST API kini mampu menyimpan, membaca, memperbarui, dan menghapus data secara persisten dengan validasi skema, pemisahan modul yang rapi, serta pengelolaan kredensial yang aman melalui `.env` dan `.gitignore`.
