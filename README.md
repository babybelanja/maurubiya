# Rubiya (maurubiya.id) — Showcase

Katalog *showcase* untuk merek **Rubiya**, disajikan di `maurubiya.id`. Register
**clean catalog** (acuan HAY): latar gading hangat, satu sans, aturan garis
tipis, dan tombol terakota. Tanpa keranjang dan tanpa harga — transaksi
dialihkan ke WhatsApp.

- Dibangun dengan **Jekyll 4.4**
- Deploy: **GitHub Actions** (`.github/workflows/pages.yml`) → GitHub Pages
- Font: Plus Jakarta Sans, *self-hosted* (variable woff2)
- Aturan SEO + Lighthouse: lihat `AGENTS.md`

## Struktur

```
_config.yml               # koleksi produk, permalink, plugin, sass
_data/site.yml            # navigasi, kontak, sosial, analytics, umbrella
_data/categories.yml      # kategori produk
_data/resellers.yml       # direktori agen (116 agen / 59 kota)
_products/*.md            # satu berkas per produk → /produk/<slug>/
_includes/                # head, header, footer, image, product-card, email
_layouts/default.html     # shell halaman + JS kecil (nav, filter katalog/reseller)
_layouts/page.html        # halaman teks (Tentang)
_layouts/product.html     # detail produk + JSON-LD Product
_sass/                    # tokens, base, type, components
assets/css/main.scss      # @use seluruh partial
assets/fonts/             # Plus Jakarta Sans (woff2)
assets/img/               # hero mukena, logo, og-image, turunan produk
assets/qr/                # kode QR WhatsApp statis per agen
index.html                # beranda
produk/index.html         # katalog + filter kategori
reseller.html             # /reseller/ — direktori agen + filter kota/nama
tentang.md                # /tentang/
kontak.md                 # /kontak/
404.html
bin/images                # pipeline master → WebP 640/1280, AVIF 400/640/960/1280 (dense)
bin/qr                    # generate ulang assets/qr/ dari _data/resellers.yml
bin/seo-audit             # cek _site terhadap aturan SEO AGENTS.md §1
AGENTS.md                 # aturan SEO + Lighthouse
```

## Komponen beranda

Hero adalah crossfade carousel berisi **delapan foto**: satu pose untuk tiap
warna mukena Zeya (navy, teracota, biru, marun, coklat tua, hitam) dan satu foto
utama dari Ameena Set serta Azura Set. Warna mukena diselang-seling hangat dan
dingin, lalu kedua setelan menutup putaran. Foto ditampilkan **utuh**
(`object-fit: contain`) di kolom kanan selebar 48% dengan tinggi band
`clamp(28rem, 85svh, 54rem)`. Teks duduk di kolom kiri pada latar krem, jadi
tidak perlu scrim dan tidak ada teks di atas foto.

Latar band mengikuti foto yang sedang tampil: elemen `[data-hero-backdrop]`
memakai gambar aktif sebagai backdrop blur (`filter: blur(22px)`), lalu ditutup
veil krem bergradasi sebelum kolom foto. Teks tetap tinta di atas bidang terang,
jadi kontras tidak bergantung pada warna yang kebetulan tampil — diukur 10:1
sampai 14:1 untuk navy, teracota, dan hitam. Tepi kiri kolom foto di-feather
dengan `mask-image` supaya tidak ada garis vertikal keras.

Di bawah 56rem kolom menumpuk: foto 4:5 selebar layar (tanpa crop) lalu teks di
bawahnya; backdrop dan veil disembunyikan. Hanya slide pertama yang dimuat saat
halaman dibuka; slide lain disimpan di `<template>` dan baru dipasang saat
dibutuhkan — satu slide ke depan setelah halaman idle, lalu satu lagi setiap
kali slide berganti, jadi paling banyak satu foto tambahan yang diunduh pada
satu waktu. Tanpa JavaScript hanya slide pertama yang tampil dan tombol titik
disembunyikan. Perpindahan slide menunggu gambarnya selesai di-decode, jadi
band tidak pernah berkedip kosong. Auto-advance dimatikan saat
`prefers-reduced-motion: reduce`.

