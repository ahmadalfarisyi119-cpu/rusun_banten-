# RUSUN BANTEN — Petualangan Budaya

Paket ini disiapkan untuk publikasi melalui GitHub Pages.

## Isi paket

- `index.html` — halaman utama game (gunakan nama ini agar GitHub Pages dapat membukanya otomatis).
- `assets/videos/video-pembuka.mp4` — video pembuka.
- `assets/videos/materi-1.mp4` sampai `materi-6.mp4` — video enam materi.
- Model 3D, kuis interaktif, gambar, gaya visual, materi, dan navigasi yang semula tertanam di HTML tetap disertakan di `index.html`.
- `.nojekyll` — membantu GitHub Pages menyajikan aset tanpa pemrosesan Jekyll.

## Cara upload ke GitHub

1. Buat repository baru atau buka repository yang akan digunakan.
2. Pada tab **Code**, pilih **Add file → Upload files**.
3. Buka folder hasil ekstraksi paket ini, lalu unggah **isi foldernya**: `index.html`, folder `assets`, dan `.nojekyll` (README boleh ikut diunggah).
4. Commit perubahan ke branch `main`.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**; pilih branch `main` dan folder `/(root)`, lalu **Save**.
7. Tunggu proses deployment selesai. Buka alamat GitHub Pages yang ditampilkan di halaman Settings → Pages.

## Catatan

- Unggah folder `assets` bersama `index.html`; jangan hanya mengunggah file HTML.
- Semua video sudah dipisahkan dari HTML dan dipanggil menggunakan path relatif `assets/videos/...` agar file HTML jauh lebih ringan.
- Dua video yang semula melebihi batas unggah browser GitHub telah dikompres dengan tetap mempertahankan durasi dan konten videonya. Video lain dipertahankan tanpa transkode.
- Model 3D dan kuis yang semula tertanam tetap berada di dalam `index.html`.
- Pemuat model 3D menggunakan library `model-viewer` dari CDN unpkg, sehingga browser perlu koneksi internet saat membuka fitur model 3D.
- Progress dan pengaturan game menggunakan penyimpanan browser pada perangkat masing-masing; paket sumber ini tidak mengonfigurasi leaderboard online atau sinkronisasi antar-pemain.
- Fitur editor isi yang tidak aktif pada file sumber tetap tidak diubah dalam paket ini.

## Pemeriksaan teknis

JavaScript utama diperiksa dengan parser Node.js dan seluruh tujuh video diuji sebagai berkas MP4 yang valid. Pemeriksaan ini bukan pengganti uji coba langsung di browser setelah deployment.
