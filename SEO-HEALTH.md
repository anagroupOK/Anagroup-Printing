# SEO Health Check — dicetaksaja.id

Audit terakhir: **1 Desember 2026** · Property GSC: `sc-domain:dicetaksaja.id`

## Ringkasan eksekutif

| Aspek | Status | Catatan |
|---|---|---|
| Indexing landing page | ✅ | URL Inspection: "URL ada di Google" + "Halaman diindeks" |
| Sitemap | ✅ | 127 URL live; GSC status Sukses, 127 halaman ditemukan, dikirim ulang 1 Des 2026 |
| Semua URL sitemap | ✅ | 126/126 artikel sehat (health check 1 Des 2026) |
| Schema landing | ✅ | LocalBusiness + WebSite + FAQPage, tanpa keywords meta |
| Schema 30 artikel | ✅ | Semua `BlogPosting`, rating/review palsu sudah dihapus (24 Nov) |
| Judul artikel | ✅ | 2 artikel "[Tanpa judul]" sudah diperbaiki (24 Nov) |
| Posisi brand query | ✅ | `dicetaksaja.id` = hasil organik #1 untuk "DicetakSaja Rawamangun" |
| Posisi keyword lokal | ⚠️ | Fokus baru: `percetakan rawamangun 24 jam` (utama), `fotocopy dan print 24 jam jakarta timur` (quick win, posisi GSC 20), `cetak buku umroh jakarta timur` (konversi) |
| Google Business Profile | ✅ | Kedua listing Anagroup memakai `https://dicetaksaja.id/` (terverifikasi live 26 Nov) |
| Konsistensi NAP | ⚠️ | Alamat schema beda dengan GBP — sudah diselaraskan 24 Nov |
| Cross-link antar domain | ✅ | `www.anagroup.id ⇄ dicetaksaja.id ⇄ print.anagroup.id` sudah live (25 Nov); `www.anagroup.id` juga menaut ke `print.anagroup.id` |
| Trafik | ⚠️ | 59 tayangan, posisi rata-rata 30,9, CTR 0%, 0 klik (19–28 Nov 2026) |

## Temuan & perbaikan 24 November 2026

1. **Sitemap stale di GSC** — GSC masih membaca versi lama (6 halaman). Sitemap dihapus lalu dikirim ulang → kini **22 halaman ditemukan**, status Sukses.
2. **Schema rating/review palsu di tema Blogger** — tema otomatis menyisipkan `aggregateRating` 4.5, `reviewCount` 1, dan review anonim "Pengunjung" pada artikel. Ini memicu error *"Listingan penjual: 1 item tidak valid"* dan melanggar kebijakan testimoni. **Perbaikan:** semua post kini memakai `BlogPosting`; verifikasi live: tidak ada `Product`, `aggregateRating`, `review`, atau `no-image.png`.
3. **2 artikel tanpa judul** — `scan-dokumen-rawamangun-a4f4-cepat` dan `cetak-buku-yasin-rawamangun` bertajuk "[Tanpa judul]". Judul sudah diisi dan terverifikasi live.
4. **Alamat NAP tidak konsisten** — schema memakai "Jalan Balai Pustaka Baru, RW 07" sementara GBP mencantumkan "Jl. Balai Pustaka Baru No. 13, RT.4/RW.15, Rawamangun". Schema + alamat tampilan sudah diselaraskan dengan GBP.
5. **Web GBP tidak mengarah ke landing baru** — masih `www.anagroup.id`. Perlu diubah manual (lihat prioritas di bawah).
6. **Request indexing** dikirim ulang untuk root dan artikel #11 setelah perbaikan schema.

## Temuan & perbaikan 25 November 2026

1. **Cross-link 3 domain sudah dipasang dan diverifikasi live.**
   - `dicetaksaja.id` → `www.anagroup.id` + `print.anagroup.id` (footer + `sameAs`).
   - `www.anagroup.id` → `dicetaksaja.id` + `print.anagroup.id` lewat WPCode snippet **Anagroup Crosslink Network** (ID `8314`, HTML, Active, Site Wide Footer). Terverifikasi di homepage dan `/kontak/`.
   - `print.anagroup.id` → `dicetaksaja.id` + `www.anagroup.id` (footer + `sameAs`), setelah upload `index.html` via cPanel File Manager ke `/home/anagroup/public_html/print/index.html`.
2. Tautan memakai HTTPS dan anchor deskriptif; tidak ada `target="_blank"` di blok footer `www.anagroup.id` agar sinyal tautan tetap mengalami alami.

### Audit lanjutan 25 November 2026 (12.29 WIB)

1. **Health check otomatis: 0 masalah** — 5/5 URL inti 200, 22/22 URL sitemap 200, 21/21 artikel sehat. Laporan: `seo-reports/seo-check-20261125-1231.txt`.
2. **Lighthouse live `https://dicetaksaja.id/`: SEO 100, Accessibility 100, Best Practices 100**, tanpa failure. Tidak ada perbaikan teknis lagi di landing page.
3. **Sitemap `lastmod` tidak akurat (sudah diperbaiki).** 15 artikel bertanda 26 Nov–7 Des 2026 (masa depan), padahal `article:published_time` asli: #1–#10 = **22 Nov 2026**, #11–#16 = **24 Nov 2026**. Root diubah ke **25 Nov 2026** (setelah crosslink). `content-plan.md` juga disamakan dengan tanggal publish asli.
4. **Nomor WA konsisten** — semua 12 CTA di landing dan 2 CTA di masing-masing 30 draft memakai `wa.me/6281213053872`; tidak ada `wa.link`/nomor lama di file proyek.
5. **Crosslink masih live** (dicek ulang dengan cache-buster): homepage `www.anagroup.id` dan `print.anagroup.id` memuat tautan ke `https://dicetaksaja.id/`.
6. **Sesi Google aktif.** GSC, Blogger, dan Maps sudah terbaca. Ke-30 artikel target sudah terbit; 5 permalink `blog-post_*` lama sengaja dipertahankan agar tidak memutus URL yang sudah terindeks.
7. **GBP masih belum diperbaiki.** Google Maps live menampilkan `Percetakan Anagroup` 4,7/5 (13 ulasan), Website `anagroup.id`, booking `wa.link` — belum `https://dicetaksaja.id/`. Local Pack untuk query brand menampilkan percetakan lain (4,8/5, 68 ulasan), bukan AnaGroup. Kesenjangan ulasan/sitasi masih menjadi penghambat utama page 1.
8. **Indeksasi sudah baik.** `site:dicetaksaja.id` menampilkan landing + artikel blog (canonical HTTPS benar di semua 30 artikel target, `BlogPosting` aktif, `Product`/rating palsu tidak ada). `site:blog.dicetaksaja.id` kosong karena Google mengelola subdomain di bawah domain property — ini normal.
9. **Pipeline 30 artikel sudah rampung.** Semua intro 80–120 kata, 4 FAQ, CTA WA, tautan internal HTTPS, dan deskripsi 140–160 karakter sudah terbit. Metadata lengkap (URL live, deskripsi, label) ada di `blog-drafts/PUBLISH-META.md`. Tidak ada harga di luar daftar final, rating, atau testimoni buatan.

## Refresh artikel lama — 3 Desember 2026 (batch 1)

