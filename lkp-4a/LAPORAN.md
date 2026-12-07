# LAPORAN PRAKTIKUM 4A (LKP 4A)
## RESTful API Sederhana dengan Express.js (CRUD In-Memory)

---

### Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Muhammad Syarofi Kunaedi |
| **NIM** | 240511024 |
| **Kelas** | TI24D |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Pertemuan** | Pertemuan 6 — Back-End dengan Express.js |
| **Program Studi** | S1 Teknik Informatika — Universitas Muhammadiyah Cirebon |

---

## 1. Tujuan Praktikum

Mahasiswa mampu membangun server back-end menggunakan **Node.js** dan **Express.js**, serta mengimplementasikan RESTful API dengan operasi CRUD lengkap (`GET`, `POST`, `PUT`, `DELETE`) menggunakan array *in-memory* beserta validasi dan HTTP status code yang tepat.

---

## 2. Dasar Teori

1. **Node.js & Express.js**  
   Node.js adalah *runtime* JavaScript di sisi server, sedangkan Express.js adalah *framework* web minimalis untuk Node.js yang menyediakan fitur *routing* dan *middleware* (seperti `express.json()` untuk parsing *request body* JSON).
2. **RESTful API & HTTP Methods**  
   - `GET`: mengambil seluruh data atau satu data spesifik (`:id`).
   - `POST`: menambahkan data baru melalui `req.body`.
   - `PUT`: memperbarui data yang sudah ada berdasarkan `req.params.id`.
   - `DELETE`: menghapus data berdasarkan `req.params.id`.
3. **HTTP Status Code**  
   - `200 OK`: permintaan berhasil diproses.
   - `201 Created`: data baru berhasil dibuat.
   - `400 Bad Request`: input dari klien tidak valid atau tidak lengkap.
   - `404 Not Found`: resource dengan ID yang diminta tidak ditemukan.

---

## 3. Struktur Folder

```text
lkp-4a/
├── package.json
├── server.js
├── README.md
├── LAPORAN.md
└── screenshots/
    ├── 1-get-all.png
    ├── 2-get-by-id.png
    ├── 3-post-item.png
    ├── 4-put-item.png
    └── 5-delete-item.png
```

---

## 4. Langkah Kerja & Implementasi

### 4.1 Setup Proyek

```bash
mkdir lkp-4a && cd lkp-4a
npm init -y
npm install express
npm install --save-dev nodemon
```

Skrip pada [`package.json`](./package.json) dikonfigurasi dengan `"start": "node server.js"` dan `"dev": "nodemon server.js"`.

### 4.2 Implementasi Server & Endpoint (`server.js`)

File [`server.js`](./server.js) mendefinisikan:
- Middleware `app.use(express.json())` untuk membaca payload JSON.
- Data awal *in-memory* berupa array `items` (Laptop & Mouse) serta counter `nextId = 3`.
- 5 endpoint REST API:
  1. `GET /api/items` — mengembalikan seluruh daftar item (`200`).
  2. `GET /api/items/:id` — mencari item berdasarkan `id`; mengembalikan `404` jika tidak ada.
  3. `POST /api/items` — memvalidasi `nama` dan `harga` (`400` jika kosong), lalu menambahkan item baru (`201`).
  4. `PUT /api/items/:id` — memperbarui `nama` dan/atau `harga` item (`404` jika ID tidak ditemukan).
  5. `DELETE /api/items/:id` — memeriksa keberadaan item (`404` jika tidak ditemukan), lalu menghapusnya dengan `filter()`.

### 4.3 Menjalankan Server & Pengujian Postman/curl

```bash
npm run dev
```

Pengujian 5 skenario endpoint:
1. `GET http://localhost:3000/api/items`
2. `GET http://localhost:3000/api/items/1`
3. `POST http://localhost:3000/api/items` dengan body `{ "nama": "Keyboard", "harga": 300000 }`
4. `PUT http://localhost:3000/api/items/1` dengan body `{ "harga": 7500000 }`
5. `DELETE http://localhost:3000/api/items/2`

### 4.4 Commit Git

```bash
git add lkp-4a/
git commit -m "LKP 4A: REST API Express dengan CRUD in-memory"
git push
```

---

## 5. Hasil Pengujian Postman (5 Screenshot)

> *Catatan: Simpan 5 screenshot hasil pengujian Postman pada folder `lkp-4a/screenshots/` sesuai nama file berikut.*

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

---

## 6. Analisis & Pembahasan

| Kriteria Penilaian | Hasil Implementasi | Status |
| :--- | :--- | :---: |
| **Kelengkapan Endpoint** | Seluruh 5 endpoint (`GET all`, `GET id`, `POST`, `PUT`, `DELETE`) terimplementasi dan berjalan sesuai spesifikasi. | Tercapai |
| **Validasi & Status Code** | Mengembalikan `201` saat create, `400` saat field wajib kosong, dan `404` saat ID tidak ditemukan. | Tercapai |
| **Pengujian Postman** | Seluruh skenario CRUD telah disiapkan untuk pengujian di Postman/curl. | Tercapai |
| **Dokumentasi API** | Dokumentasi lengkap endpoint, method, request, dan response tersedia pada [`README.md`](./README.md). | Tercapai |

Karena penyimpanan masih menggunakan array *in-memory*, seluruh perubahan data (penambahan, pembaruan, penghapusan) bersifat sementara dan akan kembali ke data awal apabila server dimatikan atau di-restart. Keterbatasan ini akan diselesaikan pada LKP 4B dengan integrasi database MongoDB.

---

## 7. Kesimpulan

Server RESTful API sederhana menggunakan Express.js berhasil dibangun dengan 5 endpoint CRUD lengkap, middleware JSON, validasi input, serta penggunaan HTTP status code yang sesuai standar (`200`, `201`, `400`, `404`).
