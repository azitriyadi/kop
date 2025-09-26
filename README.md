# KEDAI KOPI SENJA

sebuah kedai kopi kecil yang sedang berkembang. Saat ini, kami tidak hanya menjual minuman seperti kopi dan teh, tetapi juga beberapa makanan ringan (pastry) dan merchandise seperti cangkir dan biji kopi kemasan.

Bisnis saya berjalan cukup baik, tapi jujur saja, cara kerja saya masih sangat manual dan saya mulai kewalahan. Di sinilah saya harap Anda bisa membantu.

Masalah yang Saya Hadapi Saat Ini:
1. Pencatatan Stok Manual: Saat ini, semua pencatatan stok barang saya lakukan di buku tulis dan spreadsheet Excel. Setiap kali ada barang baru datang dari supplier atau ada penjualan, staf saya harus mencatatnya manual. Ini sangat memakan waktu dan sering terjadi kesalahan (salah catat, lupa catat).

2. Sering "Stok Kosong" atau "Stok Berlebih": Karena pencatatan yang tidak real-time, saya seringkali baru sadar biji kopi andalan kami habis saat pelanggan memesan. Sebaliknya, saya pernah memesan terlalu banyak susu segar yang akhirnya kedaluwarsa. Ini membuat pelanggan kecewa dan saya merugi.

3. Proses Kasir yang Lambat: Kasir saya harus mengetik harga secara manual atau melihat daftar harga. Saat kedai sedang ramai, ini membuat antrean menjadi panjang dan proses pembayaran terasa lambat.

4. Sulit Mengambil Keputusan Bisnis: Saya tidak punya data yang akurat. Saya tidak tahu pasti, produk mana yang paling laku bulan ini? Apakah Americano atau Cappuccino? Apakah croissant lebih laku dari donat? Semua hanya berdasarkan firasat, bukan data.

- Apa yang Saya Butuhkan dari Sistem Anda:
Saya membayangkan sebuah sistem website sederhana yang memiliki dua bagian utama: satu untuk kasir di depan (Point of Sale), dan satu untuk saya di belakang (Manajemen Inventaris).

- Halaman Kasir (Point of Sale - POS)

- Tampilannya harus sangat sederhana dan mudah digunakan, bahkan untuk staf yang tidak terlalu paham teknologi.

- Menampilkan daftar produk yang saya jual (mungkin dengan gambar kecil) yang bisa diklik.

- Ketika produk diklik, produk itu akan masuk ke dalam "keranjang belanja" di sisi layar.

- Sistem harus bisa menghitung total belanja secara otomatis.

- Setelah pembayaran diterima, kasir akan menyelesaikan transaksi, dan yang paling PENTING: stok produk yang terjual harus otomatis berkurang di sistem inventaris.

-  Halaman Admin (Manajemen Inventaris & Laporan)

Ini adalah halaman untuk saya. Saya harus login untuk bisa mengaksesnya. Di sini, saya ingin bisa:

5. Mengelola Produk:

Menambah produk baru (misal: "Latte Gula Aren") lengkap dengan harganya dan jumlah stok awal.

Mengubah harga produk jika ada kenaikan.

Melihat daftar semua produk saya beserta sisa stoknya secara real-time.

6. Mengelola Stok:

Ada fitur untuk "Tambah Stok". Jadi ketika supplier biji kopi datang, saya bisa masuk ke sistem, cari produk "Biji Kopi Robusta", dan tambahkan jumlah stoknya.

7. Melihat Riwayat Transaksi:

Saya ingin melihat daftar semua penjualan yang terjadi, diurutkan dari yang paling baru. Saya bisa lihat apa saja yang terjual dan totalnya berapa.

8. Laporan Sederhana:

Saya butuh laporan dasar yang menjawab pertanyaan ini: "Produk apa yang paling laris minggu ini?" dan "Berapa total pendapatan harian saya?".

9. Alur Kerja yang Saya Bayangkan:
Saya (Admin): Login ke halaman admin, menambahkan produk baru "Donat Cokelat" dengan harga Rp10.000 dan stok awal 30 buah.

Kasir: Membuka halaman POS. Tampilan produk sudah diperbarui dengan adanya "Donat Cokelat".

Pelanggan: Membeli 1 Kopi Susu dan 2 Donat Cokelat.

Kasir: Klik produk "Kopi Susu" 1 kali dan "Donat Cokelat" 2 kali. Total harga otomatis muncul.

Kasir: Menyelesaikan transaksi.

Sistem (Di Belakang Layar): Stok Kopi Susu berkurang 1, dan stok Donat Cokelat berkurang 2.

Saya (Admin): Di malam hari, saya login dan membuka laporan penjualan. Saya bisa melihat transaksi tadi dan ketika saya cek daftar produk, sisa stok Donat Cokelat sudah menjadi 28.

---

## Fitur Utama

-   ✅ Fitur A :
1.  Halaman Kasir (Point of Sale - POS) : 
                 - Login Sederhana untuk Kasir : Setiap kasir punya akun login sendiri ( username & password).