Delapan titik tidak muat sebaris di ponsel pada ukuran tap target 44 px, jadi
`.hero__dots` membungkus menjadi dua baris berisi empat titik (lebar maksimum
12rem) dan kembali sebaris mulai 40rem.

## Halaman produk

Tata letaknya mengikuti halaman produk adidas: galeri di kolom kiri, panel beli
di kolom kanan yang **sticky** (`top: 1.5rem`) selama galeri dan akordeon
di-scroll. Panel hanya memuat keputusan beli — label kategori, judul, ringkasan,
catatan "harga dikonfirmasi via WhatsApp" di posisi harga, pemilih warna, dan
dua tombol lebar penuh (WhatsApp + Semua produk). Spesifikasi dan cerita produk
dilipat ke `<details>` di bawah galeri (`Tentang mukena ini`, `Detail`), jadi
halaman tetap ringkas dan tanpa JavaScript.

Pemilih warna adalah **tautan antarhalaman warna**, bukan tombol yang mengubah
halaman: setiap produk satu warna, jadi keenam swatch mengarah ke halaman
produknya masing-masing dan yang aktif memakai `aria-current="page"` plus nama
warna di bawahnya.

Di bawah 56rem urutannya berubah menjadi judul + ringkasan → galeri → panel
beli → akordeon, sama seperti urutan ponsel adidas. Ini dilakukan dengan
`display: contents` pada `.product__info` dan `order` pada anak-anaknya, jadi
tidak ada markah yang diduplikasi. Efek sampingnya panel sticky hanya aktif di
desktop. Gambar tetap ditumpuk, bukan carousel geser, supaya semua foto terlihat
tanpa interaksi.

## Menjalankan lokal

```sh
bundle install
bundle exec jekyll serve --livereload
# buka http://127.0.0.1:4000
```

## Gambar

Google Drive hanya menjadi **sumber/referensi**, bukan host gambar. Alurnya:

1. Tarik folder Drive secara lokal (`gdown --folder <url>` atau `rclone`).
2. Upscale master 4x dengan Real-ESRGAN, lalu simpan sebagai WebP 2400 px:

   ```sh
   upscayl-bin -i sumber.jpg -o /tmp/4x.png -s 4 \
     -n upscayl-standard-4x -m /Applications/Upscayl.app/Contents/Resources/models
   magick /tmp/4x.png -auto-orient -resize "2400x3000>" -quality 88 \
     ~/Downloads/maurubiya/upscaled/nama-2400w.webp
   ```

   Foto sumber dari Drive umumnya sudah 1080×1350; tanpa langkah ini tidak ada
   bahan nyata untuk lebar 1280. Untuk sumber yang sudah 1088 px, upscale dilewati dan turunan 1280 mengikuti lebar aslinya.
3. Hasilkan turunan web dengan `bin/images`. Untuk delapan foto utama (produk
   `photo:` dan carousel beranda), pakai `DENSE=1`:

   ```sh
   DENSE=1 bin/images ~/Downloads/maurubiya/upscaled/nama-2400w.webp nama
   ```

   WebP tetap `{640,1280}`. AVIF mendapat tambahan `400` dan `960` — 400 untuk
   kartu katalog, 960 untuk hero dan foto utama PDP di ponsel/DPR 2x. Foto
   galeri (`gallery:`) cukup tanpa `DENSE` supaya `assets/img` tetap di bawah
   batas 10 MB. Tier 1600 dibuang: biayanya 4,1 MB aset hanya untuk lebar yang
   cuma diminta tata letak dua kolom terlebar pada DPR 2x. Master yang lebih
   sempit dari 1280 (sumber Drive 1088 px) tidak di-upscale; berkas 1280-nya
   tetap selebar aslinya.
