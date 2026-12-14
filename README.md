# Cookspire — Mobile Application

Aplikasi mobile pencarian dan berbagi resep masakan (**Cookspire**) yang dikembangkan sebagai proyek mata kuliah **Pemrograman Mobile** (Program Studi Sistem Informasi, UIN Sunan Ampel Surabaya).

## Tech Stack
- **Mobile Frontend:** React Native (Expo)
- **Backend:** Node.js, Express.js (`server.js`, `routes/`, `controllers/`, `config/`)
- **Database:** MySQL (`cookspire.sql`)

## Dokumentasi Proyek
- Perancangan antarmuka UI/UX Figma (`DOKUMEN PERANCANGAN TAMPILAN “COOKSPIRE” DI FIGMA KEL 5 (1).pdf`)
- Laporan proyek kelompok (`Kelompok 5 cookspire fix (2).docx`)

## Cara Menjalankan Lokal
1. **Instal dependensi** pada folder aplikasi mobile maupun backend:
   ```bash
   npm install
   ```
2. **Setup Database & Backend:**
- Import file SQL ke database MySQL lokal.
- Sesuaikan kredensial database pada folder `config/`.
- Jalankan server Express:
     ```bash
     node server.js
     ```
3. **Jalankan Aplikasi Mobile (Expo):**
- Pastikan URL API pada frontend mengarah ke alamat IP lokal komputer Anda.
- Jalankan Metro Bundler:
     ```bash
     npx expo start
     ```