2.  Tampilan Daftar Produk:
                 - Menampilkan semua produk dalam bentuk kotak-kotak (grid) yang mudah dilihat.
                 - Setiap kotak menampilkan: Gambar produk (jika ada), Nama Produk, dan Harga.
3.  Proses Transaksi (Keranjang Belanja):
                 - Saat kasir mengklik sebuah produk, produk tersebut otomatis masuk ke daftar pesanan (keranjang) di sisi kanan layar.
                 - Jika produk yang sama diklik lagi, jumlahnya bertambah (misal: 2x Kopi Susu).
                 - Kasir harus bisa mengubah jumlah (quantity) atau menghapus produk dari daftar pesanan jika pelanggan berubah pikiran.
                 - Sistem secara otomatis menghitung Subtotal, Pajak (jika ada, bisa kita buat 10% saja), dan Total Akhir yang harus dibayar.
4.  Proses Pembayaran: 
                 - Setelah total akhir muncul, ada tombol "Bayar".
                 - Akan muncul pop-up atau kolom untuk memasukkan jumlah uang yang diberikan pelanggan.
                 - Sistem otomatis menghitung uang kembalian
5. Menyelesaikan Transaksi: 
                 - Setelah pembayaran selesai, kasir menekan tombol "Selesaikan Transaksi".
                 - Pada momen inilah, sistem WAJIB langsung memotong stok produk yang terjual dari database inventaris.
                 - (Opsional, tapi sangat bagus jika ada) Fitur untuk mencetak struk/nota dalam format simpel ke printer kasir. 

-   ✅ Fitur B : Halaman Admin (Dashboard Saya) : 
1.  Login Admin yang Aman: 
                 - Proses login yang terpisah dari login kasir.
2. Dashboard Utama: 
                 - Saat pertama kali login, saya ingin langsung melihat ringkasan bisnis hari ini:
                 - Total Pendapatan Hari Ini.
                 - Jumlah Transaksi Hari Ini.
                 - Daftar 3 Produk Paling Laku Hari Ini.
3.  Manajemen Produk (Menu CRUD - Create, Read, Update, Delete):
                 - Tambah Produk: Saya harus bisa menambahkan produk baru. Data yang dimasukkan: Nama Produk, Harga Jual, Kategori (Minuman/Makanan/Merchandise), Stok Awal, dan upload gambar produk.
                 - Lihat Daftar Produk: Menampilkan semua produk dalam bentuk tabel. Tabel ini harus ada kolom: Nama, Kategori, Harga, dan Sisa Stok Saat Ini.
                 - Peringatan Stok Rendah: Akan sangat membantu jika produk yang stoknya di bawah 5, misalnya, diberi tanda warna merah agar saya tahu harus segera restock.
                 - Ubah Produk: Saya bisa mengedit detail produk, terutama untuk mengubah harga.
                 - Hapus Produk: Menghapus produk yang sudah tidak saya jual lagi.

4. Manajemen Inventaris (Stok Barang): 
                 - Fitur khusus bernama "Tambah Stok". Fungsinya bukan menambah produk baru, tapi menambah jumlah stok untuk produk yang sudah ada. Misalnya, supplier datang membawa 20 bungkus biji kopi, saya bisa cari produk "Biji Kopi Robusta" lalu tambahkan 20 ke stok yang ada.
5. Laporan Penjualan: 
                  - Riwayat Transaksi: Saya bisa melihat semua detail transaksi yang pernah terjadi.
                  - Filter Laporan: Saya bisa memfilter laporan penjualan berdasarkan rentang tanggal (misalnya, dari tanggal 1 sampai 7 September).
                  - Laporan Produk Terlaris: Saya bisa melihat produk mana saja yang paling banyak terjual dalam periode waktu yang saya pilih.
---

## Cara Instalasi

1.  **Clone repository ini:**
    ```bash
    git clone [https://github.com/username/nama-proyek.git](https://github.com/username/nama-proyek.git)
    cd nama-proyek
    ```

2.  **Install dependensi Composer:**
    ```bash
    composer install
    ```

3.  **Install dependensi NPM:**
    ```bash
    npm install
    ```

4.  **Buat salinan file `.env`:**
    ```bash
    cp .env.example .env
    ```

5.  **Generate application key:**
    ```bash
    php artisan key:generate
    ```

6.  **Konfigurasi database Anda**
    Buka file `.env` dan sesuaikan pengaturan database Anda (DB_DATABASE, DB_USERNAME, DB_PASSWORD).

7.  **Jalankan migrasi database:**
    ```bash
    php artisan migrate --seed
    ```
    *(Opsional: `--seed` jika Anda memiliki seeder)*

8.  **Compile asset front-end:**
    ```bash
    npm run dev
    ```

9.  **Jalankan server pengembangan:**
    ```bash
    php artisan serve
    ```

Sekarang, buka `http://127.0.0.1:8000` di browser Anda.

---

## Tentang Saya

-   **Nama:** [Nama Anda]
-   **Email:** [email@anda.com]
-   **GitHub:** [https://github.com/username]