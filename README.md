# Berkas Tan Malaka 1897–1949

Situs buku 3D interaktif untuk tugas Sejarah. Satu berkas HTML mandiri (`Tan-Malaka.html`) berisi 22 halaman, mesin balik-lembar berbasis CSS transform, 8 lembar keterangan foto, 10 catatan kaki, dan tampilan baca satu halaman penuh.

## Isi repo

```
Tan-Malaka.html     seluruh situs: CSS, JS, teks
vercel.json         agar "/" menampilkan Tan-Malaka.html
assets/img/         foto (dioptimalkan, dipakai halaman)
assets/fonts/       font woff2 yang di-host sendiri
assets/raw/         pemindaian sumber asli (tidak di-commit, lihat .gitignore)
```

## Deploy ke Vercel

1. Buka [vercel.com/new](https://vercel.com/new), import repo `tan-malaka`.
2. Framework preset: **Other**. Build command: kosong. Output directory: kosong (root).
3. Deploy. `vercel.json` sudah mengarahkan `/` ke `Tan-Malaka.html`.

Tidak ada proses build, tidak ada dependensi, tidak ada permintaan ke server luar saat runtime.

## Menjalankan lokal

Buka `Tan-Malaka.html` langsung di browser. Aset dimuat relatif, jadi folder `assets/` harus berada di sebelah berkas HTML. Kalau ingin lewat server:

```bash
python -m http.server 8000
```

lalu buka `http://localhost:8000/Tan-Malaka.html`.

## Penyusun

- Julius Wijaya
- Naomi Bagdjana
- Matthew Lawrence
- Davyn Santoso

Kelas XI-7.

## Interaksi

- Klik halaman: membaca penuh satu kolom (foto tetap bisa diklik di dalamnya).
- Klik foto: lembar keterangan dan sumbernya.
- Angka kecil di ujung kalimat: catatan kaki.
- Panah kiri/kanan, tombol bawah, atau tepi halaman: membalik lembar.
- Di layar sempit buku dibuka satu halaman.

## Sumber

Tan Malaka, *Dari Pendjara ke Pendjara* (1947–1948); Harry A. Poeze, *Tan Malaka: Pergulatan Menuju Republik 1897–1925* dan *Gerakan Kiri dan Revolusi Indonesia*; Oliver Crawford, *The Political Thought of Tan Malaka* (disertasi, Cambridge, 2018); *Tempo*, edisi khusus 11 Agustus 2008; Keppres No. 53 Tahun 1963. Daftar lengkap ada di halaman Sumber di dalam buku.

Foto: Wikimedia Commons, domain publik / CC. Berkas sumber dan lisensinya tercatat di `assets/raw/_meta.json`.