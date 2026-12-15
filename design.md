# DESIGN.md · Bindala Tech (`bindala.my.id`)

> Dokumen arah desain (*visual direction*) untuk dipasangkan dengan skill `antislop` / `antislop-ui` saat merevisi atau mengembangkan website **Bindala Tech (Bindala Solusi Teknologi)**.

---

## 1. Identity & Brand Direction

- **Brand:** Bindala Tech — *Bindala Solusi Teknologi* (Purwokerto / Banyumas, Jawa Tengah).
- **Produk:** Landing page agensi digital & jasa pembuatan website/aplikasi (Landing Page, Company Profile, Toko Online, Aplikasi Mobile Flutter Basic, serta Program Digitalisasi UMKM Trial 6 Bulan).
- **Kepribadian Visual:** Agensi teknologi lokal yang kredibel, rapi, modern, dan mudah diajak bicara (*approachable*). Menggabungkan otoritas warna indigo-navy korporat dengan aksen teknis *sky/cyan* yang segar dan tombol aksi *emerald* yang akrab dengan ekosistem WhatsApp Indonesia.
- **Gaya Bahasa (Copywriting):** Bahasa Indonesia kasual-profesional, langsung ke inti manfaat dan harga transparan, tanpa jargon korporat kosong. CTA mengarah ke konsultasi langsung bersama **Minda** via WhatsApp.

---

## 2. Dials (`antislop` Liveliness)

- **ENERGY: 2** — Tegas dan profesional, kontras gelap-terang yang jelas antar-seksi, aksen warna terbatas pada fungsi masing-masing.
- **RHYTHM: 2** — Jarak vertikal lapang (`py-20 sm:py-24`), ritme selang-seling seksi gelap (`bg-slate-950` / `bg-dark`) dan terang (`bg-white` / `bg-surface`), serta *container* `max-w-7xl`.
- **MOTION: 2** — Gerakan halus yang mendukung alur baca: *smooth inertia scroll* (Lenis), *scroll-reveal* (`0.7s cubic-bezier(0.16, 1, 0.3, 1)`), *hero particle network* + *mouse spotlight*, dan *marquee* yang berhenti saat *hover*. Wajib tunduk pada `prefers-reduced-motion: reduce`.

---

## 3. Color Palette & Usage Rules

| Token | Hex | Peran & Aturan Pakai |
| :--- | :--- | :--- |
| `--color-brand` / `--color-primary` | `#323B60` | Warna utama merek (Indigo Navy dari logo). Dipakai untuk tombol primer, teks merek di navbar, card rekomendasi, dan ikon utama. |
| `--color-secondary` | `#4B548B` | Slate Blue untuk state `:hover` tombol brand dan gradien *scroll-progress*. |
| `--color-dark` | `#1D233A` | Latar seksi gelap (`#pricing`, `#contact`) dan warna teks judul utama di atas latar terang. |
| `--color-surface` | `#F3F6FA` | Latar seksi terang sekunder (marquee *Cocok Untuk*, `#testimoni`, card `#services`, item `#faq`). |
| `--color-brand-light` | `#EEF2F8` | Latar lembut untuk *badge* kategori terang, ikon *service card*, dan *hover* item marquee. |
| Canvas Light | `#FFFFFF` | Latar utama halaman (`body`), `#services`, `#how-to-order`, `#portfolio`, `#faq`, dan card di atas `bg-surface` / `bg-dark`. |
| Canvas Deep Dark | `#020617` (`slate-950`) | Latar Hero (`#home`) dan `<footer>`. |
| Tech Accent | `#38BDF8` / `#60A5FA` / `#22D3EE` | Aksen teknis: gradien teks headline Hero, partikel canvas, dan tombol paket *Mobile Flutter Basic*. Tidak dipakai untuk teks panjang di atas putih. |
| Action / WhatsApp | `#059669` (`emerald-600`) | Khusus aksi WhatsApp, status aktif/online, dan banner *Program Landing Page Gratis UMKM* (`bg-emerald-900`). Hover: `#047857`. |
| Promo / Rating | `rose-500` / `amber-400` | `rose` hanya untuk *badge* promo diskon; `amber-400` hanya untuk bintang rating & status *In Development*. |

### Aturan Kontras (WCAG AA)
- Teks normal di atas latar terang (`#FFFFFF`, `#F3F6FA`): gunakan `#1D233A` (`text-dark`) atau `#374151` (`text-gray-700`), hindari abu-abu terlalu pucat.
- Teks normal di atas latar gelap (`#1D233A`, `#020617`): minimal `text-slate-300` untuk isi dan `text-slate-400` untuk keterangan sekunder; hindari `text-slate-500` untuk teks kecil agar rasio kontras tetap >= 4.5:1.

---

## 4. Typography

- **Display & Headings (`--font-jakarta`):** `Plus Jakarta Sans`, weight `700` dan `800` (`font-bold`, `font-extrabold`, `font-black`). Gunakan `tracking-tight` untuk subjudul seksi dan `tracking-tighter` untuk H1 Hero.
- **Body & UI (`--font-sans`):** `Inter`, weight `400`, `500`, `600`. Line-height nyaman (`leading-relaxed` untuk paragraf).
- **Monospace (`font-mono`):** Hanya untuk contoh URL/subdomain seperti `namatoko.bindala.my.id` atau `namasekolah.sch.id`.
- **Aturan:** Maksimal 2 keluarga font (`Plus Jakarta Sans` + `Inter`). Jangan tambahkan font serif.

---

## 5. Layout & Section Cadence

Lebar konten utama `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8` (khusus FAQ `max-w-4xl`). Urutan seksi menjaga selang-seling gelap-terang:

