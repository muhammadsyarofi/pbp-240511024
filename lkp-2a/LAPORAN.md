# LAPORAN PRAKTIKUM 2A (LKP 2A)
## Halaman Profil Pribadi dengan HTML5 & CSS

---

### Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Muhammad Syarofi Kunaedi |
| **NIM** | 240511024 |
| **Kelas** | TI24D |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Pertemuan** | Pertemuan 2 — HTML5 & CSS Dasar |
| **Program Studi** | S1 Teknik Informatika — Universitas Muhammadiyah Cirebon |

---

## 1. Tujuan Praktikum

Mahasiswa mampu membangun halaman profil pribadi statis yang terstruktur menggunakan elemen HTML5 semantik serta menarik secara visual menggunakan CSS eksternal (Box Model, Flexbox, dan CSS Grid).

---

## 2. Dasar Teori

1. **HTML5 Semantik**  
   HTML5 menyediakan elemen semantik seperti `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>` untuk mendeskripsikan makna struktur halaman web. Penggunaan elemen semantik meningkatkan aksesibilitas (*screen reader*) dan optimasi mesin pencari (SEO).
2. **CSS Eksternal**  
   CSS (*Cascading Style Sheets*) digunakan untuk memisahkan konten (HTML) dari presentasi (tampilan). Penyisipan CSS eksternal melalui tag `<link rel="stylesheet" href="style.css">` merupakan praktik terbaik karena mudah dipelihara dan dapat digunakan ulang.
3. **CSS Box Model, Flexbox, dan Grid**  
   - **Box Model** terdiri dari *content*, *padding*, *border*, dan *margin* dengan properti `box-sizing: border-box` agar perhitungan lebar elemen lebih konsisten.
   - **Flexbox** (`display: flex`) digunakan untuk tata letak satu dimensi, seperti meratakan menu navigasi secara horizontal.
   - **CSS Grid** (`display: grid`) digunakan untuk tata letak dua dimensi, seperti menyusun daftar kartu keahlian secara rapi dan adaptif dengan `repeat(auto-fit, minmax(180px, 1fr))`.

---

## 3. Struktur Folder

```text
lkp-2a/
├── index.html
├── style.css
├── LAPORAN.md
└── assets/
    └── foto.jpg
```

---

## 4. Langkah Kerja & Implementasi

### 4.1 Membuat Struktur HTML (`index.html`)

File `index.html` disusun menggunakan struktur HTML5 semantik yang terdiri dari:
- `<header>`: menampilkan foto profil (`assets/foto.jpg`), nama lengkap **Muhammad Syarofi Kunaedi**, serta informasi prodi, NIM, dan kelas.
- `<nav>`: navigasi tautan internal ke bagian `#tentang`, `#keahlian`, dan `#kontak`.
- `<main>`: konten utama yang dibagi menjadi 3 `<section>` (*Tentang*, *Keahlian* dalam bentuk `.cards`, dan *Kontak*).
- `<footer>`: informasi hak cipta tahun 2026.

Lihat kode lengkap pada file [`index.html`](./index.html).

### 4.2 Menerapkan Styling (`style.css`)

File `style.css` menerapkan:
- **CSS Reset** (`* { margin: 0; padding: 0; box-sizing: border-box; }`).
- **Header gradasi biru** (`linear-gradient(135deg, #0066cc, #00aaff)`) dan foto profil berbentuk lingkaran (`border-radius: 50%`, `object-fit: cover`).
- **Flexbox pada `<nav>`** dengan `justify-content: center` dan `gap: 32px`, serta efek hover warna `#00aaff`.
- **CSS Grid pada `.cards`** dengan `grid-template-columns: repeat(auto-fit, minmax(180px, 1fr))` dan efek transisi hover `translateY(-4px)` beserta `box-shadow`.
- **Footer** dengan latar belakang gelap `#222` dan teks putih rata tengah.

Lihat kode lengkap pada file [`style.css`](./style.css).

### 4.3 Pengujian di Browser & Commit Git

1. Membuka `index.html` di browser untuk memastikan seluruh elemen HTML semantik dan gaya CSS tampil dengan baik.
2. Melakukan commit dan push ke repository GitHub:

```bash
git add lkp-2a/
git commit -m "LKP 2A: Halaman profil dengan HTML5 & CSS"
git push
```

---

## 5. Hasil Pengujian (Screenshot)

> *Catatan: Simpan screenshot tampilan browser pada folder `lkp-2a/` dengan nama `screenshot-lkp2a.png`, lalu pastikan gambar tampil di bawah ini.*

![Screenshot Halaman Profil LKP 2A](./screenshot-lkp2a.png)

---

## 6. Analisis & Pembahasan

Berdasarkan rubrik penilaian LKP 2A:

| Kriteria | Implementasi yang Dilakukan | Status |
| :--- | :--- | :---: |
| **Struktur HTML Semantik** | Menggunakan `<header>`, `<nav>`, `<main>`, `<section>`, dan `<footer>` secara tepat. | Tercapai |
| **Styling CSS** | Menerapkan tipografi (`Segoe UI`), palet warna konsisten (`#0066cc`, `#222`, `#f4f8fb`), *padding/margin*, dan `border-radius`. | Tercapai |
| **Layout Grid/Flexbox** | Menggunakan `display: flex` pada navigasi (`nav`) dan `display: grid` pada kartu keahlian (`.cards`). | Tercapai |
| **Estetika & UX** | Kontras warna teks dan latar belakang jelas, navigasi mudah dibaca, serta efek `:hover` memberikan umpan balik interaktif. | Tercapai |

---

## 7. Kesimpulan

Pada praktikum LKP 2A ini, halaman profil pribadi statis berhasil dibangun menggunakan struktur HTML5 semantik dan CSS eksternal. Pemisahan struktur dan gaya membuat kode lebih bersih dan terorganisasi, sementara kombinasi Flexbox dan CSS Grid mempermudah penyusunan tata letak komponen navigasi dan kartu keahlian.