4. Commit hanya turunan web. Master tetap di Drive / `~/Downloads`.
5. Setel `photo:` di front matter produk ke turunan 1280, mis.
   `/assets/img/produk/nama-1280.webp`; `_includes/image.html` menurunkan
   `srcset` AVIF `400/640/960/1280` (untuk `dense=true`) atau `640/1280`, plus
   WebP `640/1280`. Foto kedua memakai `gallery:`:

   ```yaml
   photo: /assets/img/produk/nama-1-1280.webp
   gallery:
     - photo: /assets/img/produk/nama-2-1280.webp
       alt: "Deskripsi foto kedua"
   ```

   Foto gaya *memegang tas* memakai akhiran `-3`; saat ini hanya empat warna
   yang punya (teracota, marun, hitam, coklat tua) dan dipakai di hero.

Katalog berisi seri mukena Zeya dan dua setelan (Ameena, Azura). Seluruh foto
berasal dari Drive; pemetaan berkas sumber ada di
`docs/foto-sumber-ameena-azura.md`. Tidak ada produk contoh atau gambar
placeholder.

> Data yang belum dikonfirmasi untuk seri mukena: bahan, ukuran, dan berat.
> Jangan diisi sebelum ada sumbernya — lihat `AGENTS.md` §3.


## Deploy

Repo: `git@github.com:babybelanja/maurubiya.git`.

Deploy otomatis belum aktif: trigger `push` di `.github/workflows/pages.yml`
sengaja dikomentari karena `maurubiya.id` belum dibeli dan Pages belum
diaktifkan. Setelah domain menunjuk ke GitHub Pages:

1. Setel Pages **Source** ke **GitHub Actions**.
2. Buka komentar `push: branches: [main]` di workflow.
3. Push ke `main` (atau jalankan workflow manual).

## Verifikasi Lighthouse

Build produksi, Chrome headless, 20 November 2026:

| Halaman | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Beranda | 100 | 100 | 100 | 100 |
| Katalog | 100 | 100 | 100 | 100 |
| Detail produk | 100 | 100 | 100 | 100 |
| Tentang / Kontak | 100 | 100 | 100 | 100 |
| 404 | 100 | 100 | 100 | 66* |

\* 404 sengaja `noindex`, sehingga audit "page is crawlable" gagal.
Metrik mobile: LCP 0,8 dtk · CLS 0 · TBT 0 ms.

Dengan Google Tag Manager aktif: **98 / 100 / 100 / 100** (LCP 2,4 dtk,
CLS 0, TBT 10 ms).

## Reseller

`/reseller/` mengelompokkan 116 agen per kota (59 kota) dan bisa disaring
berdasarkan kota atau nama. Di desktop (≥ 56rem), klik nama agen membuka modal
berisi kode QR yang mengarah ke `wa.me` dengan pesan yang sudah terisi; di
ponsel, tautan langsung membuka WhatsApp. Kode QR dihasilkan statis oleh
`bin/qr` ke `assets/qr/`, jadi tidak ada permintaan ke layanan QR pihak ketiga.

## Analytics

Google Tag Manager `GTM-KSMNPFJM`, diatur di `_data/site.yml` (`analytics.gtm_id`).
Snippet hanya dimuat saat `JEKYLL_ENV=production`. GA4 dikonfigurasi sebagai tag
di dalam container GTM — bukan di repo ini.

## Catatan

- `opencode.json` bersifat lokal dan tidak diikutkan (`.gitignore`).
- **Email jangan ditulis langsung di HTML.** Pakai `{% include email.html %}`
  atau `{% include email-text.html %}`.
- Nomor WhatsApp ada di `_data/site.yml` dan dirender lewat
  `_includes/whatsapp-url.html`: setiap angka diubah menjadi entitas HTML, jadi
  pengikis yang membaca HTML mentah tidak menemukan nomor utuh, sementara
  peramban tetap membuka tautannya. Jangan menulis nomor langsung di template.
  Pesan pembuka default ada di `contact.whatsapp_text` dan dipakai di semua
  tautan WhatsApp (kontak maupun halaman produk).
- `umbrella` di `_data/site.yml` masih kosong — isi bila Rubiya berada di bawah
  badan usaha tersebut.
- `Gemfile.lock` di-commit agar build Actions reprodusibel.