1. **Navbar (Sticky Glass):** `h-16`, `bg-white/70 backdrop-blur-xl`, border tipis bawah. Desktop 6 link + 1 CTA pill; Mobile pakai *slide-out drawer* (`#sidebar`).
2. **Hero (`#home` — Dark `slate-950`):** `min-h-[100dvh]`, grid halus + spotlight kursor + partikel canvas, 1 badge status, H1 besar, 1 paragraf nilai utama, 2 CTA (primer putih + sekunder transparan), dan 3 *trust indicator* di bagian bawah.
3. **Marquee Strip (`bg-surface`):** Pita horizontal *Cocok Untuk* (10 segmen audiens) dengan *edge fade mask*.
4. **Services (`#services` — Light `bg-white`):** Grid 4 kolom (`lg:grid-cols-4`) sejajar dengan 4 layanan utama.
5. **Pricing (`#pricing` — Dark `bg-dark`):** Grid 4 kolom paket utama (dengan 1 card putih sebagai paket *Rekomendasi* untuk kontras fokus), diikuti blok *Opsional Add-On* (3x2 grid) dan banner *Program Digitalisasi UMKM Trial 6 Bulan*.
6. **Alur Kerja (`#how-to-order` — Light `bg-white`):** 4 langkah bernomor dengan garis penghubung horizontal (desktop) / vertikal (mobile).
7. **Portfolio (`#portfolio` — Light `bg-white`):** Grid 3 kolom card berbasis foto + overlay gradien gelap dan link ke live web / GitHub.
8. **Testimoni (`#testimoni` — Light `bg-surface`):** Grid 3 kolom card putih dengan kutipan, bintang, dan profil klien.
9. **FAQ (`#faq` — Light `bg-white`):** Accordion `<details>` 1 kolom (`max-w-4xl`), satu item terbuka dalam satu waktu.
10. **Contact (`#contact` — Dark `bg-dark`):** 2 kolom — kiri info alamat/email/WhatsApp, kanan form putih yang mengirim pesan terformat langsung ke WhatsApp.
11. **Footer (`bg-slate-950`) & Mobile Floating Bar:** 4 kolom navigasi/legalitas + modal *Syarat & Ketentuan / Kebijakan Privasi* (`#legal-modal`), serta *sticky bottom bar* di mobile (`md:hidden`) yang otomatis tersembunyi saat menyentuh `#contact`.

---

## 6. Components & Surface Styling

- **Cards:** Sudut `rounded-3xl` (24px), padding `p-6 sm:p-8`, border `1px` tipis (`border-slate-200/70` di terang, `border-white/10` di gelap). Hindari bayangan tebal di kondisi diam; bayangan muncul saat hover atau pada card unggulan.
- **Buttons & CTAs:**
  - Hero & Navbar CTA: `rounded-full`, padding horizontal lega (`px-8 py-4` di Hero).
  - Card, Form, & Mobile Drawer CTA: `rounded-xl` atau `rounded-2xl`, feedback tekan `active:scale-95`.
- **Badges:** `rounded-full`, teks `10px–12px` *uppercase* `tracking-wider`. Gunakan maksimal 1–2 badge per card agar tidak ramai.
- **Icons:** Inline SVG bergaya *outline* (`stroke-width="2"` atau `"2.5"`), ditempatkan di kotak `w-14 h-14 rounded-2xl` pada seksi layanan.
- **Tooltip Info Renewal:** Popover gelap (`bg-slate-900`) muncul saat hover/focus ikon `i` di bagian bawah card harga.

---

## 7. Catatan Revisi Khusus Website Saat Ini (Checklist `antislop`)

Saat melakukan revisi dengan `antislop`, fokuskan perbaikan pada poin-poin temuan berikut tanpa merombak identitas visual di atas:

1. **Konsistensi Data & Klaim (`C-5 Evidence Over Claims`):**
   - **Testimoni:** Pastikan testimoni (`Budi Santoso`, `Santi Wijaya`, `Drs. H. Mulyono`) adalah ulasan klien asli; jika masih *placeholder*, ganti dengan ulasan asli atau sembunyikan sementara hingga data nyata tersedia.
   - **Angka Kuota UMKM:** Di JSON-LD FAQ tertulis *"2 UMKM per bulan"*, di banner tertulis *"2 UMKM / Bulan"*, sedangkan di HTML FAQ item ke-7 masih tertulis *"5 UMKM terpilih"*. Samakan seluruhnya menjadi **2 UMKM per bulan**.
   - **Alamat Konsisten:** Di JSON-LD tertulis *"Jl. Raya Rejasa"*, sedangkan di seksi `#contact` tertulis *"Jl. Letjend Pol. Soemarto No. 32, Purwokerto Utara"*. Samakan ke alamat aktif yang benar.
   - **Link Sosial Media:** Link Instagram di footer masih `href="#"` (tautan kosong / *placebo control*). Isi dengan URL Instagram resmi atau hapus ikonnya.
2. **Aksesibilitas & Kontras (`R-25`):**
   - Naikkan kontras teks label di `#contact` (`text-slate-500` di atas `bg-dark` -> ubah ke `text-slate-400`) dan teks copyright/link di `<footer>` (`text-gray-500` di atas `bg-slate-950` -> ubah ke `text-slate-400`).
3. **Kebersihan Kode & CSS:**
   - Hapus blok HTML yang di-comment (*dead code* tombol portofolio & FAQ help box) jika tidak dipakai.
   - Rapikan penomoran komentar di `src/js/main.js` (terdapat dua bagian bernomor `8.`).
   - Pastikan seluruh class Tailwind v4 di `src/input.css` tidak menduplikasi utilitas bawaan yang sudah di-generate oleh `@tailwindcss/cli`.
