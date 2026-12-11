# Web App Animasi Data — HTML Standalone

Satu file `index.html` (±454 KB), tanpa PHP, tanpa server, tanpa database.
Isinya sama dengan web app versi Muse yang sudah disetujui (V1 + revisi
terakhir): animasi grafik portrait 9:16 720×1280 dan format lebar, dot/logo
custom dengan halo hijau-merah, ATH hijau, ATL (tahun) merah, panel "Cara
angka berubah", panel bahasa (Indonesia, English, Spanyol, Mandarin,
Jepang) & mata uang (Rupiah/Dollar/satuan asli, kurs manual 1 USD =
Rp18.000), input manual/tempel/CSV, ekspor video MP4 60 fps dan gambar
720×1280. Dataset Bitcoin 2009–2026 (868 titik) sudah tertanam dan langsung
muncul saat pertama dibuka.

## Cara pakai

- **Offline:** dobel klik `index.html`, buka di Chrome/Edge/Firefox.
- **GitHub Pages:** buat repository, upload `index.html` ini, lalu aktifkan
  Settings → Pages → Deploy from a branch (main, root). Web app bisa dibuka
  dari link `https://<username>.github.io/<repo>/`.
- **cPanel:** upload `index.html` ke `public_html` atau folder subdomain.

## Data & backup

Dataset, logo, dan pengaturan tersimpan di browser yang membuka file ini
(localStorage), bukan di GitHub/cPanel — jadi tidak otomatis sinkron antar
perangkat. Di bagian bawah web app ada panel "File standalone & backup":

- **Unduh index.html** — mengunduh file web app ini sendiri.
- **Backup data (JSON)** — simpan semua dataset ke satu file JSON.
- **Impor backup JSON** — muat backup itu di perangkat/browser lain.

Satu-satunya yang diambil dari internet adalah font IBM Plex dari Google
Fonts; tanpa internet web app tetap jalan dengan font bawaan sistem.
