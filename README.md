# Studio Animasi Linimasa 2026

Aplikasi web satu file bergaya studio gelap modern untuk mengubah file riwayat perjalanan **Google Timeline (`Linimasa.json`)** menjadi video animasi rute vertikal **9:16 (MP4)** siap unggah ke TikTok, Instagram Reels, maupun WhatsApp Status.

> **Tautan Live GitHub Pages:** https://novitaduri.github.io/linimasa-2026-studio/

## Fitur Utama

- **100% Lokal & Aman Privasi**: Seluruh parsing file `Linimasa.json` (format baru `semanticSegments` maupun format lama Google Takeout `timelineObjects`) dan proses rendering video dilakukan sepenuhnya di browser Anda. Tidak ada data GPS yang dikirim ke server mana pun.
- **Data Contoh Sintetis Bawaan**: Repositori publik ini hanya menggunakan data perjalanan fiktif/dummy yang aman untuk diindeks mesin pencari.
- **5 Layer Peta Gratis (Tanpa API Key)**:
  - CARTO Dark Matter (Default)
  - CARTO Voyager
  - OpenStreetMap Standar
  - **OpenStreetMap Standar (Mode Gelap)** — menggelapkan hanya petak peta sehingga warna neon rute & HUD tetap tajam
  - OpenTopoMap
- **Durasi Fleksibel hingga 2 Menit Penuh**: Pilih durasi animasi `15`, `30`, `45`, `60`, `90`, atau `120` detik.
- **Mode Kamera Pintar**: **Tetap (Fit Semua Rute)** atau **Ikuti Perjalanan (Follow)** dengan proteksi anti-rekursi dan throttling halus.
- **Filter Lonjakan GPS (Spike)**: Menyaring titik koordinat melompat ekstrem secara otomatis dan menampilkan jumlah titik tersaring.
- **Download MP4 Langsung**: Menggunakan **WebCodecs (`VideoEncoder` + `VideoFrame`)** dan **`mp4-muxer@5.2.2`** untuk menghasilkan video MP4 H.264 (`720×1280` HD atau `1080×1920` Full HD) lengkap dengan tile peta, rute neon glow, dan HUD glassmorphism. Dilengkapi fallback otomatis ke `MediaRecorder` serta opsi sekunder **Rekam Layar (WebM)**.
- **Mode Rekam (Fokus 9:16)**: Menyembunyikan panel kontrol sementara untuk pratinjau layar penuh.

## Cara Penggunaan Singkat

1. Buka aplikasi melalui tautan GitHub Pages di atas (atau jalankan `index.html` via server lokal).
2. Jelajahi animasi bawaan atau klik **Unggah Linimasa.json** untuk memuat file Google Timeline pribadi Anda secara lokal.
3. Atur **Layer Peta**, **Durasi Animasi**, **Mode Kamera**, serta aktifkan **Saring Lonjakan GPS** bila diperlukan.
4. Pilih resolusi (`720×1280` atau `1080×1920`) lalu klik **Download MP4 Langsung** untuk merender dan mengunduh video MP4.

## Kompatibilitas Browser

- **Chrome / Edge / Brave / Opera terbaru (Desktop & Android)**: Mendukung penuh ekspor MP4 H.264 langsung via WebCodecs + `mp4-muxer`.
- **Browser lain tanpa WebCodecs H.264**: Secara otomatis menggunakan fallback `MediaRecorder` (MP4/WebM).

## Atribusi Peta

- Data peta & petak standar oleh [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).
- Basemap gelap & Voyager oleh [CARTO](https://carto.com/attributions).
- Peta topografi oleh [OpenTopoMap](https://opentopomap.org/) (CC-BY-SA).
