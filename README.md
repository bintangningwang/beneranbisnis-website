# beneranbisnis.id

Website statis untuk beneranbisnis.id: belajar bangun bisnis dari nol, tanpa modal besar dan tanpa resign.

## Halaman
- `index.html` Beranda
- `katalog.html` Katalog produk (dengan filter)
- `produk.html` Detail produk
- `paket.html` Paket & harga
- `asisten.html` Asisten AI
- `tentang.html` Tentang & FAQ
- `lembar-kerja-615da2f4.html` Lembar kerja interaktif ebook *Jangan Resign Dulu, Bisnis Itu Rumit?* (khusus pembeli): 10 lembar (Bab 1–9 + Rencana 30 Hari), skor, umpan balik, laporan PDF, dan penawaran paket "Lanjutkan bisnismu dari 0"

## Lembar kerja pembeli
- Dibuka lewat link langsung, tanpa kode. Nama file sengaja acak dan tidak ditautkan dari halaman lain; bagikan link hanya lewat ebook dan pesan pengiriman Lynk.id.
- Halaman diberi `noindex` agar tidak muncul di mesin pencari.
- Kalau link tersebar, ganti nama file (mis. `lembar-kerja-xxxxxxxx.html`) lalu perbarui link di ebook dan Lynk.id.
- Jawaban pembeli hanya tersimpan di browser mereka sendiri (localStorage), tidak dikirim ke server.
- Setiap lembar bisa dibuka langsung lewat anchor: `#bab-1` … `#bab-9`, `#rencana-30`, `#hasil` (dipakai tombol & QR di ebook).
- Hasil bisa diunduh sebagai PDF (html2pdf.js dari cdnjs; cadangan: dialog cetak browser).

## Online gratis dengan GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.

## Domain
Website ini tayang di https://bisnis.beneranbenerin.id (GitHub Pages + file `CNAME`).
DNS: record CNAME `bisnis` → `bintangningwang.github.io`.
