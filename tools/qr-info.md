# Membuat QR Code untuk Link Hosting

QR code berisi URL halaman chat (bukan nama file lokal). Audiens memindai QR, browser HP membuka halaman, lalu mereka masuk ke ruang yang sama.

## 1. Siapkan URL yang akan dijadikan QR

Format:

```
https://<username>.github.io/<repo>/?room=<kode-ruang>
```

Contoh:

```
https://budi.github.io/mqtt-chat-room/?room=ti4a
```

Catatan:

- Jangan sertakan `mode=presenter` pada QR audiens — mode itu untuk layar presenter.
- Gunakan kode ruang yang unik dan pendek, misalnya `ti4a`, `x7k2`, atau `demo-2026`.
- Pastikan halaman sudah aktif (bukan 404) sebelum QR dicetak.
- Untuk uji coba lokal dari HP, ganti domain dengan IP komputer, misalnya `http://192.168.1.10:8080/?room=uji`. Server harus dijalankan dengan `python -m http.server 8080 --bind 0.0.0.0` dan HP berada di Wi-Fi yang sama. QR berisi `http://` lokal hanya cocok untuk uji internal.

## 2. Pilihan pembuatan QR

### A. Generator QR online (paling cepat)

1. Buka generator seperti <https://www.qr-code-generator.com/> atau <https://qrcode.io/>.
2. Pilih tipe **URL** (bukan teks biasa).
3. Tempel URL audiens, buat QR, unduh dalam format **PNG** atau **SVG**.
4. SVG lebih tajam saat dicetak/diproyeksikan.

Jangan memakai layanan yang mengarahkan QR ke halaman perantara (short link berbayar). QR harus langsung berisi URL GitHub Pages.

### B. Python (lokal, tanpa unggah URL ke pihak lain)

```bash
pip install qrcode[pil]
python -c "import qrcode; qrcode.make('https://budi.github.io/mqtt-chat-room/?room=ti4a').save('qr-ti4a.png')"
```

Atau dengan opsi ukuran dan koreksi galat:

```bash
python - <<'PY'
import qrcode

url = "https://budi.github.io/mqtt-chat-room/?room=ti4a"
qr = qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_M, box_size=12, border=4)
qr.add_data(url)
qr.make(fit=True)
qr.make_image(fill_color="black", back_color="white").save("qr-ti4a.png")
print("QR dibuat untuk:", url)
PY
```

### C. Node.js

```bash
npx qrcode -o qr-ti4a.png -w 1024 "https://budi.github.io/mqtt-chat-room/?room=ti4a"
```

## 3. Uji QR sebelum presentasi

1. Pindai QR dengan kamera HP (jangan hanya melihat preview di laptop).
2. Pastikan browser membuka URL yang benar, termasuk `?room=...`.
3. Masuk dengan nama uji, kirim satu pesan, dan pastikan pesan tampil di tab presenter.
4. Coba dari jaringan seluler, bukan hanya Wi-Fi yang sama, untuk memastikan halaman publik bisa diakses.

## 4. Tips presentasi

- Tampilkan QR ukuran besar di satu slide, minimal 6×6 cm di layar proyektor.
- Sertakan URL dalam bentuk teks di bawah QR untuk yang gagal memindai.
- Cetak QR di kertas A5 sebagai cadangan bila proyektor bermasalah.
- Gunakan kontras hitam-putih; hindari QR dengan logo di tengah untuk URL panjang.
- Siapkan satu QR cadangan untuk ruang lain bila ruang utama penuh atau topiknya bentrok dengan pengguna lain di broker publik.
