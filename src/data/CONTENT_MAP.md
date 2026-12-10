# 🗺️ Content Architecture & Revision Guide - Bindala Tech Landing Page

Panduan ini dibuat agar Anda dapat merevisi teks/materi landing page dengan cepat, terstruktur, dan tanpa khawatir merusak kode layout.

---

## 📑 Peta Bagian (Section Map)

| No | Nama Bagian | Lokasi di `index.html` | Yang Bisa Direvisi |
|---|---|---|---|
| **1** | **Navbar & Header** | `<nav>` | Logo, link menu, tombol CTA |
| **2** | **Hero Section** | `<section id="home">` | Tagline, headline, value proposition, tombol CTA |
| **3** | **Layanan (Services)** | `<section id="services">` | Judul dan deskripsi layanan |
| **4** | **Paket Harga (Pricing)** | `<section id="pricing">` | Nama paket, harga, fitur, dan biaya renewal |
| **5** | **Cara Pesan (How to Order)** | `<section id="how-to-order">` | Tahapan kerja |
| **6** | **Portofolio Karya** | `<section id="portfolio">` | Nama proyek, kategori, deskripsi, link preview |
| **7** | **Testimoni Klien** | `<section id="testimoni">` | Kutipan, nama, perusahaan, dan foto |
| **8** | **Kontak & Form** | `<section id="contact">` | Kontak, tautan WhatsApp, dan form |
| **9** | **Footer** | `<footer>` | Link, sosial media, dan hak cipta |

---

## 🎯 Panduan Cepat Revisi Materi (Ctrl + F Search Keywords)

Saat membuka `index.html` di VS Code, cukup tekan **Ctrl + F** lalu ketik kata kunci berikut untuk langsung menuju ke teks yang ingin Anda ubah:

### 1. Mengubah Nomor WhatsApp & Link Chat
* **Cari kata kunci:** `https://wa.me/`
* **Lokasi:** Tombol konsultasi di hero, tombol CTA tengah, dan tombol WhatsApp di bagian kontak.
* **Format:** Ganti nomor dengan format internasional tanpa tanda `+` (contoh: `https://wa.me/6283116031192?text=Halo%20Bindala%20Tech`).

### 2. Mengubah Paket Harga & Rincian Fitur
* **Cari kata kunci:** `Pilih` atau `Paling Populer`
* **Yang diubah:** Harga, nama paket, dan daftar fitur di dalam tag `<li>`.

### 3. Mengubah Testimoni Klien
* **Cari kata kunci:** `Apa Kata`
* **Yang diubah:** Teks kutipan di dalam tag `<p class="... italic ...">"..."</p>`, serta nama klien pada tag `<h4>`.

### 4. Mengubah Portofolio
* **Cari kata kunci:** `Karya Unggulan`
* **Yang diubah:** Tag `<h3>` nama proyek, kategori di dalam tag `<span>`, serta `src="..."` gambar mockup.

---

## 🚀 File Arsitektur Proyek
```text
landing-page/
├── dist/                   # Aset publik dan CSS hasil build
│   ├── favicon-bindala.png
│   ├── logo-bindala-horizontal.png
│   └── site.css            # Dibuat oleh npm run build
├── src/
│   ├── js/
│   │   └── main.js         # Interaksi halaman
│   ├── data/
│   │   └── CONTENT_MAP.md  # Panduan revisi materi (file ini)
│   └── input.css           # Sumber Tailwind dan styling kustom
├── index.html              # Struktur utama landing page (SEO-optimized)
├── privacy.html            # Kebijakan privasi
├── terms.html              # Syarat dan ketentuan
├── robots.txt              # Panduan search engine crawler
├── sitemap.xml             # Peta halaman untuk Google index
└── package.json            # Script build Tailwind
```
