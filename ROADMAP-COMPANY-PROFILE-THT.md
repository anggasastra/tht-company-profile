# Blueprint & Roadmap Pembuatan Website Company Profile + Portal Verifikasi
**CV. TRI HASTA TUNGGALINDO**

> Dokumen ini adalah **Single Source of Truth** untuk proyek website Company Profile (CF) **CV. Tri Hasta Tunggalindo** yang terintegrasi dengan **Portal Verifikasi QR MeggerReport Pro**. Gunakan dokumen ini setiap kali memulai sesi chat baru atau berpindah AI agar desain, data perusahaan, dan kompatibilitas QR tidak melenceng.

---

## 0. Prompt Handoff Siap-Pakai (Copy-Paste ke Chat Baru / AI Lain)

```text
Saya sedang membangun website Company Profile CV. Tri Hasta Tunggalindo yang terintegrasi dengan Portal Verifikasi QR MeggerReport Pro.
Baca seluruh isi file ROADMAP-COMPANY-PROFILE-THT.md ini sebagai acuan utama.
Aturan wajib:
1. Ikuti fase yang sedang saya kerjakan sekarang (jangan melompat atau mengubah hal yang sudah selesai).
2. Gunakan Design System Minimalis Elegan dan identitas perusahaan persis seperti tertulis di dokumen ini (jangan mengarang data legalitas, tahun berdiri, atau proyek palsu).
3. Pertahankan 100% kompatibilitas link QR lama (/?id=..., /?z=..., /?d=...) dan algoritma hash calcVerifySig ("MRP-VERIFY-2026|").
4. Setelah selesai satu fase, berikan ringkasan perubahan dan update status checklist-nya.

Fase yang ingin saya kerjakan sekarang: [TULIS FASE, misal: Fase 2 — Halaman Utama Company Profile]
```

---

## 1. Identitas Resmi Perusahaan (Data Terverifikasi)

| Field | Nilai Resmi |
|---|---|
| **Nama Perusahaan** | **CV. TRI HASTA TUNGGALINDO** |
| **Tagline / Bidang Usaha** | Kontraktor MEP, Perdagangan Umum, Instalatir Listrik & Automation |
| **Layanan Khusus Pengujian** | Pengujian Tahanan Isolasi (Megger Test), Grounding Test & Penangkal Petir (PUIL 2011 / IEC 60364-6) |
| **Alamat Kantor** | Jl. Danau Toba No. 29 Terusan, Kel. Lelateng, Kec. Negara, Kab. Jembrana, Bali 82214 |
| **Telepon / WhatsApp** | `0818-0558-0462` (`+6281805580462`) |
| **Email Resmi** | `cv.trihastatunggalindo@gmail.com` |
| **Data Belum Diisi (Tunggu Input Pemilik)** | Tahun berdiri, Area layanan pasti, Nomor NIB/SBU/SKTTK, Daftar proyek asli & foto proyek |

> **Aturan Integritas Konten:** Dilarang mengarang angka pengalaman (misal "15+ tahun", "500+ proyek"), nama klien fiktif, atau nomor sertifikat palsu. Jika pemilik belum mengisi, gunakan penanda jelas `[ISI DATA ASLI]` agar mudah dilengkapi.

---

## 2. Design System Terkunci (Minimalis Elegan)

Satu sistem desain dipakai seragam untuk **Company Profile (`/`)** maupun **Portal Verifikasi QR (`/verify`)**:

- **Karakter Visual**: Minimalis Elegan, terang, bersih, ruang lega (*generous whitespace*), tipografi tegas, sangat nyaman dibaca di layar HP (`360px–430px`) maupun desktop.
- **Palet Warna Resmi** (diturunkan langsung dari logo CV):
  - **Latar Halaman**: `#F8FAFC`
  - **Permukaan Kartu**: `#FFFFFF` dengan border halus `1px solid #E2E8F0`
  - **Teks Utama / Heading**: `#0F172A`
  - **Teks Paragraf**: `#475569` | **Label/Muted**: `#64748B`
  - **Warna Utama (Navy Korporat)**: `#1B365D` (tombol utama, aksen struktural)
  - **Warna Sekunder (Biru Logo)**: `#0B5FA5` / `#1565F5` (tautan, badge, ikon)
  - **Aksen Khas (Merah-Oranye Logo)**: `#E03119` (garis aksen tipis & elemen emblem segitiga — gunakan hemat agar tetap elegan)
  - **Status Terverifikasi / Lulus**: `#059669` (latar lembut `#ECFDF5`, border `#A7F3D0`)
- **Tipografi**:
  - Sans-serif bersih: `Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
  - Monospace tabular (khusus nomor BA, kode hash, nilai `MΩ`/`Ω`): `JetBrains Mono, ui-monospace, Consolas, monospace`
- **Logo**: Persegi frame biru (`#1565F5`) berisi segitiga merah-oranye (`#E03119`) dengan 3 pilar geometris (*Tri Hasta*).

---

## 3. Arsitektur Teknis & Kompatibilitas QR (KRITIS)

