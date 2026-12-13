# EmasAji — Landing lama (redirect)

> **Status: arsip.** Repo ini tidak lagi menampilkan konten. Semua traffic dari
> `cakfan.my.id/emasaji/` dan `cakfan.github.io/emasaji/` dialihkan ke
> **https://emasaji.id/**.

Landing lama EmasAji Kursus Mengemudi & Biro Jasa di Jember. Sekarang hanya
berfungsi sebagai stub redirect ke domain resmi.

## Kenapa diubah

Halaman lama masih live dan bertahan di posisi atas SERP dengan:

- konten duplikat terhadap landing baru;
- canonical ke `cakfan.github.io/emasaji`, bukan domain resmi;
- klaim yang tidak ada di data resmi (98% lulus, rating 4.9, NPSN, "Korlantas")
  — sengaja tidak dipakai di landing baru.

Kombinasi itu memecah sinyal SEO dan membuat keyword "terjaga" oleh domain lama.

Perbaikan yang diterapkan:

- `src/pages/index.astro` — stub redirect tanpa konten bisnis, dengan canonical,
  meta refresh, dan JS pengalih ke `https://emasaji.id/`.
- `src/layouts/Layout.astro` — canonical, OG, Twitter, dan structured data ikut
  ke domain baru (berjaga-jaga bila layout ini dipakai lagi).
- `public/_redirects` — aturan 301 untuk host yang mendukung (Cloudflare Pages /
  Netlify). GitHub Pages mengabaikannya.

Untuk redirect 301 tingkat CDN, tambahkan **Bulk Redirect** / **Page Rule** di
Cloudflare untuk `cakfan.my.id/emasaji/*` dan `cakfan.github.io/emasaji/*`
→ `https://emasaji.id/` (301). Verifikasi dengan `curl -I` lalu ajukan *Change
of Address* di Google Search Console.

## Tech stack

- **Framework**: Astro 7.x (static output)
- **Deployment**: GitHub Pages (`docs/` / branch `gh-pages`)

## Perintah

| Perintah         | Fungsi                        |
| ---------------- | ----------------------------- |
| `npm run dev`    | Jalankan server dev           |
| `npm run build`  | Build ke `docs/`              |
| `npm run preview`| Preview hasil build           |

Build menghasilkan `docs/index.html` berupa stub redirect. Jangan
mengembalikan konten lama ke halaman ini.
