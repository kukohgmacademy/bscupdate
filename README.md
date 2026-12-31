# Batu Sunrise Camp — Paket Deploy Repo Cadangan

Paket multi-file lengkap untuk testing GitHub -> Cloudflare Pages.

## Struktur folder
- Root: `index.html`, `tentang-kami.html`, `paket.html`, `layanan.html`, `galeri.html`, `blog.html`.
- `blog/`: 41 artikel. Contoh URL bersih `/blog/panduan-camping-kota-batu`.
- `paket/`: detail Paket Sunrise 1-3, lokasi Coban Rondo, Coban Putri, Payung Pinus, dan 6 paket Ground Coban Putri (Glamping, Iftar, Offroad Glamping, Offroad Picnic Lunch, Picnic Gathering, Survival Kids Adventure) termasuk regulasi ground. Contoh `/paket/sunrise-1` dan `/paket/glamping-package-coban-putri`.
- `paket-wisata/`: 12 detail paket wisata (ATV Coban Rondo, Bromo, Bromo Madakaripura, Bromo Tumpak Sewu, Kawah Ijen, Lava Tour Semeru, Malang Jip Tour, Offroad, Pantai Malang Selatan, Rafting, Ranu Kumbolo, Tumpak Sewu). Contoh `/paket-wisata/bromo`.
- Harga Pantai Malang Selatan: Outbound Pantai saja mulai Rp175.000/peserta; Outbound Pantai + Camping mulai Rp325.000/peserta; Outbound Pantai + Glamping harga via admin.
- `layanan/`: 7 detail layanan. Contoh `/layanan/fun-offroad`. Layanan `/layanan/camping-glamping` tetap satu halaman dengan dua seksi segmen: Paket Camping (tenda biasa, Sunrise 1/2/3 + lokasi Coban Rondo/Coban Putri/Payung Pinus) dan Paket Glamping (Glamour Camping, Ground Coban Putri), plus tabel perbandingan.
- `assets/css/`, `assets/js/`, dan `assets/img/`: satu tempat bersama. Gambar tidak diduplikat di folder blog, paket, layanan, atau paket-wisata; halaman subfolder memakai `../assets/img/...`.
- `_redirects`, `robots.txt`, `sitemap.xml`, `llms.txt`.

`blog.html` adalah halaman daftar artikel, sedangkan folder `blog/` berisi file artikel. Hal yang sama berlaku untuk `paket.html` dengan folder `paket/`, dan `layanan.html` dengan folder `layanan/`.

## Cek local manual tanpa server
Buka `index.html` langsung di browser. Link antarhalaman memakai `.html` dan path relatif (`blog/...`, `../paket.html`, dan seterusnya) agar dapat dibuka manual dari root maupun subfolder.

## Deploy repo cadangan
1. Buat repo cadangan baru di GitHub.
2. Upload/extract seluruh isi folder ini ke root repo, bukan folder pembungkusnya.
3. Di Cloudflare Pages, hubungkan repo cadangan tersebut.
4. Framework preset: None. Build command: kosong. Build output directory: / atau root.
5. Deploy, lalu cek homepage, `/paket`, `/paket/sunrise-1`, `/layanan`, `/layanan/fun-offroad`, `/blog`, satu artikel `/blog/...`, gambar, tombol WhatsApp, dan link Maps.
6. URL produksi tampil bersih tanpa `.html` melalui `_redirects` dan script online. URL lama di root redirect 301 langsung ke URL folder baru.

Jangan mengganti repo utama sebelum hasil repo cadangan selesai dicek.

## Proporsi dan nama gambar
- Status sementara (31 Desember 2026): semua gambar sudah dihapus dari working copy ini (termasuk dummy dan background tenda), menunggu semua gambar baru dari Kukoh untuk diadaptasi. Jangan deploy versi dummy ini sebagai final.
- Website sementara tanpa gambar sama sekali: folder assets/img kosong, penempatan gambar berupa kotak kosong CSS sesuai rasio (paket 3:2, artikel 1200:630, galeri 1:1), logo berupa teks, favicon/og:image dipasang lagi saat gambar baru datang.
- Rasio wajib gambar baru nanti: semua thumbnail dan gambar detail paket 3:2; semua thumbnail artikel tepat 1200:630 (kartu Blog, kartu Artikel Terkait, og:image/twitter/schema artikel, Gambar Utama per judul artikel); Galeri dan Potret Keindahan tepat 1:1 square utuh tanpa bidang hijau/pillar blur, jumlah Galeri kelipatan 3 (saat ini 42).
- Nama file gambar baru bersih dan SEO friendly, tanpa akhiran varian/dimensi lama. Satu scene yang dipakai di penempatan dengan rasio wajib berbeda dicatat sebagai kebutuhan rasio penempatan terpisah di daftar kebutuhan gambar.
- Gambar berwatermark ditampilkan utuh tanpa crop: logo dan bar CTA website/WhatsApp harus terlihat penuh. Nomor WhatsApp pada CTA gambar baru wajib 0823-3075-0494. Page title memakai background warna hijau gelap CSS tanpa gambar di seluruh 100 halaman; fitur besar samping teks, portrait, dan avatar tanpa watermark.
- Kendaraan offroad dibedakan pada label dan alt text: Land Rover untuk kendaraan Land Rover, Jeep 4x4 untuk jeep lainnya.
- `paket-kombo/`: 13 detail Paket Kombo (Camping + Offroad, Outbound + Camping, Offroad + Rafting, Camping + Paintball, Gathering + Offroad, Offroad + Paintball, Outbound + Paintball, Offroad + Picnic, Outbound + Rafting, Gathering Lengkap A, Gathering Lengkap B, Gathering Lengkap C, Adventure Lengkap). Kartu Paket Kombo hanya tampil di halaman `/paket`. Contoh `/paket-kombo/gathering-offroad`.

- Page title warna gelap: seluruh background judul halaman memakai gradasi hijau gelap CSS tanpa gambar/foto; gambar tenda oranye contoh tidak dipakai di page title.
- `404.html`: halaman tidak ditemukan (noindex, tidak masuk sitemap) dengan arahan ke Paket, Layanan, Blog, Beranda, kartu Paket Populer/Layanan/Artikel Pilihan, dan seksi Hubungi Admin via WhatsApp 0823-3075-0494. Di Cloudflare Pages file ini otomatis dipakai untuk URL yang tidak ditemukan. Total 93 HTML (92 halaman konten + 404).