Audit body live 126 artikel (`audit-live.py`) menemukan: `OLD_OR_HTTP_LINK` 8, `NO_WA` 52, `NO_MARKER` 68, `IMG_NO_ALT` 25, `NO_NAP` 40, `BAD_PRICE` 12, `DUPLICATE_BODY` 21, `REVIEW_CLAIM` 2. Fokus: **refresh artikel lama bermasalah**, bukan artikel baru. Marker batch: `REFRESH-20261203`.

Batch 1 (6 artikel prioritas) selesai terbit dan terverifikasi live:

| # | URL kanonik | Post ID | Masalah lama | Status |
|---|---|---|---|---|
| 1 | `/2023/03/jasa-tempat-fotocopy-murah-dan-cepat-24.html` | `3383672986581760743` | tanpa WA/NAP, tanpa marker | ✅ live |
| 2 | `/2024/11/cetak-baju-kaos-sablon-dtf-dan-full.html` | `233262274314112589` | klaim review palsu | ✅ live |
| 3 | `/2025/04/jasa-cetak-buku-menu-kulit-sintetis.html` | `2910137588517822895` | klaim review palsu | ✅ live |
| 4 | `/2014/07/jasa-cetak-brosur-murah.html` | `2563605951130207285` | harga liar | ✅ live |
| 5 | `/2013/07/kartu-nama-murah-harga-bersahabat.html` | `7611175811625498470` | domain lama + harga salah | ✅ live |
| 6 | `/2025/01/cetak-buku-umroh-murah-buku-doa-panduan.html` | `3797906919827643510` | keyword konversi | ✅ live |

Verifikasi live per URL (`verify-batch.py`): judul + deskripsi penelusuran cocok, marker ada, `wa.me/6281213053872` ada, NAP ada, harga hanya dari daftar final (Rp200/Rp12.000/Rp1.750/Rp35.000), FAQ 3–5, tanpa testimoni/rating. Draf sumber: `blog-drafts/refresh-20261203/` (+ `PUBLISH-META.json`). `lastmod` sitemap untuk 6 URL ini diperbarui ke **2026-12-03**; 121 URL lain tidak disentuh.

### Batch 2 — 6 artikel layanan lama

| # | URL kanonik | Post ID | Masalah lama | Status |
|---|---|---|---|---|
| 7 | `/2014/08/jasa-print-murah-jakarta-24-jam.html` | `6927635286890032113` | link blogspot lama, tanpa WA/NAP | ✅ live |
| 8 | `/2022/11/fotocopy-digital-murah-online.html` | `9042017327962782480` | tanpa WA, harga `Rp.` ambigu | ✅ live |
| 9 | `/2022/11/cetak-kartu-nama-murah-online.html` | `1906822528708166025` | tanpa WA/NAP, harga tidak baku | ✅ live |
| 10 | `/2022/11/jasa-jilid-hard-cover-murah-jilid-lux.html` | `7005155023386865596` | tanpa WA/NAP, klaim harga | ✅ live |
| 11 | `/2022/11/promo-print-online-jakarta-timur-murah.html` | `5330469349075925221` | tanpa WA, judul typo | ✅ live |
| 12 | `/2022/12/cetak-fomr-dan-buku-kertas-ncr.html` | `7733835529853847810` | tanpa WA/NAP, harga `Rp.` | ✅ live |

Verifikasi live (`verify-batch2.py`): semua judul + deskripsi cocok, marker ada, WA + NAP ada, harga hanya dari daftar final, FAQ 4, tanpa tautan `http://`/domain lama, tanpa testimoni/rating. `lastmod` 6 URL ini juga diperbarui ke **2026-12-03**.

**Request indexing GSC:** 3 URL dikonfirmasi *Pengindeksan diminta* pada 3 Des (`jasa-print-murah-jakarta-24-jam`, `fotocopy-digital-murah-online`, `cetak-kartu-nama-murah-online`). 3 URL lain — `jasa-jilid-hard-cover-murah-jilid-lux`, `promo-print-online-jakarta-timur-murah`, `cetak-fomr-dan-buku-kertas-ncr` — sempat **tertunda karena kuota harian GSC terlampaui**, lalu **berhasil dikirim ulang 5 Des 2026** dan dikonfirmasi masuk antrean crawl prioritas. Status batch 2: **6/6 URL sudah diminta indexing**.

**Catatan insiden kecil (sudah beres):** 7 file draf batch 2 sempat ikut terunggah ke root repo sehingga live di `https://dicetaksaja.id/<nama-file>.html`. File sudah dihapus lewat commit `8ceb0bf`–`d753459`; ketiga URL contoh kini **404**, `sitemap.xml` tetap **127 URL**, dan draf hanya tersimpan lokal di `blog-drafts/refresh-20261203/`.

Batch berikutnya: 21 artikel `DUPLICATE_BODY` (mayoritas heading/paragraf berulang, bukan duplikasi antarhalaman) dan sisa `NO_WA` / `OLD_OR_HTTP_LINK`.

### Batch 3 — 6 artikel `DUPLICATE_BODY` prioritas (5 Desember 2026)

Enam artikel dengan duplikasi badan paling parah diperbaiki dengan menyunting blok yang berulang saja (tanpa menulis ulang penuh, tanpa mengubah permalink/title kanonik). Duplikat H2 dan paragraf yang identik dihapus, CTA WA + NAP dirapikan di akhir, dan marker `REFRESH-20261205` ditambahkan.

| # | URL kanonik | Post ID | Duplikat H2 dihapus | Status |
|---|---|---|---|---|
| 13 | `/2026/11/percetakan-rawamangun-jakarta-timur.html` | `3463604465016937531` | 6 | ✅ live |
| 14 | `/2026/11/cetak-spanduk-rawamangun.html` | `1203384871651766010` | 8 | ✅ live |
| 15 | `/2026/11/print-a3-rawamangun-mulai-rp1750-poster.html` | `2160959109225119358` | 6 | ✅ live |
| 16 | `/2026/11/cetak-buku-yasin-rawamangun.html` | `655827355422567295` | 6 | ✅ live |
| 17 | `/2026/11/cetak-brosur-rawamangun-untuk-promosi.html` | `823807106467719710` | 6 | ✅ live |
| 18 | `/2026/11/cetak-kartu-member-pvc-rawamangun.html` | `4421894238083417847` | 6 | ✅ live |

Verifikasi live (`verify-batch3.py`): **6/6 ALL_OK** — judul + deskripsi penelusuran cocok, marker `REFRESH-20261205` ada, `wa.me/6281213053872` ada, NAP ada, harga hanya dari daftar final, FAQ 3–5, tanpa paragraf/H2 duplikat, tanpa tautan `http://`/domain lama, tanpa testimoni/rating. Deskripsi penelusuran 145–149 karakter. `lastmod` sitemap 6 URL ini diperbarui ke **2026-12-05** (12 URL lain tetap `2026-12-03`; total sitemap tetap 127 URL). Sitemap live terverifikasi: **6 `lastmod` 2026-12-05**, commit `bba1431`.

**Request indexing GSC:** **6/6 dikonfirmasi** "Pengindeksan diminta — URL telah ditambahkan ke antrean crawl prioritas" pada 5 Des 2026 (bersama 3 URL batch 2 yang tertunda, total 9 request hari ini — masih dalam batas kuota harian).

