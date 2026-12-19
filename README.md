# Watermark Studio

PWA sederhana untuk menambahkan watermark tanggal dan waktu pada foto menggunakan HTML, CSS, dan Vanilla JavaScript.

## Menjalankan
Jalankan melalui web server statis/HTTPS (Service Worker tidak berjalan pada HTTP biasa selain localhost). Contoh deployment: GitHub Pages.

## Fitur MVP
- Pilih satu atau banyak foto (JPG, PNG, WebP).
- Mode otomatis menggunakan waktu modifikasi file sebagai fallback; input manual tersedia.
- Atur posisi, ukuran, warna, transparansi, dan format waktu.
- Proses di browser menggunakan Canvas API.
- Unduh hasil secara lokal.
- Cache aset aplikasi melalui Service Worker.

## Catatan metadata
Versi awal ini belum membaca tag EXIF DateTimeOriginal. Mode otomatis memakai File.lastModified sebagai fallback, bukan waktu kamera yang terjamin. Integrasikan parser EXIF browser-side pada tahap berikutnya. Canvas export juga tidak mempertahankan seluruh metadata EXIF asli.

## Struktur
- index.html — UI empat tahap
- css/style.css — tampilan responsif
- js/app.js — navigasi dan pemrosesan gambar
- manifest.json — konfigurasi PWA
- sw.js — cache offline