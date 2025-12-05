# 🚀 Panduan Deploy Website Kasir PENGDA

Panduan lengkap untuk deploy website kasir ke internet agar bisa diakses dari mana saja.

## 📋 Persiapan

1. **Pastikan sudah punya akun GitHub** (gratis)
   - Daftar di: https://github.com/signup

2. **Install Git** (jika belum ada)
   - Download: https://git-scm.com/downloads
   - Install seperti biasa

3. **Pilih platform backend** (pilih salah satu):
   - **Render.com** (paling mudah, gratis)
   - **Railway.app** (gratis, auto-deploy)
   - **Vercel** (gratis, serverless)

---

## 🎯 LANGKAH 1: Upload ke GitHub

### 1.1. Buat Repository Baru di GitHub

1. Login ke GitHub
2. Klik tombol **"+"** di kanan atas → **"New repository"**
3. Isi:
   - **Repository name**: `kasir-pengda` (atau nama lain)
   - **Description**: Website Kasir PENGDA
   - **Visibility**: Public (untuk GitHub Pages gratis)
   - Jangan centang "Initialize with README"
4. Klik **"Create repository"**

### 1.2. Upload File ke GitHub

Buka **PowerShell** atau **Command Prompt** di folder project Anda:

```bash
# Masuk ke folder project
cd "C:\Users\LOQ\Downloads\PENGDA WEBSITE"

# Inisialisasi Git
git init

# Tambahkan semua file
git add .

# Commit
git commit -m "Initial commit - Website Kasir PENGDA"

# Hubungkan ke GitHub (ganti USERNAME dengan username GitHub Anda)
git remote add origin https://github.com/USERNAME/kasir-pengda.git

# Push ke GitHub
git branch -M main
git push -u origin main
```

**Catatan**: Jika diminta login, gunakan:
- **Username**: username GitHub Anda
- **Password**: Personal Access Token (bukan password GitHub)
  - Cara buat token: GitHub → Settings → Developer settings → Personal access tokens → Generate new token
  - Centang scope: `repo`
  - Copy token dan gunakan sebagai password

---

## 🌐 LANGKAH 2: Deploy Backend ke Render.com (PALING MUDAH)

### 2.1. Buat Akun Render

1. Buka: https://render.com
2. Klik **"Get Started for Free"**
3. Pilih **"Sign up with GitHub"** (paling mudah)
4. Authorize Render untuk akses GitHub

### 2.2. Deploy Backend

1. Di dashboard Render, klik **"New +"** → **"Web Service"**
2. Pilih repository `kasir-pengda` yang sudah di-upload
3. Isi konfigurasi:
   - **Name**: `kasir-pengda-backend` (atau nama lain)
   - **Region**: Pilih yang terdekat (Singapore untuk Indonesia)
   - **Branch**: `main`
   - **Root Directory**: (kosongkan)
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: **Free** (gratis)
4. Scroll ke bawah, klik **"Create Web Service"**
5. Tunggu proses deploy (5-10 menit)
6. Setelah selesai, **copy URL backend** (contoh: `https://kasir-pengda-backend.onrender.com`)

**⚠️ PENTING**: 
- Render free tier akan "sleep" setelah 15 menit tidak aktif
- Request pertama setelah sleep akan lambat (cold start)
- Untuk production, pertimbangkan upgrade ke paid plan

---

## 🌐 LANGKAH 2 ALTERNATIF: Deploy Backend ke Railway.app

### 2.1. Buat Akun Railway

1. Buka: https://railway.app
2. Klik **"Start a New Project"**
3. Pilih **"Deploy from GitHub repo"**
4. Login dengan GitHub dan authorize

### 2.2. Deploy Backend

1. Pilih repository `kasir-pengda`
2. Railway akan otomatis detect Node.js project
3. Klik **"Deploy"**
4. Tunggu proses deploy
5. Setelah selesai, klik **"Settings"** → **"Generate Domain"**
6. **Copy URL backend** (contoh: `https://kasir-pengda-production.up.railway.app`)

---

## 📄 LANGKAH 3: Aktifkan GitHub Pages (Frontend)

### 3.1. Setup GitHub Pages

1. Buka repository di GitHub
2. Klik **"Settings"** (di menu atas)
3. Scroll ke **"Pages"** (sidebar kiri)
4. Di bagian **"Source"**:
   - Pilih branch: **`main`**
   - Pilih folder: **`/ (root)`**
5. Klik **"Save"**
6. Tunggu 1-2 menit
7. Website akan tersedia di: `https://USERNAME.github.io/kasir-pengda`

### 3.2. Update API URL di Frontend

1. Buka file `index.html` di GitHub (klik file → edit)
2. Cari baris dengan `id="apiUrl"`
3. Ubah `value` dari `http://localhost:3000` ke URL backend Anda:

```html
<!-- Ganti dengan URL backend dari Render/Railway -->
<input type="text" id="apiUrl" placeholder="http://localhost:3000" value="https://kasir-pengda-backend.onrender.com">
```

4. Klik **"Commit changes"**

**Atau** biarkan user input manual di website (tidak perlu edit file).

---

## ✅ LANGKAH 4: Test Website

1. Buka website di: `https://USERNAME.github.io/kasir-pengda`
2. Di input "API Server URL", pastikan sudah terisi URL backend
3. Coba input transaksi:
   - Nama Barang: Test
   - Jumlah: 1
   - Harga: 10000
   - Pembayaran: Tunai
4. Klik **"Simpan Transaksi"**
5. Jika berhasil, akan muncul pesan "✅ Transaksi berhasil disimpan ke Excel!"
6. Klik **"Refresh Data"** untuk melihat riwayat

---

## 🔧 Troubleshooting

### Error: "Failed to fetch" atau "Network error"

**Penyebab**: Backend belum aktif atau URL salah

**Solusi**:
1. Pastikan backend sudah di-deploy dan running
2. Cek URL backend di Render/Railway dashboard
3. Test URL backend langsung di browser: `https://your-backend-url.com/health`
4. Pastikan URL di input "API Server URL" benar

### Error: "Cannot GET /"

**Penyebab**: Backend tidak bisa akses file Excel

**Solusi**:
- File Excel akan dibuat otomatis di server
- Pastikan server memiliki permission write

### Website tidak muncul di GitHub Pages

**Solusi**:
1. Pastikan repository adalah **Public**
2. Tunggu 5-10 menit (GitHub Pages butuh waktu)
3. Cek di Settings → Pages apakah sudah aktif

### Backend "sleep" di Render

**Penyebab**: Render free tier sleep setelah 15 menit tidak aktif

**Solusi**:
- Request pertama akan lambat (tunggu 30-60 detik)
- Atau upgrade ke paid plan

---

## 📝 Catatan Penting

1. **File Excel di Server**: 
   - File Excel akan tersimpan di server backend (Render/Railway)
   - Bukan di komputer Anda
   - Untuk download, bisa tambahkan endpoint download di server

2. **Data Persistence**:
   - Render free tier: Data hilang jika service dihapus
   - Railway free tier: Data hilang jika project dihapus
   - Untuk production, pertimbangkan database (MongoDB, PostgreSQL)

3. **Update Website**:
   - Edit file di GitHub → Commit → Otomatis update
   - Backend perlu restart manual di Render/Railway (atau auto-restart jika ada perubahan)

---

## 🎉 Selesai!

Website kasir Anda sekarang sudah online dan bisa diakses dari mana saja!

**URL Frontend**: `https://USERNAME.github.io/kasir-pengda`  
**URL Backend**: `https://your-backend-url.com`

---

**Butuh bantuan?** Baca README.md atau buat issue di GitHub repository.

