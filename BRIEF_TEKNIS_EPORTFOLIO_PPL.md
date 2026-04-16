# BRIEF TEKNIS: Website E-Portfolio PPL Terbimbing
**Klien:** Egi Pebriyawan (Mahasiswa PPL Informatika, SMAN 1 Bandung)
**Untuk:** Junior Programmer / AI Agent
**Estimasi Waktu:** 3–5 hari kerja
**Tingkat Kesulitan:** Pemula-Menengah

---

## 1. RINGKASAN PROYEK

Buat sebuah website **static portfolio** untuk mendokumentasikan kegiatan PPL (Praktik Pengalaman Lapangan) Terbimbing mahasiswa calon guru Informatika. Website ini berfungsi seperti "portofolio digital" yang berisi profil, dokumen pembelajaran, analisis, dan visi menjadi guru profesional.

**Bukan aplikasi kompleks.** Tidak ada database, tidak ada login, tidak ada backend. Hanya HTML + CSS + JS yang di-host gratis.

---

## 2. TECH STACK (PILIH SALAH SATU)

### Opsi A – Paling Mudah (Rekomendasi untuk pemula)
```
HTML biasa + Tailwind CSS (via CDN) + Vanilla JavaScript
```
- Tidak perlu install npm/node
- Langsung buka di browser
- Deploy ke GitHub Pages: gratis, mudah

### Opsi B – Sedikit Lebih Modern
```
Next.js (static export) + Tailwind CSS
```
- Cocok jika sudah familiar dengan React
- Deploy ke Netlify atau Vercel: gratis

> **Saran:** Gunakan Opsi A kecuali klien minta framework tertentu.

---

## 3. STRUKTUR FILE PROYEK

```
eportfolio-egi/
├── index.html              ← Halaman utama (landing/profil)
├── artefak.html            ← Bagian 2: Dokumen & Media
├── analisis.html           ← Bagian 3: Analisis Mendalam
├── model-guru.html         ← Bagian 4: Visi Guru Profesional
├── assets/
│   ├── css/
│   │   └── style.css       ← Custom CSS (jika perlu override Tailwind)
│   ├── js/
│   │   └── main.js         ← Navigasi aktif, smooth scroll, dll.
│   └── img/
│       ├── foto-profil.jpg ← Foto mahasiswa
│       └── logo-upi.png    ← Logo kampus (opsional)
└── README.md
```

---

## 4. SPESIFIKASI TIAP HALAMAN

### 4.1 `index.html` — Halaman Profil (Bagian 1)

**Komponen yang harus dibuat:**

| Komponen | Keterangan |
|---|---|
| Navbar | Logo/nama + link ke 4 halaman. Sticky di atas. |
| Hero Section | Foto profil (bulat), nama lengkap, NIM, prodi, quote inspirasi |
| Narasi Profil | Paragraf cerita asal daerah & motivasi jadi guru |
| Info Card | Asal daerah, kampus, mata kuliah PPL |
| Footer | Nama + tahun + link sosmed (opsional) |

**Catatan konten:**
- Nama: Egi Pebriyawan
- NIM: 2531035
- Prodi: Informatika
- Quote: *"The mediocre teacher tells. The good teacher explains. The superior teacher demonstrates. The great teacher inspires."* — William Arthur Ward
- Asal daerah, kota, dan narasi lengkap: **minta dari klien sebelum coding**, ada placeholder di dokumen asli yang belum diisi.

---

### 4.2 `artefak.html` — Artefak Pembelajaran (Bagian 2)

**Komponen yang harus dibuat:**

| Komponen | Keterangan |
|---|---|
| Tab / Accordion | 4 kategori artefak (RPP, Media, Hasil Siswa, Penilaian) |
| Card per Artefak | Judul file, deskripsi singkat, tombol "Lihat / Unduh" |
| Embed Google Drive | iframe untuk preview dokumen PDF/PPT langsung di halaman |
| Embed YouTube | iframe untuk video tutorial live coding |

**4 Kategori Artefak:**

1. **Artefak 1 – RPP (Rencana Pelaksanaan Pembelajaran)**
   - RPP Kelas XI: Pemrograman C++ Dasar
   - RPP Kelas X: Microsoft Excel Intermediate
   - RPP Diferensiasi

2. **Artefak 2 – Media Pembelajaran**
   - Slide PPT: Cara Kerja Komputer (Biner)
   - Slide PPT: Rumus VLOOKUP "Alamat Kotak"
   - Video Tutorial: Live Coding (YouTube embed)

