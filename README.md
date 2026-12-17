# Simulasi Sistem Lampu Lalu Lintas (Traffic Light System)

## Identitas

- Nama: Zhefitra
- Absen: 35
- Kelas: XI RPL 2

## Link Deploy

[https://zhefitra24.github.io/traffic-light/](https://zhefitra24.github.io/traffic-light/)

## Gambaran Umum Fitur

Aplikasi ini merupakan simulasi lampu lalu lintas persimpangan empat arah berbasis web. Versi sumbernya dibuat dengan PHP Native, lalu di-deploy sebagai situs statis (HTML, CSS, dan JavaScript) di GitHub Pages. Tampilan menggunakan visualisasi simpang empat arah dengan dua mode simulasi utama.

### 1. Single Phase-Based State Machine dan Siklus Empat Arah

- Seluruh lampu pada persimpangan dikendalikan oleh satu pengatur siklus terpusat berbasis waktu (`requestAnimationFrame` dengan akumulasi `elapsed`), bukan timer terpisah untuk tiap lampu.
- Mendukung skema 4 arah bergiliran satu per satu dengan urutan tetap: Utara, Timur, Selatan, Barat.
- Setiap arah memiliki fase Hijau, Kuning, dan Jeda Semua Merah (All-Red Clearance) yang dapat diatur melalui slider: Hijau 3–12 detik, Kuning 1–5 detik, dan All-Red 1–4 detik.
- Logika antarfase memastikan tidak ada dua arah berpotongan yang sama-sama menyala hijau atau kuning, dan badge **Siklus #** menunjukkan nomor siklus yang sedang berjalan.
- Fase kuning memakai logika *committed* (kendaraan yang sudah terlalu dekat dengan garis henti boleh melanjutkan), sedangkan arah hijau menunggu kotak simpang bersih dari kendaraan arah lain sebelum masuk.

### 2. Mode 1: Simulasi Traffic Light (Tanpa Mobil)

- Lampu bekerja otonom hanya berdasarkan durasi timer tetap (Hijau, Kuning, Jeda Semua Merah) tanpa sensor kendaraan.
- Menampilkan lampu lalu lintas pada tiap tiang beserta countdown LED, kartu status 4 arah (mini lights, countdown, status), panel status jalur aktif, dan highlight alur lajur (chevron) saat fase hijau atau kuning.
- Arah aktif dapat dipilih langsung dengan mengklik tiang lampu atau kartu status arah.

### 3. Mode 2: Simulasi Lalu Lintas (Dengan Mobil)

- Kendaraan digambar di atas kanvas 620×620 dengan variasi warna dan bentuk (sedan, SUV, van), lengkap dengan lampu rem yang menyala saat mengerem.
- Setiap mobil membaca status lampu, posisi garis henti, dan kendaraan terdekat di depannya pada lajur yang sama.
- Mobil berhenti tepat di belakang garis henti saat lampu merah, memanfaatkan fase kuning untuk melanjutkan jika sudah terlalu dekat untuk berhenti dengan aman, dan tetap melaju melewati persimpangan bila sudah melewati garis henti.
- Menjaga jarak aman antrean minimal 9 piksel dari mobil di depan, mengurangi kecepatan hingga 0 saat berhenti, serta menunda kemunculan mobil baru bila antrean di belakang masih penuh.
- Mobil dari arah hijau hanya masuk kotak simpang jika tidak ada kendaraan dari arah lain yang masih berada di dalam simpang.
- Menampilkan jumlah kendaraan aktif dan jumlah antrean pada kartu status tiap arah.

### 4. Kontrol Simulasi, Tema, dan Responsivitas

- Tombol mode **Tanpa Mobil** dan **Dengan Mobil** di header untuk berpindah antara kedua halaman simulasi.
- Kontrol **Jeda/Lanjut (Play/Pause)**, **Berikutnya**, **Reset**, kecepatan **0.5× / 1× / 2×**, serta preset durasi **Cepat** (3/1/1), **Normal** (5/2/1), dan **Padat** (8/2/2).
- Tombol tema **Siang/Malam** yang tersimpan di `localStorage`, sehingga pilihan tema tetap aktif setelah halaman dimuat ulang.
- Tampilan responsif untuk desktop, tablet, dan mobile: dua kolom di desktop/tablet landscape, satu kolom dengan panel status dan kontrol berdampingan di tablet portrait, serta bertumpuk di layar mobile. Ukuran simpang menyesuaikan lebar layar dan tinggi viewport.

## Struktur Folder

### Sumber (PHP Native)

```
pak hendro/
├── dengan-mobil.php   -> Sumber PHP mode Dengan Mobil (konfigurasi + HTML/CSS/JS)
├── tanpa-mobil.php    -> Sumber PHP mode Tanpa Mobil
├── README.md          -> Dokumentasi proyek
├── dist/              -> Versi statis siap deploy ke GitHub Pages
└── dist-upload.zip    -> Arsip zip versi statis untuk upload manual
```

### Deploy GitHub Pages (isi repo `traffic-light`)

```
traffic-light/
├── .nojekyll            -> Menandakan GitHub Pages menyajikan file statis tanpa Jekyll
├── index.html           -> Halaman entry point (mengarahkan ke dengan-mobil.html)
├── dengan-mobil.html    -> Versi statis mode Dengan Mobil (canvas + simulasi kendaraan)
├── tanpa-mobil.html     -> Versi statis mode Tanpa Mobil
└── README.md            -> Dokumentasi proyek
```

## Cara Menjalankan Secara Lokal

- Versi PHP: jalankan `php -S localhost:8000` di folder proyek, lalu buka `http://localhost:8000/dengan-mobil.php` atau `http://localhost:8000/tanpa-mobil.php`.
- Versi statis: jalankan `python3 -m http.server 8000 --directory dist`, lalu buka `http://localhost:8000/`.
