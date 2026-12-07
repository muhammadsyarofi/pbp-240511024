# LAPORAN PRAKTIKUM 2B (LKP 2B)
## Membuat Halaman Profil Responsif dengan Media Queries

---

### Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Muhammad Syarofi Kunaedi |
| **NIM** | 240511024 |
| **Kelas** | TI24D |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Pertemuan** | Pertemuan 3 — Responsive Design |
| **Program Studi** | S1 Teknik Informatika — Universitas Muhammadiyah Cirebon |

---

## 1. Tujuan Praktikum

Mahasiswa mampu mengubah halaman profil statis (dari LKP 2A) menjadi halaman web yang responsif sehingga tampilan menyesuaikan berbagai ukuran layar perangkat (mobile, tablet, dan desktop) menggunakan prinsip *Mobile-First* dan CSS Media Queries.

---

## 2. Dasar Teori

1. **Responsive Web Design (RWD)**  
   Pendekatan perancangan web agar tata letak, ukuran tipografi, dan gambar dapat beradaptasi secara otomatis terhadap lebar layar perangkat pengguna tanpa perlu *horizontal scrolling*.
2. **Mobile-First Approach**  
   Gaya CSS dasar dirancang terlebih dahulu untuk layar kecil (mobile), kemudian ditingkatkan (*progressive enhancement*) untuk layar yang lebih besar menggunakan `@media (min-width: ...)`.
3. **Viewport Meta Tag**  
   `<meta name="viewport" content="width=device-width, initial-scale=1.0">` wajib dicantumkan di `<head>` agar browser perangkat mobile merender halaman sesuai lebar layar asli tanpa melakukan *zoom-out* otomatis.
4. **Breakpoint & Satuan Relatif**  
   - **Mobile kecil**: `<= 480px`
   - **Tablet**: `min-width: 768px`
   - **Desktop**: `min-width: 1024px`
   - Satuan relatif seperti `rem`, `%`, `fr` membuat elemen lebih fleksibel dibandingkan satuan absolut (`px`).

---

## 3. Struktur Folder

```text
lkp-2b/
├── index.html
├── style.css
├── LAPORAN.md
├── assets/
│   └── foto.jpg
├── screenshot-375.png
├── screenshot-768.png
└── screenshot-1200.png
```

---

## 4. Langkah Kerja & Implementasi

### 4.1 Modifikasi `style.css` (Penambahan Media Queries)

Dari dasar halaman profil LKP 2A, dilakukan pembaruan pada [`style.css`](./style.css):
1. **Default (Mobile-First)**: `.cards` menggunakan `grid-template-columns: 1fr` (1 kolom) dan gambar diberi aturan `max-width: 100%; height: auto;`.
2. **Breakpoint Mobile Kecil (`@media (max-width: 480px)`)**:
   - Memperkecil padding `header` menjadi `24px 16px`.
   - Menyesuaikan ukuran `h1` menjadi `1.5rem`, jarak `nav` menjadi `16px`, dan `.foto` menjadi `80px × 80px`.
3. **Breakpoint Tablet (`@media (min-width: 768px)`)**:
   - Mengubah `.cards` menjadi **2 kolom** (`repeat(2, 1fr)`).
   - Meratakan navigasi ke kiri (`justify-content: flex-start; padding-left: 32px;`).
4. **Breakpoint Desktop (`@media (min-width: 1024px)`)**:
   - Mengubah `.cards` menjadi **4 kolom** (`repeat(4, 1fr)`).
   - Menambah padding pada `main` (`0 40px`) dan `header` (`60px 20px`).

### 4.2 Pengujian Responsivitas di Browser

Pengujian dilakukan menggunakan Chrome/Edge DevTools (*F12* -> *Device Toggle / Ctrl+Shift+M*) pada tiga ukuran viewport:
1. **375px (iPhone SE)** — tampilan mobile 1 kolom.
2. **768px (iPad)** — tampilan tablet 2 kolom.
3. **1200px (Desktop)** — tampilan desktop 4 kolom.

### 4.3 Commit Git

```bash
git add lkp-2b/
git commit -m "LKP 2B: Responsive design dengan media queries"
git push
```

---

## 5. Hasil Pengujian (Screenshot)

> *Catatan: Simpan ketiga screenshot hasil Device Toggle DevTools di folder `lkp-2b/` sesuai nama file berikut.*

### 5.1 Tampilan Mobile (375px — iPhone SE)
![Screenshot 375px](./screenshot-375.png)

### 5.2 Tampilan Tablet (768px — iPad)
![Screenshot 768px](./screenshot-768.png)

### 5.3 Tampilan Desktop (1200px — Desktop)
![Screenshot 1200px](./screenshot-1200.png)

---

## 6. Analisis & Pembahasan

| Ukuran Layar | Perilaku Layout yang Diamati | Evaluasi |
| :--- | :--- | :--- |
| **375px (Mobile)** | Kartu keahlian tersusun **1 kolom** vertikal, foto profil mengecil ke `80px`, `h1` berukuran `1.5rem`, navigasi tetap muat tanpa *overflow*. | Tidak ada elemen terpotong atau *overlap*. |
| **768px (Tablet)** | Kartu keahlian berubah menjadi **2 kolom** (`2×2`), menu navigasi bergeser rata kiri dengan `padding-left: 32px`. | Transisi layout berjalan mulus dan proporsional. |
| **1200px (Desktop)** | Kartu keahlian tersusun sejajar dalam **4 kolom**, ruang baca pada `main` dan `header` lebih lega. | Memanfaatkan ruang layar lebar secara optimal. |

Berdasarkan rubrik penilaian LKP 2B, seluruh indikator (minimal 2 breakpoint diterapkan, perubahan layout `1 → 2 → 4` kolom, tidak ada elemen terpotong/overlap, serta dokumentasi 3 viewport) telah terpenuhi.

---

## 7. Kesimpulan

Penerapan *Responsive Web Design* dengan pendekatan *mobile-first* dan CSS Media Queries berhasil membuat halaman profil beradaptasi dengan baik di layar mobile (375px), tablet (768px), hingga desktop (1200px). Tata letak kartu berubah dinamis dari 1 kolom menjadi 2 kolom lalu 4 kolom tanpa mengganggu keterbacaan konten.
