# Mockup — Dubai Chewy Cookie Redina

Tiga arah desain website untuk **Redina — Dubai Chewy Cookie** (cokelat dadu isi
kunafa, Balaraja). Ini mockup pembanding, bukan situs produksi.

- Live: https://mockup-dubai-chewy-cookie-redina.pages.dev
- Folder sumber di mesin: `D:\Alif\Project\UMKM\dubai-chewy-cookie\mockup`
- Isi repo ini = salinan `mockup/_site` (tanpa PNG pratinjau 3 MB).

## Isi

```
index.html              galeri pembanding: 3 kartu + tabel + rekomendasi
01-kemasan-emas/        terang, serif, lembar pesanan menempel (penerus Dupa Keraton 05)
02-poster-gelap/        kakao pekat, headline besar, rail harga, modal pesanan
03-rak-terang/          retail, grid 4 kolom, bar ringkasan bawah layar
assets/                 foto produk klien, logo, peta statis, OG image
preview/                thumbnail galeri 820px
404.html, robots.txt, sitemap.xml, _headers, favicon
```

## Data bisnis yang dipakai

| Hal | Nilai |
|---|---|
| Ukuran & harga | Pouch 10 pcs/85 g Rp16.000 · Toples 17 pcs/185 g Rp26.000 · Box 25 pcs/200 g Rp40.000 · Box emas 36 pcs/300 g Rp51.000 |
| Rasa | Tiramisu, Stroberi, Matcha |
| Pengambilan | COD, minimal 10 toples/pouch |
| WhatsApp | 0856-9200-5628 |
| Alamat | Perum Royal Permata Balaraja Blok C12 No 7, RT 018/002, Saga, Balaraja, Tangerang 15610 |
| Jam buka | 09.00–18.00 |

## Deploy

Cloudflare Pages, Connect to Git, preset None, build command kosong,
output directory `/`, production branch `main`. Push ke `main` = rilis.

Peta memakai gambar statis OpenStreetMap sebagai default; tombol "Peta interaktif"
menukarnya dengan iframe Google. Alasannya ada di
`UMKM/dubai-chewy-cookie/BACA-DULU.md` di repo kerja utama.
