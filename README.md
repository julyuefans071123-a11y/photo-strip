# Rona — Photo Strip Studio

Aplikasi photo strip berbasis web untuk membuat strip foto dari kamera browser.

## Jalankan

1. Aktifkan GitHub Pages pada branch `main` dengan folder `/ (root)`.
2. Buka halaman HTTPS GitHub Pages.
3. Izinkan akses kamera saat browser meminta izin.

Untuk pengujian lokal, jalankan `python3 -m http.server 8000` lalu buka `http://localhost:8000`.

## Fitur

- Pratinjau kamera langsung.
- Pemilihan kamera dan resolusi.
- Timer serta jumlah 3 atau 4 foto.
- Sepuluh filter visual.
- Lima pilihan font dan caption.
- Penyimpanan hasil sebagai JPG.
- Pencetakan melalui dialog cetak browser berukuran 2,4 × 7,2 inci.
- Kontrol torch pada kamera/browser yang mendukung.

## Catatan Canon EOS 1200D

EOS 1200D tidak dapat dikendalikan langsung sebagai webcam atau diakses flash internalnya melalui API browser standar. Gunakan capture card/virtual camera atau aplikasi desktop dengan SDK Canon untuk integrasi DSLR lengkap. Flash internal 1200D perlu dikonfigurasi pada mode kamera atau dari perangkat lunak tethering yang mendukungnya.
