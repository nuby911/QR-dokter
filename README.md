# MediQR (`QR-dokter`) — Sistem Resep Digital QR Offline-First

![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-44.7-47848F?logo=electron&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-3.0-6E9F18?logo=vitest&logoColor=white)

**MediQR** adalah sistem peresepan medis digital berbasis kode QR terkompresi dengan tanda tangan kriptografis **Ed25519**. Sistem ini dipisahkan menjadi **3 aplikasi mandiri** yang terisolasi perannya — dua aplikasi desktop offline berbasis Electron (Dokter & Apotek) dan satu portal web PWA untuk Pasien — sehingga resep tetap dapat dibuat, dibaca, dan diverifikasi keasliannya tanpa bergantung pada server pusat.

---

## Arsitektur 3 Aplikasi Mandiri

| Aplikasi | Lokasi | Platform | Port Default | Peran Utama |
|---|---|---|---|---|
| **MediQR Dokter** | `apps/dokter/` | Desktop (Electron + Next.js) | `3001` | Pembuatan resep offline, penandatanganan Ed25519, cetak struk thermal 80mm |
| **MediQR Pasien** | `apps/pasien-web/` | Web / PWA (Next.js) | `3000` | Pemindaian & pratinjau resep digital dari kamera ponsel |
| **MediQR Apotek** | `apps/apotek/` | Desktop (Electron + Next.js) | `3003` | Verifikasi QR resep, manajemen stok etalase, dan penyerahan obat |

---

## Fitur Utama

### 1. MediQR Dokter (`apps/dokter`)
- Berjalan **100% offline** di jendela desktop native (Electron).
- **Onboarding wajib saat pertama kali dijalankan** untuk inisialisasi profil dan pasangan kunci dokter.
- Form peresepan medis lengkap (data pasien, daftar obat, dosis, dan *signa*).
- Tanda tangan digital **Ed25519** (`@noble/ed25519`) dengan kunci privat tersimpan lokal.
- Pratinjau & cetak **struk thermal 80mm** berisi kode QR terkompresi (`lz-string`) berstandar *Quiet Zone* ISO/IEC 18004.

### 2. MediQR Pasien (`apps/pasien-web`)
- Satu-satunya antarmuka berbasis web dan mendukung **PWA (*Progressive Web App*)** yang dapat dipasang di ponsel maupun desktop (dilengkapi *Service Worker* untuk dukungan offline).
- Dekode payload URL `#d=...` secara lokal di peramban menggunakan `lz-string` dan verifikasi tanda tangan dokter secara instan.
- Menampilkan kartu resep digital, jadwal minum obat (pagi/siang/malam), serta peringatan obat keras/antibiotik.
- Modal **QR kontras tinggi** untuk ditunjukkan langsung ke apoteker saat menebus obat.

### 3. MediQR Apotek (`apps/apotek`)
- Memulai dengan **state inventaris bersih (tanpa data dummy)** dan alur onboarding wajib untuk apotek.
- Pemindaian QR resep masuk melalui **USB Barcode Gun**, kamera web (`html5-qrcode`), atau input manual.
- **Hard Security Gate** — memverifikasi tanda tangan Ed25519 dokter dan menolak/mengunci transaksi bila resep tidak valid atau telah dimodifikasi.
- Pencocokan item resep terhadap stok inventaris lokal, pemotongan stok otomatis saat penyerahan obat, serta manajemen etalase obat dan riwayat penebusan.

---

## Teknologi yang Digunakan

- **Framework UI:** Next.js `14.2`, React `18.3`, TypeScript `5.7`
- **Styling & Ikon:** Tailwind CSS `3.4`, `lucide-react`, `clsx`, `tailwind-merge`
- **Desktop Wrapper:** Electron `44.7`
- **Kriptografi & QR:** `@noble/ed25519`, `@noble/hashes`, `lz-string`, `qrcode`, `html5-qrcode`
- **Pengujian:** Vitest `3.0` (10 berkas uji mencakup kriptografi/codec, onboarding, portal dokter/apotek, tampilan pasien, PWA offline, *edge cases*, dan alur E2E)

