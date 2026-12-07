# LKP 4A — Dokumentasi RESTful API Express.js (In-Memory)

**Mahasiswa:** Muhammad Syarofi Kunaedi | **NIM:** 240511024 | **Kelas:** TI24D

## Cara Menjalankan

```bash
npm install
npm run dev
```

Server berjalan di `http://localhost:3000`.

## Daftar Endpoint

| Method | Endpoint | Deskripsi | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/api/items` | Mengambil semua data item | `200` |
| `GET` | `/api/items/:id` | Mengambil satu item berdasarkan ID | `200`, `404` |
| `POST` | `/api/items` | Menambahkan item baru | `201`, `400` |
| `PUT` | `/api/items/:id` | Memperbarui data item berdasarkan ID | `200`, `404` |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan ID | `200`, `404` |

## Contoh Request & Response

### 1. GET Semua Item
`GET http://localhost:3000/api/items`
```json
{
  "sukses": true,
  "data": [
    { "id": 1, "nama": "Laptop", "harga": 8000000 },
    { "id": 2, "nama": "Mouse", "harga": 150000 }
  ]
}
```

### 2. GET Item berdasarkan ID
`GET http://localhost:3000/api/items/1`
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 8000000 }
}
```

### 3. POST Tambah Item
`POST http://localhost:3000/api/items` (`Content-Type: application/json`)
```json
{ "nama": "Keyboard", "harga": 300000 }
```
Response (`201 Created`):
```json
{
  "sukses": true,
  "data": { "id": 3, "nama": "Keyboard", "harga": 300000 }
}
```

### 4. PUT Update Item
`PUT http://localhost:3000/api/items/1` (`Content-Type: application/json`)
```json
{ "harga": 7500000 }
```
Response (`200 OK`):
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 7500000 }
}
```

### 5. DELETE Hapus Item
`DELETE http://localhost:3000/api/items/2`
```json
{
  "sukses": true,
  "pesan": "Item berhasil dihapus"
}
```

Untuk laporan praktikum lengkap, lihat [`LAPORAN.md`](./LAPORAN.md).
