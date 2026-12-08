# beneranbisnis.id

Website statis untuk beneranbisnis.id: belajar bangun bisnis produk digital dari nol, tanpa modal besar dan tanpa resign.

## Halaman
- `index.html` Beranda
- `katalog.html` Katalog produk (dengan filter)
- `produk.html` Detail produk
- `paket.html` Paket & harga
- `asisten.html` Asisten AI
- `tentang.html` Tentang & FAQ
- `lembar-kerja.html` Lembar kerja interaktif Bagian 1 ebook *Jangan Resign Dulu, Bisnis Itu Rumit?* (khusus pembeli)

## Lembar kerja pembeli
- Dibuka dengan kode akses. Kode tidak ditulis di file, hanya hash SHA-256 dari `beneranbisnis|KODE` (huruf besar) di daftar `HASH_KODE`.
- Bagikan kode hanya lewat ebook dan pesan pengiriman Lynk.id. Ganti kode secara berkala bila tersebar.
- Jawaban pembeli hanya tersimpan di browser mereka sendiri (localStorage), tidak dikirim ke server.
- Hasil bisa diunduh sebagai PDF (html2pdf.js dari cdnjs; cadangan: dialog cetak browser).
- Catatan: ini situs statis, jadi kunci ini mencegah pengunjung biasa, bukan orang yang membongkar kode halaman. Untuk kode unik per pembeli, perlu server kecil (mis. Cloudflare Worker).

## Yang perlu diisi
- Ganti `https://lynk.id/` dengan link toko Lynk.id kamu (cari di `paket.html` dan `produk.html`).
- Ganti `https://wa.me/` dengan nomor WhatsApp admin (`tentang.html`).
- Isi semua teks dalam kurung siku seperti `[Nama]`, `[08xx-xxxx-xxxx]`, dan testimoni.

## Online gratis dengan GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