3. **Artefak 3 – Hasil Kerja Siswa**
   - Hasil Asesmen Diagnostik Kelas X
   - Screenshot Kode C++ Siswa
   - Screenshot Google Sheets Siswa (VLOOKUP)

4. **Artefak 4 – Penilaian Guru Pamong & DPL**
   - Lampiran 7: Instrumen Penilaian RPP
   - Lampiran 8: Instrumen Penilaian Praktik Mengajar
   - Catatan Observasi DPL

**Cara embed Google Drive:**
```html
<!-- Contoh embed PDF dari Google Drive -->
<iframe 
  src="https://drive.google.com/file/d/FILE_ID/preview"
  width="100%" 
  height="480" 
  allow="autoplay"
  class="rounded-lg border">
</iframe>
```
> **Catatan:** FILE_ID akan diberikan klien setelah file di-upload ke Drive. Sementara buat placeholder dengan teks "File akan diunggah oleh Pak Egi."

---

### 4.3 `analisis.html` — Analisis Mendalam (Bagian 3)

**Komponen yang harus dibuat:**

| Komponen | Keterangan |
|---|---|
| Card Analisis per Artefak | Minimal 3 artefak dianalisis |
| Tabel 5 Aspek | Konteks, Tujuan, Kelebihan, Kekurangan, Kajian Teori |
| Expand/Collapse | Tiap kartu bisa dibuka untuk baca detail |

**Struktur data per analisis (hardcode sebagai JSON atau langsung di HTML):**

```json
{
  "judul": "RPP Kelas XI – Pemrograman C++",
  "konteks": "Lab Komputer, pencahayaan redup, tanpa client management...",
  "tujuan": "Siswa memahami percabangan IF-ELSE melalui praktik langsung...",
  "kelebihan": "Apersepsi biner yang menjawab kebingungan mendasar...",
  "kekurangan": "Apersepsi memakan 20 menit, belum ada skenario cadangan...",
  "kajianTeori": "Konstruktivisme Piaget + ZPD Vygotsky (TaRL sebagai scaffolding)..."
}
```

---

### 4.4 `model-guru.html` — Model Guru (Bagian 4)

**Komponen yang harus dibuat:**

| Komponen | Keterangan |
|---|---|
| Misi Statement | Paragraf visi "Melek Teknologi, Membumi Pedagogi" |
| 3 Poin Misi | Card dengan ikon + deskripsi singkat |
| Tabel Kompetensi | 4 baris: Pedagogik, Profesional, Sosial, Kepribadian |

**Isi 4 Kompetensi:**

| Kompetensi | Deskripsi |
|---|---|
| Pedagogik | Asesmen diagnostik, pembelajaran berdiferensiasi, karakteristik peserta didik abad 21 |
| Profesional | Pemrograman Dasar, Jaringan Komputer, Google Workspace |
| Sosial | Komunikasi efektif dengan siswa, rekan sejawat, orang tua |
| Kepribadian | Integritas digital, anti plagiarisme, sabar membimbing |

---

## 5. DESAIN & TAMPILAN

### Palet Warna (Tema Pendidikan/Profesional)
```css
:root {
  --primary: #1E3A5F;      /* Biru tua — utama */
  --accent:  #2E86AB;      /* Biru cerah — aksen */
  --light:   #F0F4F8;      /* Abu sangat muda — background */
  --white:   #FFFFFF;
  --text:    #2D3748;      /* Abu gelap — teks */
  --muted:   #718096;      /* Abu — teks sekunder */
  --success: #38A169;      /* Hijau — badge/status */
}
```

### Font
```html
<!-- Di <head> setiap halaman -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```
- Font utama: **Inter** (clean, modern, cocok untuk portfolio profesional)
- Heading: font-weight 700
- Body: font-weight 400, line-height 1.7

### Prinsip Desain
- Mobile-first (banyak dosen/guru pamong buka dari HP)
- Gunakan Tailwind utility classes sebanyak mungkin
- Tidak perlu animasi berlebihan — cukup `transition` dan `hover:shadow`
- Gambar profil: bulat (`rounded-full`), ukuran 120×120px atau 160×160px

---

## 6. NAVBAR (KOMPONEN BERSAMA)

Navbar ini sama di semua halaman. Buat sebagai komponen yang di-copy ke tiap halaman atau gunakan JS `include`.

