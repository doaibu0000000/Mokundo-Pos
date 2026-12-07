<div align="center">
  <img src="docs/logo.png" alt="Logo Mokundo POS" width="88" height="88" />

  <h1>Mokundo POS</h1>

  <p><strong>Sistem Kasir (Point of Sale) Progressive Web App Offline-First</strong></p>

  <p>
    Aplikasi kasir modern berbasis web (<strong>React 19 + TypeScript + Vite 8 + Dexie.js</strong>)
    dengan antarmuka adaptif <strong>Neumorphic</strong> yang memisahkan mode
    <strong>Mobile (GoPay-style)</strong> pada layar &lt; 1024px dan <strong>Desktop Admin Sidebar</strong>
    pada layar lebar, dukungan <em>Light / Dark / High Contrast Mode</em>, cetak struk thermal Bluetooth,
    serta sinkronisasi cloud real-time berbasis <strong>Supabase</strong>.
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Offline%20DB-Dexie%20%2F%20IndexedDB-0F766E?style=flat-square" alt="Dexie IndexedDB" />
    <img src="https://img.shields.io/badge/PWA-Installable%20Offline--First-5A0FC8?style=flat-square" alt="PWA Offline-First" />
    <a href="https://doaibu0000000.github.io/Mokundo-Pos/"><img src="https://img.shields.io/badge/Live%20App-GitHub%20Pages-1D4ED8?style=flat-square&logo=github&logoColor=white" alt="Live GitHub Pages" /></a>
  </p>

  <p>
    <a href="#ringkasan-sistem">Ringkasan</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan Aplikasi</a> &bull;
    <a href="#peran--fitur-utama">Fitur Utama</a> &bull;
    <a href="#matriks-hak-akses-role">Hak Akses</a> &bull;
    <a href="#database-sinkronisasi--cetak">Database &amp; Cetak</a> &bull;
    <a href="#struktur-proyek">Struktur Proyek</a> &bull;
    <a href="#instalasi--menjalankan-aplikasi">Instalasi</a>
  </p>
</div>

<p align="center">
  <img src="docs/screenshots/02-dashboard-desktop.webp" alt="Dashboard Ringkasan Bisnis Mokundo POS" width="100%" />
  <br />
  <sub><em>Tampilan Desktop Admin Mokundo POS — Statistik omset, profit harian, dan grafik pendapatan Recharts 7/30 hari</em></sub>
</p>

---

## Ringkasan Sistem

**Mokundo POS** adalah aplikasi kasir (*Point of Sale*) **Progressive Web App (PWA)** yang dirancang dengan prinsip *offline-first* agar operasional kasir tetap berjalan mulus tanpa gangguan meski koneksi internet terputus, lalu otomatis tersinkronisasi kembali ke cloud ketika perangkat terhubung.

### Nilai Tambah Utama

- **Dual-Layout Adaptif Otomatis**: Tampilan **Desktop Admin** dengan sidebar navigasi di layar `>= 1024px` (`WebLayout`), dan tampilan **Mobile GoPay-style** dengan kartu ringkasan omset serta *bottom navigation* pada HP/Tablet (`MobileLayout`).
- **Offline-First dengan IndexedDB (Dexie.js)**: Seluruh transaksi, produk, kategori, shift, dan log stok tersimpan lokal secara instan di peramban sebelum dikirim ke antrean sinkronisasi (`sync_queue`).
- **Sinkronisasi Cloud & Broadcast Instan**: Terintegrasi dengan PostgreSQL + Supabase Realtime CDC serta mekanisme *force-logout* lintas perangkat saat kata sandi akun diperbarui Admin.
- **Sistem Design Neumorphic Multi-Tema**: Mendukung **Light Mode** (`#E6E9EF`), **Dark Mode** (`#1a1a1a` / `#2c2c2c`), dan **High Contrast Mode** untuk aksesibilitas.
- **Siap Cetak Struk Multi-Jalur**: Mendukung koneksi langsung **Bluetooth Thermal Printer (ESC/POS)** via Web Bluetooth API, unduh **PDF (`jsPDF`)** dengan QR Code struk, maupun cetak peramban.

---

## Tampilan Aplikasi

### Dashboard Utama — Desktop Admin & Mobile App