### Batch 4 — 15 artikel `DUPLICATE_BODY` sisa (5 Desember 2026)

Melanjutkan batch 3, 15 artikel `DUPLICATE_BODY` sisanya diperbaiki. Pola umum: seluruh isi halaman terduplikasi (H2/paragraf/daftar berulang dua kali). Salinan pertama dipertahankan, duplikat dihapus, alt gambar dilengkapi, WA + NAP dipastikan, marker `REFRESH-20261205` ditambahkan. Permalink kanonik dipertahankan (termasuk `blog-post_24/25/585/721/931`). Artikel banner HUT RI ditulis ulang jadi versi evergreen "Banner & Spanduk Rawamangun" tanpa mengubah permalink.

| # | URL kanonik | Post ID | H2 duplikat dihapus | Status |
|---|---|---|---|---|
| 19 | `/2024/08/cetak-banner-dan-spanduk-hut-ri-ke-79.html` | `4414761714178550664` | 1 (tulis ulang) | ✅ live |
| 20 | `/2026/11/blog-post_24.html` (Nota NCR) | `1199575297102777250` | 6 | ✅ live |
| 21 | `/2026/11/blog-post_25.html` (Amplop) | `485719727045941118` | 6 | ✅ live |
| 22 | `/2026/11/blog-post_585.html` (Kartu Nama) | `581815087471399255` | 6 | ✅ live |
| 23 | `/2026/11/blog-post_721.html` (Map Folder) | `2942007387541450525` | 7 | ✅ live |
| 24 | `/2026/11/blog-post_931.html` (Undangan) | `4501680754576735992` | 6 | ✅ live |
| 25 | `/2026/11/cetak-booklet-rawamangun-company.html` | `3330710496530779736` | 6 | ✅ live |
| 26 | `/2026/11/cetak-flyer-promosi-rawamangun-cepat.html` | `8801998921567917114` | 6 | ✅ live |
| 27 | `/2026/11/cetak-id-card-rawamangun.html` | `6334436694946709861` | 7 | ✅ live |
| 28 | `/2026/11/cetak-kop-surat-rawamangun-identitas.html` | `7608591244722367677` | 6 | ✅ live |
| 29 | `/2026/11/cetak-lanyard-rawamangun-paket-id-card.html` | `7564409517156509631` | 6 | ✅ live |
| 30 | `/2026/11/cetak-paperbag-rawamangun.html` | `5727312168332068615` | 7 | ✅ live |
| 31 | `/2026/11/cetak-poster-a3-rawamangun-untuk-event.html` | `5330042747731907630` | 6 | ✅ live |
| 32 | `/2026/11/cutting-sticker-rawamangun.html` | `563202396725291131` | 7 | ✅ live |
| 33 | `/2026/11/print-dokumen-online-rawamangun-kirim.html` | `5274041227216020752` | 6 | ✅ live |

Verifikasi live (`verify-batch4.py`): **15/15 ALL_OK** — judul + deskripsi cocok, marker ada, `wa.me/6281213053872` ada, NAP ada, harga hanya dari daftar final, FAQ 3–5, intro 80–120 kata, tanpa H2/paragraf duplikat, tanpa `http://`/domain lama/blogspot, semua gambar ber-alt, tanpa testimoni/rating. Deskripsi penelusuran 140–150 karakter. `lastmod` sitemap 15 URL ini → **2026-12-05** (total kini **21 URL** bertanggal 5 Des). Sitemap live terverifikasi: **127 URL, 21 `lastmod` 2026-12-05**. Commit `076cc31` (15 artikel + sitemap + catatan batch 4) terverifikasi di `main`.

## Posisi di Google saat ini (penelusuran langsung)

- `"DicetakSaja" Rawamangun` → **landing page muncul sebagai hasil web organik pertama**. Blog articles juga tampil (Percetakan Rawamangun, Booklet, Spanduk, Fotocopy, Kartu Nama, dll.). Namun **AI Overview dan Local Pack masih menampilkan kompetitor** (Delisa, Prismacom, Nanda, dll.).
- `"AnaGroup Printing" Rawamangun` → **`www.anagroup.id` dan Instagram yang muncul**, `dicetaksaja.id` belum muncul sama sekali.
- `percetakan rawamangun jakarta timur` → **belum masuk halaman 1**; hasil didominasi iklan + Local Pack dengan ulasan (228, 221, 102 review).

Kesimpulan: fondasi teknis sudah sehat. Penghambat utama masuk page 1 bukan lagi error teknis, melainkan **kekuatan sinyal lokal** (GBP, ulasan, konsistensi domain, dan backlink).

## Prioritas untuk masuk Page 1

### P0 — paling berdampak, bisa dilakukan sekarang
1. **Arahkan Website di Google Business Profile ke `https://dicetaksaja.id/`** (atau tambahkan sebagai link appointment). Saat ini GBP mengirim sinyal ke `www.anagroup.id`. Sources: Google Maps → edit profil → Website.
2. **Samakan NAP di semua tempat**: `Jl. Balai Pustaka Baru No. 13, RT.4/RW.15, Rawamangun, Jakarta Timur 13220` + WA `0812-1305-3872`. Cek GBP, Instagram, Facebook, `anagroup.id`, `print.anagroup.id`, dan `dicetaksaja.id`.
3. **Minta ulasan GBP dari pelanggan nyata** (target 25–50 ulasan). Kompetitor di page 1 punya 76–228 ulasan; DicetakSaja baru 13. **Jangan beli/membuat ulasan palsu.**
4. ~~**Pasang tautan silang**: `www.anagroup.id` → `dicetaksaja.id` (WPCode snippet baru), `print.anagroup.id` → `dicetaksaja.id`, dan sebaliknya.~~ **Selesai 25 Nov** — ketiga domain saling menaut; tidak perlu diulang kecuali template/footer berubah.

