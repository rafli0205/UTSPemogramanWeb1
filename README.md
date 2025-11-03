# UTS - Pemrograman Web 1

## Identitas
- **Nama:** Rafli Dhiya Fadhaly  
- **NIM:** 312410251  
- **Kelas:** TI 24 A2  
- **Mata Kuliah:** Pemrograman Web 1  
- **Dosen Pengampu:** Ahmad Turmudi Zy, S.Kom., M.Kom.  

## Judul Proyek
### Aplikasi Web Pemesanan Buku Sederhana

Proyek ini merupakan tugas UTS Pemrograman Web 1 yang berfokus pada penerapan **front-end web development**, meliputi:  

- Struktur HTML  
- Penggunaan CSS (inline, internal, dan eksternal)  
- Interaksi DOM dan validasi dengan JavaScript  
- Penyimpanan data dalam bentuk Array JSON dari file terpisah (`data.js`)  

## Struktur Folder
<img width="1110" height="1378" alt="Struktur Folder" src="https://github.com/user-attachments/assets/0faa5ce9-53da-42ed-8b38-2f276506e108" />

## Deskripsi Halaman

### 1️ `index.html` (Login Page)
- Menyediakan form login dengan validasi JavaScript.  
- Jika email dan password benar → masuk ke halaman dashboard.  
- CSS menggunakan tema biru gradasi dan animasi lembut.  

### 2️ `dashboard.html` (Halaman Utama)
- Menampilkan ucapan otomatis berdasarkan waktu (Pagi / Siang / Malam).  
- Memiliki 4 menu utama:  
  1. Informasi Stok / Katalog  
  2. Tracking Pengiriman  
  3. Laporan Pemesanan  
  4. History Transaksi  
- Tampilan responsif, rapi, dan konsisten dengan tema aplikasi.  

### 3️ `stok.html` (Informasi Stok / Katalog Buku)
- Menampilkan daftar buku dari `data.js` menggunakan manipulasi DOM.  
- Data ditampilkan dalam bentuk **card** (gambar, judul, penulis, harga, stok).  
- Terdapat form untuk menambah buku baru (langsung tampil tanpa reload).  
- Tersedia fitur **modal popup** detail buku saat gambar diklik.  

### 4️ `tracking.html`, `laporan.html`, `history.html`
- Menggunakan layout dan tema yang sama dengan dashboard.  
- Didesain konsisten agar seluruh aplikasi terasa satu kesatuan.  

## Penjelasan JavaScript

### `data.js`
Berisi **array JSON** yang menyimpan data katalog buku.
```js
const dataKatalogBuku = [
  {
    id: 1,
    judul: "Perkembangan Anak Usia Dini",
    penulis: "Drs. Ahmad Susanto M.Pd.",
    harga: 75000,
    stok: 10,
    gambar: "assets/img/buku1.jpg"
  },
  ...
];
```

### `stok.js`
- Manipulasi DOM untuk menampilkan data buku.  
- Fungsi `tampilBuku()` membuat elemen **card** secara dinamis.  
- Fungsi `tambahBuku()` menambahkan buku baru dan memvalidasi form input.  

### `script.js`
- Validasi form login menggunakan JavaScript murni.  
- Menangani event submit dan melakukan redirect ke `dashboard.html`.  

### `dashboard.js`
- Mengatur ucapan selamat otomatis berdasarkan waktu:
```js
if (jam < 12) ucapan = "Selamat Pagi";
else if (jam < 18) ucapan = "Selamat Siang";
else ucapan = "Selamat Malam";
```

## Penerapan CSS

| Jenis CSS      | Lokasi                         | Contoh                                   |
|:---------------|:-------------------------------|:----------------------------------------|
| Inline CSS     | Elemen tertentu di HTML         | `<p style="text-align:center;">`        |
| Internal CSS   | Di tag `<style>` halaman login  | `<style> ... </style>` di `<head>`      |
| Eksternal CSS  | File `style.css`                | `<link rel="stylesheet" href="css/style.css">` |

**Style utama (`style.css`) menggunakan:**  
- `linear-gradient()`  
- `box-shadow`  
- `border-radius`  
- `grid layout`  
- `@keyframes fadeIn` (animasi)  

## Kesimpulan
Aplikasi ini telah memenuhi semua komponen penilaian UTS Pemrograman Web 1:  
- Penggunaan HTML, CSS (inline, internal, eksternal)  
- JavaScript untuk manipulasi DOM & validasi form  
- Data JSON eksternal  
- Navigasi multi-halaman  
- Desain UI konsisten & interaktif
