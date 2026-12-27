# Company Profile — CV. Tri Hasta Tunggalindo

Website Company Profile resmi **CV. Tri Hasta Tunggalindo** (Kontraktor MEP, Perdagangan Umum, Instalatir Listrik & Automation) yang terhubung langsung dengan Portal Verifikasi QR MeggerReport Pro.

## Arsitektur Ekosistem (3 Repo Terpisah)
- **Aplikasi Desktop**: `anggasastra/megger-report-pro`
- **Portal Verifikasi QR**: `anggasastra/tht-verify-portal` → `https://megger-report-pro-verify-portal.vercel.app/`
- **Company Profile (Repo ini)**: `anggasastra/tht-company-profile`

## Cara Deploy ke Vercel
1. Di **Vercel Dashboard**, klik **Add New... → Project**.
2. Import repositori **`anggasastra/tht-company-profile`**.
3. Biarkan **Root Directory** kosong, **Framework Preset** = `Other`, dan **Build Command** kosong.
4. Klik **Deploy**.