Tata letak berpindah otomatis berdasarkan lebar viewport melalui `LayoutSelector` di `src/App.tsx`.

<table>
  <tr>
    <th width="66%">Tampilan Desktop (Sidebar Admin)</th>
    <th width="34%">Tampilan Mobile (GoPay-style)</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/02-dashboard-desktop.webp" alt="Dashboard Desktop Mokundo POS" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/03-dashboard-mobile.webp" alt="Dashboard Mobile Mokundo POS" width="100%" />
    </td>
  </tr>
</table>

---

### Layar Kasir (POS) & Manajemen Produk

Kasir mendukung pencarian menu, filter kategori, pilihan varian produk melalui modal interaktif, pemisahan saluran pesanan (*Dine-in*, *Take Away*, *GrabFood*, *GoFood*, *ShopeeFood*, *TikTok*), serta pengelolaan SKU, HPP, kategori, dan ekspor/impor CSV produk.

<table>
  <tr>
    <th width="50%">Layar Transaksi Kasir (POS)</th>
    <th width="50%">Manajemen Produk &amp; Stok</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/04-kasir-pos.webp" alt="Layar Kasir POS Mokundo" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/05-produk-stok.webp" alt="Halaman Manajemen Produk dan Stok" width="100%" />
    </td>
  </tr>
</table>

---

### Laporan Keuangan & Pengaturan Sistem

Admin dan Manajer dapat memeriksa riwayat transaksi beserta rincian item dan peringkat menu terlaris, mengekspor laporan CSV, sekaligus mengatur printer thermal, shift laci kasir, keamanan sandi, dan sinkronisasi cloud.

<table>
  <tr>
    <th width="50%">Laporan Penjualan &amp; Riwayat</th>
    <th width="50%">Pengaturan Toko, Printer &amp; Shift</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/06-laporan-keuangan.webp" alt="Laporan Keuangan Mokundo POS" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/07-pengaturan.webp" alt="Halaman Pengaturan Mokundo POS" width="100%" />
    </td>
  </tr>
</table>

---

### Autentikasi & Dukungan Dark Mode

Layar masuk mendukung validasi hash kata sandi lokal maupun pembaruan kredensial terbaru saat online, dan antarmuka aplikasi menyediakan **Dark Mode** penuh berbasis CSS token.

<table>
  <tr>
    <th width="50%">Layar Login (Offline &amp; Cloud Sync)</th>
    <th width="50%">Dashboard Neumorphic Dark Mode</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/01-login.webp" alt="Layar Login Mokundo POS" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/08-dark-mode-dashboard.webp" alt="Dashboard Dark Mode Mokundo POS" width="100%" />
    </td>
  </tr>
</table>

---

## Peran & Fitur Utama

### Modul Operasional & Keuangan

- **Transaksi POS (`TransaksiView`)**: Keranjang belanja multi-varian, catatan per item, diskon nominal, PPN & *service charge*, pemilihan 6 platform penjualan (*Dine-in*, *Take Away*, *GrabFood*, *GoFood*, *ShopeeFood*, *TikTok*), 7 metode pembayaran (*Tunai*, *QRIS*, *Bank*, *DANA*, *GoPay*, *OVO*, *ShopeePay*), serta kalkulasi kembalian otomatis (`src/shared/lib/math.ts`).
- **Produk & Stok (`ProdukView`)**: CRUD produk & kategori, foto produk dengan pemotongan gambar (`react-image-crop`), SKU, HPP, ambang batas stok menipis (`threshold_stok`), serta ekspor/impor CSV.
- **Dashboard (`DashboardView`)**: Ringkasan omset hari ini, profit bersih, jumlah order, indikator stok menipis, serta grafik batang + garis 7 hari dan 30 hari (`Recharts` `ComposedChart`).
- **Laporan (`LaporanView`)**: Filter rentang waktu (*Hari Ini*, *7 Hari*, *30 Hari*), daftar riwayat transaksi (`COMPLETED` / `VOIDED`), rincian item transaksi, peringkat **Menu Terlaris**, serta ekspor CSV.
- **Pengaturan (`PengaturanView`)**: Edit profil toko, header/footer struk & QR Code promo WhatsApp/URL, koneksi Printer Thermal Bluetooth & pilihan lebar kertas, rekonsiliasi tutup shift & hitung laci kasir, ganti kata sandi pengguna, konf. sinkronisasi Supabase runtime, serta tombol *Dark Mode* & reset data aplikasi.

