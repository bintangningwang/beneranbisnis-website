# beneranbenerin.id

Website statis brand induk **beneranbenerin**: *Bangun yang beneran, benerin yang berantakan.*

## Struktur
- `index.html` Beranda induk (dua pintu: Beneran Bisnis & Benerin Bisnis)
- `beneran-bisnis/` Situs Beneran Bisnis (bangun bisnis dari nol tanpa resign): beranda, katalog, produk, paket, asisten, tentang, lembar kerja, Prompt Generator, SOP Generator
- `benerin-bisnis/` Halaman Benerin Bisnis (benahi bisnis FnB yang sudah jalan)
  - `cek-kesehatan/` Kuis Cek Kesehatan Bisnis FnB: 20 pertanyaan, skor 10 area, 3 titik bocor, rekomendasi bundel. Atur `WA_CS` (nomor CS) dan `ALAMAT_DATA` (Google Apps Script) di bagian atas skrip.
- `kebijakan-privasi/`, `syarat-ketentuan/` Halaman Kebijakan Privasi & Syarat Ketentuan (versi 1, 16 Des 2026)
- `404.html` Halaman "tidak ditemukan" (pakai jalur absolut `/assets/...`)
- `sitemap.xml`, `robots.txt` Untuk Google Search Console
- `assets/` Logo, favicon, ilustrasi, gambar pratinjau, `bb.css` (gaya bersama beranda induk & Benerin Bisnis)
- File `*.html` di root selain `index.html` = halaman pengalih dari alamat lama ke `beneran-bisnis/` (menjaga `#anchor`).

## Alamat lembar kerja (dipakai QR di ebook)
`https://beneranbenerin.id/beneran-bisnis/<nama-file>.html`, mis. `lembar-kerja-615da2f4.html`. Halaman lembar kerja diberi `noindex` dan tidak ditautkan dari halaman lain.

## Domain
Memakai domain `beneranbenerin.id` (file `CNAME`, 16 Des 2026). DNS di DNSCloud.ID: 4 A record @ ke IP GitHub Pages (proxy mati), CNAME www ke bintangningwang.github.io, TXT verifikasi `_github-pages-challenge-bintangningwang` (jangan dihapus).

## Online gratis dengan GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
