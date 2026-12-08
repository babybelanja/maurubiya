---
title: Foto sumber Ameena Set & Azura Set
---

# Foto sumber — folder Drive Ameena Set & Azura Set

Folder: https://drive.google.com/drive/folders/1FFErW9waPGl9Jf-JuYdF7dhU3tGDs7Qx
Diunggah 5 Desember 2026. Diperiksa 8 Desember 2026.

**52 foto, 0 subfolder, 78 MB.** Isinya dua setelan yang belum ada di katalog:
**Ameena Set** (midi dress + rok plaid) dan **Azura Set** (blouse + rok plaid),
masing-masing lima warna: Navy Blue, Brick, White Choco, Choco, Butteryellow
Olive.

Master tidak masuk repo (aturan `AGENTS.md` §4). Salinan lokal ada di
`~/Downloads/rubiya/ameena-azura-2026-12-05/`, diberi nama `d01`–`d52` supaya
tidak bertabrakan. Pemetaan `dNN` → berkas Drive diverifikasi lewat MD5, jadi
kolom ID di bawah pasti cocok dengan fotonya.

## Tiga hal yang perlu dibereskan di Drive

1. **26 berkas bernama `Ameena Set.png`** dalam satu folder. Google Drive
   mengizinkannya, `rclone copy` tidak — 25 di antaranya dilewati dengan pesan
   "Duplicate object found in source". Unduhan di atas karena itu memakai Drive
   API per ID, bukan per nama.
2. **Nama berkas tidak cocok dengan label di gambar.** Contoh:
   `Ameena Set - 21.png` isinya label *Azura Set*, dan `IMG_1340.JPG` adalah
   *Azura Set Navy Blue*. Kolom "isi" di tabel adalah hasil pemeriksaan foto,
   bukan hasil membaca nama berkas.
3. **Dua foto memuat daftar harga** (`d15`, `d17`). Harga tidak pernah
   ditampilkan di situs (`AGENTS.md` §3), jadi dua foto itu tidak dipakai dan
   tidak boleh masuk `assets/img`.

Nama yang disarankan: `{ameena|azura}-set-{warna}-{model|flat}-{nn}.png`.

## Ukuran sumber

50 foto berukuran 1088×1445, satu 1170×1556 (`d03`), satu 1080×1350 (`d52`).
Tidak ada master 2400 px, jadi pipeline upscale 4x di README tidak dijalankan:
turunan 1280 dibuat dari lebar asli dan tidak di-upscale.

## Isi folder

