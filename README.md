# E-Kantin (Aplikasi Kantin Digital)

Aplikasi manajemen kantin sekolah modern berbasis Android yang terintegrasi dengan Firebase. Aplikasi ini dirancang dengan antarmuka **Material 3** yang elegan menggunakan tema *Indigo & Slate* untuk memberikan pengalaman pengguna yang premium dan responsif, baik bagi Pembeli maupun Penjual.

## ✨ Fitur Utama

### 1. Sistem Autentikasi Keamanan
Menggunakan **Firebase Authentication** untuk memastikan data pengguna aman. Mendukung fitur login dan registrasi akun untuk berbagai peran pengguna.

### 2. Manajemen Peran (User Roles)
Aplikasi memiliki sistem role yang dinamis:
- **Pembeli (Buyer)**: Dapat menjelajahi menu, memesan makanan, dan melacak status pesanan.
- **Penjual (Seller)**: Memiliki akses untuk mengelola stok menu dan memproses pesanan yang masuk.
- **Admin**: Mengelola data tenant (kantin) dan melihat laporan keuangan terpusat.

### 3. Manajemen Menu Digital
Penjual dapat dengan mudah menambah, mengedit, atau menghapus menu makanan dan minuman. Dilengkapi dengan pengelolaan kategori, harga, dan ketersediaan stok secara real-time.

### 4. Keranjang Belanja & Pemesanan
Sistem pemesanan yang intuitif memungkinkan pembeli untuk:
- Menambahkan beberapa item ke keranjang.
- Melihat total harga secara otomatis.
- Melakukan checkout dengan status pesanan yang diperbarui secara instan.

### 5. Sistem Chat Real-time
Fitur komunikasi langsung antara Pembeli dan Penjual menggunakan **Firebase Realtime Database**. Memudahkan koordinasi pesanan atau tanya jawab seputar menu.

### 6. Dashboard Penjual & Laporan Keuangan
Dilengkapi dengan fitur **Revenue Sharing** untuk menghitung bagi hasil secara otomatis antara penjual dan pihak pengelola kantin, serta dashboard untuk memantau performa penjualan.

## 🎨 Antarmuka Pengguna (UI)

Berikut adalah tampilan visual dari aplikasi E-Kantin:

| Halaman Login | Dashboard Pembeli |
| :---: | :---: |
| ![Login](screenshots/login.jpeg) | ![Dashboard Pembeli](screenshots/buyer_dashboard.jpeg) |

| Dashboard Penjual | Keranjang Belanja |
| :---: | :---: |
| ![Dashboard Penjual](screenshots/seller_dashboard.jpeg) | ![Keranjang](screenshots/cart.jpeg) |

## 📋 Manajemen Proyek (SCRUM)

Pengembangan aplikasi ini dikelola menggunakan metodologi SCRUM untuk efisiensi dan transparansi progres.

- **Link ClickUp**: [Klik di sini untuk melihat Progres SCRUM](INSERT_CLICKUP_LINK_HERE)

## 🛠️ Teknologi yang Digunakan

- **Bahasa Pemrograman**: Java (Android SDK)
- **Desain**: Material 3 Design System
- **Database**: Firebase Firestore & Realtime Database
- **Backend Services**: Firebase Auth & Firebase Storage

## 🚀 Cara Menjalankan Project

1. Clone repository ini.
2. Buka folder proyek menggunakan Android Studio.
3. Pastikan file `google-services.json` milik Anda sudah terpasang.
4. Lakukan sinkronisasi Gradle.
5. Jalankan aplikasi menggunakan Emulator atau Perangkat Fisik.
