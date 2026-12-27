# Diya Collection — assets statis

Isi repo ini adalah assets statis toko Diya Collection (CSS/JS/gambar notes)
versi `2026-12-27-hp-baru-tahap163`, disajikan lewat GitHub Pages supaya
kuota unduhan Firebase tidak habis untuk file yang jarang berubah.
Katalog, akun, dan data pengguna tetap di Firebase. Toko: https://www.diyacollection.biz.id/

## Langkah unggah (sekali saja)
1. Buat repo publik baru di GitHub (nama bebas, mis. `diya-assets`).
2. Unggah seluruh isi folder ini ke root repo (termasuk `.nojekyll` dan folder `assets/`).
3. Settings → Pages → Source: Deploy from a branch → branch `main`, folder `/ (root)` → Save.
4. Tunggu 1-2 menit, cek `https://<username>.github.io/<repo>/assets/v1/version.json`
   harus menampilkan `"2026-12-27-hp-baru-tahap163"`.
5. Kabari Chiquita username + nama repo-nya; loader XML tahap164 diisi alamat itu,
   lalu Febri tempel XML dan tes hapus cache seperti biasa.
   Bila GitHub gagal diakses, loader otomatis cadangan ke Firebase.

## Update berikutnya
Setiap tahap baru: ganti file `assets/v1/*.json` yang berubah + `manifest.json`,
commit, lalu token `?v=` di XML loader dinaikkan. Tidak perlu impor Firebase lagi
untuk assets (impor hanya bila cadangan Firebase mau disamakan).
