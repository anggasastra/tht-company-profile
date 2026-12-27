# Company Profile — CV. Tri Hasta Tunggalindo

Website Company Profile resmi **CV. Tri Hasta Tunggalindo** (Kontraktor MEP, Perdagangan Umum, Instalatir Listrik & Automation) dengan rute `/verify` terhubung transparan ke Portal Verifikasi QR MeggerReport Pro via Vercel Rewrites.

## Arsitektur Ekosistem (3 Repo Terpisah, 1 Domain Publik)
- **Aplikasi Desktop**: `anggasastra/megger-report-pro`
- **Company Profile (Repo ini)**: `anggasastra/tht-company-profile` → `https://trihastatunggalindo.vercel.app/`
- **Portal Verifikasi QR**: `anggasastra/tht-verify-portal` → `https://tht-verify-portal.vercel.app/` (diakses publik melalui rute `/verify` pada domain Company Profile)

## Kompatibilitas QR Lama
- Parameter `?id=...`, `?z=...`, `?d=...`, dan `#id=...` di root otomatis dialihkan ke `/verify`.
- `vercel.json` meneruskan `/verify` ke `https://tht-verify-portal.vercel.app/`.
