# Inventa — Sistem Informasi Manajemen Gudang & Distribusi Barang

Proyek UAS mata kuliah Desain UI/UX & Pemrograman Web (Kelompok 5). Aplikasi ini dibuat sebagai prototype berbasis web statis menggunakan HTML5, CSS3, dan JavaScript, dengan **Tailwind CSS** untuk halaman depan dan **AdminLTE (Bootstrap)** untuk halaman admin.

Alur pengerjaan: wireframe → prototype Figma → web final.

## Fitur Utama

**Halaman depan (Tailwind CSS)**
- Landing page dengan slider foto gudang yang bergeser otomatis (berhenti saat kursor di atas foto).
- Promosi layanan, video panduan penggunaan, carousel testimoni, dan form kontak (validasi, disimpan di `localStorage`).
- Tombol **Daftar** dan **Masuk** di navbar.
- Halaman **Daftar Akun** (`register.html`) dan **Login** (`login.html`).

**Halaman admin (AdminLTE)**
- Dashboard statistik gudang (ringkasan stok, grafik barang masuk/keluar, peringatan stok minimum).
- CRUD Data Barang, Data Supplier, Barang Masuk, Barang Keluar, Distribusi Barang, dan Kelola User.
- Riwayat Distribusi (tabel dengan pencarian).
- Pencarian, filter, dan paginasi pada setiap tabel.
- Kontrol akses per role.

## Cara Menjalankan

1. Buka `index.html` melalui browser (atau akses lewat link GitHub Pages jika sudah aktif). Koneksi internet diperlukan karena beberapa library seperti Tailwind CSS, AdminLTE, Chart.js, dan Font Awesome dipanggil lewat CDN.
2. Untuk masuk ke halaman admin, klik **Masuk** lalu gunakan akun demo:
   - **Admin:** `admin` / `admin123`
   - **Petugas Gudang:** `gudang` / `gudang123`
3. Pengunjung baru dapat membuat akun sendiri lewat tombol **Daftar** (lihat bagian **Pendaftaran Akun**).
4. Secara bawaan data disimpan di `localStorage` browser (hanya terlihat di browser/perangkat yang sama). Agar data admin dan petugas tersinkron antar perangkat, aktifkan sinkronisasi (lihat bagian **Sinkronisasi Data Antar Perangkat**). Jika ingin mengembalikan data barang dan transaksi ke awal, gunakan tombol **Reset Data** di dashboard (khusus Admin). Data user tidak ikut direset.

## Pendaftaran Akun

Halaman `register.html` memungkinkan pengunjung membuat akun sendiri.

- **Isian form:** nama lengkap, username, email, nomor HP, dan password.
- **Validasi:** semua kolom wajib diisi; username 3–20 karakter (huruf, angka, titik, underscore) dan harus unik; email harus valid dan unik; nomor HP diawali `08` dengan 10–14 digit; password minimal 6 karakter.
- **Role otomatis:** akun hasil pendaftaran mendapat role **User** dengan akses terbatas (hanya Dashboard). Tidak ada pilihan role pada form.
- **Pengaturan oleh Admin:** Admin dapat mengubah role akun tersebut (User → Petugas atau Admin) lewat menu **Kelola User**.
- Setelah berhasil mendaftar, pengguna diarahkan ke halaman login dengan pesan sukses.
- Role bawaan pendaftar diatur pada konstanta `DEFAULT_ROLE` di `register.html`. Ubah ke `'Petugas'` jika pendaftar harus langsung dapat mengisi transaksi.

## Role dan Hak Akses

| Menu | Admin | Petugas Gudang | User (hasil daftar) |
| --- | :---: | :---: | :---: |
| Dashboard | ✔ | ✔ | ✔ |
| Master Data (Data Barang, Data Supplier) | ✔ | ✘ | ✘ |
| Transaksi (Barang Masuk, Barang Keluar, Distribusi) | ✔ | ✔ | ✘ |
| Laporan (Riwayat Distribusi) | ✔ | ✘ | ✘ |
| Kelola User (lihat, tambah, ubah, hapus user) | ✔ | ✘ | ✘ |

- Menu yang tidak diizinkan tidak tampil di sidebar. Jika halamannya dibuka langsung lewat URL, pengguna dialihkan ke dashboard dengan pesan "Akses ditolak".
- Admin tidak dapat menghapus akunnya sendiri, tidak dapat mengubah role akunnya sendiri, dan tidak dapat menghapus Admin terakhir.
- User yang dihapus Admin otomatis keluar dari sistem saat halaman berikutnya dibuka.
- Hak akses didefinisikan pada konstanta `ACCESS` di `assets/js/admin.js`.

## Sinkronisasi Data Barang dan Barang Masuk

