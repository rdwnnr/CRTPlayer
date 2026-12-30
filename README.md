# CRT TV Player

Pemutar video lokal dan YouTube dengan tampilan retro TV tabung: layar gelap, scanline, warna RGB, dan OSD hijau neon. Aplikasi dibuat sebagai satu halaman HTML tanpa proses build atau dependensi.

## Fitur

- Memutar video lokal lewat pemilih file.
- Memutar video YouTube dari tautan atau ID video.
- Pencarian judul YouTube melalui mirror API Piped publik.
- Kontrol play/pause, stop, seek, volume, dan fullscreen.
- Efek CRT dapat dinyalakan atau dimatikan.
- Antarmuka responsif untuk layar kecil.

## Menjalankan

Buka `index.html` di browser modern. Untuk pemutaran video lokal dan fullscreen, gunakan browser yang mendukung HTML5 Video dan Fullscreen API.

## Catatan

Pencarian judul menggunakan layanan Piped publik yang tidak dikelola proyek ini; layanan dapat tidak tersedia atau membatasi permintaan. Jika pencarian gagal, tempelkan tautan YouTube secara langsung. Pemutaran YouTube memakai embed resmi dan dapat dibatasi oleh pemilik video, wilayah, atau pengaturan YouTube.