| Berkas lokal | Isi | Piksel | Ukuran | Nama di Drive | Dipakai sebagai |
| --- | --- | --- | --- | --- | --- |
| `d01.jpeg` | Azura Set · White Choco · model di luar ruangan | 1088x1445 | 0.38 MB | `0233CC03-F56B-4BDB-8A1E-6DDD713F2588.jpeg` | — |
| `d02.jpeg` | Ameena Set · grup 5 warna (Navy Blue, Brick, White Choco, Choco, Butteryellow Olive) | 1088x1445 | 0.37 MB | `15EBF8F2-6024-4C65-A133-35654340A4F8.jpeg` | `assets/img/produk/ameena-set-2-*` |
| `d03.jpeg` | Poster "Coming Soon" · dua model, latar gelap | 1170x1556 | 0.20 MB | `18176E7A-C9DB-4C02-86D4-41F27C242053.jpeg` | — |
| `d04.jpeg` | Ameena Set · White Choco · flat-lay di sofa | 1088x1445 | 0.30 MB | `1F31CC57-F346-44ED-BD6E-E344C8A8793B.jpeg` | — |
| `d05.jpeg` | Azura Set · Brick · gantung di depan cermin | 1088x1445 | 0.45 MB | `2191FE97-0CA6-450A-BE69-CE1CF9A42E1B.jpeg` | — |
| `d06.jpeg` | Azura Set · Navy Blue · model di luar ruangan | 1088x1445 | 0.42 MB | `31772871-357F-4BEA-A0A1-380A6427E572.jpeg` | — |
| `d07.jpeg` | Ameena Set · Butteryellow Olive · model di luar ruangan | 1088x1445 | 0.38 MB | `3A2FEC98-C81E-4BF1-AE9F-A082260C0AAF.jpeg` | — |
| `d08.jpeg` | Ameena Set · Brick · flat-lay di sofa | 1088x1445 | 0.39 MB | `6E3B1E4C-B59C-4B4E-ABF4-39E1551BAEF3.jpeg` | `assets/img/produk/ameena-set-4-*` |
| `d09.jpeg` | Ameena Set · Choco · model di luar ruangan | 1088x1445 | 0.37 MB | `6EEA7925-5CD6-4792-9D04-E51705B011AD.jpeg` | — |
| `d10.jpeg` | Ameena Set · Choco · flat-lay di sofa | 1088x1445 | 0.35 MB | `8D98123E-0BBB-4DA1-87C1-C3D8A5BCC8D1.jpeg` | — |
| `d11.jpeg` | Ameena Set · Butteryellow Olive · flat-lay di sofa | 1088x1445 | 0.43 MB | `9094B7FA-929B-4AD6-8986-E0E2DEC43B16.jpeg` | — |
| `d12.png` | Azura Set · White Choco · flat-lay (nama file Ameena) | 1088x1445 | 1.98 MB | `Ameena Set - 21.png` | `assets/img/produk/azura-set-4-*` |
| `d13.png` | Azura Set · Navy Blue · flat-lay (nama file Ameena) | 1088x1445 | 2.67 MB | `Ameena Set - 24.png` | `assets/img/produk/azura-set-3-*` |
| `d14.png` | Azura Set · Brick · flat-lay (nama file Ameena) | 1088x1445 | 2.48 MB | `Ameena Set - 27.png` | — |
| `d15.png` | Azura Set · tabel ukuran + daftar harga, model Choco | 1088x1445 | 2.12 MB | `Ameena Set - 3.png` | — |
| `d16.png` | Azura Set · Butteryellow Olive · flat-lay (nama file Ameena) | 1088x1445 | 2.37 MB | `Ameena Set - 30.png` | — |
| `d17.png` | Ameena Set · tabel ukuran + daftar harga, model Choco | 1088x1445 | 1.85 MB | `Ameena Set - 4.png` | — |
| `d18.png` | Azura Blouse · tumpukan 5 warna | 1088x1445 | 2.10 MB | `Ameena Set.png` | — |
| `d19.png` | Ameena Set · Brick · model di luar ruangan | 1088x1445 | 1.65 MB | `Ameena Set.png` | — |
| `d20.png` | Ameena Set · Navy Blue · gantung di depan cermin | 1088x1445 | 1.88 MB | `Ameena Set.png` | `assets/img/produk/ameena-set-3-*` |
| `d21.png` | Ameena Tunik · tumpukan 5 warna | 1088x1445 | 2.09 MB | `Ameena Set.png` | — |
| `d22.png` | Ameena Set · Butteryellow Olive · model di luar ruangan | 1088x1445 | 1.73 MB | `Ameena Set.png` | — |
| `d23.png` | Ameena Set · Butteryellow Olive · gantung di depan cermin | 1088x1445 | 1.58 MB | `Ameena Set.png` | — |
| `d24.png` | Azura Set · White Choco · model di luar ruangan | 1088x1445 | 4.02 MB | `Ameena Set.png` | — |
| `d25.png` | Rak gantung · enam setelan Ameena dan Azura | 1088x1445 | 2.22 MB | `Ameena Set.png` | — |
| `d26.png` | Ameena Set · White Choco · model, latar terang | 1088x1445 | 1.61 MB | `Ameena Set.png` | — |
| `d27.png` | Ameena Set · White Choco · gantung di depan cermin | 1088x1445 | 1.75 MB | `Ameena Set.png` | — |
| `d28.png` | Ameena Set · grup 4 model putih (Blue, Choco, Brick, Olive) | 1088x1445 | 1.72 MB | `Ameena Set.png` | — |
| `d29.png` | Azura Set · Butteryellow Olive · model di luar ruangan | 1088x1445 | 1.84 MB | `Ameena Set.png` | — |
| `d30.png` | Azura Set · Brick · model di luar ruangan | 1088x1445 | 1.92 MB | `Ameena Set.png` | `assets/img/produk/azura-set-1-*` |
| `d31.png` | Ameena Set · Navy Blue · model di luar ruangan | 1088x1445 | 1.76 MB | `Ameena Set.png` | — |
| `d32.png` | Azura Set · Butteryellow Olive · model dengan tas | 1088x1445 | 1.83 MB | `Ameena Set.png` | — |
| `d33.png` | Azura Set · White Choco · model dengan tas | 1088x1445 | 4.04 MB | `Ameena Set.png` | — |
| `d34.png` | Azura Set · Brick · model di luar ruangan | 1088x1445 | 1.88 MB | `Ameena Set.png` | — |
| `d35.png` | Ameena Set · Navy Blue · model di luar ruangan | 1088x1445 | 1.64 MB | `Ameena Set.png` | — |
| `d36.png` | Ameena Set · Brick · flat-lay di sofa | 1088x1445 | 1.65 MB | `Ameena Set.png` | — |
| `d37.png` | Rok plaid · tumpukan 4 warna (Choco, Blue, Olive, Brick) | 1088x1445 | 2.63 MB | `Ameena Set.png` | — |
| `d38.png` | Ameena Set · Choco · model di luar ruangan | 1088x1445 | 1.82 MB | `Ameena Set.png` | — |
| `d39.png` | Ameena Set · Choco · gantung di depan cermin | 1088x1445 | 1.69 MB | `Ameena Set.png` | — |
| `d40.png` | Ameena Set · White Choco · model di luar ruangan | 1088x1445 | 1.63 MB | `Ameena Set.png` | `assets/img/produk/ameena-set-1-*` |
| `d41.png` | Azura Set · grup 4 model (Brick, Olive, Blue, Choco) | 1088x1445 | 1.92 MB | `Ameena Set.png` | — |
| `d42.png` | Azura Set · grup 5 warna (Butteryellow Olive, Navy Blue, White Choco, Brick, Choco) | 1088x1445 | 1.89 MB | `Ameena Set.png` | `assets/img/produk/azura-set-2-*` |
| `d43.png` | Ameena Set · Brick · model di luar ruangan | 1088x1445 | 1.75 MB | `Ameena Set.png` | — |
| `d44.jpeg` | Azura Set · Choco · flat-lay | 1088x1445 | 0.40 MB | `BA1B5881-C133-41D5-AB76-8B0CCC4FCA28.jpeg` | — |
| `d45.jpeg` | Azura Set · Choco · model di luar ruangan | 1088x1445 | 0.35 MB | `D4A851CC-D65A-4C72-ABA7-ED6AA1687E4C.jpeg` | — |
| `d46.jpeg` | Azura Set · Choco · flat-lay dengan sepatu | 1088x1445 | 0.42 MB | `E164F52E-A3EC-44A4-93E4-D084CF1927F4.jpeg` | — |
| `d47.jpeg` | Azura Set · Navy Blue · model dengan tas | 1088x1445 | 0.41 MB | `E88CD8D3-E3C2-40F2-9A56-05F63C6D0D31.jpeg` | — |
| `d48.jpeg` | Ameena Set · Navy Blue · flat-lay dengan sepatu | 1088x1445 | 0.42 MB | `EDA2A03A-0B92-43A7-945B-255740DF9997.jpeg` | — |
| `d49.jpg` | Azura Set · Navy Blue · gantung dengan sepatu (IMG_1340) | 1088x1445 | 1.39 MB | `IMG_1340.JPG` | — |
| `d50.jpg` | Azura Set · Butteryellow Olive · gantung dengan sepatu (IMG_1343) | 1088x1445 | 1.42 MB | `IMG_1343.JPG` | — |
| `d51.jpg` | Azura Set · White Choco · gantung dengan sepatu (IMG_1345) | 1088x1445 | 1.52 MB | `IMG_1345.JPG` | — |
| `d52.png` | Poster "Coming soon" · tumpukan blouse 5 warna | 1080x1350 | 1.59 MB | `Our COLLECTION Is Launching Soon.png` | — |

