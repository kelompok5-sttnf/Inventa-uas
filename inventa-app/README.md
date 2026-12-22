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

1. Buka `index.html` melalui browser. Koneksi internet diperlukan karena beberapa library seperti Tailwind CSS, AdminLTE, Chart.js, dan Font Awesome dipanggil lewat CDN. Ataupun bisa membukanya menggunakan link vercel berikut ini https://inventa-uas.vercel.app/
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
```

## Penyimpanan Data

Data disimpan di `localStorage` dengan awalan `wms_`: `wms_supplier`, `wms_barang`, `wms_masuk`, `wms_keluar`, `wms_distribusi`, `wms_users`, dan `wms_pesan` (pesan dari form kontak). Data awal (seed) dibuat otomatis saat aplikasi pertama kali dibuka. Sesi login disimpan di `sessionStorage` (`wms_user`) dan berakhir saat tab ditutup. Untuk mengembalikan semuanya ke kondisi awal, hapus data situs lewat pengaturan browser (atau jalankan `localStorage.clear()` di konsol).

## Catatan

- Aplikasi ini masih berupa prototype frontend tanpa backend server maupun database sungguhan. Pembatasan role dan password user hanya berlaku/tersimpan di browser (password belum di-hash), sehingga hanya cukup untuk keperluan demo.
- Perubahan stok barang dilakukan melalui menu **Barang Masuk** dan **Barang Keluar**, sedangkan menu **Distribusi** mencatat proses pengiriman/distribusi.
- Data barang atau supplier yang sudah tercatat pada transaksi tidak bisa langsung dihapus agar riwayat data tetap aman.