- **Stack Rekomendasi**: HTML5 + CSS3 (CSS Variables bersama `theme.css`) + Vanilla JavaScript (statis murni — tanpa build berat, loading instan, gratis di Vercel, mudah diedit oleh AI mana pun).
- **Repositori & Hosting**: GitHub `anggasastra/megger-report-pro` (branch `main`) → Auto-deploy ke **Vercel** (Root Directory: `verify-portal/` atau folder website terpadu yang diarahkan di pengaturan Vercel).
- **Struktur File Target**:
  ```text
  web/ (atau verify-portal/)
  ├── index.html          # Company Profile CV. Tri Hasta Tunggalindo (+ auto-redirect jika ada ?id=/?z=/?d=)
  ├── verify.html         # Portal Verifikasi Dokumen QR (cleanUrl -> /verify)
  ├── styles/
  │   └── theme.css       # Design System bersama (variabel warna, navbar, tombol, kartu, footer)
  ├── assets/
  │   ├── logo-tht.svg    # Logo vektor resmi
  │   └── projects/       # Foto proyek asli (WebP/JPG terkompresi)
  ├── config.js           # Konfigurasi Supabase (window.PORTAL_CONFIG) — jangan hardcode di HTML
  └── vercel.json         # cleanUrls: true, headers keamanan
  ```
- **Aturan Anti-Putus QR Code Lama**:
  1. Pada `index.html`, tambahkan skrip ringan paling awal: jika `window.location.search` mengandung `id=`, `z=`, atau `d=` (atau hash `#id=`), langsung `window.location.replace('/verify' + window.location.search + window.location.hash)`.
  2. Fungsi `calcVerifySig(obj)` dengan prefix `'MRP-VERIFY-2026|'` **TIDAK BOLEH DIUBAH** karena harus 100% cocok dengan aplikasi desktop **MeggerReport Pro**.
  3. Tabel Supabase tetap menggunakan `public.megger_verifications` (`id`, `payload`, `updated_at`).

---

## 4. Roadmap Pengerjaan Step-by-Step

### Fase 1 — Persiapan Data & Aset Asli
**Tujuan:** Mengumpulkan bahan faktual agar website 100% autentik dan bebas teks fiktif.
- [ ] Tentukan **tahun berdiri** CV dan **cakupan wilayah kerja** (misal: Jembrana, seluruh Bali, atau luar Bali).
- [ ] Kumpulkan daftar **legalitas & sertifikasi** yang ingin ditampilkan (NIB, SBU, SKTTK, surat keterangan kalibrasi alat).
- [ ] Siapkan **3–6 contoh proyek** (nama/jenis pekerjaan, lokasi/kota, tahun, kategori: MEP / Listrik / Pengujian / Automation, plus foto jika ada).
- [ ] Siapkan link **Google Maps** lokasi kantor (Jl. Danau Toba No. 29 Terusan, Lelateng, Negara).

**Definisi Selesai (DoD):** Seluruh data asli siap dimasukkan ke Fase 2 & Fase 3.

---

### Fase 2 — Fondasi Design System & Halaman Utama Company Profile (MVP)
**Tujuan:** Membangun tampilan inti Company Profile yang elegan, ringan, dan responsif.
- [x] Buat `styles/theme.css` berisi CSS variables, tipografi, komponen tombol, kartu, navbar sticky, dan footer.
- [x] Buat **Navbar Sticky** (Logo + CV. Tri Hasta Tunggalindo + menu: Beranda, Layanan, Tentang, Kontak, tombol **Verifikasi QR** & **Hubungi Kami**).
- [x] Buat **Hero Section Minimalis**: headline tegas, subheadline singkat, 2 tombol CTA (*Konsultasi & Telepon* + *Cek Keaslian Dokumen QR*).
- [x] Buat **Seksi 4 Pilar Layanan**:
  1. **Kontraktor MEP** (Mechanical, Electrical, Plumbing)
  2. **Instalatir Listrik** (Panel LVMDP/SDP, instalasi gedung, perbaikan & penyeimbangan beban)
  3. **Pengujian Instalasi** (Megger Test, Grounding Test, Penangkal Petir standar PUIL 2011 / IEC 60364-6)
  4. **Automation & Perdagangan Umum** (Panel kontrol/PLC, sistem otomasi, pengadaan material teknik)
- [x] Buat **Seksi Kontak & Footer Resmi** (alamat lengkap, klik langsung Telepon & Email, slot Google Maps).

**Definisi Selesai (DoD):** `index.html` tampil bersih dan rapi di desktop (`1280px`) maupun mobile (`375px`), tanpa overflow horizontal. *(Selesai — live di `https://trihastatunggalindo.vercel.app/` dengan arsitektur 3-repo terpisah.)*

---