- Saat **Barang Masuk** dicatat, stok pada **Data Barang** otomatis bertambah. Mengubah jumlah akan menghitung ulang stok, dan menghapus catatan akan mengurangi stok kembali.
- Pada form Barang Masuk, **Supplier terisi otomatis** sesuai supplier yang terdaftar pada barang yang dipilih dan tidak dapat diubah dari form tersebut. Untuk mengganti supplier suatu barang, ubah dulu di **Data Barang**.
- Data yang tidak sesuai (supplier berbeda dengan supplier barang) ditolak saat disimpan.
- Pada **Barang Keluar**, transaksi ditolak jika stok tidak mencukupi.

## Sinkronisasi Data Antar Perangkat

`localStorage` terkunci per browser, sehingga data yang diubah Admin di satu perangkat tidak terlihat oleh Petugas di perangkat lain. Untuk berbagi data, aplikasi dapat memakai **Firebase Realtime Database** (gratis, tanpa kode server):

1. Buka [console.firebase.google.com](https://console.firebase.google.com), buat project baru (Google Analytics boleh dimatikan).
2. Menu **Build → Realtime Database → Create Database**, pilih lokasi (mis. Singapore), lalu pilih **Start in test mode**.
3. Buka tab **Rules**, ganti isinya dengan kode berikut lalu **Publish** (agar tidak kedaluwarsa dalam 30 hari):
   ```json
   { "rules": { ".read": true, ".write": true } }
   ```
4. Salin URL database dari tab **Data** (bentuknya `https://nama-project-default-rtdb.<wilayah>.firebasedatabase.app`).
5. Buka `assets/js/data.js`, tempel URL tersebut ke `const WMS_REMOTE_URL = '...';`, lalu deploy ulang (mis. push ke GitHub Pages).

Cara kerja: saat halaman dibuka, data diambil dari server; setiap perubahan (termasuk akun baru dari halaman Daftar) dikirim ke server; halaman admin memeriksa server tiap 10 detik dan memuat ulang otomatis bila ada perubahan dari perangkat lain (tidak saat form sedang terbuka). Lencana **Tersinkron** / **Offline (data lokal)** tampil di topbar. Saat pertama kali dipakai, server diisi data awal (akun `admin` dan `gudang` ikut dibuat). Jika `WMS_REMOTE_URL` dikosongkan atau server tidak terjangkau, aplikasi tetap berjalan dengan data lokal.

Batasan: bila dua orang mengubah koleksi yang sama (mis. data barang) pada saat bersamaan, perubahan yang terakhir disimpan yang menang. Dengan aturan di atas, siapa pun yang mengetahui URL database dapat membaca dan menulis data (termasuk password user yang tidak di-hash), jadi gunakan hanya untuk demo dan jangan memakai password asli.

## Struktur Folder

```
inventa-app/
├── index.html          Landing page: slider foto, layanan, video, carousel testimoni, form kontak
├── login.html          Halaman login
├── register.html       Halaman pendaftaran akun
├── admin/              Dashboard dan CRUD (barang, supplier, barang masuk, barang keluar,
│                       distribusi, riwayat, kelola user)
├── assets/
│   ├── css/            admin.css
│   ├── img/            Logo, foto gudang, dan video panduan penggunaan
│   └── js/
│       ├── data.js     Penyimpanan data (localStorage) dan data awal
│       └── admin.js    Layout, autentikasi, hak akses, dan mesin CRUD
└── wireframes/         Rancangan awal wireframe UI/UX
```

## Penyimpanan Data

Data disimpan di `localStorage` dengan awalan `wms_`: `wms_supplier`, `wms_barang`, `wms_masuk`, `wms_keluar`, `wms_distribusi`, `wms_users`, dan `wms_pesan` (pesan dari form kontak). Data awal (seed) dibuat otomatis saat aplikasi pertama kali dibuka. Sesi login disimpan di `sessionStorage` (`wms_user`) dan berakhir saat tab ditutup. Untuk mengembalikan semuanya ke kondisi awal, hapus data situs lewat pengaturan browser (atau jalankan `localStorage.clear()` di konsol).

## Catatan

- Aplikasi ini masih berupa prototype frontend tanpa backend server maupun database sungguhan. Pembatasan role dan password user hanya berlaku/tersimpan di browser (password belum di-hash), sehingga hanya cukup untuk keperluan demo.
- Perubahan stok barang dilakukan melalui menu **Barang Masuk** dan **Barang Keluar**, sedangkan menu **Distribusi** mencatat proses pengiriman/distribusi.
- Data barang atau supplier yang sudah tercatat pada transaksi tidak bisa langsung dihapus agar riwayat data tetap aman.
- Foto pada halaman depan berasal dari sumber gambar stok; periksa lisensinya jika proyek dipakai di luar keperluan tugas.
