# HIRA Learning Kit – Website

Website statis (HTML, CSS, JS) tanpa build step.

## Struktur
- `index.html` – seluruh halaman (navigasi memakai hash, mis. `#produk`, `#artikel`)
- `assets/` – logo dan foto
- `vercel.json` – konfigurasi Vercel

## Push ke GitHub
```bash
cd hira-website
git init
git add .
git commit -m "Initial commit: HIRA website"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

## Deploy ke Vercel
1. Buka vercel.com, klik **Add New → Project**, lalu import repo GitHub tadi.
2. Framework Preset: **Other**. Build Command dan Output Directory dibiarkan kosong.
3. Klik **Deploy**.

## Yang perlu diganti
- Link tombol Shopee dan TikTok Shop di `index.html` (cari `shopee.co.id` dan `tiktok.com`).
