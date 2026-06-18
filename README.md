# React Hello World 👋

Aplikasi React sederhana ini adalah titik awal (boilerplate) yang dibuat menggunakan [Create React App](https://github.com/facebook/create-react-app). Saat ini, aplikasi telah dimodifikasi untuk menampilkan teks "Hello world!".

## Cara Menjalankan Proyek

Pastikan kamu sudah menginstal [Node.js](https://nodejs.org/) di komputermu. Setelah repositori ini di-clone, ikuti langkah-langkah berikut:

### 1. Instalasi Dependensi
Buka terminal di direktori proyek ini dan jalankan perintah berikut untuk menginstal semua *library* yang dibutuhkan:

```bash
npm install
```

### 2. Menjalankan Aplikasi
Setelah instalasi selesai, jalankan aplikasi di mode *development*:

```bash
npm start
```
Aplikasi akan otomatis terbuka di *browser* pada alamat [http://localhost:3000](http://localhost:3000). Halaman akan otomatis *reload* jika kamu melakukan perubahan pada kode.

## 🛠️ Struktur File Utama
* `src/App.js`: Komponen utama tempat teks "Hello world!" di-render.
* `src/index.js`: Titik masuk (entry point) dari aplikasi React.
* `src/App.css`: File untuk *styling* komponen App.

## Testing & Catatan
Secara bawaan, file `src/App.test.js` mencari teks "learn react". Karena kode di `App.js` sudah diubah menjadi "Hello world!", *test* bawaan akan gagal. 

Untuk memperbaikinya, ubah baris ke-6 pada `src/App.test.js` menjadi:
```javascript
const linkElement = screen.getByText(/hello world/i);
```

Setelah disesuaikan, kamu bisa menjalankan *test runner* dengan perintah:
```bash
npm test
```

---
*Dibuat untuk keperluan belajar dan eksplorasi React.*
