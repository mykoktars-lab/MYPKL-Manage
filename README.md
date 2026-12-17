# E-Logbook PKL Politala – Update

Versi update dari repository MYPKL-Manage.

Perubahan:
- Menyembunyikan menu To-Do List, Catatan Rumus, dan Kalkulator dari navigasi.
- Galeri dokumentasi tetap menggunakan grid foto yang sederhana.
- Kolom kegiatan pada hasil cetak menggunakan ukuran font adaptif dalam tinggi baris tetap.
- Judul kolom paraf menjadi "Paraf Pembimbing Lapangan".
- Bagian tanda tangan menjadi "Pembimbing PKL".
- Menambahkan isian nama pembimbing/divisi pada setiap baris logbook untuk dicetak kecil di bawah area paraf.

## Build APK
Workflow tersedia di `.github/workflows/build-apk.yml`.
Upload seluruh isi folder repository ke GitHub, lalu jalankan workflow melalui tab Actions.
APK akan tersedia di Artifacts setelah build berhasil.

## Catatan data
Aplikasi tetap menggunakan storage key lama `elogbook_pkl_politala_yusuf_v1` agar data lokal dari instalasi sebelumnya tetap dapat dibaca ketika aplikasi di-update dengan application ID dan signing yang kompatibel.
