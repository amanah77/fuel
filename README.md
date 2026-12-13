# Web App Animasi Data — HTML Standalone

Web app animasi grafik seri waktu, tanpa PHP, tanpa server, tanpa database.
Isinya sama dengan web app versi Muse yang sudah disetujui (V1 + revisi
terakhir): animasi grafik portrait 9:16 720×1280 dan format lebar, grafik
reveal mengikuti dot, sumbu kiri zoom out saat rekor baru, efek momen dan
jejak dot/logo custom dengan halo hijau-merah, ATH hijau, ATL (tahun) merah,
panel "Cara angka berubah", panel bahasa (Indonesia, English, Spanyol,
Mandarin, Jepang) & mata uang (Rupiah/Dollar/satuan asli, kurs manual 1 USD =
Rp18.000), input manual/tempel/CSV, ekspor video MP4 60 fps dan gambar
720×1280.

## Struktur file

- `index.html` — web app-nya.
- `assets/datasets/index.json` — daftar dataset yang dimuat web app.
- `assets/datasets/bitcoin.json` — dataset Bitcoin 2009–2026 (868 titik),
  lengkap dengan metadata, catatan sumber, dan pengaturan default.
- `assets/datasets/pertamax.json` — dataset Pertamax RON 92 2000–2026
  (35 titik), lengkap dengan trial narasi Bahasa Indonesia: 7 klip suara
  tertanam sebagai data URI base64 di field `narration` (caption besar di
  bawah, musik latar WebAudio pelan yang mengecil saat narator bicara, hook
  di 3 detik pertama). Karena tertanam di JSON, narasi ikut bekerja di
  GitHub Pages dan file standalone offline. Mode narasi memakai tempo
  khusus sekitar 41 detik supaya klip tidak bertumpuk, dan hasil ekspor
  video 720×1280 berisi audio narasi+musik serta caption terbakar.
- `assets/logos/bitcoin.svg` dan `assets/logos/pertamax.svg` — logo dot
  bawaan (koin Bitcoin lucu dan tetes Pertamax 92).
- `assets/standalone.html` — halaman unduh file standalone & backup. Halaman
  ini tidak ditautkan dari halaman utama, jadi pengunjung biasa tidak
  melihatnya (bukan proteksi password: yang tahu URL-nya tetap bisa membuka).

## Cara pakai

- **GitHub Pages:** web app ini terbit di https://amanah77.github.io/fuel/
  (Settings → Pages → Deploy from a branch, main, root).
- **Offline:** buka halaman standalone (`#standalone` atau
  `assets/standalone.html`), lalu unduh file standalone-nya. File hasil
  unduhan menanam snapshot dataset, jadi bisa dibuka dobel klik tanpa
  internet dan tanpa folder `assets/`.
- **cPanel:** upload `index.html` beserta folder `assets/` ke `public_html`
  atau folder subdomain.

## Menambah / mengubah dataset

Dataset sengaja dipisah jadi file JSON supaya gampang dibaca dan diedit,
termasuk oleh agent AI lain, tanpa mengutak-atik `index.html`:

- **Dataset baru:** buat file JSON baru di `assets/datasets/` mengikuti
  format `bitcoin.json`, lalu daftarkan di `assets/datasets/index.json`.
- **Mengubah dataset lama:** edit file JSON-nya dan naikkan field `version`
  di file itu, supaya browser pengunjung memperbarui salinan lokalnya tanpa
  menimpa logo dan pengaturan pengguna.

## Data & backup

Dataset hasil editan, logo, dan pengaturan tersimpan di browser yang membuka
web app ini (localStorage), bukan di GitHub/cPanel — jadi tidak otomatis
sinkron antar perangkat. Di halaman standalone ada panel
"File standalone & backup":

- **Unduh file standalone** — satu file HTML dengan snapshot dataset
  tertanam, bisa dibuka offline.
- **Backup data (JSON)** — simpan semua dataset ke satu file JSON.
- **Impor backup JSON** — muat backup itu di perangkat/browser lain.

Satu-satunya yang diambil dari internet adalah font IBM Plex dari Google
Fonts; tanpa internet web app tetap jalan dengan font bawaan sistem.