### Fase 3 — Seksi Kredibilitas (Tentang Kami, Standar Kerja, Portofolio & Legalitas)
**Tujuan:** Membangun kepercayaan klien korporat, pengawas proyek, dan pemilik bangunan.
- [x] Buat **Seksi Tentang Kami & Keunggulan** (alat ukur terkalibrasi, Berita Acara digital dengan verifikasi QR anti-modifikasi, kepatuhan standar PUIL).
- [x] Buat **Seksi Portofolio Proyek** dengan filter kategori sederhana (`Semua`, `MEP`, `Listrik`, `Pengujian`, `Automation`) *(slot proyek menggunakan `[ISI DATA ASLI]` sampai data asli dimasukkan)*.
- [x] Buat **Seksi Legalitas & Sertifikasi** dalam kartu minimalis yang rapi *(slot nomor dokumen menggunakan `[ISI DATA ASLI]`)*.
- [x] Buat **Alur Kerja Singkat (4 Langkah)**: Survei & Konsultasi → Penawaran & Desain → Pengerjaan / Pengujian → Serah Terima & Berita Acara Digital QR.

**Definisi Selesai (DoD):** Struktur & UI selesai; tinggal pengisian data asli pemilik untuk mengganti seluruh penanda `[ISI DATA ASLI]`.

---

### Fase 4 — Integrasi Portal Verifikasi QR (`/verify`) ke Satu Desain
**Tujuan:** Menyatukan Portal Verifikasi yang sudah ada di bawah satu domain publik (`https://trihastatunggalindo.vercel.app/verify`) sambil tetap menjaga pemisahan repo.
- [x] Hubungkan `/verify` lewat `vercel.json` Rewrite ke backend `https://tht-verify-portal.vercel.app/` + sinkronkan `config.js` root.
- [x] Tambahkan tombol **"← Profil Perusahaan"** di navbar & footer Portal Verifikasi (`anggasastra/tht-verify-portal`, tersembunyi pada `@media print`).
- [x] Pasang skrip auto-redirect di `index.html` untuk query `?id=`, `?z=`, `?d=`, dan `#id=`.
- [x] Uji backward compatibility & konfigurasi QR terpusat di **MeggerReport Pro** (`ota/qr-config.json` v1.3.43).

**Definisi Selesai (DoD):** Company Profile (`/`) dan Portal Verifikasi (`/verify`) tampil terhubung dalam satu domain publik tanpa memecahkan QR lama.

---

### Fase 5 — Optimasi Mobile, SEO & Kualitas Teknis
**Tujuan:** Memastikan website cepat dibuka, mudah ditemukan di Google, dan profesional saat dibagikan lewat WhatsApp.
- [x] Lengkapi `<meta name="description">`, canonical URL, Open Graph (`og:title`, `og:description`, `og:image` `assets/og-tht.png`), Twitter Card, dan favicon logo CV.
- [x] Tambahkan `robots.txt`.
- [x] Tambahkan tombol floating Kontak + Kembali ke Atas yang halus (tidak menutupi teks di HP), `skip-link`, `focus-visible`, ScrollSpy navbar, dan scroll-reveal (`prefers-reduced-motion`).
- [x] Rapikan tampilan cetak (`@media print`) agar Company Profile & `/verify` tetap bersih saat disimpan ke PDF.
- [x] Validasi sintaks JS (`node` / `vm.Script`) dan pastikan nol error di console browser.

**Definisi Selesai (DoD):** Preview link di WhatsApp rapi, mobile score nyaman, nol broken link.

---

### Fase 6 — Deploy Vercel, Domain & Uji End-to-End
**Tujuan:** Rilis resmi ke produksi dan sinkronisasi dengan aplikasi desktop **MeggerReport Pro**.
- [ ] Push ke GitHub (`main`) dan pastikan auto-deploy Vercel berhasil (`Ready`).
- [ ] (Opsional) Hubungkan custom domain resmi (misal `trihastatunggalindo.co.id` atau `.com`) di Vercel Domains.
- [ ] Jika pakai domain baru, perbarui URL Portal di **MeggerReport Pro → Pengaturan → Verifikasi QR Code Online**.
- [ ] Uji End-to-End: buat Berita Acara di **MeggerReport Pro** → ekspor PDF → scan QR pakai kamera HP → cek hasil di `/verify` → klik ke beranda Company Profile.

**Definisi Selesai (DoD):** Website live, QR end-to-end 100% sukses, proyek selesai!

---

## 5. Guardrails Anti-Melenceng (Catatan Wajib untuk Setiap AI)

1. **Jangan over-engineer**: Jangan tiba-tiba migrasi ke Next.js/React/Tailwind/WordPress kecuali pemilik meminta secara eksplisit. HTML/CSS/JS statis jauh lebih cepat, stabil, dan mudah dipelihara.
2. **Jangan sentuh logika kriptografi QR**: `calcVerifySig` (`MRP-VERIFY-2026|`) dan query Supabase `megger_verifications` harus tetap identik dengan **MeggerReport Pro**.
3. **Jangan bocorkan kunci sensitif**: Kredensial Supabase tetap hanya disimpan di `config.js`, bukan di-paste ke dokumen publik.
4. **Satu Fase = Satu Commit Rapi**: Setiap selesai satu fase, validasi sintaks JS, uji tampilan mobile & desktop, baru commit ke Git.
