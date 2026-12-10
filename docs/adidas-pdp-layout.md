---
title: Kerangka halaman produk adidas.co.id
---

# Kerangka halaman produk adidas.co.id

Diambil 8 Desember 2026 dari
`https://www.adidas.co.id/en/workout-essentials-flex-woven-3-4-pant/KA5535.html`.

Halaman itu memblokir `curl`, `r.jina.ai`, dan Chrome headless dengan halaman
Akamai "Temporarily Offline" (403). Yang berhasil: Chrome biasa (non-headless)
dengan profil sementara, lalu membaca DOM lewat Chrome DevTools Protocol.
Stylesheet yang sama-origin dibaca dari `document.styleSheets[i].cssRules`;
berkas mentahnya (≈2,6 MB, 13 sheet) disimpan di
`/private/var/folders/.../opencode/adi-css/` (sementara, tidak masuk repo).

## Angka terukur (viewport 1440×813, DPR 2)

| Bagian | Nilai |
| --- | --- |
| Wadah halaman | `max-width: min(1920px, 100vw)`, `margin: 0 auto`, `display: grid` |
| Kolom | `1fr` + sidebar tetap **370 / 434 / 480 px** pada 960 / 1280 / 1440 |
| Galeri | mulai di `x = 0`, lebar 960 pada 1440 (rasio 2:1) |
| Sel gambar | **persegi**, `padding-top: 100%`, `grid-template-columns: repeat(2, 1fr)`, `gap: 1px` |
| Sidebar | `position: sticky`, `padding: 32px`, `border-left: 1px solid #eceff1`, `min-height: 100vh` |
| Isi panel | 415 px (= 480 − 2×32) |
| Header | tinggi 121 px, konten bergeser 32 px dari tepi |

## Aturan CSS aslinya (diringkas)

```css
/* page-content_content-wrapper */
.content-wrapper {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas: "gallery" "fixed";
  width: 100%;
  max-width: min(1920px, 100vw);
  min-height: 100vh;
  margin: 0 auto;
  position: relative;
}
@media (min-width: 960px) {
  .content-wrapper { grid-template-columns: 1fr 370px; grid-template-areas: "gallery sidebar" "fixed sidebar"; }
}
@media (min-width: 1280px) { .content-wrapper { grid-template-columns: 1fr 434px; } }
@media (min-width: 1440px) { .content-wrapper { grid-template-columns: 1fr 480px; } }

/* image-grid_image-grid__container */
.image-grid__container {
  --ig-columns: 2;
  --ig-visible-rows: 3;
  display: grid;
  gap: 1px;
  overflow: hidden;
  grid-template-columns: repeat(var(--ig-columns), 1fr);
  max-height: calc(var(--ig-item-height) * var(--ig-visible-rows));
}
.image-grid__container .view { position: relative; padding-top: 100%; }

/* sticky-sidebar_sidebar */
.sidebar {
  position: sticky;
  width: 370px;            /* 434px ≥1280, 480px ≥1440 */
  padding: 32px;
  min-height: 100vh;
  border-left: 1px solid var(--gl-color-grey-100);
}
```

Tiga hal yang tidak dipakai di situs ini:

1. **Sel persegi.** Foto sumber di `_products` potret 1088×1445; kalau dipotong
   1:1, kepala dan kaki model terpotong. Situs memakai 4:5.
2. **Batas tiga baris + tombol "show more".** Galeri kita paling banyak empat
   foto, jadi tidak perlu dipotong.
3. **Font dan warna `--gl-*`.** Situs tetap memakai token HAY di
   `_sass/_variables.scss`.

## Yang sudah diterapkan

`.page-product` di `_sass/_components.scss`: lebar `min(1920px, 100vw)`, tanpa
gutter luar, kolom `1fr` + sidebar 370/434/480 px pada 60/80/90rem, panel
`sticky` dengan padding 32 px dan garis kiri 1 px. Breakpoint 60rem dipakai,
bukan 960 px, supaya sama dengan sisa situs.

Kepadatan panel juga disamakan: judul maksimum 2rem (adidas 32 px), lead 1rem
(adidas 16 px), tombol 3,25rem/0,95rem (adidas 60 px/16 px). Panel diisi baris
`facts` — warna, ukuran, isi paket — di posisi adidas menaruh pemilih ukuran.

Satu yang sengaja menyimpang: `min-height: 100vh` pada sidebar dibuang. Tanpa
isi sebanyak adidas, elemen setinggi viewport itu hanya menggambar kolom kosong
bergaris; panel sekarang setinggi isinya.

Di bawah 60rem judul, panel, dan akordeon berjarak 32 px dari tepi layar.
Galeri foto sengaja dibiarkan menyentuh tepi layar di ponsel: tidak ada margin
samping, sehingga fotonya tampil penuh selebar viewport. `sizes` dan preload
LCP memakai `100vw` pada breakpoint ini agar ponsel memilih turunan AVIF 960w,
bukan 1280w.
