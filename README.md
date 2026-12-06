# Notification API & Web Admin (Flask, MySQL & FCM)

Dokumentasi backend API dan Web Admin berbasis Python Flask yang berjalan di `localhost`, terhubung ke database MySQL untuk menyimpan data *user*, *device* (`fcm_token`), dan riwayat notifikasi, serta menerima pendaftaran FCM token dari aplikasi Android (APK).

## Identitas Mahasiswa
- **Nama:** Fadhil Hidayattulloh
- **NIM:** 1124160087
- **Kelas:** Software Engineering 2

---

## Ringkasan & Tujuan Praktik
- Menyediakan API di `localhost` untuk pengelolaan data dan pengiriman notifikasi.
- Menyimpan data ke database MySQL, termasuk data *device* dan `fcm_token` yang terdaftar.
- Mengambil dan mendaftarkan `fcm_token` dari aplikasi Android (APK) ke server/database agar perangkat dapat menerima notifikasi.
- Mendokumentasikan tahapan pengerjaan serta hasil pengujian lengkap dengan *screenshot*.

## Arsitektur Singkat Sistem
1. **Aplikasi Android (APK):** Melakukan autentikasi/koneksi ke API, mengambil `fcm_token` perangkat, dan mengirimkannya ke endpoint backend agar tersimpan di database.
2. **Backend API (`localhost`):** Memproses *request* API, memvalidasi data, membaca/menulis data ke MySQL, serta mengirim notifikasi ke perangkat target melalui FCM.
3. **Web Admin (`localhost`):** Antarmuka web untuk memantau data, melihat *device* & `fcm_token` yang terdaftar, mengirim notifikasi, dan melihat riwayat pengiriman.
4. **Database MySQL:** Menyimpan data utama sistem, termasuk tabel *device* yang menampung `fcm_token` setiap perangkat yang terdaftar dari Android.

## Struktur Folder
```text
PERTEMUAN_10/
├── notification_api/
│   ├── app.py
│   └── ...
├── postman/
│   └── ...
├── screenshots/
│   └── ...
└── README.md
```

## Cara Menjalankan di Lokal (`localhost`)
1. Pastikan layanan **MySQL** aktif (misalnya melalui Laragon) dan database sudah siap digunakan.
2. Masuk ke folder proyek backend (`notification_api`) dan pastikan dependensi Python sudah terpasang (`pip install -r requirements.txt`).
3. Jalankan server Flask di `localhost`:
   ```bash
   python app.py
   ```
4. Buka aplikasi Web Admin di browser (`http://localhost:5000` atau port sesuai konfigurasi) serta jalankan aplikasi Android (APK) untuk mendaftarkan `fcm_token` perangkat.

## Hasil Pengujian (Screenshot)

1. Pengujian Web Admin — Halaman Kirim Notifikasi
- Endpoint: `http://localhost:5000/`
- Hasil: Halaman Web Admin berjalan di `localhost` dan dapat diakses untuk mengelola pengiriman notifikasi maupun memantau data yang terhubung ke API dan database.
- Screenshot: `screenshots/01-web-admin-send.png`

  ![Web Admin Sender](screenshots/01-web-admin-send.png)

2. Bukti Request & Response Pengiriman Notifikasi (Web Admin)
- Endpoint: `POST/api/notifications`
- Hasil: Setelah tombol kirim diklik, bagian Request memperlihatkan payload JSON yang dikirim (target_type: "user", user_id: 6), sedangkan bagian Response menampilkan success: true, pesan "Notifikasi disimpan & dikirim", recipient_count: 1, sent_count: 1, failed_count: 0, serta status: 200 dari FCM pada device_id: 1.
- Screenshot: `screenshots/02-web-admin-response.png`

  ![Hasil Response](screenshots/02-web-admin-response.png)

3. Pengujian Web Admin — Daftar Device
- Endpoint: `http://localhost:5000/devices`
- Hasil: Daftar device yang terdaftar dari aplikasi Flutter beserta pemilik, platform, dan potongan fcm_token tampil di halaman Devices.
- Screenshot: `screenshots/03-web-admin-device.png`

  ![Daftar Device](screenshots/03-web-admin-device.png)

4. Pengujian Web Admin — Daftar / Riwayat Notifikasi
- Endpoint: `http://localhost:5000/history`
- Hasil: Riwayat notifikasi yang pernah dikirim beserta jumlah penerima, status terkirim/gagal, dan jumlah sudah dibaca tampil di halaman History
- Screenshot: `screenshots/04-web-admin-history.png`

  ![Riwayat Notifikasi](screenshots/04-web-admin-history.png)

5. Pengujian Notifikasi Masuk di Android Emulator
- Perangkat: Emulator Android.
- Hasil: Notifikasi berhasil diterima/muncul di perangkat Android yang `fcm_token`-nya sudah terdaftar di database.
- Screenshot: `screenshots/05-user-notifikasi.png`

  ![Notifikasi Masuk di Android](screenshots/05-user-notifikasi.png)
