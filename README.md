
# Kenzo Project — Deskripsi Singkat

Ini adalah koleksi halaman HTML/CSS/JS sederhana yang dibuat sebagai tampilan personal/landing kecil.

Ringkasan fungsi utama:
- `index.html`: Halaman utama yang menampilkan wallpaper, animasi hati, dan pesan. Termasuk watermark di pojok bawah yang dapat diklik. Watermark mengarah ke halaman `sosmed.html`.
- `sosmed.html`: Halaman tujuan (social links) berisi tombol-tombol dengan efek aurora/neon yang lembut. Tombol membuka WhatsApp, Instagram, dan GitHub di tab baru (tautan masih berupa placeholder; silakan ganti ke profil Anda).
- `css/` dan `js/`: Folder berisi stylesheet lokal dan skrip (`css/style.css`, `css/styles.css`, `css/styless.css`, `js/main.js`). Halaman juga memuat stylesheet eksternal dari `feeldreams.github.io`.

Fitur desain penting:
- Watermark interaktif: teks watermark di `index.html` dibuat sebagai tautan (`#watermark`) ke `sosmed.html`.
- Efek aurora: di `sosmed.html` tombol-tombol memiliki lapisan `glow` dengan animasi transform (translate3d/scale) untuk gerakan lembut tanpa patah-patah, serta pinggiran tipis putih bercahaya untuk efek lampu neon.

Cara menjalankan/preview lokal:
1. Buka file `index.html` atau `sosmed.html` langsung di browser (double-click), atau jalankan server sederhana di folder proyek, mis.:

```powershell
# Windows (PowerShell) - jalankan dari folder proyek
python -m http.server 8000
# lalu buka http://localhost:8000/index.html
```

Penyesuaian yang direkomendasikan:
- Ganti placeholder tautan di `sosmed.html` (`href`) ke nomor/akun WhatsApp, Instagram, dan GitHub Anda.
- Sesuaikan warna variabel CSS (`--neon1`, `--neon2`, `--neon3`) untuk selera warna berbeda.
- Jika ingin watermark lebih transparan/terlihat, ubah gaya `#watermark` di `index.html`.

Catatan teknis singkat:
- Animasi aurora menggunakan `will-change` dan `translate3d` untuk kinerja yang lebih halus pada banyak browser; untuk performa terbaik, gunakan browser modern.
- File memuat beberapa stylesheet eksternal yang bisa memengaruhi tampilan; override ditambahkan inline di `index.html` untuk mengganti watermark default.

----
Jika mau, saya bisa:
- Mengganti tautan di `sosmed.html` ke profilmu, atau
- Menambahkan file `README.md` penjelasan ini ke repo (sudah diperbarui), atau
- Menjalankan preview lokal sekarang.

