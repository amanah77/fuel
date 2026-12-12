# Web App Animasi Data — HTML Standalone

Web app animasi grafik seri waktu, tanpa PHP, tanpa server, tanpa database.
Isinya sama dengan web app versi Muse yang sudah disetujui (V1 + revisi
terakhir): animasi grafik portrait 9:16 720×1280 dan format lebar, grafik
reveal mengikuti dot, sumbu kiri zoom out saat rekor baru, efek momen dan
jejak dot/logo custom dengan halo hijau-merah, ATH hijau, ATL (tahun) merah,
panel "Cara angka berubah", panel bahasa (Indonesia, English, Spanyol,
Mandarin, Jepang) & mata uang (Rupiah/Dollar/satuan asli, kurs manual 1 USD =
Rp18.000), input manual/tempel/CSV, ekspor video MP4 60 fps dan gambar
720×1280. Tampilannya layout studio: di layar lebar panel kontrol dan panel
"Paste JSON dataset" ada di kiri, panggung animasi portrait 9:16 sticky di
kanan (portrait hanya untuk panggungnya, bukan seluruh halaman); di HP
animasi tampil dulu di atas, panel-panel di bawahnya.

## Struktur file

- `index.html` — web app-nya.
- `assets/datasets/index.json` — daftar dataset yang dimuat web app.
- `assets/datasets/pertamax.json` — dataset Pertamax RON 92 2000–2026
  (35 titik), satu-satunya dataset bawaan, lengkap dengan narasi Bahasa
  Indonesia: 16 klip suara tertanam sebagai data URI base64 di field
  `narration` (caption besar di bawah, musik latar WebAudio pelan yang
  mengecil saat narator bicara, hook di 3 detik pertama). Karena tertanam
  di JSON, narasi ikut bekerja di GitHub Pages dan file standalone
  offline. Mode narasi memakai tempo khusus sekitar 48 detik supaya klip
  tidak bertumpuk, dan hasil ekspor video 720×1280 berisi audio
  narasi+musik serta caption terbakar.
- `assets/logos/pertamax.svg` — logo dot bawaan (tetes Pertamax 92).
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

Cara tercepat: paste dataset langsung di panel **"Paste JSON dataset"** di
halaman utama, lalu tekan **"Generate grafik"**. Format yang dikenali:
skema dataset bawaan, `{title, unit, points:[{date, value}]}`, array
`{date, value}`, varian `tanggal/nilai` dan `time/price`,
`data/observations`, peta tanggal→nilai, serta CSV/TSV tempelan Excel.
Judul dan satuan terisi otomatis (bisa diubah), ada pratinjau jumlah titik
dan rentang tanggal, tanggal dobel dipakai yang terakhir, dan error
ditampilkan dalam Bahasa Indonesia. Dataset hasil paste langsung jadi
grafik, tersimpan di browser setelah reload, bisa diedit/dihapus/diekspor,
dan otomatis dapat klip narasi dari momen penting (awal, naik/turun tajam,
rekor, akhir) yang siap diedit, di-generate suara Google, atau diupload
MP3 sendiri. Dataset Pertamax bawaan tetap ada.

Dataset bawaan sengaja dipisah jadi file JSON supaya gampang dibaca dan
diedit, termasuk oleh agent AI lain, tanpa mengutak-atik `index.html`:

- **Dataset baru:** buat file JSON baru di `assets/datasets/` mengikuti
  format `pertamax.json`, lalu daftarkan di `assets/datasets/index.json`.
- **Mengubah dataset lama:** edit file JSON-nya dan naikkan field `version`
  di file itu, supaya browser pengunjung memperbarui salinan lokalnya tanpa
  menimpa logo dan pengaturan pengguna.

## Data & backup

Dataset hasil editan, logo, dan pengaturan tersimpan di browser yang membuka
web app ini (localStorage), bukan di GitHub/cPanel — jadi tidak otomatis
sinkron antar perangkat. Dataset bawaan yang tidak lagi terdaftar di
`assets/datasets/index.json` otomatis dihapus dari salinan lokal browser
pengunjung (dataset buatan sendiri tetap aman).

Di panel "Narasi & musik", daftar klip tampil ringkas satu baris per klip
(tanggal, caption, status suara, durasi). Ikon pensil di kanan tiap baris
membuka editor klip itu saja — ketikan/caption, "Generate swara Google",
"Dengar ketikan", upload audio, dengar/hapus audio custom, dan hapus
ketikan — lalu menutupnya kembali ke daftar ringkas. Tiap klip bisa diketik
narasi sendiri: ketikan
menjadi caption besar, tersimpan per dataset+klip di perangkat ini, dan bisa
didengar memakai suara browser (speechSynthesis, suara Indonesia bila
tersedia). Ketikan juga bisa dibuatkan suara Google Gemini TTS lewat
Cloudflare Worker `https://animasi-data-tts.pndmyid.workers.dev/tts` dengan
tombol "Generate swara Google"; WAV hasilnya disimpan di IndexedDB sebagai
audio custom, jadi ikut diputar dan masuk ekspor video. API key Google hanya
ada di secret Worker. Pengguna memasukkan `APP_PIN` yang sama dengan secret
Worker di panel; PIN itu hanya tersimpan di localStorage browser/perangkat
ini dan bisa dihapus dengan tombol "Hapus PIN". Kalau ketikan diubah setelah
suara Google dibuat, panel menandai caption dan suara bisa tidak sinkron
sampai di-generate ulang.

Prioritas suara per klip: audio Google/upload custom (MP3/WAV/M4A/OGG,
disimpan di IndexedDB) > ketikan suara browser > narator bawaan. Caption
ketikan ikut terbakar di ekspor video/gambar. Suara browser tidak bisa
direkam ke file ekspor, jadi klip ketikan tanpa audio Google/upload di ekspor
hanya caption + musik. Di halaman standalone ada panel
"File standalone & backup":

- **Unduh file standalone** — satu file HTML dengan snapshot dataset
  tertanam, bisa dibuka offline.
- **Backup data (JSON)** — simpan semua dataset ke satu file JSON.
- **Impor backup JSON** — muat backup itu di perangkat/browser lain.

Yang diambil dari internet adalah font IBM Plex dari Google Fonts dan, hanya
saat tombol generate ditekan, suara Google TTS dari Cloudflare Worker di
atas; tanpa internet web app tetap jalan dengan font bawaan sistem, narator
bawaan, upload custom, dan suara Google yang sudah tersimpan di perangkat.