---

## Matriks Hak Akses (Role)

Hak akses dikendalikan di sisi navigasi `WebLayout` (`layout-web.tsx`), `MobileLayout` (`layout-mobile.tsx`), dan `setActiveTab()` (`AppContext.tsx`):

| Fitur / Modul | Admin | Manajer | Kasir |
| :--- | :---: | :---: | :---: |
| **Dashboard Ringkasan & Grafik** | Penuh | Penuh | Dibatasi |
| **Produk & Kategori** | Penuh | Penuh | Dibatasi |
| **Transaksi (POS) & Pembayaran** | Penuh | Penuh | Penuh |
| **Laporan Penjualan & Menu Terlaris** | Penuh | Penuh | Dibatasi |
| **Pengaturan Lengkap (Toko, Printer, Cloud, Shift, User)** | Penuh | Penuh | Profil / Terbatas |

---

## Database, Sinkronisasi & Cetak

### 1. Skema Penyimpanan Lokal (`Dexie.js` — `MokundoPOSDatabase`)

| Tabel | Kegunaan |
| :--- | :--- |
| `users` | Akun pengguna (`Admin`, `Manajer`, `Kasir`) dengan password hash SHA-256 |
| `stores` | Konfigurasi toko (nama, alamat, PPN, *service charge*, struk, lebar kertas, QR, opsi sinkronisasi) |
| `products` & `categories` | Master kategori serta produk lengkap beserta varian, harga jual, HPP, SKU, stok, & gambar |
| `transactions` & `transaction_items` | Header transaksi (metode bayar, platform, total, status sync/void, shift) beserta item pesanan |
| `shifts` | Catatan buka/tutup laci kasir, modal awal, penjualan tunai vs non-tunai, & selisih kas |
| `stock_logs` & `sync_queue` | Riwayat pergerakan stok (`IN`/`OUT`) dan antrean sinkronisasi offline ke cloud |

Migrasi skema SQL sisi cloud tersedia pada folder `supabase/migrations/` (`001_initial_setup.sql` hingga `006_fix_missing_transactions.sql`). Konfigurasi endpoint cloud juga dapat diubah langsung melalui **Pengaturan → Sinkronisasi Cloud** tanpa membangun ulang aplikasi.

### 2. Cetak Struk (`PrintService`)

| Metode | Dukungan & Detail |
| :--- | :--- |
| **Bluetooth Thermal (ESC/POS)** | Koneksi langsung lewat Web Bluetooth API (Chrome Android/Desktop); mendukung ukuran kertas `44mm`, `48mm`, `57mm`, `58mm`, `76mm`, `80mm`, dan `112mm`. |
| **PDF (`jsPDF`)** | Menghasilkan file struk PDF lengkap beserta QR Code transaksi/promo (`qrcode`). |
| **Browser Print** | Cetak melalui iframe tersembunyi & dialog print bawaan browser. |

---

## Arsitektur & Tech Stack

| Kategori | Teknologi |
| :--- | :--- |
| **UI & Bahasa** | React 19, TypeScript (~6.0), Vite 8, CSS Design Tokens (Neumorphic Light/Dark/HC) |
| **Database Offline & Cloud** | Dexie.js 4 (IndexedDB) & Supabase JS 2 (PostgreSQL + Realtime CDC) |
| **Visualisasi & Media** | Recharts 3 (`ComposedChart`), `lucide-react`, `react-image-crop`, `jimp` |
| **Struk & Utilitas** | `jspdf` 4, `qrcode` 1.5, Web Bluetooth ESC/POS, Web Crypto SHA-256 |
| **PWA & Caching** | `vite-plugin-pwa` (Workbox Service Worker, *autoUpdate*, cache API offline) |
| **Quality & Testing** | Vitest 4 + `@testing-library/react`, `jsdom`, & `oxlint` |

---

## Struktur Proyek

