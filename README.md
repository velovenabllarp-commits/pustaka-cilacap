# PUSTAKA CILACAP

Prototype perpustakaan digital SMK Negeri 1 Cilacap. Website statis ini dapat dijalankan langsung di browser dan dipublikasikan dengan GitHub Pages.

## Fitur demo

- Halaman login demo serta dashboard siswa.
- Katalog buku dengan pencarian, filter kategori, tahun, dan ketersediaan.
- Detail buku, simulasi peminjaman, perpanjangan, dan riwayat.
- Profil, pengaturan, dan dashboard admin sederhana untuk mengelola koleksi.
- Layout responsif untuk desktop dan ponsel.

Semua akun dan data di prototype ini adalah data contoh yang tersimpan di browser. Ini belum terhubung ke server, basis data, autentikasi sungguhan, atau layanan e-book; jangan masukkan kata sandi atau data pribadi asli.

## Menjalankan lokal

Buka `index.html` di browser. Login tidak memerlukan kredensial; gunakan tombol **Jelajahi sebagai siswa**.

## Publikasi

Aktifkan GitHub Pages satu kali melalui **Settings → Pages → Build and deployment → Source: GitHub Actions**, lalu jalankan workflow **Publish Pustaka Cilacap** dari tab Actions. Setelah aktif, workflow menerbitkan isi repository ke GitHub Pages setiap ada push ke branch `main`.