---

## Struktur Proyek

```text
QR-dokter/
├── apps/
│   ├── dokter/                # Aplikasi Desktop Dokter (Next.js + Electron, port 3001)
│   ├── apotek/                # Aplikasi Desktop Apotek (Next.js + Electron, port 3003)
│   └── pasien-web/            # Portal Web & PWA Pasien (Next.js, port 3000)
├── docs/                      # Dokumen rencana implementasi
├── public/                    # Aset ikon & manifest PWA root
├── tests/                     # Suite pengujian Vitest (unit, integrasi, E2E)
├── 1-Aplikasi-Dokter.bat      # Peluncur cepat Windows — MediQR Dokter
├── 2-Web-Pasien.bat           # Peluncur cepat Windows — Portal Web Pasien
├── 3-Aplikasi-Apotek.bat      # Peluncur cepat Windows — MediQR Apotek
├── Pasang-Shortcut-Desktop.bat# Pemasang shortcut desktop Windows
├── PANDUAN_3_APLIKASI.md      # Panduan ringkas operasional 3 aplikasi
├── 2026-10-10-qr-prescription-system-design.md # Dokumen desain sistem
├── package.json
├── vitest.config.ts
└── README.md
```

---

## Prasyarat & Cara Menjalankan

### Prasyarat
- Node.js (versi 18 LTS atau lebih baru) dan npm
- Sistem operasi Windows jika ingin menggunakan peluncur `.bat` dan pemasang shortcut desktop

### 1. Instalasi Dependensi

Clone repository lalu instal dependensi pada root serta masing-masing sub-aplikasi yang akan dijalankan:

```bash
git clone https://github.com/nuby911/QR-dokter.git
cd QR-dokter

npm install
npm --prefix apps/dokter install
npm --prefix apps/pasien-web install
npm --prefix apps/apotek install
```

### 2. Menjalankan via npm Scripts

```bash
# Mode web development
npm run dev:dokter      # http://localhost:3001
npm run dev:pasien      # http://0.0.0.0:3000
npm run dev:apotek      # http://0.0.0.0:3003

# Membuka jendela desktop Electron
npm run app:dokter
npm --prefix apps/apotek run app
```

### 3. Menjalankan via Peluncur Windows (`.bat`)

- `1-Aplikasi-Dokter.bat` — Menjalankan jendela desktop **MediQR Dokter**.
- `2-Web-Pasien.bat` — Menjalankan web server **MediQR Pasien** pada `0.0.0.0:3000` (dapat diakses dari ponsel dalam satu jaringan Wi-Fi lokal).
- `3-Aplikasi-Apotek.bat` — Menjalankan jendela desktop **MediQR Apotek**.
- `Pasang-Shortcut-Desktop.bat` — Opsional, dijalankan sekali untuk membuat shortcut di Desktop Windows.

> **Catatan Tunnel Publik (`cloudflared`):** Binary `cloudflared.exe` tidak disimpan di dalam repository untuk menjaga ukuran Git tetap ringan. Jika ingin mengekspos `apps/pasien-web` ke internet melalui Cloudflare Tunnel, pasang `cloudflared` secara terpisah (mis. via `winget install --id Cloudflare.cloudflared`) lalu jalankan `cloudflared tunnel --url http://localhost:3000`.

---

## Pengujian

Jalankan seluruh suite pengujian Vitest dari direktori root:

```bash
npm test
```

## Dokumentasi Tambahan

- [PANDUAN_3_APLIKASI.md](./PANDUAN_3_APLIKASI.md) — Panduan operasional terpisah untuk Dokter, Apotek, dan Pasien.
- [2026-10-10-qr-prescription-system-design.md](./2026-10-10-qr-prescription-system-design.md) — Dokumen arsitektur dan desain sistem resep QR.