### P1 — 2–4 minggu
5. **#1–#30 sudah 30/30 terbit** sesuai `content-plan.md`; tidak ada artikel baru yang dijadwalkan hari ini.
6. Perbaiki permalink `blog-post_*` (#1, #5, #8, #11, #15) ke slug keyword saat sesi Blogger stabil; update semua referensi.
7. Bangun sitasi lokal: direktori usaha Jakarta Timur, Google Maps, Instagram, Facebook, sidebar komunitas Rawamangun.
8. Tambah internal link kontekstual dari artikel ke halaman layanan landing (bukan hanya footer).

### P2 — pendukung
9. Pasang testimoni **hanya dengan izin tertulis** + atribusi nama/inisial (slot sudah tersedia di landing).
10. Pantau Data Web Inti (masih "Tidak ada data") — pastikan LCP < 2,5 dtk dan CLS < 0,1.
11. Evaluasi iklan Google Ads untuk keyword lokal saat organik masih naik (cepat, tapi bayar).

## Cara menjalankan monitoring

```powershell
powershell -ExecutionPolicy Bypass -File .\seo-monitor.ps1
```

Script ini memeriksa:
- HTTP status URL inti (`/`, `robots.txt`, `sitemap.xml`, `www`, blog)
- Jumlah URL di sitemap + status HTTP masing-masing
- Title, deskripsi, H1, alt gambar, CTA WA, meta keywords, schema, canonical di landing
- Judul/H1 kosong, schema Product/rating palsu, CTA WA, dan internal link di 30 artikel target

Hasil tersimpan otomatis di `seo-reports/seo-check-YYYYMMDD-HHMM.txt`.

Jadwal yang disarankan: **cek setiap hari setelah publish artikel**, plus cek GSC tiap 3 hari (imresi, posisi, coverage).

## Tindak lanjut 25 November 2026 (sesi lanjutan 17.12 WIB)

1. **Permintaan indexing GSC: 12 dari 15 URL berhasil masuk antrean crawl prioritas.**
   - Berhasil: `percetakan-24-jam-jakarta-timur.html`, `blog-post_721.html`, `blog-post_25.html`, `cetak-sertifikat-rawamangun-seminar.html`, `blog-post_209.html`, `cetak-kartu-member-pvc-rawamangun.html`, `cetak-lanyard-rawamangun-paket-id-card.html`, `cetak-stiker-vinyl-tahan-air-rawamangun.html`, `cetak-packaging-umkm-rawamangun-box.html`, `cetak-flyer-promosi-rawamangun-cepat.html`, `cetak-kalender-mejadinding-rawamangun.html`, `fotocopy-warna-rawamangun-hasil-tajam.html`.
   - **Tertunda karena kuota harian GSC** (jangan diulang hari ini, lanjut 26 Nov): `print-dokumen-online-rawamangun-kirim.html`, `cetak-undangan-pernikahan-rawamangun.html`, dan `https://dicetaksaja.id/`.
   - Sitemap 36 URL sudah dikirim ulang 25 Nov dan berstatus **Sukses**; GSC masih menampilkan "Memproses data, harap periksa kembali setelah sekitar satu hari".
2. **Coverage dan Performance GSC sudah dicek ulang setelah login.** Coverage/"Pengindeksan halaman" masih **"Memproses data, harap periksa kembali setelah sekitar satu hari"**. Performance (19–23 Nov 2026, diperbarui 3,5 jam lalu): **0 klik, 10 tayangan, CTR 0%, posisi rata-rata 34,9**; kueri teratas semuanya 1 tayangan tanpa klik.
3. **GBP sudah diperbarui dari akun pemilik yang benar.** Akun `andra.aya09@gmail.com` (`business.google.com/u/1`) memiliki 2 listing Anagroup terverifikasi. Website **AnaGroup Printing** (Maps: **Percetakan Anagroup**, 4,7/5, 13 ulasan) diubah dari `https://www.anagroup.id/` menjadi `https://dicetaksaja.id/`. Website **Fotocopy Percetakan Anagroup** juga diubah dari `http://www.dicetaksaja.com/` menjadi `https://dicetaksaja.id/`. Pada **26 Nov 2026 ~18.00 WIB**, review Google selesai: kedua listing sudah menampilkan **`https://dicetaksaja.id/`** sebagai **Situs TERBARU** di halaman Edit profil. Akun `anagroupprinting@gmail.com` sengaja tidak diubah karena mengelola bisnis lain (**Print Buku Murah dan Cetak Buku Cepat**).
4. **9 draft Blogger sudah dibersihkan.** Dua draft baru adalah duplikat #17/#18 yang sudah live; tujuh lainnya kosong/lama. Status kini **Draf 0, Dipublikasikan 126, Sampah 2** — tidak ada artikel live yang terhapus.
5. **Health check terbaru 17.11 WIB: 0 masalah** — 5/5 URL inti 200, sitemap 36 URL, 35/35 artikel sehat. Laporan: `seo-reports/seo-check-20261125-1712.txt`.
6. **Commit GitHub selesai.** `SEO-HEALTH.md` → `0d08bf3` lalu `8c79dd0`, laporan 15:48 → `9a3bf43`, laporan 17:12 → `5b00963` (plus `d542576` untuk menghapus folder salah dari percobaan pertama). GitHub Pages build **#82 dan #83 completed successfully**; pembaruan status GBP di-commit setelahnya.

## Tindak lanjut 26 November 2026

1. **Health check 17.56 WIB: 0 masalah.** 5/5 URL inti `200`, sitemap 36 URL, **35/35 artikel sehat**, 42 gambar dengan alt lengkap, 12 tautan WA, 49 tautan blog, tanpa meta keywords. Laporan: `seo-reports/seo-check-20261126-1759.txt`.
2. **GBP terverifikasi live.** Kedua listing Anagroup (`AnaGroup Printing` / Maps `Percetakan Anagroup`, dan `Fotocopy Percetakan Anagroup`) kini memakai Website `https://dicetaksaja.id/` sebagai data TERBARU.
3. **Request indexing GSC selesai dari akun pemilik.** Setelah login sebagai `anagroupprinting@gmail.com`, dua URL tersisa berhasil dikirim dan GSC mengonfirmasi **"Pengindeksan diminta — URL telah ditambahkan ke antrean crawl prioritas"**: `https://blog.dicetaksaja.id/2026/11/print-dokumen-online-rawamangun-kirim.html` dan `https://blog.dicetaksaja.id/2026/11/cetak-undangan-pernikahan-rawamangun.html`. URL ketiga, `https://dicetaksaja.id/`, ternyata **sudah diindeks** ("URL ada di Google", "Halaman diindeks"), jadi tidak perlu diminta lagi. Total request indexing: **14 dari 14 URL target** (12 pada 25 Nov + 2 pada 26 Nov).
4. **Commit GitHub selesai.** Laporan `seo-check-20261126-1759.txt` → `2336700`, pembaruan status GBP → `42fbb51`. GitHub Pages build **#85 dan #86 completed successfully**.
5. **Performance GSC membaik.** Data 19–24 Nov 2026 (terakhir diperbarui ~3 jam lalu): **0 klik, 19 tayangan, CTR 0%, posisi rata-rata 25,6** (sebelumnya 10 tayangan dan posisi 34,9). Tujuh kueri semuanya 1 tayangan tanpa klik: `fotocopy dan print 24 jam jakarta timur`, `cetak spanduk 24 jam`, `cetak buku agenda`, `cetak nota rawamangun`, `dicetak`, `percetakan jakarta timur`, `cetak spanduk berkualitas jakarta`.
6. **Sitemap & Coverage.** `https://dicetaksaja.id/sitemap.xml` tetap **Sukses**, 36 URL ditemukan, terakhir dibaca 25 Nov 2026. Laporan "Pengindeksan halaman" masih **"Memproses data, harap periksa kembali setelah sekitar satu hari"**; ini normal setelah sitemap dikirim ulang.

## Tindak lanjut 27 November 2026

1. **Health check 11.03 WIB: 0 masalah.** 5/5 URL inti `200`, sitemap 36 URL, **35/35 artikel sehat**, 42 gambar dengan alt lengkap, 12 tautan WA, 49 tautan blog, tanpa meta keywords. Laporan: `seo-reports/seo-check-20261127-1106.txt`.
2. **Crosslink 3 domain masih live.** `dicetaksaja.id` → `www.anagroup.id` + `print.anagroup.id`; `www.anagroup.id` → `dicetaksaja.id` + `print.anagroup.id`; `print.anagroup.id` → `dicetaksaja.id` + `www.anagroup.id`. Semua `200`.
3. **Indeks publik bertambah.** Pencarian `site:dicetaksaja.id` menampilkan landing page + **10 artikel** (termasuk `blog-post_24`, `blog-post_320`, `blog-post_950`, `blog-post_585`, `blog-post_721`, `blog-post_931`, `blog-post_25`, serta artikel lama spanduk/cutting sticker).
4. **Cuplikan rating lama masih muncul di hasil penelusuran.** Google menampilkan "4,5(1)" pada beberapa artikel, tetapi pemeriksaan langsung HTML live (`blog-post_950`, `blog-post_585`, `blog-post_721`, `blog-post_24`) menunjukkan **0 `aggregateRating`, 0 `review`, 0 `Product`, 1 `BlogPosting`, 0 `no-image.png`**. Ini data rich snippet lama dari crawl sebelum perbaikan 24 Nov, bukan markup yang terpasang sekarang; akan hilang setelah Google crawl ulang.
5. **GSC Coverage sudah tersedia lagi.** Data 11.03 WIB: **94 halaman terindeks**, **153 tidak diindeks** (8 alasan): alternatif dengan kanonis tepat 68, pengalihan 21, duplikat tanpa kanonis pengguna 20, 404 sebanyak 4, diblokir robots.txt 3, kesalahan pengalihan 2, *di-crawl - saat ini tidak diindeks* 24, *ditemukan - saat ini tidak diindeks* 11. Pada 14.13 WIB, kategori *di-crawl - saat ini tidak diindeks* bertambah menjadi **90 entri** (48 artikel kanonik unik + duplikat `?m=1`, `http://`, feed, favicon, dan homepage blog) karena Google terus me-crawl artikel baru. Sitemap tetap Sukses 36 URL (terakhir diperbarui 27/11/26).
6. **Performance tidak berubah dari 26 Nov.** 19–24 Nov 2026: **0 klik, 19 tayangan, CTR 0%, posisi rata-rata 25,6**, 7 kueri masing-masing 1 tayangan.
7. **GBP diverifikasi ulang.** Kedua listing Anagroup masih memakai `https://dicetaksaja.id/` sebagai Situs TERBARU di halaman Edit profil.
8. **Commit laporan 27 Nov selesai.** `seo-reports/seo-check-20261127-1106.txt` → `f3f9337`; pembaruan GSC/GBP di `SEO-HEALTH.md` → `7ef67af`; GitHub Pages build **#90 completed successfully**.
9. **Perbaikan konversi & kepatuhan 27 Nov sudah live.** Dihapus klaim "4.9/5 dari pelanggan" + inisial avatar palsu dan 3 kutipan testimoni 5 bintang tanpa izin tertulis; diganti kartu galeri 42 hasil cetak asli. Harga scan `Rp250/lembar` (estimasi lama) diganti "konfirmasi WA" di 3 tempat; kini hanya 4 harga final eksplisit yang tersisa. Ditambahkan 17 tombol "Pesan via WA" dengan pesan khusus per layanan di kartu layanan (total tautan WA naik dari 12 ke 29). CSS `.service-order` ditambahkan supaya CTA menonjol. Commit `d476d82`, Pages build **#91 completed successfully**. Verifikasi live: `service-order` 17, `Pesan via WA` 17, `4.9/5` 0, `Rp250` 0, `5 dari 5` 0.
10. **Health check ulang 11.33 WIB: 0 masalah.** 5/5 URL inti `200`, sitemap 36 URL, 35/35 artikel sehat, **29 tautan WA**, 49 tautan blog, 42 gambar ber-alt. Laporan: `seo-reports/seo-check-20261127-1135.txt`.
11. **Dua postingan GBP tayang 27 Nov.** Listing `AnaGroup Printing` (ID `5400775394910345261`) dan `Fotocopy Percetakan Anagroup` (ID `8185761003403608653`) sama-sama memuat update berisi layanan 24 jam, WA `0812-1305-3872`, antar-jemput, dan tautan `https://dicetaksaja.id/`. Tidak ada harga, rating, atau testimoni dalam postingan.
12. **Detail GSC "tidak diindeks" sudah dibaca.** Dari 11 URL *Ditemukan - saat ini tidak diindeks*, semuanya artikel lama 2022–2024. Dari 24 URL *Di-crawl - saat ini tidak diindeks*, sebagian adalah artikel target baru (`cetak-flyer-promosi-rawamangun-cepat`, `blog-post_24`, `cetak-kop-surat-rawamangun-identitas`, `blog-post_931`, `cetak-stiker-label-produk-umkm`) — Google sudah crawl tapi memilih tidak mengindeks, jadi request indexing ulang tidak dijadikan prioritas; perbaikan lewat keunikan konten dan internal link lebih relevan.
13. **Refresh 24 artikel selesai 14.13 WIB.** Diambil dari daftar GSC *Di-crawl - saat ini tidak diindeks*: 22 artikel kanonik 2026/11 + 2 artikel lama (`2024/10/cetak-buku-umroh-panduan-manasik-haji.html`, `2024/08/cetak-banner-dan-spanduk-hut-ri-ke-79.html`). Tiap artikel diberi bagian unik "Contoh Kebutuhan … di Rawamangun" berisi studi kasus, ukuran, bahan, finishing, 1 FAQ tambahan, dan tautan internal HTTPS ke `https://dicetaksaja.id/` plus CTA WA `0812-1305-3872`. Tidak ada artikel baru, harga di luar daftar izin, rating, testimoni, atau meta keywords. Verifikasi live: **24/24 URL menampilkan bagian refresh**. Health check 14.13 WIB: **0 masalah**, 5/5 URL inti `200`, sitemap 36 URL, 35/35 artikel sehat, 42 gambar ber-alt, 29 tautan WA, 49 tautan blog. Laporan: `seo-reports/seo-check-20261127-1415.txt`.
14. **Refresh 25 artikel lama selesai 15.08 WIB.** Melanjutkan sisa artikel kanonik dari kategori *Di-crawl - saat ini tidak diindeks*: 25 artikel lama (2014–2025). Audit menemukan 18 artikel masih memuat blok produk warisan berisi domain lama `dicetaksaja.com`, harga eksplisit di luar daftar izin, dan klaim "ulasan positif" tanpa bukti. Isi ke-25 artikel ditulis ulang menjadi versi ringkas dan unik: intro Rawamangun, contoh kebutuhan, ukuran/bahan/finishing, 4 FAQ, CTA `wa.me/6281213053872`, internal link HTTPS ke `https://dicetaksaja.id/`, dan 2 tautan artikel terkait. Pemeriksaan per-`post-body`: **25/25 bersih** (0 domain lama, 0 klaim ulasan, 0 harga di luar izin, 25/25 punya CTA WA dan refresh marker). Audit 35 artikel dari sitemap: semua harga yang tampil masih dalam izin (`Rp200`, `Rp1.750`, `Rp12.000`, `Rp35.000`), 0 `aggregateRating`/`review`/`Product`. Health check 15.08 WIB: **0 masalah**, 5/5 URL inti `200`, sitemap 36 URL, 35/35 artikel sehat. Laporan: `seo-reports/seo-check-20261127-1510.txt`.
15. **Commit kedua selesai.** `1df2678` — laporan `seo-check-20261127-1510.txt` + `SEO-HEALTH.md`. GitHub Pages build **#94: completed successfully**.
16. **Request indexing 9 URL kanonik selesai 15.30 WIB.** GSC mengonfirmasi "Pengindeksan diminta — URL telah ditambahkan ke antrean crawl prioritas" untuk: `daftar-harga-cetak-kalender-meja`, `cetak-spanduk-mura-dan-cepat`, `cetak-nota-ncr-kwitansi-surat-jalan`, `cetak-buku-pengajian-menjelang`, `jasa-fotocopy-amurah-antar-jemput`, `jasa-cetak-sertifikat-murah-online-24`, `jasa-cetak-brosur-murah-kertas-licin`, `jasa-cetak-kotak-nasi-box-makanan-murah`, `cetak-kalender-meja-dinding-dan-poster`. Total request indexing kumulatif: **23 URL** (14 sebelumnya + 9 hari ini). Sisa URL yang diubah menyusul setelah kuota harian tersedia.
17. **Data GSC terbaru 15.30 WIB berubah signifikan.** Sekilas/Pengindeksan halaman menunjukkan **37 halaman terindeks** dan **239 tidak diindeks** (7 alasan): alternatif dengan kanonis tepat 78, pengalihan 32, duplikat tanpa kanonis pengguna 22, diblokir robots.txt 7, kesalahan pengalihan 5, 404 sebanyak 5, *di-crawl - saat ini tidak diindeks* 90, *ditemukan - saat ini tidak diindeks* 0. Sebelumnya 94 terindeks / 153 tidak diindeks. Kategori *di-crawl* masih 90 entri karena Google belum crawl ulang hasil refresh; pantau selama beberapa hari sebelum menilai hasil.

## Tindak lanjut 30 November 2026

1. **Health check 09.57 WIB: 0 masalah.** 5/5 URL inti `200`, sitemap 36 URL (versi live saat itu), **35/35 artikel sehat**, 42 gambar ber-alt, 29 tautan WA, 49 tautan blog, tanpa meta keywords. Laporan: `seo-reports/seo-check-20261130-1000.txt`.
2. **Audit feed Blogger: 126 URL** (35 artikel 2026/11 + 91 artikel lama). Penanda `REFRESH-OLD-20261127` ternyata ikut muncul di widget artikel terkait, jadi **tidak bisa dipakai sebagai bukti refresh per artikel**. Audit ulang dilakukan pada badan artikel saja (`post-body` sampai `after-content`): 78 URL terflag, sebagian besar artikel sangat lama tanpa CTA WA; 10 URL prioritas mengandung masalah nyata — domain lama `dicetaksaja.com`, harga eksplisit di luar daftar izin, dan klaim testimoni/ulasan positif.
3. **10 artikel prioritas ditulis ulang 30 Nov** menjadi versi ringkas dan unik: intro Rawamangun, contoh kebutuhan, ukuran/bahan/finishing, 4 FAQ, CTA `wa.me/6281213053872`, internal link HTTPS, dan marker `REFRESH-20261130`:
   - `2024/10/cetak-buku-umroh-panduan-manasik-haji.html`
   - `2024/10/cetak-kalender-murah-hasil-terbaik.html`
   - `2024/10/cetak-nota-kwitansi-surat-jalan-kertas.html`
   - `2024/10/jasa-cetak-brosur-flyer-murah-online-24.html`
   - `2024/10/jasa-cetak-kop-surat-murah-online-24.html`
   - `2024/11/harga-cetak-buku-novel-custom-pada.html`
   - `2025/01/cetak-buku-yasin-murah-jakarta-pesan-di.html`
   - `2025/06/percetakan-dan-digital-printing-solusi.html`
   - `2018/11/jasa-cetak-amplop-folio-putih-di.html`
   - `2023/05/tempat-jilid-hard-cover-skripsi-murah.html`
   
   Verifikasi live per `post-body`: **10/10** punya CTA WA + marker refresh; **0** domain lama, **0** klaim ulasan, **0** harga di luar empat harga final. Satu karakter asing yang terselip di artikel kop surat sudah diperbaiki.
4. **Request indexing 4 URL berhasil 30 Nov** dan dikonfirmasi GSC masuk antrean crawl prioritas: `cetak-buku-umroh-panduan-manasik-haji.html`, `cetak-kalender-murah-hasil-terbaik.html`, `cetak-nota-kwitansi-surat-jalan-kertas.html`, `jasa-cetak-brosur-flyer-murah-online-24.html`. `jasa-cetak-kop-surat-murah-online-24.html` sempat tertunda karena kuota harian GSC terlampaui, lalu **berhasil dikirim 1 Des** bersama 6 URL lain: `jasa-scan-dokumen-murah-cepat-jakarta.html`, `harga-cetak-buku-novel-custom-pada.html`, `cetak-buku-yasin-murah-jakarta-pesan-di.html`, `percetakan-dan-digital-printing-solusi.html`, `jasa-cetak-amplop-folio-putih-di.html`, dan `tempat-jilid-hard-cover-skripsi-murah.html`. Semuanya dikonfirmasi "Pengindeksan diminta". Total kumulatif: **34 URL** (23 pada 25–27 Nov + 4 pada 30 Nov + 7 pada 1 Des).
5. **GSC masih menampilkan data 27 Nov untuk Pengindeksan halaman** (lag ±3 hari): **37 halaman terindeks**, **239 tidak diindeks**. Alasan: kanonis tepat 78, pengalihan 32, duplikat tanpa kanonis 22, diblokir robots.txt 7, kesalahan pengalihan 5, 404 sebanyak 5, *di-crawl - saat ini tidak diindeks* 90, *ditemukan* 0. Performance sudah sampai **19–28 Nov**: **0 klik, 59 tayangan, CTR 0%, posisi rata-rata 30,9** (diperbarui ~4 jam lalu); kueri teratas masih tanpa klik. Drilldown *Di-crawl* berisi 90 entri / 72 URL unik dengan crawl 21–29 Nov. Evaluasi hasil refresh dilakukan 2–3 hari lagi.
6. **Gap sitemap ditemukan dan diperbaiki.** Sitemap lama hanya 36 URL (root + 35 artikel baru), sehingga 91 artikel lama yang di-refresh tidak pernah dikirim lewat sitemap. `sitemap.xml` sekarang berisi **127 URL unik**: root + 35 artikel baru + 91 artikel lama. `lastmod` artikel lama: **2026-11-27** untuk 81 artikel dan **2026-11-30** untuk 10 artikel yang ditulis ulang. Commit `593ed4e` membuat sitemap live; GSC dikirimi ulang 1 Des 2026 dan menampilkan **Sukses, 127 halaman ditemukan** (terkirim & terakhir dibaca 1 Des 2026).
7. **Health check final 1 Des 2026: 0 masalah.** 5/5 URL inti `200`, **sitemap 127 URL**, **126/126 artikel sehat**, 42 gambar ber-alt, 29 tautan WA, 49 tautan blog, tanpa meta keywords. Laporan: `seo-reports/seo-check-20261201-0542.txt`.
8. **Commit dan build selesai.** `593ed4e` (sitemap 127 URL + SEO-HEALTH) dan `04243be` (2 laporan 30 Nov); GitHub Pages build **#97 completed successfully**. Build #96 dibatalkan karena digantikan commit berikutnya. Pantau GSC 2–3 hari lagi untuk melihat apakah 90 entri *Di-crawl* turun dan tayangan naik dari 57.

## Tindak lanjut 1 Desember 2026 — optimasi kata kunci

1. **Analisis kata kunci selesai.** Sumber: 18 kueri GSC, Google Suggest, dan SERP langsung (20 hasil, `hl=id`, `gl=id`). Keyword utama: **`percetakan rawamangun 24 jam`** (varian `percetakan rawamangun jakarta timur`). Quick win: **`fotocopy dan print 24 jam jakarta timur`** — sudah muncul di GSC dengan posisi rata-rata **20**. Keyword konversi: **`cetak buku umroh jakarta timur`**. Pendukung: `scan a0 terdekat` (posisi GSC **1**), `cetak buku rawamangun`, `cetak spanduk rawamangun`, `jilid buku rawamangun`, dan `cetak kartu nama rawamangun`. Query brand `anagroup printing rawamangun` tetap dipegang `anagroup.id` + `print.anagroup.id`; `dicetaksaja.id` difokuskan pada layanan lokal generik.
2. **Landing page diselaraskan.** Title, meta description (**144 karakter**), `og:*`, `twitter:*`, H1, dan lead kini memakai `Percetakan Rawamangun 24 Jam` serta `fotocopy dan print 24 jam Jakarta Timur`. Pertanyaan FAQ schema diubah menjadi "Apakah percetakan Rawamangun 24 jam melayani order lewat WhatsApp?". Internal link baru/diperbaiki mengarah ke artikel #30, artikel fotocopy `blog-post_950.html`, dan artikel buku umroh yang di-refresh 30 Nov.
3. **3 artikel existing ditulis ulang — tanpa artikel baru:**
   - `2026/11/percetakan-24-jam-jakarta-timur.html` → difokuskan ke `percetakan Rawamangun 24 jam`; duplikat badan artikel lama dihapus.
   - `2026/11/blog-post_950.html` → difokuskan ke `fotocopy dan print 24 jam Jakarta Timur`; duplikat badan artikel lama dihapus.
   - `2024/10/cetak-buku-umroh-panduan-manasik-haji.html` → difokuskan ke `cetak buku umroh Jakarta Timur`; marker `REFRESH-20261130` tetap dipertahankan.
   
   Ketiganya memakai marker `OPTIMIZE-20261201`, deskripsi penelusuran **143–150 karakter**, 4 FAQ, CTA `wa.me/6281213053872`, NAP lengkap, internal link HTTPS, dan hanya 4 harga final yang diizinkan. Tidak ada testimoni, rating, atau harga scan.
4. **Verifikasi live 1 Des: 3/3 berhasil.** Judul berubah sesuai target, deskripsi 140–160 karakter, exact phrase hadir di badan artikel, CTA WA aktif, 0 `Rp250`, 0 klaim ulasan.
5. **Request indexing GSC: 3/3 berhasil.** Ketiga URL kanonik yang diubah mendapat status *Pengindeksan diminta*. Total kumulatif menjadi **37 URL** (34 sebelumnya + 3 hari ini); 34 URL lama tidak diulang. Data coverage/performa GSC masih lag, jadi evaluasi dilakukan 2–3 hari lagi.
6. **Tema Blogger dibersihkan dari markup warisan.** Blok meta `keywords`, `schemaMarkupProduk` (`Product` + `AggregateRating` + `Review`), dan `schemaMarkupOffers` (`Offer`) beserta 2 pemanggilnya dihapus lewat editor XML Blogger; cadangan lokal `blogger-theme-fixed.xml` ikut dibersihkan. Verifikasi live: `0 name='keywords'`, `0 schema.org/Product`, `0 schema.org/Offer`, `0 aggregateRating`, `0 review`, `0 itemprop='priceCurrency'`. BreadcrumbList dan JSON-LD `BlogPosting` tetap ada.
7. **Health check terakhir 1 Des 06.44 WIB: 0 masalah.** 5/5 URL inti `200`, sitemap 127 URL, 126/126 artikel sehat, 42 gambar ber-alt, 29 tautan WA, 51 tautan blog, tanpa meta keywords di landing. Laporan: `seo-reports/seo-check-20261201-0651.txt`.

## Tindak lanjut 5 Desember 2026

1. **Request indexing batch 2 tuntas 6/6.** Tiga URL yang tertahan kuota dikirim ulang dan dikonfirmasi GSC "Pengindeksan diminta – URL telah ditambahkan ke antrean crawl prioritas": `jasa-jilid-hard-cover-murah-jilid-lux.html`, `promo-print-online-jakarta-timur-murah.html`, `cetak-fomr-dan-buku-kertas-ncr.html`.
2. **Request indexing batch 4 selesai 15/15 pada 17 Des 2026.** Rencana 6–7 Des tertunda karena sesi GSC terputus saat server restart; setelah login ulang, ke-15 URL dikirim dan dikonfirmasi GSC "Pengindeksan diminta — URL masuk antrean crawl prioritas" tanpa kuota terlampaui. Hanya 15 URL batch 4 yang diminta; URL batch 1–3 tidak diulang.
3. **Sisa pekerjaan refresh: batch 3 & 4 selesai.** Semua **21 artikel `DUPLICATE_BODY` tuntas** (6 artikel batch 3 + 15 artikel batch 4, lihat subbagian Batch 3 & Batch 4 di atas). Sisa pekerjaan: `NO_WA`/`IMG_NO_ALT`/`NO_NAP` pada artikel yang belum disentuh batch mana pun.
4. **Evaluasi GSC dilakukan 17 Des 2026** (data 19 Nov–15 Des): klik **1**, tayangan **209** (dulu 59), CTR **0,5%**, posisi rata-rata **18,5** (dulu 30,9). Penyusunan indeks: **20 halaman terindeks**, 310 tidak diindeks; alasan terbesar: *Di-crawl – saat ini tidak diindeks* **100** (target awal turun dari 90, belum tercapai), *Ditemukan – saat ini tidak diindeks* 47, kanonis tepat 79, pengalihan 36, duplikat tanpa kanonis 22, kesalahan pengalihan 14, robots.txt 7, 404 5. Sitemap GSC terakhir diperbarui 14/12/26.

## Tindak lanjut 17 Desember 2026

1. **Request indexing batch 4: 15/15 sukses.** Semua URL `/2024/08/cetak-banner-dan-spanduk-hut-ri-ke-79.html`, `/2026/11/blog-post_24/25/585/721/931.html`, dan 10 URL rawamangun sisanya dikonfirmasi GSC masuk antrean crawl prioritas. Total request indexing kumulatif: **52 URL** (37 pada 1–5 Des + 15 pada 17 Des). Tidak ada URL lama yang diulang.
2. **Folder `blog-drafts/` dihapus dari repo.** 30 file HTML draf lama + `PUBLISH-META.md` (31 file) dihapus via GitHub web editor (commit `fa50e7d` … `55c849f`, 30 commit berpesan sama + 2 commit awal). Alasan: konten draf ikut tersaji live di `https://dicetaksaja.id/blog-drafts/*.html` (200, tanpa title/canonical/noindex, tidak di sitemap) — berisiko konten duplikat/tipis dan melanggar aturan "draf tidak boleh di root repo yang live". Verifikasi: API `contents/blog-drafts` → **404**, URL contoh draft → **404**, permalink artikel & sitemap tetap **200**. Cadangan lokal 31 file tetap ada di `C:\Users\&RA-pc\dicetaksaja-landing\blog-drafts\` (folder `refresh-20261203/` dan `refresh-20261205/` juga lokal saja, tidak di-upload).
3. **GSC monitor lanjutan 20–22 Des 2026.** Target: *Di-crawl – saat ini tidak diindeks* turun dari 100, halaman terindeks naik dari 20, tayangan menembus >209, CTR >0,5%. Perlu juga cek alasan *Ditemukan – saat ini tidak diindeks* (47) dan duplikat tanpa kanonis (22) setelah crawl selesai.
4. **Sisa pekerjaan konten:** artikel dengan `NO_WA`/`NO_NAP`/`IMG_NO_ALT` yang belum tersentuh batch 1–4 (dari audit awal: 52/40/25 artikel sebelum refresh; 21 artikel `DUPLICATE_BODY` sudah tuntas semua). Prioritaskan yang punya potensi klik lokal (`percetakan rawamangun 24 jam`, `jilid buku rawamangun`, `fotocopy dan print 24 jam jakarta timur`).

## Tindak lanjut 21 Desember 2026

1. **Refresh 6 artikel lama batch 5 selesai dan terverifikasi live.** Keenam artikel ditulis ulang menjadi versi ringkas, unik, dan lokal dengan marker `REFRESH-20261221`, intro 92–100 kata, 7 H2 unik, 5 FAQ, CTA `wa.me/6281213053872`, NAP lengkap, internal link HTTPS, dan deskripsi penelusuran **143–147 karakter**. Verifikasi per `post-body`: **6/6 ALL_OK** (0 domain lama, 0 `http://`, 0 testimoni/rating, 0 harga di luar izin, 0 gambar tanpa alt, judul & deskripsi sesuai):
   - `2014/07/jasa-fotocopy-jilid-murah.html`
   - `2014/07/jasa-cetak-kop-surat-murah-rawamangun.html`
   - `2022/04/jasa-print-online-jakarta-timur.html`
   - `2022/08/buku-induk-siswa-jilid-hard-cover.html`
   - `2015/10/cetak-printing-jilid-baut-buku-menu.html`
   - `2013/07/jasa-yang-kami-tawarkan.html`
2. **Request indexing 6 URL kanonik batch 5 berhasil 21 Des 2026.** GSC mengonfirmasi "Pengindeksan diminta — URL telah ditambahkan ke antrean crawl prioritas" untuk keenam URL di atas. Total request indexing kumulatif: **58 URL** (52 sebelumnya + 6 hari ini). URL lama tidak diulang dan kuota harian tidak terlampaui.
3. **Sitemap diperbarui untuk 6 URL yang benar-benar diubah.** `sitemap.xml` tetap **127 URL**; keenam `lastmod` menjadi `2026-12-21`. Draf batch 5 hanya tersimpan lokal di folder `blog-drafts/refresh-20261221/` dan tidak di-upload ke repo yang live.
4. **Commit & build selesai.** `2b9c446` (sitemap + `SEO-HEALTH.md`); GitHub Pages build **#154 completed successfully**. Verifikasi sitemap live: **127 URL**, 6 URL batch 5 ber-`lastmod 2026-12-21`, total 6 entri tanggal tersebut.
5. **GA4: `wa_click` kini peristiwa utama.** Admin → Peristiwa → tab *Peristiwa terbaru*, bintang `wa_click` diaktifkan dan dikonfirmasi "wa_click kini telah diaktifkan sebagai peristiwa utama". Tab *Peristiwa utama* kini menampilkan `kontak`, `purchase`, dan `wa_click`. Ringkasan 7 hari terakhir: 12 pengguna aktif, 19 tampilan, 53 peristiwa.
6. **Masih menunggu evaluasi 22 Des 2026.** Bandingkan indeks 20, *Di-crawl – belum diindeks* 100, tayangan 217, CTR 0,5%, dan posisi 22,5. Jangan mengulang request indexing 58 URL lama.

## Catatan penting

- Harga final yang boleh disebut eksplisit: fotocopy A4 `Rp200/lembar`, buku umroh `Rp12.000`, Print Digital A3+ `Rp1.750`, kartu nama `Rp35.000`. Layanan lain: "mulai dari / konfirmasi WA".
- Dilarang memasang testimoni, rating, atau klaim tanpa izin dan bukti.
- `http://` dan `www` saat ini menyajikan konten identik dengan canonical ke `https://dicetaksaja.id/` (aman, tapi redirect 301 lebih ideal jika bisa diatur di DNS/hosting).


## Tindak lanjut 30 Desember 2026

1. **Evaluasi GSC (dicek 30 Des 2026; data Pengindeksan terakhir diperbarui 25/12/26, sitemap terbaca 25/12/26).** Terindeks **20** (tetap), tidak diindeks **315** (dulu 310). Alasan: *Di-crawl – saat ini tidak diindeks* **111** (naik dari 100), *Ditemukan – saat ini tidak diindeks* 42 (turun dari 47), alternatif kanonis tepat 78, pengalihan 36, duplikat tanpa kanonis 22, kesalahan pengalihan 14, diblokir robots.txt 7, 404 sebanyak 5. Performa Penelusuran (19 Nov–27 Des): klik **1**, tayangan **233** (dulu 217 pada cek 20 Des), CTR **0,4%**, posisi rata-rata **24,9** (dulu 22,5). Kueri teratas masih tanpa klik: `scan` (6), `dicetak` (4), `scan online`/`cetak buku agenda`/`percetakan 24 jam` (3). Kesimpulan: indeks belum naik dan *Di-crawl* masih naik; tayangan naik tipis tanpa klik. Fokus berikutnya tetap refresh konten + perkuat internal link, bukan mengulang request indexing 58 URL lama.
2. **Refresh 6 artikel lama batch 6 selesai dan terverifikasi live.** Marker `REFRESH-20261230`, intro 87–94 kata, 7 H2 unik, 5 FAQ, deskripsi penelusuran **141–149 karakter**, CTA `wa.me/6281213053872`, NAP lengkap, internal link HTTPS, tanpa `Rp250`, testimoni, rating, atau `http://`. Verifikasi per `post-body`: **6/6 ALL_OK**:
   - `2014/07/jasa-cetak-undangan-pernikahan-mewah.html`
   - `2015/09/jasa-cetak-buku-yasin-murah-jakarta.html`
   - `2018/11/fotocopy-murah-jakarta-online-24-jam.html`
   - `2022/11/tempat-fotocopy-warna-murah-di-jakarta.html`
   - `2024/08/cetak-continius-form-jakarta-timur.html`
   - `2015/09/jasa-cetak-buku-menu-restoran-murah.html`
3. **Sitemap diperbarui untuk 6 URL yang benar-benar diubah.** `sitemap.xml` tetap **127 URL**; keenam `lastmod` menjadi `2026-12-30`. Draf batch 6 hanya tersimpan lokal di folder `blog-drafts/refresh-20261230/` dan tidak di-upload ke repo yang live.
4. **Request indexing batch 6 sudah dikirim (30 Des 2026):** ke-6 URL kanonik di atas, masing-masing mendapat konfirmasi GSC *"URL telah ditambahkan ke antrean crawl prioritas"*. Hanya URL yang benar-benar diubah; total kumulatif **64 URL**; 58 URL lama tidak diulang. Commit `b3912b4`, Pages build `#156 completed successfully`, `sitemap.xml` live 127 URL dengan 6 `lastmod 2026-12-30`.