```html
<nav class="sticky top-0 z-50 bg-white shadow-sm">
  <div class="max-w-5xl mx-auto px-4 py-3 flex justify-between items-center">
    <a href="index.html" class="font-bold text-blue-900">E-Portfolio PPL</a>
    <div class="flex gap-6 text-sm font-medium">
      <a href="index.html">Profil</a>
      <a href="artefak.html">Artefak</a>
      <a href="analisis.html">Analisis</a>
      <a href="model-guru.html">Model Guru</a>
    </div>
  </div>
</nav>
```

**Untuk mobile:** Tambahkan hamburger menu dengan toggle JS sederhana.

---

## 7. CARA DEPLOY (GITHUB PAGES)

Langkah-langkah:
1. Buat repository baru di GitHub: `eportfolio-egi`
2. Upload semua file ke branch `main`
3. Buka Settings → Pages → Source: `main` / `root`
4. URL otomatis jadi: `https://username.github.io/eportfolio-egi`

> Tidak perlu bayar apapun. Domain bisa diganti custom nanti jika mau.

---

## 8. CHECKLIST PENGERJAAN

### Fase 1 — Setup (Hari 1)
- [ ] Buat struktur folder
- [ ] Setup Tailwind via CDN di semua `.html`
- [ ] Buat navbar dan footer yang konsisten
- [ ] Deploy kosong ke GitHub Pages untuk cek

### Fase 2 — Konten Statis (Hari 2–3)
- [ ] Selesaikan `index.html` (profil + hero)
- [ ] Selesaikan `model-guru.html` (tabel + misi)
- [ ] Selesaikan `analisis.html` (3 kartu analisis)
- [ ] Selesaikan `artefak.html` (4 tab/accordion, placeholder embed)

### Fase 3 — Integrasi Media (Hari 4)
- [ ] Minta link Google Drive dari klien
- [ ] Pasang iframe embed untuk tiap dokumen
- [ ] Minta link video YouTube dari klien, pasang embed
- [ ] Test di HP (mobile responsiveness)

### Fase 4 — Finishing (Hari 5)
- [ ] Cek semua link navigasi berfungsi
- [ ] Cek tampilan di Chrome, Firefox, Safari
- [ ] Cek tampilan di HP (minimal iPhone SE dan Android ukuran standar)
- [ ] Deploy final ke GitHub Pages
- [ ] Kirim link ke klien

---

## 9. INFORMASI YANG PERLU DIMINTA DARI KLIEN

Sebelum mulai coding, minta hal-hal berikut dari Pak Egi:

| No | Yang Dibutuhkan | Untuk |
|---|---|---|
| 1 | Foto profil (JPG/PNG) | Hero section `index.html` |
| 2 | Asal kota/kabupaten | Narasi profil |
| 3 | Narasi lengkap profil | Isi teks section profil |
| 4 | Link Google Drive tiap file artefak | Embed di `artefak.html` |
| 5 | Link YouTube video tutorial | Embed di `artefak.html` |
| 6 | Narasi analisis artefak 2 & 3 | Isi `analisis.html` |
| 7 | Akun GitHub (jika mau kelola sendiri) | Deploy |

---

## 10. CATATAN PENTING UNTUK AI AGENT

Jika yang mengerjakan ini adalah AI agent (Cursor, Windsurf, GitHub Copilot, dsb):

1. **Jangan buat backend.** Ini pure static site. Tidak ada server.
2. **Jangan install npm** jika menggunakan Tailwind CDN (Opsi A).
3. **Gunakan placeholder** untuk semua konten yang belum ada (foto, link Drive).
4. **Tulis komentar** di HTML setiap bagian: `<!-- SECTION: Profil Mahasiswa -->` agar klien mudah menemukan bagian yang perlu diubah.
5. **Prioritas mobile** — test responsiveness di viewport 375px (iPhone SE).
6. **Hindari JavaScript yang kompleks.** Accordion, tab, dan toggle menu cukup 20–30 baris JS vanilla.
7. **Gunakan semantic HTML:** `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` — penting untuk SEO dan aksesibilitas.

---

## 11. REFERENSI DESAIN

Inspirasi tampilan (search di Google atau open di browser):
- `https://brittanychiang.com` — Portfolio developer yang clean
- `https://read.cv` — Gaya portfolio akademik/profesional
- Google Sites template "Portfolio" — karena klien sebelumnya pakai Google Sites

---

*Brief ini dibuat berdasarkan dokumen "STRUKTUR E-PORTFOLIO 1 PPL TERBIMBING – INFORMATIKA, SMA NEGERI 1 BANDUNG" milik Egi Pebriyawan.*
