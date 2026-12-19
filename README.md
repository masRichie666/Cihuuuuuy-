# PO Bus Aurel Trans — Website Interaktif Statis

Website prototipe interaktif untuk **PO Bus Aurel Trans** yang dibangun dalam **satu file statis (`index.html`)** tanpa build step, tanpa framework, dan tanpa dependensi CDN wajib.

## Fitur Utama
- **Header & Nav Sticky + Hero**: Navigasi responsif dengan menu mobile, ilustrasi bus CSS, dan tombol CTA pesan tiket.
- **Pencarian Jadwal**: Filter berdasarkan kota asal, kota tujuan, tanggal keberangkatan, dan kelas bus dengan **13 jadwal contoh** rute Jawa & Sumatera.
- **Booking & Seat Map Interaktif**: Denah kursi layout 2-2 (tersedia, terisi, dipilih), form nama & nomor HP, dukungan kode promo, kalkulasi total harga otomatis, dan kode booking acak.
- **Galeri Armada**: Kartu kelas **Ekonomi**, **Executive**, dan **Sleeper** lengkap dengan fasilitas (AC, WiFi, USB, reclining, selimut, snack) menggunakan ikon/ilustrasi CSS.
- **Tracking Simulasi**: Peta skematik SVG koridor Sumatera–Jawa dengan animasi bus bergerak dan pembaruan status/ETA berkala.
- **Promo, Testimoni, FAQ & Kontak**: Salin kode promo dengan toast notifikasi, carousel testimoni, FAQ accordion, tombol WhatsApp (`wa.me/6281234567890` contoh), dan footer lengkap.

## Cara Membuka
1. Buka langsung file `index.html` di browser modern (Chrome, Firefox, Edge, Safari), atau
2. Jalankan server statis lokal dari folder ini, misalnya:
   ```bash
   python3 -m http.server 8080
   ```
   lalu buka `http://localhost:8080`.

## Catatan Data Demo
Seluruh data rute, jadwal, tarif, posisi bus simulasi, ulasan pelanggan, kode promo, dan nomor WhatsApp (`6281234567890`) pada situs ini adalah **data demo/contoh** dan telah ditandai secara jelas di antarmuka.
