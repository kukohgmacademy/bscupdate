# Batu Sunrise Camp — Paket Deploy Repo Cadangan

Paket multi-file lengkap untuk testing GitHub -> Cloudflare Pages.

## Struktur folder
- Root: `index.html`, `tentang-kami.html`, `paket.html`, `layanan.html`, `galeri.html`, `blog.html`.
- `blog/`: 28 artikel. Contoh URL bersih `/blog/panduan-camping-kota-batu`.
- `paket/`: detail Paket Sunrise 1-3 dan lokasi Coban Rondo, Coban Putri, Payung Pinus. Contoh `/paket/sunrise1` dan `/paket/camping-coban-rondo`.
- `layanan/`: 7 detail layanan. Contoh `/layanan/fun-offroad`.
- `assets/css/`, `assets/js/`, dan `assets/img/`: satu tempat bersama. Gambar tidak diduplikat di folder blog, paket, atau layanan; halaman subfolder memakai `../assets/img/...`.
- `_redirects`, `robots.txt`, `sitemap.xml`, `llms.txt`.

`blog.html` adalah halaman daftar artikel, sedangkan folder `blog/` berisi file artikel. Hal yang sama berlaku untuk `paket.html` dengan folder `paket/`, dan `layanan.html` dengan folder `layanan/`.

## Cek local manual tanpa server
Buka `index.html` langsung di browser. Link antarhalaman memakai `.html` dan path relatif (`blog/...`, `../paket.html`, dan seterusnya) agar dapat dibuka manual dari root maupun subfolder.

## Deploy repo cadangan
1. Buat repo cadangan baru di GitHub.
2. Upload/extract seluruh isi folder ini ke root repo, bukan folder pembungkusnya.
3. Di Cloudflare Pages, hubungkan repo cadangan tersebut.
4. Framework preset: None. Build command: kosong. Build output directory: / atau root.
5. Deploy, lalu cek homepage, `/paket`, `/paket/sunrise1`, `/layanan`, `/layanan/fun-offroad`, `/blog`, satu artikel `/blog/...`, gambar, tombol WhatsApp, dan link Maps.
6. URL produksi tampil bersih tanpa `.html` melalui `_redirects` dan script online. URL lama di root redirect 301 langsung ke URL folder baru.

Jangan mengganti repo utama sebelum hasil repo cadangan selesai dicek.