```text
Mokundo-Pos/
├── .github/workflows/
│   └── deploy.yml                  # Build Vite otomatis & publikasi ke cabang gh-pages
├── public/                         # Aset statis & ikon PWA installable (192px, 512px, maskable, splash)
├── docs/                           # Aset dokumentasi (logo.png & screenshots/*.webp)
├── supabase/
│   └── migrations/                 # Skema SQL PostgreSQL, kebijakan RLS & Realtime (001–006)
├── src/
│   ├── app/
│   │   ├── layout-mobile/          # Antarmuka HP/Tablet (< 1024px) & Home GoPay-style
│   │   └── layout-web/             # Antarmuka Desktop (>= 1024px) dengan sidebar navigasi
│   ├── modules/
│   │   ├── auth/                   # Layar Login & verifikasi hash sandi offline/online
│   │   ├── dashboard/              # Statistik omset, profit, stok menipis & grafik Recharts
│   │   ├── transaksi/              # Kasir POS, varian menu, platform order & checkout
│   │   ├── produk/                 # CRUD produk, kategori, crop gambar & CSV export/import
│   │   ├── laporan/                # Riwayat transaksi, menu terlaris & rincian struk
│   │   └── pengaturan/             # Profil toko, printer thermal, QR struk, shift, cloud sync & tema
│   ├── shared/
│   │   ├── components/             # Komponen Neumorphic (Card, Button, Input, Modal, BottomSheet)
│   │   ├── design-system/          # tokens.css (Light Mode, Dark Mode, High Contrast)
│   │   ├── lib/                    # math.ts & unit test Vitest (__tests__/math.test.ts)
│   │   ├── services/               # db.ts (Dexie + seeder), syncService.ts, printService.ts
│   │   └── config.ts               # Konfigurasi default sinkronisasi
│   ├── store/
│   │   └── AppContext.tsx          # State global keranjang, shift, user, dark mode & installer PWA
│   ├── App.tsx                     # Switcher layout desktop/mobile & modal force-logout
│   └── main.tsx                    # Entry point aplikasi React
├── index.html
├── vite.config.ts                  # Konfigurasi Vite + VitePWA manifest (/Mokundo-Pos/)
└── package.json
```

---

## Instalasi & Menjalankan Aplikasi

### 1. Prasyarat

- **Node.js 20+** & **npm**

### 2. Pengaturan Lokal & Pengujian

1. **Kloning repositori & pasang dependensi**
   ```bash
   git clone https://github.com/doaibu0000000/Mokundo-Pos.git
   cd Mokundo-Pos
   npm install
   ```

2. **Jalankan server pengembangan**
   ```bash
   npm run dev
   ```
   Akses aplikasi di browser melalui URL yang tampil di terminal (misalnya `http://localhost:5173/Mokundo-Pos/`).

3. **Kredensial Demo Offline Bawaan (IndexedDB)**
   | Peran | Username | Password |
   | :--- | :---: | :---: |
   | **Admin** *(akses penuh seluruh modul)* | `admin` | `admin` |
   | **Kasir** *(khusus layar POS & profil)* | `kasir` | `kasir` |

   > Kata sandi di-hash menggunakan **SHA-256** lewat Web Crypto API sebelum disimpan di IndexedDB.

4. **Jalankan Unit Test, Lint & Build Produksi**
   ```bash
   # Jalankan pengujian kalkulasi kasir (Vitest)
   npm run test

   # Jalankan pemeriksaan kode (oxlint)
   npm run lint

   # Bangun bundle produksi + Service Worker ke folder dist/
   npm run build
   ```

### 3. Publikasi Otomatis (GitHub Pages)

Workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) otomatis menjalankan `npm ci` serta `npm run build` pada setiap push ke cabang `main` dan memublikasikan isi folder `dist/` ke cabang `gh-pages`:
1. Aktifkan **Read and write permissions** pada **Settings &rarr; Actions &rarr; General &rarr; Workflow permissions**.
2. Pada **Settings &rarr; Pages**, pilih sumber **Deploy from a branch** dengan cabang **`gh-pages`** dan folder **`/ (root)`**.
3. Aplikasi PWA akan tayang di `https://<username>.github.io/Mokundo-Pos/`.

---

<p align="center">
  <sub><strong>Mokundo POS</strong> &mdash; Sistem Kasir PWA Offline-First · React + TypeScript + Dexie + Supabase</sub>
</p>
