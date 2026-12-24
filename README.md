# AmikomMart SisTer — E-Commerce Kampus

**Project oleh Ahmad Dafanda Abdullah** — Web Developer & IoT Engineer, Universitas Amikom Purwokerto.

## Ringkasan Proyek (5W1H)

| Aspek | Keterangan |
|---|---|
| **What (Apa)** | Platform e-commerce kampus bernama Amikom Mart (SisTer) untuk jual-beli produk komunitas mahasiswa, lengkap dengan katalog, akun, upload produk, dan manajemen toko. |
| **Why (Kenapa)** | Menggantikan proses jual-beli manual antar mahasiswa dengan katalog digital terpusat agar produk lebih mudah ditemukan, pesanan tercatat, dan transaksi lebih rapi. |
| **Who (Siapa)** | Dibuat oleh Ahmad Dafanda Abdullah bersama tim untuk mahasiswa dan pelaku usaha di lingkungan Universitas Amikom Purwokerto. |
| **When (Kapan)** | Dibuat 12 Oktober 2026 dan terus dikembangkan hingga Desember 2026. |
| **Where (Di mana)** | Lingkungan kampus Universitas Amikom Purwokerto; dijalankan lokal/laravel-free Node stack (belum ada deployment publik). |
| **How (Bagaimana / Mekanisme)** | Terdiri dari dua sub-aplikasi: `frontend/` (React 19 + Vite + React Router + Axios, ESLint) untuk antarmuka pembeli/penjual, dan `amikom-mart/` (Express 5 + MySQL via mysql2 + JWT + bcrypt + multer + CORS + dotenv) untuk API, autentikasi, dan upload berkas. Berkas produk tersimpan di `uploads/` dan `Hasil Upload Produk`, dengan `docker-compose.yml` untuk menyiapkan database. Frontend memanggil REST API backend untuk login, katalog, dan transaksi. |

**Status hosting:** belum ada link live yang terverifikasi.

---

## Cara Menjalankan

Lihat struktur folder dan berkas konfigurasi di repositori ini. Untuk proyek statis, cukup buka `index.html` di browser atau jalankan `python -m http.server 8000`.
