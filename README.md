<div align="center">
  <img src="docs/logo.png" alt="Logo Mokundo POS" width="84" height="84" />

  <h1>Mokundo POS</h1>
  <p><strong>Aplikasi Kasir Web Offline-First untuk UMKM &amp; Kedai</strong></p>

  <p>
    Aplikasi kasir berbasis web yang tetap bisa dipakai berjualan meski internet sedang mati.
    Tampilannya otomatis menyesuaikan layar komputer maupun HP, lengkap dengan laporan omset,
    kelola stok, cetak struk thermal Bluetooth, dan mode gelap.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Aplikasi-PWA%20Offline--First-1D4ED8?style=flat-square" alt="PWA Offline-First" />
    <img src="https://img.shields.io/badge/Tampilan-Desktop%20%26%20Mobile-0F766E?style=flat-square" alt="Desktop & Mobile" />
    <img src="https://img.shields.io/badge/Cetak-Bluetooth%20Thermal%20%26%20PDF-334155?style=flat-square" alt="Cetak Struk" />
    <a href="https://doaibu0000000.github.io/Mokundo-Pos/"><img src="https://img.shields.io/badge/Demo%20Live-Mokundo--Pos-059669?style=flat-square" alt="Live Demo" /></a>
  </p>

  <p>
    <a href="#tentang-proyek">Tentang</a> &bull;
    <a href="#tampilan-aplikasi">Tampilan</a> &bull;
    <a href="#fitur-utama">Fitur</a> &bull;
    <a href="#teknologi--keamanan">Teknologi</a>
  </p>
</div>

<p align="center">
  <img src="docs/screenshots/02-dashboard-desktop.webp" alt="Dashboard Mokundo POS" width="100%" />
  <br />
  <sub><em>Ringkasan omset, profit harian, jumlah transaksi, dan grafik penjualan 7 hingga 30 hari.</em></sub>
</p>

---

## Tentang Proyek

**Mokundo POS** dibuat untuk membantu operasional harian kedai dan UMKM tanpa harus membeli perangkat kasir mahal. Aplikasi bisa dipasang langsung di HP Android, tablet, atau komputer kasir, tetap lancar saat koneksi internet terputus, lalu menyinkronkan data secara otomatis begitu kembali online.

---

## Tampilan Aplikasi

<table>
  <tr>
    <th width="66%">Tampilan Desktop (Admin &amp; Kasir)</th>
    <th width="34%">Tampilan Mobile (HP / Tablet)</th>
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

<table>
  <tr>
    <th width="50%">Layar Transaksi Kasir</th>
    <th width="50%">Manajemen Produk &amp; Stok</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/04-kasir-pos.webp" alt="Layar Kasir POS" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/05-produk-stok.webp" alt="Produk dan Stok" width="100%" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">Laporan Penjualan</th>
    <th width="50%">Pengaturan &amp; Mode Gelap</th>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/screenshots/06-laporan-keuangan.webp" alt="Laporan Penjualan" width="100%" />
    </td>
    <td valign="top">
      <img src="docs/screenshots/08-dark-mode-dashboard.webp" alt="Mode Gelap Mokundo POS" width="100%" />
    </td>
  </tr>
</table>

---

## Fitur Utama

- **Kasir Cepat &amp; Fleksibel** - Pilih varian menu, tambah catatan pesanan, diskon, PPN, layanan (*Dine-in, Take Away, GrabFood, GoFood, ShopeeFood, TikTok*), dan 7 metode bayar termasuk Tunai dan QRIS.
- **Tetap Jalan Tanpa Internet** - Data tersimpan dulu di perangkat sehingga antrean kasir tidak berhenti saat sinyal hilang, lalu tersinkron otomatis ke server cloud ketika online.
- **Stok &amp; Kategori Produk** - Atur harga jual, modal (HPP), stok minimal, foto produk, hingga ekspor dan impor data lewat CSV.
- **Laporan &amp; Menu Terlaris** - Pantau omset, profit, riwayat transaksi harian/bulanan, serta daftar menu paling laku.
- **Cetak Struk Thermal &amp; PDF** - Mendukung printer Bluetooth (ukuran kertas 44mm sampai 112mm), cetak browser, dan simpan struk PDF dengan QR Code toko.
- **Pembagian Hak Akses** - Akses dipisahkan untuk **Admin**, **Manajer**, dan **Kasir**, dilengkapi buka/tutup shift laci kasir.

| Peran | Akses Utama |
| :--- | :--- |
| **Admin &amp; Manajer** | Dashboard, produk &amp; stok, kasir, laporan keuangan, dan pengaturan toko |
| **Kasir** | Layar transaksi kasir, cetak struk, dan profil akun |

---

## Teknologi &amp; Keamanan

Dibangun dengan **React**, **TypeScript**, **Vite**, **IndexedDB (Dexie)** untuk penyimpanan offline, **Recharts** untuk grafik, serta dukungan sinkronisasi cloud dan cetak struk Bluetooth ESC/POS.

> **Catatan Akses:** Demi keamanan operasional toko, data akun login dan konfigurasi sinkronisasi tidak dicantumkan secara publik dan diatur langsung oleh pemilik atau administrator saat serah terima aplikasi.

```bash
npm install
npm run dev
```

---

<p align="center">
  <sub>Mokundo POS &middot; Aplikasi Kasir Web Offline-First untuk UMKM</sub>
</p>
