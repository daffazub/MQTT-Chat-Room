# MQTT Chat Room

Aplikasi demo chat real-time satu halaman untuk presentasi kuliah Teknik Informatika. Peserta memindai QR code di HP, memasukkan nama panggilan, lalu mengobrol lewat broker MQTT publik. Semua data mengalir melalui broker — tidak ada backend sendiri.

Fitur yang didemokan: **publish/subscribe**, **broker**, **topic**, **wildcard**, **QoS 0/1/2**, **retained message**, dan **Last Will**.

- Teknologi: HTML + CSS + JavaScript murni (tanpa framework, tanpa build step).
- Pustaka: [MQTT.js 5.10.1](https://cdn.jsdelivr.net/npm/mqtt@5.10.1/dist/mqtt.min.js) dari CDN jsDelivr.
- Broker bawaan: `wss://broker.hivemq.com:8884/mqtt` (cadangan: `wss://test.mosquitto.org:8081/mqtt`).
- Semua antarmuka berbahasa Indonesia.

> **Peringatan:** ini broker publik. Jangan mengirim data pribadi atau sensitif. Siapa pun yang tahu nama topik dapat membaca pesannya.

## Struktur proyek

```
Chat Room MQTT/
├── index.html        # aplikasi (CSS + JS inline)
├── README.md
├── docs/
│   └── PRD.md
└── tools/
    └── qr-info.md
```

## Cara menjalankan lokal

**Cara 1 — buka langsung**

Klik dua kali `index.html`, atau buka file itu di browser. Semua fitur berjalan tanpa server karena asetnya hanya CDN.

**Cara 2 — server lokal (disarankan untuk uji dua tab dan QR dari HP)**

```bash
cd "D:/KULIAH/Semester 4/Chat Room MQTT"
python -m http.server 8080
```

Lalu buka <http://localhost:8080> di browser.

Untuk dicoba dari HP di jaringan Wi-Fi yang sama, cari IP komputer (`ipconfig` di Windows), jalankan server dengan `python -m http.server 8080 --bind 0.0.0.0`, lalu buka `http://<IP-komputer>:8080/?room=demo`.

## Publikasi ke GitHub Pages dan QR code

1. Buat repositori baru di GitHub, misalnya `mqtt-chat-room`.
2. Unggah isi folder ini (`index.html`, `README.md`, `docs/`, `tools/`). `index.html` harus berada di root repositori.
3. Buka **Settings → Pages**, pilih **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. URL akan menjadi:
   `https://<username>.github.io/mqtt-chat-room/`
5. Buka URL tersebut dengan parameter ruang, misalnya:
   - Audiens: `https://<username>.github.io/mqtt-chat-room/?room=ti4a`
   - Presenter (layar proyektor): `https://<username>.github.io/mqtt-chat-room/?room=ti4a&mode=presenter`
6. Buat QR code dari URL audiens memakai salah satu cara di [`tools/qr-info.md`](tools/qr-info.md), lalu tempel QR itu di slide.

Semua klien yang membuka URL dengan `?room=ti4a` akan bertemu di topik `kelas-ti-sem4-ti4a/chat`.

## Parameter URL

| Parameter | Nilai | Contoh | Keterangan |
|---|---|---|---|
| `room` | huruf kecil, angka, `-`, `_` (maks. 24) | `?room=ti4a` | Kode ruang. Default `demo`. Huruf besar dan simbol lain dibersihkan. |
| `mode` | `presenter` | `?mode=presenter` | Membuka panel Info MQTT, Presenter, dan Pesan Mentah; font lebih besar dan kontras lebih tinggi. |

Bisa digabung: `index.html?room=x7k2&mode=presenter`.

Nama topik dibentuk dari prefix + room:

```
kelas-ti-sem4-<room>/chat      # topik chat
kelas-ti-sem4-<room>/#         # wildcard untuk seluruh sub-topik ruang itu
kelas-ti-sem4-<room>/uji       # contoh topik lain untuk demo wildcard
```

## Skenario demo 7 menit

Persiapan: buka jendela presenter dengan `?room=demo&mode=presenter` di laptop yang tersambung proyektor, siapkan satu tab audiens di laptop/HP sebagai pembanding, dan tampilkan QR di slide.

| Waktu | Yang dilakukan | Konsep MQTT yang ditunjukkan |
|---|---|---|
| 0:00–0:45 | Perkenalkan masalah: chat tanpa backend, cukup broker. Tunjukkan badge status berubah dari *Menghubungkan* ke **Terhubung**. | Peran **broker** sebagai perantara; koneksi **WSS**; Client ID acak (`chat_xxxxxxxx`) di panel Info MQTT. |
| 0:45–1:30 | Minta audiens scan QR, isi nama, klik Masuk. Pesan sistem "… bergabung" muncul di layar. | **Publish** ke topik chat dan **subscribe** otomatis ke `kelas-ti-sem4-demo/chat`. |
| 1:30–2:30 | Audiens mengirim pesan; tunjukkan bubble kiri (orang lain) dan kanan (sendiri), lalu buka **Pesan Mentah** untuk memperlihatkan JSON `{"nama","teks","waktu"}`. | Format payload, topik, QoS level pada paket yang diterima. |
| 2:30–3:15 | Presenter memilih **QoS 1**, kirim beberapa pesan; lalu QoS 2 dan bandingkan. Jelaskan konsekuensi tiap level. | **QoS**: 0 at most once, 1 at least once (bisa duplikat), 2 exactly once. |
| 3:15–4:15 | Presenter klik **Langganan wildcard #**, lalu publish ke topik `kelas-ti-sem4-demo/uji` lewat form *Publish ke topik custom*. Pesan muncul karena cocok dengan `#`. | **Wildcard** `+` (satu level) dan `#` (semua level di bawahnya). |
| 4:15–5:15 | Aktifkan **Retain**, kirim satu pesan, lalu buka tab/HP baru dan masuk ruang yang sama. Pesan retained langsung tampil (bertanda *retained*). Akhiri dengan tombol **Hapus pesan retained**. | **Retained message**: broker menyimpan pesan terakhir per topik untuk pelanggan baru. |
| 5:15–6:15 | Tutup paksa tab audiens (tutup tab, bukan tombol keluar). Dalam beberapa detik muncul "… keluar" di layar presenter. | **Last Will and Testament**: broker menyiarkan wasiat klien yang terputus mendadak. |
| 6:15–7:00 | Tutup dengan ringkasan alur: klien → publish ke topik → broker → semua subscriber. Sebutkan batasan topik publik dan keamanan. | Rangkaian konsep: broker, topic, pub/sub, wildcard, QoS, retain, will. |

Tips: gunakan dua perangkat nyata (laptop + HP) agar terlihat bahwa pesan benar-benar melewati jaringan, bukan hanya state lokal.

## Troubleshooting

**WebSocket diblokir / tidak bisa connect**

- Jaringan kampus, kantor, atau hotel kadang memblokir port non-443. Coba jaringan lain (tethering HP).
- Pastikan memakai `wss://` (bukan `ws://`). Halaman `https://` hanya boleh membuka `wss://`.
- Ekstensi pemblokir atau firewall bisa memutus WebSocket. Coba mode incognito.
- HiveMQ publik memakai port **8884** untuk WSS. Jika port itu diblokir, ganti broker.

**Broker lambat atau tidak stabil**

- Broker publik dipakai bersama seluruh dunia; antrean dan latensi bisa naik drastis saat ramai.
- Gunakan kode ruang yang unik agar tidak tercampur peserta lain yang kebetulan memakai topik serupa.
- Untuk presentasi penting, siapkan broker cadangan (lihat bawah) atau broker MQTT sendiri (Mosquitto/EMQX) dengan WebSocket aktif.

**Pesan tidak muncul**

1. Periksa badge status: harus **Terhubung**.
2. Pastikan kedua tab memakai `room` yang sama. Topik aktif terlihat di panel Info MQTT.
3. Buka panel **Pesan Mentah**: kalau payload masuk tetapi bubble tidak muncul, berarti format JSON tidak sesuai.
4. Jangan mengirim teks biasa ke topik chat — klien hanya menerima JSON `{"nama","teks","waktu"}`.
5. Pastikan jam perangkat benar; waktu ditampilkan dari payload, bukan dari jam lokal penerima.

**Ganti broker**

Semua konfigurasi ada di blok `KONFIG` pada bagian atas `<script>` di `index.html`:

```js
var KONFIG = {
  BROKER: 'wss://broker.hivemq.com:8884/mqtt',
  BROKER_CADANGAN: 'wss://test.mosquitto.org:8081/mqtt',
  PREFIX_TOPIK: 'kelas-ti-sem4',
  ...
};
```

- Ubah `BROKER` untuk memakai broker lain (harus mendukung WebSocket + TLS).
- Tombol **Pakai broker cadangan** di panel Info MQTT berpindah antara `BROKER` dan `BROKER_CADANGAN` tanpa mengedit file.
- Ubah `PREFIX_TOPIK` bila ingin memakai topik yang lebih unik, misalnya `demo-mqtt-2026`.
- Broker cadangan `test.mosquitto.org` lebih longgar tetapi sering lambat; jangan pakai untuk acara besar.

**Retained message mengganggu demo berikutnya**

Pesan retained akan terus dikirim ke setiap klien baru. Hapus dengan tombol **Hapus pesan retained di topik chat** di panel Presenter (payload kosong + retain). Lakukan setelah demo selesai.

## Uji manual dengan dua tab

1. Jalankan `python -m http.server 8080`, buka <http://localhost:8080/?room=uji1> di tab A dan tab B.
2. Masuk dengan nama berbeda di kedua tab (misal "Budi" dan "Sari").
3. Kirim pesan dari tab A: harus muncul di tab B dalam waktu kurang dari 1 detik, dan di tab A sebagai bubble kanan.
4. Ketik `<script>alert(1)</script>` lalu kirim: harus tampil sebagai teks biasa, tanpa alert.
5. Buka tab C dengan `?room=uji2`: pesan dari ruang `uji1` tidak boleh muncul.
6. Putuskan jaringan sebentar (matikan Wi-Fi) lalu nyalakan lagi: badge menjadi *Menyambung ulang* lalu **Terhubung** tanpa memuat ulang halaman.
7. Buka satu tab dengan `?mode=presenter`, aktifkan Retain, kirim pesan, lalu masuk dari tab baru: pesan retained tampil.
8. Tutup paksa satu tab audiens: dalam beberapa detik tab lain menerima pesan "… keluar".

## Batasan yang diketahui

- Broker publik: tidak privat, bisa lambat, dan pesan bisa dibaca siapa pun yang tahu topiknya.
- Tidak ada riwayat pesan selain 50 pesan terakhir di layar dan retained message terakhir per topik di broker.
- Nama tidak diverifikasi; siapa pun bisa memakai nama yang sama. Deteksi "pesan sendiri" memakai pencocokan payload, sehingga dua orang dengan nama identik bisa terlihat sama.
- Jumlah pesan dihitung per sesi tab dan tidak bertahan setelah muat ulang.
- Tema dan nama tidak disimpan; setiap muat ulang meminta nama lagi.
- Wildcard dan topik custom hanya tersedia di mode presenter.
- Bergantung pada CDN jsDelivr (MQTT.js) dan pada WebSocket port 8884 yang tidak diblokir jaringan.