`d15` dan `d17` memuat harga; keduanya sengaja tidak dipakai.

## Yang dipakai di situs

| Produk | `photo` / galeri | Sumber |
| --- | --- | --- |
| Ameena Set | `ameena-set-1` | `d40` — model White Choco |
| Ameena Set | `ameena-set-2` | `d02` — grup lima warna |
| Ameena Set | `ameena-set-3` | `d20` — Navy Blue, gantung |
| Ameena Set | `ameena-set-4` | `d08` — Brick, flat-lay |
| Azura Set | `azura-set-1` | `d30` — model Brick |
| Azura Set | `azura-set-2` | `d42` — grup lima warna |
| Azura Set | `azura-set-3` | `d13` — Navy Blue, flat-lay |
| Azura Set | `azura-set-4` | `d12` — White Choco, flat-lay |

Semua foto membawa tulisan yang dicetak di gambar (nama set, warna, panah) dan
watermark Rubiya di kanan bawah. Template situs memotongnya ke rasio 4:5
sehingga sebagian tulisan terpotong, tetapi tidak hilang seluruhnya. Foto tanpa
lapisan teks tetap dibutuhkan sebelum setelan ini tampil sebagai katalog final.

## Regenerasi turunan

```sh
M=~/Downloads/rubiya/ameena-azura-2026-12-05
bin/images $M/d40.png ameena-set-1
bin/images $M/d02.jpeg ameena-set-2
bin/images $M/d20.png ameena-set-3
bin/images $M/d08.jpeg ameena-set-4
bin/images $M/d30.png azura-set-1
bin/images $M/d42.png azura-set-2
bin/images $M/d13.png azura-set-3
bin/images $M/d12.png azura-set-4
```
