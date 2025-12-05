# 💰 Website Kasir PENGDA

Website kasir digital dengan database Excel untuk mencatat transaksi penjualan.

## ✨ Fitur

- 📝 Input transaksi: Nama Barang, Jumlah, Harga, Metode Pembayaran (Tunai/QRIS)
- 📊 Riwayat transaksi real-time
- 💾 Data tersimpan langsung ke file Excel (`Penjualan PENGDA.xlsx`)
- 🎨 UI modern dan responsive
- 🌐 Bisa di-deploy ke GitHub Pages + Backend hosting

## 🚀 Cara Menggunakan (Lokal)

### 1. Install Dependencies

```bash
npm install
```

### 2. Jalankan Server

```bash
npm start
```

Server akan berjalan di `http://localhost:3000`

### 3. Buka Website

Buka browser dan akses: `http://localhost:3000`

## 📦 Deploy ke GitHub

### ⭐ Opsi Terbaik: GitHub Pages (100% Client-Side)

Website ini sudah dioptimasi untuk berjalan **100% di browser** tanpa perlu backend server!

**Lihat panduan lengkap di**: [DEPLOY-GITHUB.md](DEPLOY-GITHUB.md)

**Cara cepat:**
1. Upload `index.html` ke GitHub repository
2. Aktifkan GitHub Pages di Settings
3. Selesai! Website langsung online

**Keuntungan:**
- ✅ Gratis (hanya butuh GitHub)
- ✅ Tidak perlu backend server
- ✅ Data tersimpan di browser (localStorage)
- ✅ Bisa export/import Excel

### Opsi 2: GitHub Pages (Frontend) + Backend Terpisah

#### Frontend (GitHub Pages):

1. Upload file `index.html` ke repository GitHub
2. Aktifkan GitHub Pages di Settings → Pages
3. Pilih branch `main` dan folder `/root`
4. Website akan tersedia di: `https://username.github.io/repo-name`

#### Backend (Deploy ke Render/Railway/Vercel):

**Menggunakan Render (Gratis):**

1. Buat akun di [render.com](https://render.com)
2. Pilih "New Web Service"
3. Connect repository GitHub Anda
4. Set:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Environment**: Node
5. Deploy!

**Menggunakan Railway (Gratis):**

1. Buat akun di [railway.app](https://railway.app)
2. Pilih "New Project" → "Deploy from GitHub"
3. Pilih repository Anda
4. Railway akan otomatis detect dan deploy

**Menggunakan Vercel (Serverless):**

1. Install Vercel CLI: `npm i -g vercel`
2. Di folder project, jalankan: `vercel`
3. Ikuti instruksi

#### Update API URL di Frontend:

Setelah backend di-deploy, dapatkan URL backend (contoh: `https://your-app.onrender.com`)

Edit `index.html`, cari input dengan id `apiUrl` dan set default value ke URL backend Anda:

```html
<input type="text" id="apiUrl" placeholder="http://localhost:3000" value="https://your-backend-url.com">
```

Atau biarkan user input manual di website.

### Opsi 2: Full Stack di VPS/Server

1. Clone repository ke server
2. Install Node.js dan npm
3. Jalankan `npm install`
4. Jalankan `npm start`
5. Setup reverse proxy dengan Nginx (opsional)
6. Website akan tersedia di domain Anda

## 📁 Struktur File

```
PENGDA WEBSITE/
├── index.html          # Frontend website kasir
├── server.js           # Backend server (Node.js/Express)
├── package.json        # Dependencies
├── Penjualan PENGDA.xlsx  # Database Excel
├── .gitignore          # Git ignore file
└── README.md           # Dokumentasi
```

## 🔧 Konfigurasi

### Mengubah Sheet Name

Jika sheet di Excel Anda bukan "Data", edit di `server.js`:

```javascript
const SHEET_NAME = "NamaSheetAnda";
```

### Mengubah Port

Edit di `server.js` atau set environment variable:

```bash
PORT=3001 npm start
```

## 📊 Format Excel

File Excel akan memiliki kolom:
- Nama Barang
- Jumlah
- Harga Satuan
- Total
- Pembayaran (Tunai/QRIS)
- Tanggal

## 🛠️ Teknologi

- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Backend**: Node.js, Express
- **Database**: Excel (XLSX)
- **Library**: SheetJS (xlsx)

## 📝 Catatan

- File Excel akan dibuat otomatis jika belum ada
- Data akan ditambahkan ke baris baru setiap transaksi
- Riwayat transaksi menampilkan data terbaru di atas
- Website auto-refresh setiap 30 detik untuk update data

## 🐛 Troubleshooting

### Error: Cannot find module 'xlsx'

```bash
npm install
```

### Error: Port already in use

Ubah port di `server.js` atau kill process yang menggunakan port tersebut.

### Excel file tidak ter-update

Pastikan:
1. Server berjalan
2. File Excel tidak sedang dibuka di aplikasi lain
3. Folder memiliki permission write

## 📄 License

ISC

## 👤 Author

PENGDA

---

**Selamat menggunakan! 🎉**

