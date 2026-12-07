# LKP 4B — REST API Express + MongoDB Atlas (Mongoose)

**Mahasiswa:** Muhammad Syarofi Kunaedi | **NIM:** 240511024 | **Kelas:** TI24D

## Cara Instalasi & Menjalankan

1. Install dependensi:
   ```bash
   npm install
   ```
2. Salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dengan connection string MongoDB Atlas Anda:
   ```env
   MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/pbp_db
   PORT=3000
   ```
   > **Penting:** File `.env` sudah masuk di `.gitignore` agar kredensial database tidak ter-commit ke GitHub.
3. Jalankan server:
   ```bash
   npm run dev
   ```

## Daftar Endpoint

| Method | Endpoint | Deskripsi | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/api/items` | Mengambil semua item (diurutkan terbaru) | `200`, `500` |
| `GET` | `/api/items/:id` | Mengambil item berdasarkan MongoDB `_id` | `200`, `400`, `404` |
| `POST` | `/api/items` | Menambahkan item baru ke MongoDB | `201`, `400` |
| `PUT` | `/api/items/:id` | Memperbarui item berdasarkan `_id` dengan validasi schema | `200`, `400`, `404` |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan `_id` | `200`, `400`, `404` |

Untuk laporan praktikum lengkap, lihat [`LAPORAN.md`](./LAPORAN.md).
