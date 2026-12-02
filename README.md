# RapiKas — Rapikan Keuangan, Rapikan Masa Depan (Online & Offline PWA)

Aplikasi pencatatan keuangan pribadi dan keluarga **offline-first PWA** yang dapat dipakai langsung di HP maupun desktop (bisa di-install seperti aplikasi native), mendukung banyak pengguna (**multi-user**), dan siap dikomersilkan dengan biaya operasional **Rp0 (gratis)** menggunakan **Cloudflare Workers + D1**.

## Fitur Utama

- **100% Offline-First + Sinkronisasi Cloud**: Tetap bisa mencatat transaksi tanpa koneksi internet (disimpan lokal + Service Worker cache). Saat online & masuk akun, data otomatis disinkronkan antar perangkat.
- **Buku Kas Keluarga / Bersama (Multi-User Kolaborasi)**: Suami, istri, atau anggota keluarga masing-masing login dengan email sendiri, buat **Buku Kas Keluarga**, lalu gabung lewat **Kode Undangan** (bisa dikirim langsung via WhatsApp). Setiap transaksi otomatis tersinkron ke semua HP dan menampilkan label **siapa yang mencatat** (`oleh Nama`).
- **Multi-Dompet / Rekening**: Tunai, Rekening Bank, E-Wallet, Tabungan, Investasi — lengkap dengan saldo otomatis per dompet, mutasi, dan **Transfer antar dompet**.
- **Pemasukan, Pengeluaran & Edit Transaksi**: Pengeluaran, Pendapatan tetap, Pendapatan tidak tetap, Transfer, pencarian & filter berdasarkan jenis/dompet, serta fitur **Edit** dan **Hapus**.
- **Anggaran Bulanan (Budgeting)**: Tetapkan batas anggaran bulanan per kategori pengeluaran dengan progress bar otomatis & peringatan di Beranda saat mencapai ≥ 80% atau melebihi batas.
- **Hutang & Piutang + Tagih WhatsApp**: Catat hutang/piutang, setoran bertahap, opsi catat otomatis ke dompet kas, pengingat jatuh tempo, riwayat pembayaran, dan tombol **Tagih lewat WhatsApp**.
- **Laporan, Export CSV & Cadangan JSON**: Grafik batang per kategori, ringkasan 6 bulan terakhir, posisi kekayaan bersih, **Export CSV** (siap buka di Excel/Google Sheets), dan cadangan/pulihkan JSON.
- **Tema Gelap / Terang / Otomatis**: Nyaman dipakai siang maupun malam.

## Struktur Proyek

```text
buku-kas-pribadi/
├── public/                 # Frontend PWA (tanpa build step)
│   ├── index.html          # Halaman utama & dialog
│   ├── styles.css          # Tampilan responsif (light/dark mode)
│   ├── app.js              # Logika kas, dompet, budget, hutang, CSV & sync
│   ├── manifest.webmanifest# Konfigurasi install PWA
│   ├── sw.js               # Service Worker untuk mode offline
│   └── icons/              # Ikon PWA (SVG & PNG)
├── src/
│   └── worker.js           # Backend Cloudflare Workers (Auth PBKDF2 + Sync D1)
├── schema.sql              # Skema database Cloudflare D1 (SQLite)
└── wrangler.jsonc          # Konfigurasi deploy Cloudflare Workers + D1
```

## Cara Menjalankan Lokal (Tanpa Install Node.js)

Untuk mencoba langsung tampilan PWA & semua fitur offline-first di browser:

```bash
cd /Users/saparwadiashari/.gemini/antigravity/scratch/buku-kas-pribadi/public
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080` di browser.

## Cara Deploy Gratis & Komersil ke Cloudflare Workers + D1

Cloudflare Free Plan memperbolehkan penggunaan komersial dengan kuota harian yang sangat besar (100.000 request Worker/hari, 5 GB D1, 5 juta read D1/hari, bandwidth aset statis tanpa batas). Karena aplikasi ini **offline-first**, sebagian besar aktivitas pengguna tidak menyentuh server — hanya saat sinkronisasi saja.

### Langkah Deploy (memerlukan Node.js & akun Cloudflare gratis):

1. **Login ke Cloudflare CLI**:
   ```bash
   npx wrangler login
   ```
2. **Buat database D1**:
   ```bash
   npx wrangler d1 create buku-kas-db
   ```
   Salin nilai `database_id` yang muncul, lalu tempelkan menggantikan `REPLACE_WITH_YOUR_D1_DATABASE_ID` di file `wrangler.jsonc`.
3. **Jalankan skema database**:
   ```bash
   npx wrangler d1 execute buku-kas-db --remote --file=./schema.sql
   ```
4. **Deploy aplikasi**:
   ```bash
   npx wrangler deploy
   ```

Selesai! Aplikasi Anda langsung online dengan HTTPS, PWA installable, multi-user login/register, dan sinkronisasi cloud otomatis. Anda juga bisa menghubungkan domain sendiri (custom domain) langsung dari Dashboard Cloudflare secara gratis.
