# PRD — MQTT Chat Room

## 1. Ringkasan

Aplikasi web demo untuk presentasi mahasiswa Teknik Informatika tentang MQTT. Audiens (±20–50 orang) memindai QR code, membuka satu halaman web, memasukkan nama panggilan, lalu bertukar pesan real-time melalui broker MQTT publik. Aplikasi berfungsi sebagai alat peraga langsung untuk konsep publish/subscribe, broker, topik, wildcard, QoS, retained message, dan Last Will.

## 2. Tujuan

- Memberi pengalaman langsung memakai MQTT kepada 20–50 peserta dalam satu sesi presentasi.
- Menampilkan konsep MQTT secara transparan (topik, payload, QoS, retain, client ID).
- Dapat dijalankan tanpa backend, tanpa build step, dan tanpa instalasi di perangkat peserta.
- Cukup andal untuk presentasi 7 menit, dengan indikator status dan auto-reconnect.

## 3. Pengguna

| Pengguna | Kebutuhan |
|---|---|
| Presenter (dosen/mahasiswa) | Kontrol demo: QoS, retain, topik custom, wildcard, panel teknis, tampilan proyektor. |
| Audiens (mahasiswa) | Masuk cepat dari HP lewat QR, chat sederhana, tanpa pengaturan. |

## 4. Ruang lingkup

**Termasuk:** satu halaman statis, chat real-time via broker publik, mode presenter, panel info teknis, pesan mentah, Last Will, eskaping XSS.

**Tidak termasuk:** akun/autentikasi, riwayat permanen, database, moderasi, unggah berkas, notifikasi push, backend sendiri, build tool.

## 5. Kebutuhan fungsional

### Must

| ID | Kebutuhan |
|---|---|
| F1 | Koneksi ke broker melalui WSS dengan Client ID acak berformat `chat_` + 8 karakter acak. |
| F2 | Layar masuk: input nama panggilan maksimal 20 karakter dan tombol **Masuk**. |
| F3 | Auto-subscribe ke topik `<PREFIX>-<room>/chat`; `PREFIX` bawaan `kelas-ti-sem4`; `room` dari `?room=xxxx`, default `demo`. |
| F4 | Kirim pesan (publish) JSON `{"nama","teks","waktu"}`, teks maksimal 200 karakter, lewat tombol **Kirim** dan tombol Enter. |
| F5 | Tampilkan pesan real-time sebagai bubble; pesan sendiri di kanan, orang lain di kiri; auto-scroll; maksimal 50 pesan terakhir di layar. |
| F6 | Indikator status koneksi (Menghubungkan / Terhubung / Menyambung ulang / Terputus) dengan warna berbeda dan auto-reconnect. |

### Should

| ID | Kebutuhan |
|---|---|
| F7 | Kode ruang dari URL (`?room=x7k2`) sehingga kelompok berbeda tidak saling menerima pesan. |
| F8 | Panel **Info MQTT** yang dapat dilipat: broker, topik aktif, Client ID, QoS, jumlah pesan terkirim/diterima. |
| F9 | Mode presenter (`?mode=presenter`): pilihan QoS 0/1/2, toggle Retain, input topik subscribe tambahan (mendukung `+` dan `#`), input topik publish custom. |

### Could

| ID | Kebutuhan |
|---|---|
| F10 | Panel **Pesan Mentah** menampilkan topik, payload, QoS, dan flag retain setiap pesan masuk. |
| F11 | Last Will: saat klien terputus paksa, broker menyiarkan `<nama> keluar` ke topik chat; pesan `<nama> bergabung` dikirim saat masuk. |
| F12 | Tombol **Bersihkan layar** yang hanya membersihkan tampilan lokal. |

## 6. Kebutuhan non-fungsional

- **Keamanan:** semua teks masuk dirender dengan `textContent` (bukan `innerHTML`); payload divalidasi dengan `try/catch` dan pesan berformat salah diabaikan; banner tetap "Broker publik: jangan kirim data pribadi atau sensitif".
- **Responsif:** mobile-first, nyaman pada lebar ≥360 px, tetap terbaca dari proyektor.
- **Mode presenter:** font lebih besar, kontras lebih tinggi, dukungan tema gelap/terang.
- **Aksesibilitas:** label form eksplisit, fokus terlihat, kontras memadai, status diumumkan lewat `role="status"`.
- **Performa:** pesan tampil < 1 detik pada jaringan normal.
- **Kualitas kode:** fungsi terpisah (connect, subscribe, publish, render), komentar singkat berbahasa Indonesia pada bagian berkaitan konsep MQTT.

## 7. Desain antarmuka

- Header: nama aplikasi, kode ruang, badge status, tombol tema.
- Banner peringatan broker publik di bawah header.
- Area chat di tengah dengan bubble dan auto-scroll; kolom input menempel di bawah.
- Panel Info MQTT, Presenter, dan Pesan Mentah berbentuk accordion; tertutup untuk audiens, terbuka di mode presenter.
- Satu warna aksen, gaya bersih, tanpa gambar eksternal.

## 8. Arsitektur & teknologi

- `index.html` tunggal: CSS dan JS inline.
- MQTT.js 5.10.1 dari jsDelivr (versi dipin).
- Broker `wss://broker.hivemq.com:8884/mqtt`, cadangan `wss://test.mosquitto.org:8081/mqtt`.
- Konfigurasi broker, prefix topik, batas karakter, dan batas pesan berada di konstanta `KONFIG` di atas script.
- Topik: `kelas-ti-sem4-<room>/chat`, wildcard `kelas-ti-sem4-<room>/#`.
- Payload: `{"nama": string, "teks": string, "waktu": ISO-8601}`; pesan sistem menambahkan `"sistem": true`.

## 9. Kriteria penerimaan

- [ ] Dua tab browser dapat saling kirim pesan di room yang sama.
- [ ] Room berbeda tidak saling menerima pesan.
- [ ] Input berisi `<script>` tampil sebagai teks biasa.
- [ ] Reconnect otomatis berfungsi saat koneksi diputus lalu dipulihkan.
- [ ] Mode presenter: QoS, retain, dan subscribe wildcard `<PREFIX>-<room>/#` berfungsi.
- [ ] Pesan retained langsung diterima klien yang baru masuk.
- [ ] Last Will terkirim saat tab ditutup paksa.
- [ ] Tidak ada error di console browser.

## 10. Risiko & batasan

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Broker publik lambat atau ramai | Pesan terlambat, demo tersendat | Broker cadangan, kode ruang unik, uji sebelum presentasi |
| WebSocket port 8884 diblokir jaringan | Tidak bisa connect | Jaringan alternatif/tethering, broker dengan port 443 |
| Topik publik dapat dibaca pihak lain | Kebocoran informasi | Banner peringatan, larangan data sensitif |
| Retained message tertinggal | Mengganggu demo berikutnya | Tombol hapus retained di mode presenter |
| Nama tidak unik | Pesan sendiri sulit dibedakan | Deteksi berbasis payload; gunakan nama pembeda saat demo |
